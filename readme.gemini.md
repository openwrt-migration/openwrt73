# gemini Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on gemini, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `generic` — `knowngood.config` (Linux 7.3.11, itian_sq201).

The patches-7.3 series was re-derived from the current upstream 6.18 tree
(1/4 copies it verbatim) and re-anchored on Linux 7.3.10; `generic` was
re-tested against the current branch at Linux 7.3.11; the other subtargets
were compile-tested on earlier 7.3.x point releases.

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for gemini:

- `target/linux/gemini/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/gemini/patches-7.3`
  - 7 outdated backports removed (now upstream in 7.3 or versioned backports):
    `0001-ARM-dts-gemini-Fix-partition-offsets.patch`,
    `0002-ARM-dts-Add-a-Verbatim-Gigabit-NAS-DTS.patch`,
    `0003-ARM-dts-Add-a-Raidsonic-IB-4210-B-DTS.patch`,
    `0004-ARM-dts-gemini-Correct-the-RUT1xx.patch`,
    `0009-v7.4-usb-fotg210-use-the-common-EHCI-core.patch`,
    `302-ARM-dts-gemini-Tag-disk-led-for-disk-activity.patch`,
    `304-gemini-augment-SQ201-DTS-with-botched-partitions.patch`.
  - 12 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `0005-v7.4-usb-ehci-support-non-standard-port-status-registers.patch`,
    `0006-v7.4-usb-ehci-add-port-reset-hooks.patch`,
    `0007-v7.4-usb-ehci-add-port-speed-hook.patch`,
    `0012-v7.5-net-ethernet-cortina-Bound-RX-descriptor-processing.patch`,
    `0013-v7.5-net-ethernet-cortina-Use-devm_clk_get_enabled-in-gemini_ethernet_port_probe.patch`,
    `0014-v7.5-net-ethernet-cortina-Keep-shared-free-queue-parent-owned.patch`,
    `0015-v7.5-net-ethernet-cortina-Keep-ports-bound-for-shared-IRQ.patch`,
    `0016-v7.5-net-ethernet-cortina-Drain-free-queue-IRQ-before-resize.patch`,
    `0017-v7.5-net-ethernet-cortina-Normalize-free-queue-pointers-on-rebuild.patch`,
    `0018-v7.5-net-ethernet-cortina-Correct-free-queue-DMA-mappings.patch`,
    `0019-v7.5-net-ethernet-cortina-Index-free-queue-fragments-with-XArray.patch`,
    `0020-v7.5-net-ethernet-cortina-Preserve-in-flight-free-queue-pages.patch`.

- `target/linux/gemini/config-7.3`
  - 5 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on gemini:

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
