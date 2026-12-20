# 06 — Flash image generation

## Pre-existing mechanics (not changed by this project)

`lfs/flash-images` builds the aarch64 image roughly as (line numbers may
drift):

1. Stage a rootfs from rootfiles into `$(DIR_TMP)/root`.
2. Partition with `sfdisk`: boot FAT32 starting at sector 32768 (16 MiB),
   EFI partition, root ext4 (~2.5 GiB base).
3. `mkfs.*-d` against the staged tree; grub EFI install for aarch64;
   `uEnv.txt` with per-partition UUIDs.
4. Hard-coded Rockchip step (line ~298 before the change):
   `dd if=/usr/share/u-boot/nanopi_r2s/u-boot-rockchip.bin of=$(IMG) bs=1K seek=32 conv=notrunc`
   — the R2S bootloader written at the **32 KiB** offset, inside the gap
   before the first partition at 16 MiB.
5. `xz` compress to `$(IMAGES_DIR)/$(SNAME)-$(VERSION)-core$(CORE)-$(BUILD_ARCH).img.xz`,
   then `b2sum`.

Resulting standard artifact name for this tree:
`ipfire-2.29-core207-aarch64.img.xz`.

## The change (uncommitted, +16 lines)

View with `git diff -- lfs/flash-images`.

1. New variable next to `IMAGE_FILE` (line ~33):

   ```
   IMAGE_FILE_R28S = $(IMAGES_DIR)/$(SNAME)-$(VERSION)-core$(CORE)-$(BUILD_ARCH)-nanopi_r28s.img.xz
   ```

   → in this tree: `ipfire-2.29-core207-aarch64-nanopi_r28s.img.xz`.

2. Inside the existing `ifeq "$(BUILD_ARCH)" "aarch64"` block, immediately
   **after** the untouched R2S `dd`:

   ```
   cp -v $(IMG) $(IMG).nanopi_r28s
   dd if=/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin of=$(IMG).nanopi_r28s bs=1K seek=32 conv=notrunc
   ```

   The comment in the recipe states the design: identical preinstalled
   system, bootloader replaced, same partition layout, same 32 KiB offset;
   board selection happens at U-Boot runtime via SARADC HW_ID.

3. Compression and checksums are duplicated for the second image, both
   guarded by `ifeq "$(BUILD_ARCH)" "aarch64"`; the temporary
   `$(IMG).nanopi_r28s` is removed after compression.

## R2S preservation analysis

- The R2S `dd` line is **unchanged** and executes before the copy; the R2S
  image content and name are produced by exactly the old code path.
- The copy happens after all R2S-relevant writes, so the R28S image differs
  from the base image **only** in the bytes covered by the R28S
  `u-boot-rockchip.bin` write.
- Residual-data question: the R28S bootloader (9 463 808 B ≈ 9.03 MiB at
  offset 32 KiB) is **larger** than the R2S one, so it overwrites more of
  the pre-partition gap. The gap (32 KiB … 16 MiB) contains no filesystem
  data in the IPFire layout, so no partition content is touched; but stale
  bytes from the R2S bootloader beyond the R28S image's own length could
  remain inside the gap. Practically irrelevant for BootROM (which reads a
  fixed layout) but worth a structural check on the final image — logged in
  09 as a verification item, **not** treated as a defect.
- Size fit: 9 463 808 B + 32 768 B offset < 16 MiB first partition —
  `Confirmed` arithmetically and by the recipe's own runtime sanity check.

## What is verified vs. not

- `Confirmed`: the diff exists and implements exactly the above; R2S path
  unchanged; output names as stated.
- `Not tested`: **no image has been produced yet.** `images_aarch64/`
  contains only `packages/` (checked 2026-12-19); the build has not reached
  `flash-images`. Nothing about the actual second image (partition table
  integrity after the `cp`, UUIDs, bootability) is proven.
- Planned structural verification when the image exists: `fdisk -l`,
  `sfdisk -d`, mount boot/root partitions, compare R2S vs R28S images
  outside the bootloader gap (expect identical), verify `.b2`.

## Known design trade-offs (recorded, not fixed here)

- Both images are built in one `flash-images` run — no board selector
  variable was introduced (see [07](07-ipfire-build-integration.md)).
- The second image doubles the `xz` compression time and image disk usage;
  acceptable for now.
- If more RK3528-family boards appear, the current one-off `cp`+`dd` block
  will want a loop; deliberately not generalized yet (YAGNI, easier review).