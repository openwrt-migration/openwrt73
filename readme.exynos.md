# exynos Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on exynos, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`, Linux 7.3.10; seed config used):**
- `cortexa9` — `knowngood.config` (Linux 7.3.10).

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for exynos:

- `target/linux/exynos/patches-7.3`
  - `target/linux/exynos/patches-7.3` carries the two DTS/board patches copied
    from `patches-6.18`; both apply -F0-clean on 7.3.10 against the generic
    backport/pending/hack set, so 2/4 (deletions) and 3/4 (updates) are empty.
- `target/linux/exynos/config-7.3`
  - 1 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Out-of-tree packages that do not build against Linux 7.3

None observed: no out-of-tree package failures were seen during the 7.3
migration for exynos.

## Feed packages that need patches

None observed for exynos during this migration.

## Materialising the feed patches

The `7.3 feed fixes` commit materialises feed patches into
`feeds/packages/**` for the packages that need them. Run
`scripts/feeds update packages && scripts/feeds install -a` before
building; the feed patches apply on `feeds/packages` checkout.
