# ipq806x Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on ipq806x, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `generic` — `knowngood.config` (Linux 7.3.11).
- `chromium` — `knowngood2.config` (Linux 7.3.11).

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for ipq806x:

- `target/linux/ipq806x/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/ipq806x/patches-7.3`
  - 5 outdated backports removed (now upstream in 7.3 or versioned backports):
    `001-01-v6.19-err.h-add-INIT_ERR_PTR-macro.patch`,
    `001-02-v6.19-soc-qcom-smem-better-track-SMEM-uninitialized-state.patch`,
    `002-v6.19-cpufreq-qcom-nvmem-add-compatible-fallback-for-ipq80.patch`,
    `900-arm-add-cmdline-override.patch`,
    `903-net-stmmac-force-name-from-dt-alias.patch`.
  - 9 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `102-mtd-rootfs-conflicts-with-OpenWrt-auto-mounting.patch`,
    `107-10-ARM-dts-qcom-add-saw-for-l2-cache-and-kraitcc-for.patch`,
    `107-13-ARM-dts-qcom-add-opp-table-for-cpu-and-l2-for-ipq.patch`,
    `107-15-ARM-dts-qcom-add-multiple-missing-binding-for-cpu.patch`,
    `114-01-devfreq-qcom-Add-L2-Krait-Cache-devfreq-scaling-driv.patch`,
    `115-01-devfreq-add-ipq806x-fabric-scaling-driver.patch`,
    `850-soc-add-qualcomm-syscon.patch`,
    `901-02-ARM-decompressor-add-option-to-ignore-MEM-ATAGs.patch`,
    `902-ARM-decompressor-support-for-ATAGs-rootblock-parsing.patch`.

- `target/linux/ipq806x/config-7.3`
  - 194 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

- `package/kernel/linux/modules/crypto.mk`
  - `kmod-crypto-ghash` `FILES`/`AUTOLOAD` updated for the Linux 7.3
    module removal:
    `crypto/ghash-generic.ko@lt7.3`, so nothing is packaged on 7.3
    (the module fold into the crypto core).

## Feed packages that need patches

The following packages require patches to build against Linux 7.3 on ipq806x:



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
