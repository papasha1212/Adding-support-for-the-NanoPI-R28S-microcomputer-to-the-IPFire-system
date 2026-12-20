# 05 — Bootloader and boot chain (U-Boot)

## Situation before the change

`lfs/u-boot` builds U-Boot **2024.10** + ATF 2.12 and installs
`u-boot-rockchip.bin` for five Rockchip boards into
`/usr/share/u-boot/<board>/`, plus `/boot/{boot.cmd,boot.mk,boot.scr,uEnv.txt,uboot.env}`.
U-Boot 2024.10 has no RK3528 support at all. A backport to 2024.10 was
audited and rejected: 2024.10 lacks the board target, SARADC HW_ID
selection and bootflow infrastructure.

## The change: isolated second build inside `lfs/u-boot`

Uncommitted working-tree modification (+59/−1); view with
`git diff -- lfs/u-boot`. Structure:

### 1. New download objects (Definitions block)

| Object | Source | Checksum |
|---|---|---|
| `u-boot-2026.10.tar.gz` | `https://codeload.github.com/u-boot/u-boot/tar.gz/refs/tags/v2026.10` | BLAKE2 pinned (`7e07566b…`), comment "verified 2026-12-12" |
| `rk3528_bl31_v1.20.elf` | rkbin @ `74213af1e952c4683d2e35952507133b61394862`, `bin/rk35/` | BLAKE2 pinned (`c98533e3…`) |
| `rk3528_ddr_1056MHz_v1.11.bin` | same rkbin revision | BLAKE2 pinned (`908f2a55…`) |

**Provenance of the blobs.** BL31 (ATF for RK3528) and the DDR-init TPL are
**proprietary Rockchip binaries** from `rockchip-linux/rkbin`. The recipe
comment states the rkbin license allows use/copying/redistribution
(reverse engineering prohibited) and that they are **not free software**.
They are downloads pinned by checksum — they are **not** part of IPFire
source and **not** project-original code. Independently measured SHA-256:
`rk3528_bl31_v1.20.elf` 205 040 B `886496df…a04fd`;
`rk3528_ddr_1056MHz_v1.11.bin` 60 904 B `f033ad7a…af6e`.

### 2. Build block (end of `$(TARGET)`)

Executed after the existing 2024.10 install, in the same recipe:

1. `tar axf` the 2026.10 tarball into `$(DIR_SRC)/u-boot-2026.10`
   (fresh tree each time; removed at the end).
2. Apply all `src/patches/u-boot/2026.10/*.patch` via `patch -Np1` (glob
   order 001-\* → 002-\*).
3. `make CROSS_COMPILE="" nanopi-zero2-rk3528_defconfig` — note
   `CROSS_COMPILE=""` + `HOSTCC="gcc $(CFLAGS)"`, the same native-build
   pattern the existing R2S block uses (inside the IPFire chroot, `gcc` is
   the aarch64 toolchain compiler).
4. `sed` two config values:
   - `CONFIG_BOOTCOMMAND="console=ttyS0,1500000n8;bootflow scan -lb"`
     — 1500000 8N1 matches the board's uart0 `stdout-path`; `bootflow scan`
     is U-Boot's standard-boot entry, used instead of the boot.cmd/boot.scr
     path the 2024.10 boards use (open question Q2 — see 09);
   - `CONFIG_IDENT_STRING=" NanoPi R28S - IPFire.org"` — board
     identification in the banner, mirroring how other IPFire boards label
     themselves.
5. `make … BL31=$(DIR_DL)/rk3528_bl31_v1.20.elf
   ROCKCHIP_TPL=$(DIR_DL)/rk3528_ddr_1056MHz_v1.11.bin …` — BL31/TPL are
   passed to the Rockchip binman/packaging step, which produces the combined
   `u-boot-rockchip.bin` (= idbloader region + u-boot.itb with FIT images).
6. Sanity check: `u-boot-rockchip.bin` size `≤ 16 744 448` bytes (gap
   between the 32 KiB write offset and the first partition at 16 MiB).
7. Install to `/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin`
   (mode 644); `rm -rf` the build tree.

