# apm821xx Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on apm821xx, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `nand` — `knowngood.config` (Linux 7.3.11).
- `sata` — `knowngood3.config` (Linux 7.3.11).

The patches-7.3 series was re-derived from the current upstream 6.18 tree
(1/4 copies it verbatim) and re-anchored on Linux 7.3.10; `sata` was
re-tested against the current branch at Linux 7.3.11 (`wd_mybooklive`); `nand` was
compile-tested on an earlier 7.3.x point release.

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for apm821xx:

- `target/linux/apm821xx/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/apm821xx/patches-7.3`
  - 5 outdated backports removed (now upstream in 7.3 or versioned backports):
    `151-v7.2-crypto-amcc-convert-irq_of_parse_and_map-to-platform.patch`,
    `152-v7.3-crypto-crypto4xx-move-ioremapping-up.patch`,
    `153-v7.3-crypto-amcc-fix-racy-teardown-with-devm_request_irq.patch`,
    `700-net-ibm-emac-Clear-MAL-descriptors-without-memset.patch`,
    `710-net-ibm_emac-Use-napi_gro_receive-for-Rx-packets.patch`.
  - 2 new patches added:
    `713-net-ibm-emac-convert-to-phylink.patch`,
    `727-net-ibm-emac-attach-the-PHY-when-the-interface-is-opened.patch`.
  - 18 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `149-v7.5-crypto-amcc-fix-scatter-ring-full-check.patch`,
    `150-02-crypto-amcc-fix-missing-DMA-memory-barriers-in-descr.patch`,
    `150-03-crypto-amcc-allocate-all-algorithm-wrappers-before-r.patch`,
    `150-04-crypto-amcc-don-t-use-memcpy-on-the-coherent-SA-and-.patch`,
    `150-05-crypto-amcc-fix-the-DMA-mappings-of-the-source-and-d.patch`,
    `150-06-crypto-amcc-fix-the-inverted-AEAD-error-ratelimit.patch`,
    `154-v7.4-crypto-crypto4xx-get-irq-and-ioremap-resource-first.patch`,
    `155-v7.4-crypto-crypto4xx-pass-core_dev-to-request_irq.patch`,
    `156-v7.4-crypto-crypto4xx-use-int-for-ppc4xx_trng_probe.patch`,
    `157-crypto-amcc-set-up-the-TRNG-before-registering-the-a.patch`,
    `160-01-crypto-amcc-map-the-TRNG-registers-with-devm_of_ioma.patch`,
    `160-02-crypto-amcc-embed-the-device-context-and-pd_uinfo-ar.patch`,
    `160-06-crypto-amcc-convert-the-TRNG-to-the-hwrng-read-callb.patch`,
    `301-fix-memory-map-wndr4700.patch`,
    `712-net-ibm-emac-use-page_pool-for-RX-buffers.patch`,
    `714-net-ibm-emac-fix-TX-skb-double-free-in-emac_full_tx_.patch`,
    `715-net-ibm-emac-fix-MR0-write-in-emac_rx_enable.patch`,
    `910-dma-direct-Clear-pages-before-coherent-remap.patch`.

- `target/linux/apm821xx/config-7.3`
  - 3 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on apm821xx:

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
