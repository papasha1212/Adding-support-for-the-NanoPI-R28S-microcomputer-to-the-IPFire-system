# 10 — Maintainer review guide

Suggested review order with concrete commands. Branch
`nanopi-r28s`, base `01770bf`, HEAD `9735c93`. All commands assume the
repository root as working directory.

## Step 1 — Overall diff

```sh
git log --oneline 01770bf..HEAD          # expect exactly 1 commit
git show 9735c93                          # kernel config line + rationale
git diff --stat                           # expect 4 files, +79/−4 total
git status --porcelain                    # 2 untracked paths + backup file
```

## Step 2 — Architectural isolation

Read [01-change-inventory.md](01-change-inventory.md) and
[07-ipfire-build-integration.md](07-ipfire-build-integration.md). Check
that every hunk is either additive, inside an `aarch64` condition, or a new
file. The only global-behavior change is `make.sh` (step 9 below).

## Step 3 — Kernel configuration

```sh
git show 9735c93 -- config/kernel/config-aarch64-generic
grep -n "DWCMSHC\|MMC_DW_ROCKCHIP" config/kernel/config-aarch64-generic
```

Expect: one line flipped to `=m`; `MMC_DW_ROCKCHIP=y` remains (microSD).
Cross-check the dracut hostonly rule claim:
`grep -rn "mmc/host" config/ | head`.

## Step 4 — DTS and drivers (patch 0009)

```sh
less src/patches/linux/aarch64/0009-rockchip-rk3528-nanopi-r28s.patch
grep -n "patch -Np1" lfs/linux     # application hook, line ~150
```

Review against the upstream commit IDs recorded in each patch header; the
documented fuzz/offset deviations are described in
[04-device-tree-and-hardware.md](04-device-tree-and-hardware.md).
Optional dry check on a pristine 6.18.67 tree:
`patch --dry-run -Np1 < 0009-….patch`.

## Step 5 — U-Boot backport series

```sh
ls src/patches/u-boot/2026.10/
for f in src/patches/u-boot/2026.10/*.patch; do sed -n '1,25p' "$f"; done
```

Each header carries authorship and upstream commit IDs — these are
third-party (u-boot-rockchip queue) commits, not project code. Verify they
match the IDs quoted in [05-bootloader-and-boot-chain.md](05-bootloader-and-boot-chain.md).

## Step 6 — External binaries

The recipe pins rkbin @ `74213af1e952…`, files `rk3528_bl31_v1.20.elf`,
`rk3528_ddr_1056MHz_v1.11.bin`, BLAKE2s in `lfs/u-boot`. Independent SHA-256
values and sizes: [05 §"Verified build evidence"](05-bootloader-and-boot-chain.md).
Licensing question: [09 L5](09-known-limitations.md).

## Step 7 — `lfs/u-boot` recipe

```sh
git diff -- lfs/u-boot
```

Check: separate `UBOOT2_*` namespace; `objects` + BLAKE2 entries; defconfig
`nanopi-zero2-rk3528_defconfig`; `BOOTCOMMAND`/`IDENT_STRING` seds;
`BL31=`/`ROCKCHIP_TPL=` passed to make; size sanity `≤16744448`; install to
`/usr/share/u-boot/nanopi_r28s/`; tree cleanup. Confirm the 2024.10 path is
byte-identical to base (`git diff 01770bf -- lfs/u-boot` shows only additions).

## Step 8 — `lfs/flash-images` recipe + rootfiles

```sh
git diff -- lfs/flash-images config/rootfiles/common/aarch64/u-boot
```

Confirm: R2S `dd` unchanged and earlier; copy-then-dd order; both `xz` and
both `.b2`; R28S name suffix `-nanopi_r28s`; rootfile lines follow the
`nanopi_r2c` pattern.

## Step 9 — `make.sh` (review separately; likely drop/split)

```sh
git diff -- make.sh
```

Two hunks: `--network` on all `make_pkg` calls; `IPFIRE_BUILD_JOBS`
override. Neither is needed for R28S functionality.

## Step 10 — Regression check for other ARM boards

- `git diff 01770bf -- config/rootfiles/ lfs/ make.sh` — confirm no hunk
  outside aarch64 conditions/new files touches other boards.
- After the build finishes: compare the R2S image against a baseline build
  (bytes outside the bootloader gap should be identical to the pre-change
  pipeline output; at minimum the R2S `dd` source file must be unchanged:
  `/usr/share/u-boot/nanopi_r2s/u-boot-rockchip.bin` comes from the
  untouched 2024.10 block).

## Step 11 — Image structure (after build completes)

```sh
ls -la images_aarch64/*.img.xz *.b2
xz -dc ipfire-2.29-core207-aarch64-nanopi_r28s.img.xz | fdisk -l -   # partitions
# mount boot/root, check /boot/dtb-*/rockchip/rk3528-nanopi-r28s.dtb exists
# cmp R2S vs R28S images outside [32KiB, 32KiB+9463808)
b2sum -c images_aarch64/*.b2
```

## Step 12 — Hardware (user-side)

Write R28S image to microSD; serial 1500000 8N1; expect U-Boot banner
"NanoPi R28S - IPFire.org", correct FDT selection, kernel boot, WAN+LAN.
Then eMMC/USB/RTC checks per [09](09-known-limitations.md).

## Step 13 — Upstream tasks

- Linux: get the DTS series into a 6.18.x stable or accept permanent
  downstream patch (09 L12).
- U-Boot: the backported series already exists upstream in newer releases;
  long-term, consider following IPFire's U-Boot version policy instead of
  a pinned 2026.10.
- Decide the rkbin redistribution question (09 L5).

## Dependencies between changes

- Independent: A1 (kernel config), A4 (DTS patch), A5 (U-Boot patches).
- A2 (recipe) depends on A5; A3 depends on A2; A6 depends on A2+A3.
- A7 (make.sh) depends on nothing and is required by nothing — review first
  for possible removal.