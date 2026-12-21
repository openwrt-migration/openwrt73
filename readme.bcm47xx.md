# bcm47xx Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on bcm47xx, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `generic` — `knowngood.config` (Linux 7.3.9).
- `mips74k` — `knowngood2.config` (Linux 7.3.10 iteration).
- `legacy` — `knowngood3.config` (Linux 7.3.11).

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for bcm47xx:

- `target/linux/bcm47xx/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/bcm47xx/patches-7.3`
  - 2 outdated backports removed (now upstream in 7.3 or versioned backports):
    `209-b44-register-adm-switch.patch`,
    `830-huawei_e970_support.patch`.
  - 6 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `159-cpu_fixes.patch`,
    `210-b44_phy_fix.patch`,
    `400-mtd-bcm47xxpart-get-nvram.patch`,
    `791-tg3-no-pci-sleep.patch`,
    `831-old_gpio_wdt.patch`,
    `940-bcm47xx-yenta.patch`.

- `target/linux/bcm47xx/config-7.3`
  - 24 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on bcm47xx:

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