Isolation guarantees: separate `DIR_APP`, separate defconfig, separate
install directory; the 2024.10 tree, its five board installs and all other
arches are untouched. Rootfiles updated accordingly (A3).

## The 9 backport patches (`src/patches/u-boot/2026.10/`, untracked)

All are cherry-picks of upstream u-boot-rockchip queue commits (authors
Jonas Karlman, 安容; Reviewed-by Quentin Schulz), backported to the v2026.10
tag. Each patch header records its upstream commit ID. In short:

- `001-01-watchdog` — RK3528 watchdog node (upstream `eb24b60553eb`).
- `001-02-usb-nodes` — RK3528 USB DWC3/EHCI/OHCI + PHY nodes (upstream
  `5f3ae9b12a6c`).
- `001-03-zero2-usb` — enable USB2 ports on NanoPi Zero2 (upstream
  `ff660109f412`).
- `002-01-bindings` — dt-bindings: NanoPi R28S/RK3528 series (upstream
  `bdcf29a379af`).
- `002-02-split-common` — split common NanoPi RK3528 DTS into
  `rk3528-nanopi.dtsi` (upstream `fdb087806e80`).
- `002-03-r28s-dts` — the R28S board DTS, same content family as the Linux
  side (upstream `c1e23f3425c4`).
- `002-04-uboot-dtsi` — split common `rk3528-nanopi-u-boot.dtsi`
  (PWM regulators vdd_arm/vdd_logic init).
- `002-05-common-board-target` — `TARGET_NANOPI_RK3528`: new
  `board/friendlyelec/nanopi-rk3528/` with `nanopi-rk3528.c` that reads
  HW_ID from SARADC channel 2 and selects the FDT
  (Zero2: 82..150, R28S: 212..274); moves Zero2 onto the new target.
- `002-06-board-r28s` — adds R28S to the board target, `CONFIG_BUTTON_GPIO`,
  `rk3528-nanopi-r28s-u-boot.dtsi`.

One image carries **both** DTBs (`CONFIG_OF_LIST="rockchip/rk3528-nanopi-zero2
rockchip/rk3528-nanopi-r28s"`); SPL picks the right one at runtime from the
HW_ID voltage divider. **There is no fallback DTB if the SARADC read fails**
(documented limitation of the upstream board target; noted in the recipe
comment and in 09).

## Verified build evidence (2026-12-12, external toolchain)

Standalone verification build (pristine v2026.10 clone + `git apply` 9/9
clean + Ubuntu `gcc-aarch64-linux-gnu` 13.3 + the same rkbin blobs),
2026-12-12: RC=0. Artifacts:

| Artifact | Size | SHA-256 |
|---|---|---|
| `u-boot-rockchip.bin` | 9 463 808 B (≤ 16 744 448 limit) | `4dd26d763dd6e6d88a2a5f3a544dd6a32582820c966dcfa321728bcca43521d5` |
| `idbloader.img` | 180 224 B (byte-identical prefix of the above) | `09a05e06c82f4c62c2790c58f4a9efa17947617fbddc23ea7dfddb012f011a3c` |

FIT contains both DTBs (verified with `dumpimage -l`). This proves the
source+patches+config level builds; it does **not** prove the IPFire-recipe
invocation works (different toolchain flags) and proves nothing about
booting.

## Boot chain summary and open points

BootROM → idbloader@32 KiB → SPL (HW_ID → FDT) → U-Boot proper →
`bootflow scan -lb` → ??? → kernel.

The "???" is the interface between U-Boot standard boot and the IPFire
aarch64 boot assets (`/boot/boot.scr`, `uEnv.txt`, `/boot/vmlinuz-*`,
`/boot/dtb-<KVER>/…`, `/boot/uInit-*`). Open question **Q2**:
whether BOOTSTD's bootmeth ordering actually executes IPFire's boot.scr/uEnv
path on this image layout. Statically unresolved; hardware-untested. The
recipe's `BOOTCOMMAND` override and the 1500000-baud console setting
(matching the DTS `stdout-path`) are the project's answer so far, pending a
real build+boot test.