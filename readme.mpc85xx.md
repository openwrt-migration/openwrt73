# mpc85xx Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on mpc85xx, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `p1010` — `knowngood.config` (Linux 7.3.11).
- `p1020` — `knowngood2.config` (Linux 7.3.8).
- `p2020` — `knowngood3.config` (Linux 7.3.10 iteration).

The patches-7.3 series was re-derived from the current upstream 6.18 tree
(1/4 copies it verbatim) and re-anchored on Linux 7.3.10; `p1010` was
re-tested against the current generic branch at Linux 7.3.11
(`aerohive_br200-wp`), the other seeds were compile-tested on earlier
iterations.

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for mpc85xx:

- `target/linux/mpc85xx/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/mpc85xx/patches-7.3`
  - 1 outdated backport removed (now upstream in 7.3 or versioned backports):
    `220-usb-fsl-mph-dr-of-add-regulator-support.patch`.
  - 4 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `099-mpc85xx-p1010-change-wrapper-address-of-simple-image-devices.patch`,
    `121-leds-add-support-for-turris-1x-leds.patch`,
    `151-powerpc-code-patching-flush-the-patch-area-TLB-entry-locally.patch`,
    `900-powerpc-dts-WatchGuard-Firebox-T30.patch`.
  - 2 upstream 6.18 patches ported to 7.3 (added in 3/4):
    `113-powerpc-boot-shrink-the-xz-dictionary-of-the-zImage.patch`,
    `114-powerpc-boot-do-not-build-the-default-uImage.patch`.

- `target/linux/mpc85xx/config-7.3`
  - 0 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).
  - Dropped the target override of `CONFIG_KERNEL_GZIP=y` /
    `# CONFIG_KERNEL_XZ is not set` so the generic `CONFIG_KERNEL_XZ=y`
    default applies again (zImage compressed with xz).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on mpc85xx:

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
