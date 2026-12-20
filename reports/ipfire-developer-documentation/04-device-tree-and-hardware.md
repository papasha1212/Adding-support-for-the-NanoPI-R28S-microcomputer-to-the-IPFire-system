# 04 — Device Tree and hardware description (Linux side)

## The artifact

One new file: `src/patches/linux/aarch64/0009-rockchip-rk3528-nanopi-r28s.patch`
(34 756 bytes). It is applied automatically by `lfs/linux` (line ~150,
`cat … src/patches/linux/aarch64/* | patch -Np1`).

It is **not original project code**: it aggregates upstream Linux and
OpenWrt commits, backported to 6.18.67. Composition:

| Sub-change | Upstream commit | Files |
|---|---|---|
| phy: inno-usb2 simplify usbgrf | `be29cd958f53` | `drivers/phy/rockchip/phy-rockchip-inno-usb2.c` |
| phy: inno-usb2 clkout_ctl_phy | `2775541de058` | same |
| phy: inno-usb2 RK3528 | `864b3617df82` | same + bindings |
| dts: PCIe Gen2x1 controller for RK3528 | `263fac6b09b4` | `rk3528.dtsi` |
| dts: USB nodes for RK3528 | `5f3ae9b12a6c` | `rk3528.dtsi` |
| dts: split out common NanoPi RK3528 parts | `fdb087806e80` | `rk3528-nanopi.dtsi` (new), `rk3528-nanopi-zero2.dts` |
| dts: NanoPi R28S | `c1e23f3425c4` | `rk3528-nanopi-r28s.dts` (new), DTS `Makefile` |
| dt-bindings: NanoPi R28S | `bdcf29a379af` | `rockchip.yaml` |

Known application deviations (`Confirmed`, application test 2026-12-09):
the bindings hunk applied with fuzz 2/offset −63 against 6.18.67 (later
entries missing);
the split hunk uses the adapted OpenWrt variant because 6.18.67 lacks the
`usb_host0_ehci/ohci` board hooks. Result was visually checked; no
`.rej`/`.orig` files remain.

## Node-by-node description (what the DTS actually says)

All values below are read from the patch itself — no invented GPIOs,
registers or addresses.

### `rk3528.dtsi` (SoC level)

- `pcie: pcie@fe000000` — compatible `rockchip,rk3528-pcie`,
  `rockchip,rk3568-pcie`; reg windows `dbi@0xfe000000`, `apb@0xfe4f0000`,
  `config@0xfc000000`; six GIC SPI interrupts (153–158).
- `soc` `ranges` widened: `0xfe000000/0x2000000` → `0xfc000000/0x44000000`
  so the PCIe config/APB windows are addressable.
- USB: `usb_host0_xhci: usb@fe500000` (DWC3, `rockchip,rk3528-dwc3`),
  EHCI/OHCI controllers and `usb2phy`/`usb2phy_otg` (Innosilicon USB2 PHY +
  Naneng combo PHY references), per upstream commit `5f3ae9b12a6c`.

### `rk3528-nanopi.dtsi` (new; common Zero2+R28S parts)

Moved out of `rk3528-nanopi-zero2.dts`: power tree (fixed regulators
`vcc5v0_sys`, `vcc_3v3`, `vcc_1v8`, `vdd_0v9`, `vcc_ddr`, `vcc0v6_ddr`,
`vcc3v3_sd` with `sdmmc_pwren_l` GPIO4_PA1), PWM regulators pwm1/pwm2,
SARADC, consoles and interfaces:

- `&gmac1` — WAN: `phy-mode = "rgmii-id"`, `phy-handle` → `ethernet-phy@1`
  on `mdio1` (RTL8211F per board description), reset GPIO4_PC2
  (`gmac1_rstn_l`), assert 20 ms / deassert 100 ms.
- `&sdhci` — eMMC: `bus-width = <8>`, `cap-mmc-highspeed`,
  `mmc-hs200-1_8v`, `no-sd`, `no-sdio`, `non-removable`.
- `&sdmmc` — microSD: 4-bit, `sd-uhs-sdr104`, `vmmc-supply = <&vcc3v3_sd>`.
- `i2c1` + `hym8563: rtc@51` — `haoyu,hym8563`, interrupt GPIO4_PC1.
- LEDs: led-0 SYS (red, GPIO4_PB0, heartbeat), led-1 (green, GPIO4_PB1,
  function/trigger set per-board), pinctrl labels `led_sys_pin`/`led1_pin`.
- `uart0` console (`stdout-path = "serial0:1500000n8"`), adc-keys, GPU
  supply, aliases.

### `rk3528-nanopi-r28s.dts` (new; board file)

- `model = "FriendlyElec NanoPi R28S"`,
  `compatible = "friendlyarm,nanopi-r28s", "rockchip,rk3528"`.
- `&pcie` — `status = "okay"`, reset `pcie_eth_perstb` GPIO4_PC0,
  `vpcie3v3-supply = <&vcc_3v3>` (LAN RTL8111H hangs off this).
- `&led1` redefined as WAN (netdev trigger); new `led-2` LAN green
  GPIO4_PB3.
- `gpio-keys` USER button GPIO4_PB2 (`BTN_1`, wakeup).
- `sdio_pwrseq` (`mmc-pwrseq-simple`, reset GPIO1_PC2, power pin `pwr_wf`
  GPIO1_PC2) + `&sdio0` 4-bit SDR104 for the AIC8800D80 — **the WiFi chip
  itself gets no node because no upstream driver exists**; only its
  controller, power-sequencing and wake pins (GPIO1_PA6/PA7/PB4/PB5) are
  described, per the patch's own commit message.
- `&usb_host0_xhci` — OTG with `extcon`, `maximum-speed = "high-speed"`,
  comment noting the port doubles as the 5V power input.
- `&uart2` enabled with RTS/CTS (debug/aux UART per aliases `serial2`).

### DTS Makefile

`dtb-$(CONFIG_ARCH_ROCKCHIP) += rk3528-nanopi-r28s.dtb` — this is what makes
`lfs/linux`'s "copy all dtbs" install step pick the board file up.

## Evidence classification

- **DTS-source-confirmed**: every node/property/GPIO above (read from the
  patch).
- **Vendor-doc / commit-message**: PHY part numbers (RTL8211F, RTL8111H,
  AIC8800D80), 1 GB RAM, board name details.
- **Hardware-tested**: **nothing**. No DTS claim in this document has been
  validated on a physical board.
- **Not confirmed**: RTL8111H binding to the in-tree r8169 stack under
  IPFire's config (driver presence in `config-aarch64-generic` was not
  re-audited here — open check for the maintainer); actual eMMC behavior;
  actual PCIe link training.