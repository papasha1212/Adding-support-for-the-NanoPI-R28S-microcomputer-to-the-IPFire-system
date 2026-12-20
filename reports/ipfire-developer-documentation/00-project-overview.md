# 00 — Project overview (for an IPFire developer)

## Goal

Add boot and run support for the **FriendlyELEC NanoPi R28S** router board to
the IPFire 2.29 (core207) aarch64 build, without regressing the existing
aarch64 Rockchip boards (NanoPi R2S/R2C/R4S and others already handled by
`lfs/u-boot` + `lfs/flash-images`).

## Board and platform

Hardware description below mixes two evidence levels, marked accordingly:

- *DTS-confirmed*: the fact appears in the device-tree sources added by this
  project (Linux patch 0009 / U-Boot backport series).
- *Vendor-documented / patch-description*: taken from FriendlyELEC
  documentation and upstream patch commit messages; **not** independently
  verified on hardware.

| Component | Value | Evidence |
|---|---|---|
| SoC | Rockchip RK3528A, quad-core Cortex-A53 | DTS (`rockchip,rk3528`), patch description |
| RAM | 1 GB LPDDR4 | patch description; *not tested* |
| WAN | 1× GbE, GMAC1 + Realtek RTL8211F, RGMII-ID | DTS-confirmed (`&gmac1`, `ethernet-phy@1` on `mdio1`) |
| LAN | 1× GbE, Realtek RTL8111H behind PCIe | DTS-confirmed (PCIe node enabled with reset GPIO); PHY side is handled by the Linux r8169 stack — *not tested* |
| Boot storage | microSD (`&sdmmc`, 4-bit, SDR104) | DTS-confirmed |
| Optional eMMC | 8-bit HS200 on `&sdhci` (DWCMSHC controller) | DTS-confirmed; driver enable in kernel config — *not tested* |
| Wi-Fi | AICSemi AIC8800D80 over SDIO (+BT) | DTS pins/pwrseq only; **no upstream Linux driver** — unsupported |
| RTC | Haoyu HYM8563 on i2c1 @0x51 | DTS-confirmed |
| USB | 1× USB 2.0 Type-C OTG (also 5V power input) | DTS-confirmed (`usb_host0_xhci`, extcon) |
| LEDs | 3× (SYS, WAN/led1, LAN/led2 GPIO4_PB3) | DTS-confirmed |
| Buttons | USER (GPIO4_PB2), MaskROM (SARADC) | DTS-confirmed |
| Debug console | uart0 @ **1500000** 8N1 (onboard CH340E Type-C) | DTS `stdout-path` + U-Boot `CONFIG_BAUDRATE=1500000` |

Presence of a component on the board is **not** a claim that IPFire supports
it in software today (see Wi-Fi above; eMMC/PCIe are *not tested*).

## Why the change set looks like this

1. **Kernel 6.18.67 already contains RK3528 SoC support** (SoC dtsi,
   NanoPi Zero2 board, DWCMSHC, PCIe/Rockchip drivers are all in
   `config-aarch64-generic` since before this project — those lines are
   pre-existing IPFire/upstream state, *not* new patches). What 6.18.67
   lacks is the **R28S board DTS** and the RK3528 PCIe/USB SoC nodes as
   needed by this board; those arrive as local backport patch 0009
   ([04-device-tree-and-hardware.md](04-device-tree-and-hardware.md)).
2. **U-Boot 2024.10 (what IPFire ships) cannot boot this board.** RK3528
   board support in U-Boot only exists in much newer versions with the
   `nanopi-rk3528` board target and SARADC HW_ID board detection. Instead of
   bumping the shared recipe, the project adds a fully isolated second build
   of U-Boot 2026.10 ([05-bootloader-and-boot-chain.md](05-bootloader-and-boot-chain.md)).
3. **One build produces two images.** `lfs/flash-images` keeps the existing
   generic/R2S aarch64 image untouched and derives a second image with the
   R28S bootloader swapped in at the same 32 KiB offset
   ([06-flash-image-generation.md](06-flash-image-generation.md)).

## Boot chain (design)

```
BootROM (SoC ROM)
  → idbloader.img (DDR init TPL blob + SPL)      @ 32 KiB on media
  → U-Boot 2026.10 (SPL reads HW_ID on SARADC ch2,
      picks rk3528-nanopi-r28s.dtb from FIT)
  → bootflow scan -lb  (CONFIG_BOOTCOMMAND override)
  → IPFire boot mechanism (boot.scr/uEnv.txt path, see open question Q2)
  → kernel Image + /boot/dtb-<KVER>/rockchip/rk3528-nanopi-r28s.dtb + uInit
  → rootfs by UUID (ext4)
```

Status of each arrow: the U-Boot part is built and structurally verified
(2026-12-12); everything after "bootflow" is design + recipe code, **not yet
tested end-to-end**.

## Relationship to the rest of IPFire

- Architecture selection stays `BUILD_ARCH=aarch64`; no new arch, no new
  package, no `make.sh` board selector.
- The only committed change is one kernel-config line; everything else is
  recipe/patch-file level and isolated behind `aarch64` conditions or new
  files.
- Current validation status and build progress:
  [08-validation-and-test-results.md](08-validation-and-test-results.md).