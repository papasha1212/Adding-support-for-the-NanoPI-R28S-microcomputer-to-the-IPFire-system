# 01 — Change inventory

Complete registry of every change related to NanoPi R28S support, as found in
the repository on 2026-12-19. Categories:

- **A. Implemented** — present in the current source tree.
- **B. In progress / partially verified** — present but not fully validated.
- **C. Researched, not implemented** — considered, deliberately not in the code.
- **D. Open tasks** — required for complete board support.

Line numbers refer to the working-tree state on 2026-12-19 and may drift; the
quoted block context is the stable anchor.

---

## A. Implemented changes

### A1. Kernel config: `CONFIG_MMC_SDHCI_OF_DWCMSHC=m` — COMMITTED

- File: `config/kernel/config-aarch64-generic`
- Type: modification of existing config, **committed** as `9735c930e7d1`
  (only commit on top of base `01770bf`).
- Location: line 2412, in the `CONFIG_MMC_SDHCI_*` block:
  `# CONFIG_MMC_SDHCI_OF_DWCMSHC is not set` → `CONFIG_MMC_SDHCI_OF_DWCMSHC=m`.
- Problem solved: the optional eMMC socket of the R28S hangs off a Synopsys
  DWCMSHC controller; without this driver the eMMC cannot be probed.
- Rationale for `=m` (module) and the full technical argument: see
  [03-kernel-configuration.md](03-kernel-configuration.md).
- Used by: kernel build (`lfs/linux` consumes `config/kernel/config-aarch64-generic`),
  dracut initramfs generation (hostonly=no installs `drivers/mmc/host`).
- Dependencies: DT node for the controller must exist (it does — provided by
  upstream `rk3528.dtsi` and re-enabled in `rk3528-nanopi.dtsi`, see A4).
- Verified: source-level `Confirmed`. Runtime `Not tested` (stated explicitly
  in the commit message).

### A2. `lfs/u-boot` — second, isolated U-Boot 2026.10 build — UNCOMMITTED

- File: `lfs/u-boot` (diff: +59/−1, unstaged; view with `git diff -- lfs/u-boot`)
- Type: modification of existing recipe.
- What was there before: recipe builds U-Boot 2024.10 (`VER = 2024.10`) plus
  ATF 2.12 and installs `u-boot-rockchip.bin` for five Rockchip boards
  (incl. `nanopi_r2s`, `nanopi_r2c`), Raspberry Pi, Orange Pi.
- What is added:
  - New variables block after `ATF_VER = 2.12`: `UBOOT2_VER = 2026.10`,
    `UBOOT2_DL_FILE`, `UBOOT2_DL_FROM` (GitHub codeload tarball of tag
    `v2026.10`), `UBOOT2_DIR_APP = $(DIR_SRC)/u-boot-2026.10`,
    `RKBIN_REV = 74213af1e952c4683d2e35952507133b61394862`,
    `RKBIN_DL_FROM` (raw.githubusercontent.com rockchip-linux/rkbin),
    `RK3528_BL31 = rk3528_bl31_v1.20.elf`, `RK3528_TPL = rk3528_ddr_1056MHz_v1.11.bin`.
  - `objects` extended with the three new downloads; BLAKE2 checksums pinned
    for all three (comment: "verified 2026-12-12").
  - New install block at the end of `$(TARGET)`: unpack tarball → apply all
    `src/patches/u-boot/2026.10/*.patch` with `patch -Np1` →
    `make CROSS_COMPILE="" nanopi-zero2-rk3528_defconfig` →
    `sed` of `CONFIG_BOOTCOMMAND` to `"console=ttyS0,1500000n8;bootflow scan -lb"`
    and `CONFIG_IDENT_STRING` to `" NanoPi R28S - IPFire.org"` →
    `make CROSS_COMPILE="" BL31=$(DIR_DL)/rk3528_bl31_v1.20.elf
    ROCKCHIP_TPL=$(DIR_DL)/rk3528_ddr_1056MHz_v1.11.bin HOSTCC="gcc $(CFLAGS)"` →
    size sanity check `≤ 16744448` bytes (gap between 32 KiB bootloader offset
    and first partition at 16 MiB) → install to
    `/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin` → remove build tree.
- Isolation: the 2024.10 tree, its sources, the existing five board installs
  and all non-Rockchip boards are untouched; the new build uses a separate
  `UBOOT2_DIR_APP` and is removed after install.
- Why a second version instead of bumping 2024.10: RK3528/R28S support exists
  only in much newer U-Boot (see [05-bootloader-and-boot-chain.md](05-bootloader-and-boot-chain.md));
  bumping the shared recipe would put five shipping boards at risk.
