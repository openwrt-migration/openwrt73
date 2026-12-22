# lantiq Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on lantiq, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `ase` — `knowngood.config` (Linux 7.3.9).
- `xrx200` — `knowngood2.config` (Linux 7.3.11).
- `xrx200_legacy` — `knowngood3.config` (Linux 7.3.10).
- `xway` — `knowngood4.config` (Linux 7.3.9).
- `xway_legacy` — `knowngood5.config` (Linux 7.3.11).
- `falcon` — `knowngood6.config` (Linux 7.3.11).

The patches-7.3 series was re-derived from the current upstream 6.18 tree
(1/4 copies it verbatim) and re-anchored on Linux 7.3.10; `xrx200` and
`xrx200_legacy` were re-tested against the final branch (Linux 7.3.10);
`xway_legacy` was re-tested against the current branch at Linux 7.3.11
(arcadyan_arv4518pwr01); the other subtargets were compile-tested on earlier 7.3.x point
releases.

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for lantiq:

- `package/kernel/lantiq/ltq-adsl` and `package/kernel/lantiq/ltq-atm`
  - Ported to 7.3: `strncpy` replaced with `strscpy` (`414-kernel-7.3-string-api.patch`)
    and the removed SVC-era ATM callbacks/fields dropped (`ltq_atm.c`). A full
    `make world` image build for the `ase` subtarget succeeds.

- `target/linux/lantiq/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/lantiq/patches-7.3`
  - 1 outdated backport removed (now upstream in 7.3 or versioned backports):
    `050-v7.1-gpio-stp-xway-normalize-return-value-of-gpio_get.patch`.
  - 10 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `001-MIPS-lantiq-add-pcie-driver.patch`,
    `002-irqchip-add-the-lantiq-msi-pic-driver.patch`,
    `003-spi-raise-the-transfer-wait-tolerance.patch`,
    `004-MIPS-lantiq-add-atm-hack.patch`,
    `031-I2C-MIPS-lantiq-add-FALC-ON-i2c-bus-master.patch`,
    `035-owrt-lantiq-wifi-and-ethernet-eeprom-handling.patch`,
    `101-find_active_root.patch`,
    `152-lantiq-VPE.patch`,
    `200-MIPS-lantiq-xway-vmmc-use-platform_get_irq-to-get-ir.patch`,
    `302-mtd-cfi_cmdset_0001-Disable-write-buffer-functions-i.patch`.

- `target/linux/lantiq/config-7.3`
  - 0 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on lantiq:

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
