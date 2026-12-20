# FILE-MAP

Every file changed or added for the NanoPi R28S support, relative to the
repository root. States are relative to base `01770bf`: **committed** = in
`9735c93`; **new** = added by this work.

| File | State | Subsystem | Change | Reason | Documentation |
|---|---|---|---|---|---|
| `config/kernel/config-aarch64-generic` | committed (`9735c93`) | kernel config | 1 line: `CONFIG_MMC_SDHCI_OF_DWCMSHC=m` (line 2412) | eMMC support for R28S | [03](03-kernel-configuration.md) |
| `lfs/u-boot` | modified | bootloader | isolated U-Boot 2026.10 build block, 3 new downloads w/ BLAKE2, install to `/usr/share/u-boot/nanopi_r28s/` | 2024.10 cannot boot RK3528 | [05](05-bootloader-and-boot-chain.md) |
| `config/rootfiles/common/aarch64/u-boot` | modified | packaging | declare `nanopi_r28s/u-boot-rockchip.bin` | rootfiles consistency for staging/check | [05](05-bootloader-and-boot-chain.md) |
| `lfs/flash-images` | modified | image build | second aarch64 image `…-nanopi_r28s.img.xz` via copy+dd | ship R28S image without touching the R2S path | [06](06-flash-image-generation.md) |
| `src/patches/linux/aarch64/0009-rockchip-rk3528-nanopi-r28s.patch` | new (34 756 B) | kernel DTS/driver | R28S DTS + RK3528 PCIe/USB nodes + inno-usb2 PHY backport | 6.18.67 lacks R28S board support | [04](04-device-tree-and-hardware.md) |
| `src/patches/u-boot/2026.10/001-01-watchdog.patch` | new | U-Boot DTS | RK3528 watchdog node (upstream backport) | prerequisite for R28S target | [05](05-bootloader-and-boot-chain.md) |
| `src/patches/u-boot/2026.10/001-02-usb-nodes.patch` | new | U-Boot DTS | RK3528 USB nodes (upstream backport) | prerequisite | [05](05-bootloader-and-boot-chain.md) |
| `src/patches/u-boot/2026.10/001-03-zero2-usb.patch` | new | U-Boot DTS | Zero2 USB2 enable (upstream backport) | prerequisite | [05](05-bootloader-and-boot-chain.md) |
| `src/patches/u-boot/2026.10/002-01-bindings.patch` | new | U-Boot DTS | dt-bindings R28S (upstream backport) | R28S series | [05](05-bootloader-and-boot-chain.md) |
| `src/patches/u-boot/2026.10/002-02-split-common.patch` | new | U-Boot DTS | common `rk3528-nanopi.dtsi` split (upstream backport) | R28S series | [05](05-bootloader-and-boot-chain.md) |
| `src/patches/u-boot/2026.10/002-03-r28s-dts.patch` | new | U-Boot DTS | R28S board DTS (upstream backport) | R28S series | [05](05-bootloader-and-boot-chain.md) |
| `src/patches/u-boot/2026.10/002-04-uboot-dtsi.patch` | new | U-Boot DTS | common u-boot.dtsi split (upstream backport) | R28S series | [05](05-bootloader-and-boot-chain.md) |
| `src/patches/u-boot/2026.10/002-05-common-board-target.patch` | new | U-Boot board | `TARGET_NANOPI_RK3528` + SARADC HW_ID selection (upstream backport) | runtime board detection | [05](05-bootloader-and-boot-chain.md) |
| `src/patches/u-boot/2026.10/002-06-board-r28s.patch` | new | U-Boot board | R28S added to board target (upstream backport) | R28S series | [05](05-bootloader-and-boot-chain.md) |

## Notes

- Kernel patches `0001–0008` in `src/patches/linux/aarch64/` are
  pre-existing IPFire files, not part of this work.
- `lfs/linux`, `src/kernel/*` and all other recipes are **not** modified by
  this work; the DTS patch joins the kernel build automatically through the
  existing "apply all aarch64 patches" hook in `lfs/linux`.
- Unrelated build-environment edits (e.g. parallelism/network flags in
  `make.sh`) are deliberately **not** part of this change set.