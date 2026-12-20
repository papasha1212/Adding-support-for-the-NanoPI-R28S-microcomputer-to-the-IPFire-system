# 02 — Kernel support

## Kernel version and source

- `lfs/linux` declares `VER = 6.18.67` (Definitions block, line ~27). The
  file is **not modified** by this project (working tree identical to HEAD).
- Tarball: `linux-6.18.67.tar.xz`, 155 533 868 bytes,
  SHA-256 `5101aecb9198c8153f6915b5f5186333b8e5f01b7f19ae465f39c14dc3a0a54c`
  (verified against the download cache, 2026-12-19). `Confirmed`.

## How IPFire builds the aarch64 kernel (pre-existing mechanics)

All of the following exists in upstream IPFire and is **not** changed by this
project; it is described so the R28S-specific deltas can be seen against it:

- `lfs/linux` lines ~38–41: for `BUILD_ARCH = aarch64`,
  `HEADERS_ARCH = arm64`, `KERNEL_ARCH = arm64`, `KERNEL_TARGET = Image`.
- `lfs/linux` line ~150 (prepare stage):
  `cd $(DIR_APP) && cat patch $(DIR_SRC)/src/patches/linux/aarch64/* | patch -Np1`
  — **every** file in `src/patches/linux/aarch64/` is applied in glob order.
  This is the hook by which new patch `0009-…` joins the build with no
  recipe change.
- Kernel config comes from `config/kernel/config-aarch64-generic` merged
  through the `src/kernel/configure` machinery (configcommon/configdiff/
  configrestore).
- `lfs/linux` lines ~202–206 (install stage):
  `make $(MAKETUNING) dtbs`, then **all** produced `*.dtb` files are copied
  preserving their relative path into `/boot/dtb-$(KVER)/`. So
  `rk3528-nanopi-r28s.dtb` will land at
  `/boot/dtb-6.18.67-ipfire/rockchip/rk3528-nanopi-r28s.dtb` automatically
  once the DTS Makefile entry exists (added by patch 0009).
- `config/u-boot/boot.cmd` (pre-existing) loads `${fdtfile}` DTB from
  `/boot/dtb-$(KVER)/`; on Rockchip boards `fdtfile` is set at runtime by
  U-Boot board code.

## RK3528 state in Linux 6.18.67 — precise status

- The 6.18.67 tree already contains (pre-existing, upstream):
  - `arch/arm64/boot/dts/rockchip/rk3528.dtsi` (SoC level),
  - `rk3528-nanopi-zero2.dts` (a *different* FriendlyELEC board),
  - the DWCMSHC MMC host driver and its Kconfig symbol,
  - Rockchip pincontrol/GPIO/thermal/PCIe-DW drivers referenced by the
    aarch64 config (`CONFIG_PINCTRL_ROCKCHIP=y`, `CONFIG_GPIO_ROCKCHIP=y`,
    `CONFIG_PCIE_DW_PLAT_HOST=y`, `CONFIG_PCIE_ROCKCHIP_DW_HOST=y`, …).
- The 6.18.67 tree does **not** contain:
  - the NanoPi R28S board DTS,
  - the RK3528 PCIe controller node and USB controller/PHY nodes in
    `rk3528.dtsi` as needed here,
  - RK3528 support in `phy-rockchip-inno-usb2.c`.
  All three gaps are closed by local patch 0009 (category A4). Saying
  "RK3528 is supported by generic Rockchip drivers" would be wrong: the
  board-specific description simply is not in 6.18.67, which is exactly why
  the patch exists.

Status labels: kernel-version facts `Confirmed` (source/cache); patch
application `Confirmed` at patch level (application test against a partial
6.18.67 tree with dtc 1.7.2, 2026-12-09); full kernel compile `Not tested`
— the running build has not reached the `linux` package yet.

## What the project changes in kernel land

| Change | File | Status |
|---|---|---|
| `CONFIG_MMC_SDHCI_OF_DWCMSHC=m` | `config/kernel/config-aarch64-generic` (committed) | see [03](03-kernel-configuration.md) |
| R28S DTS + SoC PCIe/USB nodes + PHY driver backport | `src/patches/linux/aarch64/0009-…patch` (untracked) | see [04](04-device-tree-and-hardware.md) |
| nothing else | `lfs/linux`, `src/kernel/*`, kernel patch series 0001–0008 | unmodified |

Note on patches 0001–0008 in `src/patches/linux/aarch64/`: these are
pre-existing IPFire patches (mmc-core signal voltage, PCIe retry, R4S/R2
overclock DTS tweaks etc.), present in the base tree — **not** part of this
project.