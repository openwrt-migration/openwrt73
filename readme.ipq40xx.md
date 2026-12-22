# ipq40xx Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on ipq40xx, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `generic` — `knowngood.config` (Linux 7.3.11).
- `chromium` — `knowngood2.config` (Linux 7.3.11).
- `mikrotik` — `knowngood3.config` (Linux 7.3.10 iteration).

The patches-7.3 series was re-derived from the current upstream 6.18 tree
(1/4 copies it verbatim) and re-anchored on Linux 7.3.10; `chromium` was
re-tested against the current branch at Linux 7.3.11; the other subtargets
were compile-tested on earlier 7.3.x point releases.

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for ipq40xx:

- `target/linux/ipq40xx/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/ipq40xx/patches-7.3`
  - 2 outdated backports removed (now upstream in 7.3 or versioned backports):
    `850-soc-add-qualcomm-syscon.patch`,
    `999-atm-mpoa-intel-dsl-phy-support.patch`.
  - 9 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `400-mmc-sdhci-sdhci-msm-use-sdhci_set_clock-instead-of-s.patch`,
    `401-mmc-sdhci-msm-comment-unused-sdhci_msm_set_clock.patch`,
    `422-firmware-qcom-scm-fix-SCM-cold-boot-address.patch`,
    `444-mtd-nand-rawnand-add-support-for-Toshiba-TC58NVG0S3H.patch`,
    `700-net-ipqess-introduce-the-Qualcomm-IPQESS-driver.patch`,
    `701-net-dsa-add-out-of-band-tagging-protocol.patch`,
    `900-PCI-qcom-add-hack-compatible-for-ipq4019-Lantiq-DSL.patch`,
    `910-Revert-firmware-qcom_scm-Clear-download-bit-during-r.patch`,
    `911-Revert-firmware-qcom_scm-Disable-SDI.patch`.

- `target/linux/ipq40xx/config-7.3`
  - 5 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on ipq40xx:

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
