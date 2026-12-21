# mvebu Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on mvebu, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `cortexa53` — `knowngood.config` (Linux 7.3.11).
- `cortexa9` — `knowngood2.config` (Linux 7.3.11).
- `cortexa72` — `knowngood3.config` (Linux 7.3.11).

`cortexa9` was re-tested against the current generic branch at Linux 7.3.11
(`netgear_readynas-102`, LED-alias patch); an earlier run at Linux 7.3.10
with the netfilter flowtable fix added `kmod-nft-flow-offload=y` at
defconfig time (not part of the committed seed) so `nf_flow_table_core`
compiled with `CONFIG_NF_FLOW_TABLE=m`. `cortexa72` was re-tested against
the current generic branch at Linux 7.3.11 (`checkpoint_v-80`);
`cortexa53` was compile-tested on an earlier 7.3.x point release.  `cortexa9`
was re-tested again against the upstream-aligned branch at Linux 7.3.11
(`netgear_readynas-102`).

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for mvebu:

- `target/linux/mvebu/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/mvebu/patches-7.3`
  - 7 outdated backports removed (now upstream in 7.3 or versioned backports):
    `300-mvebu-Mangle-bootloader-s-kernel-arguments.patch`,
    `303-mvebu-armada-38x-errata.patch`,
    `326-arm64-dts-marvell-glinet-mv1000-fix-sdhci1.patch`,
    `340-v7.2-arm64-dts-marvell-armada-37xx-mark-EIP97-as-dma-cohe.patch`,
    `701-phy-mvebu-a3700-comphy-guard-polarity-argument.patch`,
    `830-03-i2c-pxa-handle-Early-Bus-Busy-condition-on-Armada-3700.patch`,
    `901-dt-bindings-Add-IEI-vendor-prefix-and-IEI-WT61P803-P.patch`.
  - 5 new patches added:
    `303-2-arm-boot-compressed-disable-fortify.patch`,
    `317-v7.5-ARM-dts-armada-WRT3200ACM-add-marvell-invalid-reg-hi.patch`,
    `318-v7.5-ARM-dts-armada-38x-rename-sdhci-d8000-node-to-mmc-d8.patch`,
    `328-ARM-dts-turris-omnia-add-status-LED-aliases.patch`,
    `903-fixup-iei-wt61p803-puzzle-hwmon-thermal-api.patch`.
  - 17 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `100-aardvark-workaround-PCIe.patch`,
    `301-mvebu-armada-38x-enable-libata-leds.patch`,
    `323-arm64-dts-marvell-update-LED-and-partition-labels-fo.patch`,
    `400-find_active_root.patch`,
    `702-v7.5-net-mvneta-lift-the-per-queue-TX-rate-limits.patch`,
    `703-v7.5-net-mvneta-fix-the-removal-of-the-mqprio-offload.patch`,
    `704-v7.5-net-mvneta-check-the-TX-queue-range-of-an-mqprio-offload.patch`,
    `705-v7.5-net-mvneta-keep-the-TX-rate-limits-across-open-and-MTU-change.patch`,
    `706-v7.5-net-mvneta-validate-an-mqprio-setup-before-applying-it.patch`,
    `707-v7.5-net-mvneta-serve-the-TX-queues-in-weighted-round-robin.patch`,
    `830-02-i2c-pxa-prevent-calling-of-the-generic-recovery-init-code.patch`,
    `902-drivers-mfd-Add-a-driver-for-IEI-WT61P803-PUZZLE-MCU.patch`,
    `903-drivers-hwmon-Add-the-IEI-WT61P803-PUZZLE-HWMON-driv.patch`,
    `904-drivers-leds-Add-the-IEI-WT61P803-PUZZLE-LED-driver.patch`,
    `906-Documentation-hwmon-Add-iei-wt61p803-puzzle-hwmon-dr.patch`,
    `907-MAINTAINERS-Add-an-entry-for-the-IEI-WT61P803-PUZZLE.patch`,
    `913-drivers_spi_add_mtpoe_device_compatible.patch`.

- `target/linux/mvebu/config-7.3`
  - 132 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on mvebu:

- **`netatop` / `kmod-netatop`**
  - Failure without patch: implicit declaration of `strncpy`; missing `<linux/string.h>`
  - Patch: `200-kernel-7.3-string-api.patch`
  - Location: `feeds/packages/admin/netatop/patches/`
- **`xtables-addons` / `kmod-nf-nathelper-rtsp`**
  - Failure without patch: removed `strncpy`; `nf_conntrack_helper.tuple` removed; new `nf_conntrack_helper_register()` signature
  - Patch: `700-kernel-7.3-string-api.patch`, `701-rtsp-kernel-helper-api.patch`
  - Location: `feeds/packages/net/xtables-addons/patches/`

### netatop

Linux 7.3 removed the legacy string helpers used by the module. The patch
includes `<linux/string.h>` and replaces `strncpy` with `memcpy_and_pad()`.

### xtables-addons

Two separate API changes are handled:

- `700-kernel-7.3-string-api.patch` replaces removed `strncpy` usage.
- `701-rtsp-kernel-helper-api.patch` adapts to the new `nf_conntrack_helper`
  layout (`nfproto` / `l4proto` instead of `tuple`) and the new
  `nf_conntrack_helper_register(helper, &ptr)` signature.

## Materialising the feed patches

The `target/linux/generic/hack-7.3/*-kernel-7.3.patch` files are meta-patches.
They create the actual feed patch files listed above and must be applied once
to the OpenWrt tree:

```sh
for p in \
    target/linux/generic/hack-7.3/netatop-kernel-7.3.patch \
    target/linux/generic/hack-7.3/xtables-addons-kernel-7.3.patch; do
    patch -p1 -N < "$p" || true
done
```