- Verified: recipe syntax reviewed; standalone build of the same source+patches
  succeeded 2026-12-12 with an external toolchain (`Confirmed` for the
  source/patch/config level; the recipe itself has **not yet run** inside the
  IPFire build — `Not tested` until the running build reaches `u-boot`).

### A3. `config/rootfiles/common/aarch64/u-boot` — UNCOMMITTED

- Diff: +2 lines (view with `git diff -- config/rootfiles/common/aarch64/u-boot`).
- Adds, in alphabetical position before `nanopi_r2c`:
  `#usr/share/u-boot/nanopi_r28s` and
  `usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin`.
- Follows the exact pattern of the existing `nanopi_r2s`/`nanopi_r2c` entries
  (directory line commented, file line active).
- Needed by: `src/compare-rootfile` post-build check and rootfs staging in
  `lfs/flash-images`.

### A4. Linux DTS backport patch 0009 — UNTRACKED NEW FILE

- File: `src/patches/linux/aarch64/0009-rockchip-rk3528-nanopi-r28s.patch`
  (34 756 bytes)
- Type: new patch file in the standard IPFire kernel-patch directory.
  `lfs/linux` line ~150 applies **all** files of
  `src/patches/linux/aarch64/` via `cat … | patch -Np1`, so the new file is
  picked up automatically — no `lfs/linux` change is needed.
- Contents (aggregates upstream/OpenWrt backports, see
  [04-device-tree-and-hardware.md](04-device-tree-and-hardware.md)):
  - `arch/arm64/boot/dts/rockchip/Makefile`: adds `rk3528-nanopi-r28s.dtb`;
  - `arch/arm64/boot/dts/rockchip/rk3528.dtsi`: PCIe controller node,
    USB (DWC3 + EHCI/OHCI + PHYs) nodes, `soc` `ranges` widened from
    `0xfe000000/0x2000000` to `0xfc000000/0x44000000` (to cover the PCIe
    config/apb windows), `#include <dt-bindings/phy/phy.h>`;
  - `arch/arm64/boot/dts/rockchip/rk3528-nanopi-zero2.dts`: reduced to
    board-specific nodes (common parts moved out);
  - new `arch/arm64/boot/dts/rockchip/rk3528-nanopi.dtsi`: common NanoPi
    RK3528 parts (power tree, GMAC1+RTL8211F RGMII, SDIO, RTC HYM8563,
    LEDs, eMMC `&sdhci` 8-bit HS200, microSD `&sdmmc`, uart0 console);
  - new `arch/arm64/boot/dts/rockchip/rk3528-nanopi-r28s.dts`: R28S board
    file (PCIe enable + reset GPIO, LAN LED, USER button, SDIO WiFi power
    sequence pins, USB OTG);
  - `drivers/phy/rockchip/phy-rockchip-inno-usb2.c`: RK3528 PHY support
    (`clkout_ctl_phy`, `phy_base` regmap split).
- Verified: application tested against a partial 6.18.67 tree with
  dtc 1.7.2 (2026-12-09), no rejects — `Confirmed` at patch level. Full
  kernel compile — `Not tested` (build in progress).

### A5. U-Boot 2026.10 backport patch series — UNTRACKED NEW DIRECTORY

- Directory: `src/patches/u-boot/2026.10/` (9 files)
- All nine are cherry-picked upstream commits (authors: Jonas Karlman,
  安容/HystericalDragons; Reviewed-by Quentin Schulz) from the
  u-boot-rockchip queue, backported onto the v2026.10 tag. They are
  **upstream code, not project-original code**; per-patch upstream commit
  IDs are recorded in each patch header (summary in
  [05-bootloader-and-boot-chain.md](05-bootloader-and-boot-chain.md)).
- Applied by the A2 recipe block (glob order `001-*` then `002-*`).
- Verified: `git apply` 9/9 clean on a pristine v2026.10 clone and a full
  standalone build on 2026-12-12 (external toolchain) — `Confirmed` at
  build level.

### A6. `lfs/flash-images` — second aarch64 image — UNCOMMITTED

- Diff: +16 lines (view with `git diff -- lfs/flash-images`).
- Adds `IMAGE_FILE_R28S = $(IMAGES_DIR)/$(SNAME)-$(VERSION)-core$(CORE)-$(BUILD_ARCH)-nanopi_r28s.img.xz`
  next to the existing `IMAGE_FILE`;
  in the `ifeq "$(BUILD_ARCH)" "aarch64"` block, after the existing R2S
  `dd` of `/usr/share/u-boot/nanopi_r2s/u-boot-rockchip.bin` at
  `bs=1K seek=32`, copies the finished base image to `$(IMG).nanopi_r28s`
  and overwrites the bootloader slot with
  `/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin` at the same 32 KiB
  offset; thenxz-compresses both images and writes both `.b2` checksum files.
