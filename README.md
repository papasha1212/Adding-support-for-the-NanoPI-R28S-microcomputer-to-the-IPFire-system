# FriendlyELEC NanoPi R28S support for IPFire (aarch64)

Change set adding support for the FriendlyELEC NanoPi R28S router board
(Rockchip RK3528A, ARM64) to the IPFire 2.29 (core207) aarch64 build.

This repository is a standalone snapshot of the change set. It does not
contain the IPFire history. The files are taken as-is from an IPFire 2.x
tree based on master commit `01770bfe3172` ("kernel: update to 6.18.67");
apply them to a tree at that base, preserving the directory structure.

## Contents

| Path | Purpose |
|---|---|
| `config/kernel/config-aarch64-generic` | enables `CONFIG_MMC_SDHCI_OF_DWCMSHC=m` (eMMC driver) |
| `src/patches/linux/aarch64/0009-rockchip-rk3528-nanopi-r28s.patch` | R28S device tree + RK3528 PCIe/USB nodes + USB2 PHY driver backport (applied automatically by `lfs/linux`) |
| `src/patches/u-boot/2026.10/` | U-Boot backport series for RK3528/NanoPi R28S (applied by `lfs/u-boot`) |
| `lfs/u-boot` | adds an isolated U-Boot 2026.10 build installing `/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin` |
| `config/rootfiles/common/aarch64/u-boot` | rootfiles entry for the new bootloader |
| `lfs/flash-images` | builds a second image `ipfire-2.29-core207-aarch64-nanopi_r28s.img.xz`; the existing R2S image path is unchanged |
| `reports/ipfire-developer-documentation/` | full technical documentation (start with its `README.md`) |

## Status

- U-Boot 2026.10 with all backports builds successfully (verified standalone, 2026-12-12).
- The full IPFire build was in progress at the time of publication; no image had been produced yet.
- **Not tested on hardware.** Wi-Fi (AIC8800D80) is not supported (no upstream driver).

See `reports/ipfire-developer-documentation/09-known-limitations.md` for
the complete list of open items.
