# 08 — Validation and test results

Status vocabulary (strict): *source checked* < *recipe dry-checked* <
*component built* < *image created* < *image structurally verified* <
*verified on hardware*. Nothing here claims a higher level than the evidence.

All checks were performed or re-verified on 2026-12-19/20 unless an earlier
date is stated.

## 1. Source-level checks — Confirmed

| Check | Method | Result |
|---|---|---|
| Branch/HEAD | `git branch --show-current`, `git log --oneline 01770bf..HEAD` | `nanopi-r28s` @ `9735c93`, exactly one commit on top of base `01770bf` |
| Staged changes | `git diff --cached --stat` | empty |
| Worktree diff | `git diff --stat` | the three recipe/rootfiles files listed in [01](01-change-inventory.md) (plus unrelated build-harness edits in `make.sh`, excluded from this work) |
| New files | `git status --porcelain` | `src/patches/linux/aarch64/0009-…patch` (34 756 B), `src/patches/u-boot/2026.10/` (9 files) |
| Line endings of touched files | `git ls-files --eol` | all `i/lf w/lf` |
| Kernel config line | `grep -n DWCMSHC config/kernel/config-aarch64-generic` | line 2412 `=m` |
| Pre-existing Rockchip config | same grep | `ARCH_ROCKCHIP=y` (112), `PCIE_ROCKCHIP=y` (495), `DWMAC_ROCKCHIP=m` (870), `PINCTRL_ROCKCHIP=y` (1064) — all pre-existing, not project changes |
| Patch auto-application hook | `grep -n aarch64 lfs/linux` | line ~150 applies all `src/patches/linux/aarch64/*` |
| DTB auto-install hook | `lfs/linux` install stage | `make dtbs` + copy-all-dtbs loop present |
| Kernel tarball | download cache | `linux-6.18.67.tar.xz`, 155 533 868 B |

## 2. Component built — U-Boot 2026.10 standalone (2026-12-12) — Confirmed (external toolchain)

Standalone verification build: pristine `v2026.10` clone + 9/9 `git apply`
clean + `nanopi-zero2-rk3528_defconfig` + the pinned rkbin BL31/TPL, built
with Ubuntu `gcc-aarch64-linux-gnu` 13.3: RC=0.

| Artifact | Size | SHA-256 |
|---|---|---|
| `u-boot-rockchip.bin` | 9 463 808 B (≤ 16 744 448 limit) | `4dd26d763dd6e6d88a2a5f3a544dd6a32582820c966dcfa321728bcca43521d5` |
| `idbloader.img` | 180 224 B (byte-identical prefix of the above) | `09a05e06c82f4c62c2790c58f4a9efa17947617fbddc23ea7dfddb012f011a3c` |

FIT contains both the Zero2 and R28S DTBs (verified with `dumpimage -l`).
**Proves**: source/patch/defconfig/buildability of the bootloader.
**Does not prove**: the `lfs/u-boot` recipe invocation, IPFire-toolchain
compatibility, bootability.

## 3. DTS patch application (2026-12-09) — Confirmed at patch level

All backport hunks of patch 0009 were applied to a partial 6.18.67 tree
without rejects and validated with dtc 1.7.2. Documented deviations: the
bindings hunk applied with fuzz 2 / offset −63 (6.18.67 lacks later
binding entries), and the Zero2-split hunk uses the adapted variant because
6.18.67 lacks the `usb_host0_ehci/ohci` board hooks; both results were
visually checked. **Does not prove**: full kernel compile with the patch.

## 4. Full IPFire build — IN PROGRESS (not complete)

Facts observed 2026-12-20:

- `./make.sh --target=aarch64 build` running with
  `SYSTEM_RELEASE=IPFire 2.29 (aarch64) - core207 Development Build`,
  `KVER=6.18.67-ipfire`.
- 200+ per-package build logs present; current stage around dhcp/dhcpcd.
- **Not reached yet**: `linux` (main kernel), `u-boot`, `flash-images`.
- No `.img.xz` artifacts exist yet — **no image has been produced**.

## 5. Not tested / cannot be claimed

- Kernel compiled with patch 0009 — pending build.
- `lfs/u-boot` recipe executing inside the IPFire build — pending build.
- Any image (R2S or R28S) — pending `flash-images`.
- Boot on real NanoPi R28S hardware — **never tested**; the `9735c93` commit
  message itself states no board was available.
- WAN/LAN/eMMC/USB/RTC/LED behavior — never tested.
- No stamp-file counting was used to estimate project completion.