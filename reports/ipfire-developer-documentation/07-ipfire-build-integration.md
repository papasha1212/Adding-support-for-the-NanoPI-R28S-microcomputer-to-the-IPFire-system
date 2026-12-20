# 07 — Integration into the IPFire build system

Answers to the maintainer's questions, each anchored to real code.

## 1. How does IPFire know it is building ARM64?

`make.sh` derives `BUILD_ARCH` from the `--target` option
(`make.sh --target=aarch64 build`); `BUILD_ARCH` is exported into every LFS
recipe environment by `execute()`/`make_pkg()` (associative array
`environ`, make.sh lines ~630–780 and ~966–996). Recipes branch
with `ifeq "$(BUILD_ARCH)" "aarch64"`. `BUILDTARGET` is only the toolchain
triplet (`aarch64-pc-linux-gnu`), **not** a board selector — confirmed by
its actual usage. **No board-level selector exists in IPFire**, and this
project deliberately does not add one.

## 2. How are packages selected?

`make.sh` walks the `lfs/` directory; package order is fixed by the
build sequence (`lfsmake2` calls). No new package is introduced by this
project — the R28S work lives **inside existing packages** (`u-boot`,
`flash-images`) and **inside data files** (kernel config, patch dirs).

## 3. How does U-Boot join the chain?

Unchanged: `lfs/u-boot` is one package. The new 2026.10 build is an extra
block at the end of the same `$(TARGET)` recipe, sharing `$(DIR_DL)` (the
download/cache dir), the stamp machinery and the chroot. Downloads of the
new objects happen through the standard `objects =` mechanism with BLAKE2
verification, so a corrupted/missing tarball or blob fails the build
explicitly.

## 4. How does `flash-images` get its artifacts?

Via the rootfs staging: `lfs/u-boot`'s install steps put
`/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin` into the build rootfs;
rootfiles (`config/rootfiles/common/aarch64/u-boot`, updated) declare it;
`flash-images` stages that tree and `dd`s from it. Same mechanism as
`nanopi_r2s`/`nanopi_r2c`/`nanopi_r4s`. The kernel DTB arrives the same way
(`/boot/dtb-$(KVER)/rockchip/rk3528-nanopi-r28s.dtb`, automatic via the
existing "copy all dtbs" install loop in `lfs/linux`).

## 5. How is the R28S build separated from other boards?

- Kernel: the DWCMSHC line is additive; the DTS patch only adds files/nodes
  and shrinks Zero2 (a board IPFire does not ship an image for).
  `rk3528-nanopi-r28s.dtb` is an **extra** DTB file; existing DTBs are
  byte-comparable to before except where upstream commits intentionally
  restructured Zero2 DTS (split into dtsi — same effective content).
- U-Boot: fully separate source tree, defconfig, output directory, install
  path. 2024.10 build untouched.
- Images: separate output file; the base (R2S) image pipeline is untouched.

## 6. Existing mechanisms reused without change

`make.sh` orchestration, LFS download+BLAKE2 verification, chroot/unshare
execution, stamp files in `log_aarch64/`, rootfiles checking
(`src/compare-rootfile`), dracut initramfs generation, `sfdisk`/`mkfs` image
assembly, `xz`+`b2sum` packaging.

## 7. What was actually necessary for the new board?

Five things (see 01): kernel config line, DTS backport patch, U-Boot 2026.10
backport series, `lfs/u-boot` second build block, `lfs/flash-images` second
image + rootfiles entries.

## 8. New dependencies?

Build-time: none for the host beyond what IPFire already requires; the new
downloads (U-Boot tarball, two rkbin blobs) add ~tens of MB to the cache.
Runtime: none new (the DWCMSHC module ships inside the existing kernel
module set).

## 9. Regression risk to other ARM64 platforms?

- `lfs/flash-images`: risk is limited to the aarch64 branch; the added code
  runs after the R2S `dd` and only reads `$(IMG)`. The `xz` of the base
  image still reads `$(IMG)` (unchanged), so even a failure of the R28S copy
  cannot corrupt the R2S artifact — but it **will** fail the build (exit
  code propagates), which is the desired loud failure.
- `lfs/u-boot`: the new block runs after the existing installs; a failure
  fails the whole `u-boot` package (affects all boards' image assembly, but
  only by stopping the build, not by producing wrong artifacts).
- `make.sh` (A7): the `--network` flag and `IPFIRE_BUILD_JOBS` override are
  the only changes with **global** effect. `--network` loosens build
  isolation for every package; `IPFIRE_BUILD_JOBS` is inert unless the env
  var is set. Recommend reviewing/dropping these before upstream submission.

## Build-harness changes detail (A7)

`make.sh` line ~1053: `make_pkg --chroot …` → `make_pkg --network --chroot …`
(all packages). Line ~2520:
`SYSTEM_PROCESSORS="${IPFIRE_BUILD_JOBS:-$(system_processors)}"`.
Both were introduced to run the build comfortably under WSL2/QEMU. They are
**not** required by the R28S feature itself and are **excluded from the
NanoPi R28S change set and publication**.