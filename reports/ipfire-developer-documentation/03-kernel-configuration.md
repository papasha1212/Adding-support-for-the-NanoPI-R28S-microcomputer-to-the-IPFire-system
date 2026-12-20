# 03 — Kernel configuration: `CONFIG_MMC_SDHCI_OF_DWCMSHC=m`

## The change

- File: `config/kernel/config-aarch64-generic`
- Line 2412 (working tree 2026-12-19), inside the SDHCI driver block:

  ```
  CONFIG_MMC_SDHCI_OF_ESDHC=m
  -# CONFIG_MMC_SDHCI_OF_DWCMSHC is not set
  +CONFIG_MMC_SDHCI_OF_DWCMSHC=m
  # CONFIG_MMC_SDHCI_CADENCE is not set
  ```

- State: **committed** — `9735c930e7d1` "config: enable
  CONFIG_MMC_SDHCI_OF_DWCMSHC as module for aarch64", the single commit on
  top of base `01770bf` (view with `git show 9735c93`).

## What the driver is

`drivers/mmc/host/sdhci-of-dwcmshc.c` — the Synopsys DesignWare MMC/SDHC
("dwcmshc") platform driver. On Rockchip SoCs it binds the eMMC controllers
through Devicetree `compatible` strings; on RK3528 the eMMC node's
compatible list contains `rockchip,rk3528-dwcmshc` with
`rockchip,rk3588-dwcmshc` as fallback (as stated in the commit message; the
node itself comes from upstream `rk3528.dtsi` / the common
`rk3528-nanopi.dtsi` re-enables `&sdhci` with `bus-width = <8>`,
`mmc-hs200-1_8v`, `no-sd`, `no-sdio` — see patch 0009).

## Why it was enabled

The R28S optional eMMC socket is the only storage path served by this
driver. Without it the eMMC cannot be probed at all. microSD boot is served
by the built-in `MMC_DW`/`MMC_DW_ROCKCHIP` DesignWare drivers and is
unaffected.

## Why `=m` (module), not `=y`

Arguments recorded in the commit message (all source-level reasoning,
`Confirmed` as reasoning; runtime effect `Not tested`):

1. Consistency with the neighbouring IPFire aarch64 config, where sibling
   SDHCI OF drivers (`OF_ARASAN`, `OF_ESDHC`, `PXAV3`, …) are `=m`.
2. The IPFire dracut initramfs is built hostonly=no with
   `install =drivers/mmc/host`, so the module is present in the initramfs
   and available before the real root is mounted — eMMC works both as extra
   storage and potentially as an alternative root location.
3. Auto-load: kmod generates the OF alias
   `of:N*T*Crockchip,rk3588-dwcmshc`, which matches the device modalias via
   fnmatch, so the module loads on probe without explicit configuration.

## What is confirmed vs. not

- `Confirmed` (source level): the config line exists and is committed; the
  driver symbol exists in 6.18.67; the DTS node enabling `&sdhci` is added
  by patch 0009; dracut hostonly rule is pre-existing IPFire behavior.
- `Partially verified`: the module will be built (depends on the full kernel
  build, currently pending).
- `Not tested`: whether the physical eMMC controller on a real R28S probes,
  at what speed, and whether it can serve as boot/root medium. The commit
  message itself states "Hardware testing: NOT DONE (no NanoPi R28S
  available)".

## Boundary that must not be blurred

General driver support in the kernel ≠ working eMMC on this specific board.
The controller instance, its compatible strings and the HS200 signaling
settings are taken from DTS sources authored upstream by the board
maintainers; none of it has been exercised on hardware in this project.