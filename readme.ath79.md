# ath79 Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on ath79, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `generic` — `knowngood.config` (Linux 7.3.11).
- `mikrotik` — `knowngood2.config` (Linux 7.3.11).
- `nand` — `knowngood3.config` (Linux 7.3.11).
- `tiny` — `knowngood4.config` (Linux 7.3.11).

The patches-7.3 series was re-derived from the current upstream 6.18 tree
(1/4 copies it verbatim) and re-anchored on Linux 7.3.10; `tiny` was
re-tested against the current branch at Linux 7.3.11; the other subtargets
were compile-tested on earlier 7.3.x point releases.

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for ath79:

- `target/linux/ath79/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.

- `target/linux/ath79/patches-7.3`
  - 1 new patch added:
    `912-spi-add-ap83-spi-driver.patch`.
  - 17 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `020-pci.patch`,
    `100-reset-ath79-read-back-reset-register.patch`,
    `101-reset-ath79-reset-ETH-switch-for-AR9344.patch`,
    `340-register_gpio_driver_earlier.patch`,
    `341-wifi-ath9k-always-register-system-gpios.patch`,
    `356-watchdog-ath79_wdt-depend-on-OF-and-allow-COMPILE_TEST.patch`,
    `357-watchdog-ath79_wdt-convert-to-the-watchdog-core.patch`,
    `366-clk-add-a-driver-for-the-Atheros-Qualcomm-ath79-PLL-controller.patch`,
    `370-MIPS-ath79-sanitize-symbols.patch`,
    `371-MIPS-ath79-register-a-SoC-device.patch`,
    `400-mtd-nor-support-mtd-name-from-device-tree.patch`,
    `700-phy-add-ath79-usb-phys.patch`,
    `701-usb-add-more-OF-quirk-properties.patch`,
    `800-leds-add-reset-controller-based-driver.patch`,
    `900-unaligned_access_hacks.patch`,
    `910-mikrotik-rb4xx.patch`,
    `911-mikrotik-rb91x.patch`.

- `target/linux/ath79/config-7.3`
  - 0 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on ath79:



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
includes `<linux/string.h>` and replaces `strncpy` with
`memcpy_and_pad()`.

### xtables-addons

Two separate API changes are handled:

- `700-kernel-7.3-string-api.patch` replaces removed `strncpy` usage.
- `701-rtsp-kernel-helper-api.patch` adapts to the new
  `nf_conntrack_helper` layout (`nfproto` / `l4proto` instead of `tuple`,
  `expect_policy[]` instead of `expect_policy`) and the new
  `nf_conntrack_helper_register(helper, &ptr)` signature.

## Materialising the feed patches

The `target/linux/generic/hack-7.3/*-kernel-7.3.patch` files are
meta-patches. They create the actual feed patch files listed above and
must be applied once to the OpenWrt tree:

```sh
for p in \
    target/linux/generic/hack-7.3/netatop-kernel-7.3.patch \
    target/linux/generic/hack-7.3/xtables-addons-kernel-7.3.patch; do
    patch -p1 -N < "$p" || true
done
```
