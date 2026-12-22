# sunxi Linux 7.3 build notes

This file documents the out-of-tree packages that do not build against
Linux 7.3 on sunxi, and the patches used to make them work.
**Compile-tested subtargets (`CONFIG_TESTING_KERNEL=y`; seed config used):**
- `arm926ejs` — `knowngood.config` (Linux 7.3.11).
- `cortexa8` — `knowngood2.config` (Linux 7.3.10 iteration).
- `cortexa7` — `knowngood3.config` (Linux 7.3.11).
- `cortexa53` — `knowngood4.config` (Linux 7.3.10).

The patches-7.3 series was re-derived from the current upstream 6.18 tree
(1/4 copies it verbatim) and re-anchored on Linux 7.3.10; `cortexa53`
was re-tested against the final branch (Linux 7.3.10); `cortexa7` was
re-tested against the current branch at Linux 7.3.11; the other subtargets
were compile-tested on earlier 7.3.x point releases.

## Kernel and target prerequisites

The following target changes were made to enable a Linux 7.3 build for sunxi:

- `target/linux/sunxi/Makefile`
  - `KERNEL_TESTING_PATCHVER:=7.3` added to enable 7.3 kernel builds.
- `target/linux/sunxi/patches-7.3`
  - 35 outdated backports removed (now upstream in 7.3 or versioned backports):
    `001-arm64-dts-allwinner-a523-Add-GMAC200-ethernet-contro.patch`,
    `002-arm64-dts-allwinner-a527-cubie-a5e-Enable-second-Eth.patch`,
    `003-arm64-dts-allwinner-t527-avaota-a1-enable-second-Eth.patch`,
    `004-arm64-dts-allwinner-t527-orangepi-4a-Enable-Ethernet.patch`,
    `005-dt-bindings-dma-allwinner-sun50i-a64-dma-Add-compati.patch`,
    `006-ASoC-dt-bindings-allwinner-sun4i-a10-i2s-Add-compati.patch`,
    `007-ASoC-dt-bindings-allwinner-sun4i-a10-spdif-Add-compa.patch`,
    `008-ASoC-sun4i-spdif-Support-SPDIF-output-on-A523-family.patch`,
    `009-arm64-dts-allwinner-a523-Add-DMA-controller-device-n.patch`,
    `010-arm64-dts-allwinner-a523-Add-device-node-for-SPDIF-b.patch`,
    `011-arm64-dts-allwinner-a523-Add-device-nodes-for-I2S-co.patch`,
    `012-arm64-dts-allwinner-a523-Add-I2S2-pins-on-PI-pin-gro.patch`,
    `013-arm64-dts-allwinner-a523-Add-SPDIF-TX-pin-on-PB-and-.patch`,
    `019-01-v6.19-spi-dt-bindings-sun6i-Add-compatibles-for-A523-s-SPI.patch`,
    `019-02-v6.19-spi-sun6i-Support-A523-s-SPI-controllers.patch`,
    `019-03-v7.0-arm64-dts-allwinner-sun55i-Add-SPI-controllers.patch`,
    `019-04-v7.0-arm64-dts-allwinner-t527-orangepi-4a-Enable-SPI-NOR-.patch`,
    `029-01-v7.1-dt-bindings-leds-sun50i-a100-Add-compatible-for-Allw.patch`,
    `029-02-v7.1-arm64-dts-allwinner-sun55i-a523-Add-LED-controller.patch`,
    `029-03-v7.1-arm64-dts-allwinner-sun55i-t527-avaota-a1-Enable-LED.patch`,
    `030-02-v7.1-arm64-dts-allwinner-sun55i-a523-Add-pinmux-for-spi0-.patch`,
    `030-03-v7.1-arm64-dts-allwinner-sun55i-t527-avaota-a1-Add-SPI-NA.patch`,
    `060-01-v7.4-net-stmmac-sun8i-reset-the-MAC-after-PHY-initializat.patch`,
    `061-v7.0-dts-allwinner-d1-add-led-controller-node.patch`,
    `107-arm64-dts-allwinner-sun55i-a523-Add-LED-controller.patch`,
    `108-arm64-dts-allwinner-sun55i-t527-avaota-a1-Enable-LED.patch`,
    `109-dt-bindings-leds-sun50i-a100-Add-compatible-for-Allw.patch`,
    `311-dts-allwinner-d1-add-led-controller-node.patch`,
    `402-spi-dt-bindings-sun6i-Add-compatibles-for-A523-s-SPI.patch`,
    `403-spi-sun6i-Support-A523-s-SPI-controllers.patch`,
    `404-arm64-dts-allwinner-sun55i-Add-SPI-controllers.patch`,
    `405-arm64-dts-allwinner-t527-orangepi-4a-Enable-SPI-NOR-.patch`,
    `406-arm64-dts-allwinner-sun55i-a523-Add-pinmux-for-spi0-.patch`,
    `407-arm64-dts-allwinner-sun55i-t527-avaota-a1-Add-SPI-NA.patch`,
    `803-riscv-dts-allwinner-d1-Add-thermal-sensor.patch`.
  - 20 patches refreshed to apply cleanly on 7.3 against the generic backport/pending/hack set:
    `060-net-stmmac-sun8i-reset-the-MAC-after-PHY-initializat.patch`,
    `101-sunxi-add-bananapi-p2-zero.patch`,
    `103-thermal-drivers-sun8i-replace-devm_reset_control_get.patch`,
    `104-thermal-drivers-sun8i-get-calibration-data-from-two-.patch`,
    `105-thermal-drivers-sun8i-Add-support-for-A523-THS0-1-co.patch`,
    `106-Allwinner-A523-add-support-for-A523-THS0-1-controlle.patch`,
    `303-ARM-dts-riscv-add-uart0_pins-on-Port-E-pins.patch`,
    `304-ARM-dts-sunxi-add-support-for-MangoPI-MQDual-T113-va.patch`,
    `305-ARM-dts-add-support-for-MYIR-MYD-YT113X-boards.patch`,
    `306-ARM-dts-add-support-for-Rongpin-RP-T113-board.patch`,
    `307-ARM-dts-sunxi-add-support-for-LctechPi-PC-T113.patch`,
    `308-dts-support-uart4-on-pd.patch`,
    `309-dts-add-olimex-t113-olinuxino.patch`,
    `401-riscv-dts-allwinner-d1-Add-QSPI-pins-node-for-pinmux.patch`,
    `801-f1c100s-sram-driver.patch`,
    `805-arm64-dts-allwinner-sun55i-a523-add-iommu-and-PCIe-U.patch`,
    `808-iommu-sunxi-add-sun55i-A523-IOMMU-driver.patch`,
    `809-pci-sunxi-add-sun55i-PCIe-RC-and-DMA-support.patch`,
    `811-mfd-Add-support-for-X-Powers-AC200.patch`,
    `813-drivers-sun55i-iommu-silence-errors.patch`.

- `target/linux/sunxi/config-7.3`
  - 1 new defaults appended to config-7.3 (unique `CONFIG_*` symbols added in 4/4).

## Feed packages that need patches

The following feed packages require patches to build against Linux 7.3 on sunxi:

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
