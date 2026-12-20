# 09 — Known limitations and open questions

Each item: what is unfinished / on what the conclusion is based / severity /
what to do / how to verify the result.

## L1. Nothing has been booted on hardware — Open issue, critical

- **What:** no image exists yet, and no NanoPi R28S has ever run this code.
  Even the upstream board commit only claims "SD-card boot, Ethernet tested"
  for the *upstream* U-Boot, not for this IPFire integration.
- **Basis:** `images_aarch64/` empty; commit message of `9735c93` says
  "Hardware testing: NOT DONE"; no boot logs exist.
- **Severity:** blocks any "it works" claim.
- **Do:** finish the build, write the R28S image to microSD, boot, check
  `dmesg`, both NICs, eMMC.
- **Verify:** serial console at 1500000 8N1; `ip link` shows both interfaces.

## L2. Build not complete — Open issue, critical

- **What:** the aarch64 build (started 2026-12-18) has not reached `linux`,
  `u-boot`, `flash-images`. The recipe-level changes have never executed
  inside the real IPFire build.
- **Basis:** 08 §4 (208 logs, dhcp stage).
- **Do:** let it finish; watch `log_aarch64/{linux-6.18.67,u-boot*,flash-images}`.
- **Verify:** RC=0 of `make.sh build`; both `.img.xz` + `.b2` in
  `images_aarch64/`.

## L3. `bootflow scan -lb` ↔ IPFire boot assets unproven (Q2) — Open issue, high

- **What:** it is not established that U-Boot 2026.10 standard boot will
  consume IPFire's `boot.scr`/`uEnv.txt`/EFI path on this image layout.
- **Basis:** design analysis of the U-Boot 2026.10 standard-boot
  bootmeth ordering; no static resolution yet.
- **Severity:** could require recipe rework (e.g. explicit bootcmd instead
  of bootflow).
- **Do:** static check of bootmeth ordering in 2026.10 sources; then
  hardware test.
- **Verify:** U-Boot console log showing which bootmeth succeeded.

## L4. SARADC HW_ID has no fallback — Open issue, medium

- **What:** if the HW_ID voltage read fails, SPL has no fallback DTB and
  the board won't pick a FDT. Documented limitation of the upstream board
  target, inherited as-is.
- **Basis:** recipe comment in `lfs/u-boot`; upstream `nanopi-rk3528.c`.
- **Do:** decide whether acceptable for a shipped image; possibly add a
  default-fdt fallback downstream.
- **Verify:** code review of `board/friendlyelec/nanopi-rk3528/nanopi-rk3528.c`.

## L5. Proprietary rkbin blobs — Open issue (licensing), medium

- **What:** BL31 + DDR TPL are proprietary Rockchip binaries downloaded at
  build time. rkbin license permits redistribution but is not a free
  software license; IPFire policy on shipping/deriving from them is a
  maintainer decision.
- **Basis:** recipe comment in `lfs/u-boot`.
- **Do:** raise with IPFire maintainers; consider whether blobs may be
  embedded in distributed images (they are — inside `u-boot-rockchip.bin`).
- **Verify:** legal review outcome.

## L6. Wi-Fi AIC8800D80 unsupported — Known limitation, accepted scope

- **What:** no upstream Linux driver; the DTS only describes the SDIO
  controller, power sequencing and wake pins.
- **Basis:** patch 0009 commit message ("The AIC8800D80 has no upstream
  driver yet").
- **Severity:** low for a firewall appliance image; must simply not be
  advertised.

## L7. LAN (PCIe RTL8111H) unverified end-to-end — Not tested, medium

- **What:** PCIe controller node + reset GPIO are in the DTS; the r8169
  driver's presence/behavior under IPFire's kernel config was not
  re-audited, and no hardware test exists.
- **Do:** after boot, check `lspci`, r8169 probe, link at 1000 Mb/s.

## L8. eMMC/DWCMSHC unverified — Not tested, low-medium

- See 03. The `=m` choice and alias auto-load reasoning is source-level
  only. Verify after boot: `mmcblk` appears, module auto-loads.

## L9. Residual bytes in the bootloader gap — Verification item, low

- **What:** R28S bootloader (9.03 MiB) is larger than R2S's; after
  `cp`+`dd`, stale R2S bytes may remain in the 32 KiB…16 MiB gap beyond the
  R28S image length. No partition data is affected.
- **Basis:** size arithmetic + recipe structure (06).
- **Do:** structural image diff (R2S vs R28S outside the gap) once images
  exist; decide whether zero-filling is wanted.

## L10. `make.sh` harness changes have global effect — Review item, medium

- `--network` for all packages and `IPFIRE_BUILD_JOBS` override are not
  board-specific. Recommend splitting or dropping before upstream review
  (07 §9). They are **excluded from the NanoPi R28S change set**.

## L12. Upstream status of the Linux DTS series — Open issue, medium

- Patch 0009 aggregates commits that exist upstream in newer kernels /
  OpenWrt, but 6.18.67 itself does not carry the R28S board. For an
  IPFire-upstream-ready state, either wait for a 6.18.x stable pickup or
  carry the patch downstream permanently. Maintainer decision.

## Explicitly NOT problems (checked, to avoid false alarms)

- R2S image path: unchanged (06).
- MAKETUNING usage in `lfs/groff`/`lfs/u-boot`: proposal only, not applied
  (01 C4).