- The R2S image path is byte-for-byte the old one: same name, same source,
  same `dd` command, executed **before** the copy. `Confirmed` by diff.
- Verified: recipe-level `Confirmed`; produced image `Not tested` (build in
  progress). Structural concerns (residual data in the copied image, size of
  the R28S bootloader vs. the 16 MiB gap) are analyzed in
  [06-flash-image-generation.md](06-flash-image-generation.md) and
  [09-known-limitations.md](09-known-limitations.md).

### A7. `make.sh` — build-harness tweaks — UNCOMMITTED (not board-specific)

- Diff: +2/−2 (view with `git diff -- make.sh`).
- Two changes:
  1. `lfsmake2()` (~line 1053): `make_pkg --chroot …` → `make_pkg --network --chroot …`
     — allows package builds network access;
  2. (~line 2520): `SYSTEM_PROCESSORS="$(system_processors)"` →
     `SYSTEM_PROCESSORS="${IPFIRE_BUILD_JOBS:-$(system_processors)}"` —
     allows overriding parallelism via environment.
- These are **build-environment conveniences introduced while running the
  build in WSL/QEMU**, not R28S functionality. They change global build
  behavior and should be reviewed (and likely dropped or split) separately
  from the board support. They are **excluded from the NanoPi R28S change
  set and publication**. Flagged in
  [09-known-limitations.md](09-known-limitations.md).

---

## B. In progress / partially verified

- **B1. Full IPFire aarch64 build.** `./make.sh --target=aarch64 build` has
  been running since 2026-12-18
  (`SYSTEM_RELEASE=IPFire 2.29 (aarch64) - core207 Development Build`,
  `KVER=6.18.67-ipfire`). As of 2026-12-20: 200+ package logs, current
  stage around dhcp.
  `linux` (main), `u-boot`, `flash-images` **not yet reached**. Details:
  [08-validation-and-test-results.md](08-validation-and-test-results.md).
- **B2. Kernel 0009 patch inside a real kernel build** — pending B1.
- **B3. U-Boot 2026.10 via the IPFire recipe/toolchain** — pending B1 (only
  the external-toolchain standalone build exists so far).
---

## C. Researched, not implemented

- **C1. Backporting RK3528 support into U-Boot 2024.10** (the version IPFire
  ships). Audited and rejected in favor of the isolated 2026.10 build:
  2024.10 lacks the needed infra (board target, SARADC HW_ID selection,
  bootflow). No code.
- **C2. A board-selector variable in `make.sh`** (e.g. per-board image
  selection). Rejected — `flash-images` derives both images in one pass, no
  new variable needed. No code.
- **C3. Bumping the shared U-Boot recipe to 2026.10 for all boards.**
  Rejected for risk isolation. No code.
- **C4. `MAKETUNING` usage in `lfs/groff` / `lfs/u-boot`** (build-speed
  proposal from a separate performance audit). Verified **not applied**:
  `grep -c MAKETUNING lfs/u-boot lfs/groff` → 0/0. Proposal only.
- **C5. eMMC as boot medium / rootfs.** The DWCMSHC module is enabled
  (A1), but no image/partition work targets eMMC boot; SD-card boot is the
  only supported path.

---

## D. Open tasks (required for complete support)

1. Complete the running build; produce and structurally verify both images
   (partitions, bootloader offsets, filesystems, `.b2`).
2. Verify the R28S bootloader actually fits and that `bootflow scan -lb`
   finds the boot method on this image layout (open question Q2 in
   [05-bootloader-and-boot-chain.md](05-bootloader-and-boot-chain.md)).
3. Hardware bring-up on a real NanoPi R28S: SD boot, WAN (GMAC1/RTL8211F),
   LAN (PCIe/RTL8111H), eMMC, microSD, USB, RTC, LEDs.
4. Wi-Fi AIC8800D80: no upstream Linux driver exists (stated in the DTS
   patch's own commit message); out of scope for now.
5. Decide the fate of the `make.sh` harness changes (A7) — keep, split, or
   drop before any upstream submission.
6. rkbin binary redistribution question for IPFire maintainers (license is
   not GPL-compatible-free; see 09).
7. Upstream submission status of the Linux DTS series for 6.18.x stable /
   next merge window — currently only local patch 0009.
8. Resolve whether the SARADC HW_ID read failure path (no fallback DTB) is
   acceptable for a shipped image.