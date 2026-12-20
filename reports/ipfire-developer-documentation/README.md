# IPFire aarch64 support for FriendlyELEC NanoPi R28S — Developer Documentation

Audited and re-verified: **2026-12-20**. Evidence labels used throughout:
`Confirmed` / `Partially verified` / `Not tested` / `Assumption` /
`Open issue`.

## Repository facts

| Item | Value |
|---|---|
| Branch | `nanopi-r28s` |
| HEAD | `9735c930e7d164f6b7440c48b2dce11ad578870d` — "config: enable CONFIG_MMC_SDHCI_OF_DWCMSHC as module for aarch64" |
| Base commit | `01770bfe3172` — "kernel: update to 6.18.67" (IPFire master) |
| Committed change | kernel config line (1 file, 1 line) |
| Working-tree modifications | `lfs/u-boot`, `lfs/flash-images`, `config/rootfiles/common/aarch64/u-boot` |
| New files | `src/patches/linux/aarch64/0009-rockchip-rk3528-nanopi-r28s.patch`, `src/patches/u-boot/2026.10/` (9 files) |
| Hardware testing | **Not done** — no NanoPi R28S was available |

All paths in this documentation are relative to the repository root.

## Document map

| File | Content |
|---|---|
| [00-project-overview.md](00-project-overview.md) | Board, SoC, platform context, what "support" means here |
| [01-change-inventory.md](01-change-inventory.md) | Complete registry of every change, split into A/B/C/D categories |
| [02-kernel-support.md](02-kernel-support.md) | Kernel version, build rules, DTB handling, RK3528 state in 6.18.67 |
| [03-kernel-configuration.md](03-kernel-configuration.md) | `CONFIG_MMC_SDHCI_OF_DWCMSHC=m` — rationale and evidence |
| [04-device-tree-and-hardware.md](04-device-tree-and-hardware.md) | Linux DTS backport patch 0009, node-by-node |
| [05-bootloader-and-boot-chain.md](05-bootloader-and-boot-chain.md) | U-Boot 2026.10 isolated build, 9 backport patches, boot chain |
| [06-flash-image-generation.md](06-flash-image-generation.md) | Second aarch64 image, partition layout, R2S preservation |
| [07-ipfire-build-integration.md](07-ipfire-build-integration.md) | How the changes fit the make.sh/lfs architecture |
| [08-validation-and-test-results.md](08-validation-and-test-results.md) | What was verified, how, when; build status |
| [09-known-limitations.md](09-known-limitations.md) | Open issues and blockers |
| [10-maintainer-review-guide.md](10-maintainer-review-guide.md) | Suggested review order with concrete commands |
| [FILE-MAP.md](FILE-MAP.md) | One row per touched file |
| [README.ru.md](README.ru.md) | Краткое описание на русском |

The exact diffs are best read directly from git (`git show 9735c93`,
`git diff 01770bf`); no duplicated patch snapshots are part of this
documentation set.

## State in one paragraph

The kernel-side change (one config line) is committed on top of
`01770bf`. The bootloader and image changes are working-tree modifications
to existing recipes; the DTS/U-Boot backport patches are new files. A
standalone U-Boot 2026.10 build with all 9 backports succeeded on
2026-12-12 (external toolchain). The full IPFire aarch64 build via the
normal toolchain is **in progress**; `linux` (main), `u-boot` and
`flash-images` have not been reached yet, so no image exists. Nothing has
been booted on real hardware.