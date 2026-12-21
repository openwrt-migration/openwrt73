# Kernel 7.3 status

The active baseline is `generic`, based on upstream OpenWrt main
(`9c8efc6248`, rebased on 2026-12-31). The kernel is Linux 7.3.11;
`target/linux/generic/kernel-7.3` carries the version and hash. The migration
is complete for the generic build system and all targets.

## Generic branch

The migration commits are:

1. `generic 7.3 (1/4): copy patches and config from 6.18`
2. `generic 7.3 (2/4): delete outdated backports`
3. `generic 7.3 (3/4): update patches`
4. `generic 7.3 (4/4): fix configuration`

There is also a feed-fixes commit adding two `*-kernel-7.3.patch` meta-patches
for netatop and xtables-addons, followed by the helpers commit
(`AGENTS.md`, `KERNEL-7.3.md`, and `scripts/kernel-migration/`).

Generic 2/4 deletes backports confirmed upstream in 7.3.11. Generic 3/4 regenerates
patches where upstream has changed. The full generic patch series replays with zero
failures and zero fuzz.

Generic 4/4 adds the 7.3 kernel version file and the generic build-system changes
(`include/kernel.mk`, `include/image.mk`, `config-filter`, and
`package/kernel/linux/modules/*.mk`). It also reconciles `config-7.3` to the
7.3.11 symbol set, keeping the OpenWrt `PREEMPT_NONE` policy
(graysky deviates with `PREEMPT_LAZY`).

## Target branches

All 47 target branches have the standard four migration commits plus their readme
commit (`qualcommbe` has one extra non-migration commit). Each target readme links
device-selected `knowngood*.config` seeds carrying the full selection set.

## Feed packages

The meta-patches in `target/linux/generic/hack-7.3/` materialise these feed patches:

- `netatop`: `200-kernel-7.3-string-api.patch`
- `xtables-addons`: `700-kernel-7.3-string-api.patch`, `701-rtsp-kernel-helper-api.patch`

The `feeds/` tree is git-ignored; these patches must be re-materialised after a
feeds update. Feed breakage itself is fixed upstream in the feeds, not in this tree.

## 2026-12-26: bcm27xx repair and reparent

- Toolkit: `common.py` gained `snapshot_tree()`, `restore_tree()` and
  `diff_entry()`, and `regen_patch.py` / `refresh.py` were wired onto them, so
  patches that create a symlink can be regenerated and refreshed instead of
  losing the symlink hunk.  `compile_test.py` now matches both `linux-<ver>`
  and `linux-<ver>.<point>` kernel trees.
- `bcm27xx`:
  - `950-0016` was repaired: the `arch/arm64/boot/dts/overlays` symlink hunk
    had been lost by the old refresh tooling and the patch body carried a stray
    `diff:` diagnostic line.  The symlink hunk is restored at the end of the
    patch body (`patch(1)` skips a git-mode section that follows a large
    creation hunk) and the stray line is removed.
  - The gpiolib pair `950-0371` / `950-0649` was re-anchored onto upstream
    7.3.11, which now caps the gpio device numbering with `ida_alloc_max()`.
  - `950-0273` was re-anchored onto the 7.3 `macb_dma64()` helper (the
    `bp->hw_dma_cap` field only exists in 7.4), `950-0276` moved to
    `irq_domain_create_linear(of_fwnode_handle(...))`, `950-0636` selects
    `SGL_ALLOC` from `BLK_DEV_NVME`, and `950-0671` formats the
    reserved-memory entry count with `%zu`.
  - All five subtargets (`bcm2708`, `bcm2709`, `bcm2710`, `bcm2711`,
    `bcm2712`) compile cleanly against Linux 7.3.11; the readme rows and seeds
    were updated accordingly.
- All 47 target branches were reparented onto the current `generic` tip.

## 2026-12-26: kconfig_sweep fidelity fix

`kconfig_sweep.py` under-reported the `(NEW)` prompts it was supposed to find.
Three defects, all now fixed:

- The merged configuration was built from a subset of OpenWrt's config list
  and missed the `CONFIG_KERNEL_*` copy-out of the top-level `.config`, the
  forced `KALLSYMS` lines and `env/kernel-config`, so the sweep ran against a
  configuration the build would never use.  The sweep now mirrors
  `Kernel/Configure/Default` (include/kernel-defaults.mk) step by step.
- The sweep ran `oldconfig` with the *host* compiler.  The kernel probes the
  compiler for `CC_HAS_*`, `GCC_VERSION`, `LD_VERSION` and friends, so on
  e.g. mips the host `gcc` was invoked with mips-only flags and every probe
  failed.  The sweep now puts the target toolchain in `PATH` and sets
  `CROSS_COMPILE`, and provides `STAGING_DIR` and the host `rustc` that the
  kernel also probes.
- The `(NEW)` marker is printed in several shapes by kconfig (`(NEW)` before
  the prompt, after the prompt, and on choice members); all of them are now
  recognised, and a symbol resolved to "not set" is recorded as such.

Measured against the kernel `.config` the real build produces, the fixed
sweep now reproduces it exactly (0 missing, 0 extra, 0 wrong values) for
ath79/generic and ramips/mt7621; the old sweep was 181 symbols short with 9
wrong values on ramips/mt7621 (including `GCC_VERSION` and `CC_VERSION_TEXT`
resolved against the host gcc).

## 2026-12-26: full re-sweep of all targets

Every target branch was swept again with the corrected `kconfig_sweep.py`
(device-selected seed, `make target/linux/prepare`, in-place `oldconfig`).
All 46 device targets report 0 prompts; `uml` has no devices and is the
documented exception.  The 7.3 configs were already complete, so no config
changed.

Note that a missed symbol does not fail the build loudly: the kernel runs
`syncconfig`, which on end-of-input prints "Error in reading or end of file"
and continues with the *default* of every missing symbol.  A config that is
missing `OF` or `COMMON_CLK` therefore builds a kernel with whole driver
trees switched off instead of failing.

## 2026-12-26/27: upstream alignment (20 commits from openwrt/main)

Rebased `generic` onto openwrt/main (`1e7005674e`, 20 commits) and reparented
all 47 targets.  No path overlap between the upstream commits and the generic
migration commits.  No config-6.18/config-7.3, kernel version, `include/kernel.mk`
or `config-filter` changes arrived.

Mechanical carry (via `align_engine.py --execute`):

- generic: 2 new 6.18 backports inherited (`811-v6.19-gpio-regmap...`,
  `811-v7.4-dt-bindings-net-wireless-add-flag-marvell...`).  The gpio-regmap fix
  is already in 7.3.11, so it is not copied into the 7.3 series; the dt-binding
  one is not needed for compile.
- package: uboot-tools (realtek envtools) and the mac80211 mwl mwifiex patch
  inherited by all targets.
- airoha: dts mirror (Gemtek RTD2 disable).
- mvebu: 2 new dts patches (317/318) carried to patches-7.3, plus unversioned
  dts/hotplug mirrors.
- realtek: 7 unversioned mirrors (dts/base-files/image), 7 files-7.3 copies,
  PSE patch series reconciled: upstream renamed `816-01..03` to `044-01..03`
  (already upstream in 7.3, so copied in 1/4 and deleted in 2/4 like the former
  816 copies), deleted `817-01` (moved to new `045`), added `045` to 7.3,
  re-anchored `899` (hunk headers only).  `files-7.3/.../otto_l3.c` was ported
  by 3-way merge (one conflict resolved: the 7.3 tree has no direct-/32 nexthop,
  so the upstream direct-neighbour block is not applicable); it takes the new
  gw hash table, VRF l3mdev rule, neighbour probe, and netdev notifier move.
- qualcommax: v5 CPR patch set replaces the v1 series.  Deleted 39 old 7.3
  patches (28 upstream deletions + 11 renamed/duplicate-numbered old names) into
  2/4, kept the v5 candidates, removed `0092` (already in 7.3.11), and
  re-anchored all 22 regenerated patches (including semantics of
  0125/0133/0134/0135) to zero-offset replay.
- Re-generated readme patch lists/counts for realtek, mvebu and qualcommax.

Verification: replay 0/0/0 for airoha (84), mvebu (47), realtek (59),
qualcommax (100); audit 47 branches / 0 issues; verify-carry OK; all 1/4
parents on the generic tip.

Compile tests (Linux 7.3.11, device-seeded): realtek rtl838x (29 modules),
realtek rtl930x (30), qualcommax ipq807x (73), qualcommax ipq60xx (63),
mvebu cortexa9 (37), airoha an7581 (54) all pass.  qualcommax ipq807x first
failed in `drivers/pmdomain/qcom/cpr4.c` because 7.3 changed
`devm_thermal_of_cooling_device_register()` to take a `u32 cdev_id` and use
`dev->of_node` itself: patch 0176 now passes `0` instead of the of_node
(re-generated on the 7.3 base).

## 2026-12-27: delete-then-add shape repair

`audit.py` now flags a path deleted in `(2/4)` and then re-added in `(3/4)`
(the old placement check only looked for additions in 2/4 and deletions in
3/4).  `qualcommax` had 9 such paths (`0143`-`0146`, `0173`-`0177`) from the
upstream alignment: they existed in 1/4, were deleted by the old 2/4 and
re-added with new content in 3/4.  Restored the 1/4 blobs into 2/4 so they
persist from 1/4 and 3/4 is a modification; readme regenerated.

## 2026-12-27: upstream alignment (48 commits from openwrt/main)

Generic rebased onto `30e256f721` (48 commits, no conflicts; upstream touched
no generic patches/config, so no fold work and no Kconfig sweep).  Five
targets carried: lantiq (DrayTek Vigor 2860 DTS/image; `004` re-anchored after
the `__HAVE_PORT_CELL_INFO` guard copy), mediatek (`943` updated, `740`/`978`
re-anchored), qualcommax (unversioned `qca_ppe` mirror), ipq806x (D7800 DTS),
realtek (PCS split: 6 new files, old `pcs-rtl-otto.c` deleted in 2/4, `730`/
`308` updated; 9 otto files copied; `otto_l3.c` ported manually by 3-way merge
carrying direct IPv4 /32 and CPU next-hop/route-offload logic while keeping
the 7.3 `otto_l3_83xx_ingress_blocked()` helper and `sockaddr_unsized`
adaptation).  Readme prerequisites regenerated for all affected targets.
`verify_carry` was fixed to accept copy-class patches that needed hunk-offset
re-anchoring after carry (`semantic_delta` 0).

Verification: replay 0/0/0 for realtek, lantiq, mediatek; verify-carry OK;
audit 47 branches / 0 issues.  Compile tests (Linux 7.3.11, device-seeded):
realtek rtl838x (29 modules), realtek rtl930x (30), lantiq xrx200 (45).

## 2026-12-28: upstream alignment (7 commits to 0b5893998a) and qualcommax fixes

Generic rebased onto `0b5893998a` (7 commits, no conflicts; no generic
patch/config commits). Affected targets: ath79 (QCA956x PCIe resets) and
qualcommax (QCA EDMA/PPE and kernel PSE-PD updates). Compile testing
qualcommax/ipq50xx exposed two migration gaps: the generic
`include/linux/mailbox/tmelcom-qmp.h` prerequisite was missing (restored as
`pending-7.3/830-00-mailbox-qcom-share-TME-L-QMP-client-header.patch`), and
`dwmac-ipq5018.c` still used the 6.18 3-argument `fix_mac_speed` callback
instead of the 7.3/7.4 stmmac signature. Both were fixed in 73 and 74.

Verification: replay 0/0/0 for qualcommax; audit 47 branches / 0 issues.
Compile tests (Linux 7.3.11, device-seeded): ath79 generic (62 modules),
qualcommax ipq50xx (66).

## 2026-12-28: upstream alignment (20 commits from openwrt/main)

Generic rebased onto `00b7606518` (20 commits, no conflicts; no generic
patch/config commits, no Kconfig sweep).  Affected targets: mvebu (image
`cortexa53.mk` firmware fix) and realtek (L3 routing split into
`otto_l3pie.c`/`otto_l3tbl.c` plus FDB/DSA-core notification moves and
`rtl838x_eth` TX-queue reclaim).  Mechanical copies of the new realtek files
and other aligned shadows were carried; `otto_l3.c` was ported manually by
3-way merge against the split upstream core, keeping the 7.3
`sockaddr_unsized` adaptation and dropping the now-upstream ingress helper.
Readme prerequisites regenerated; realtek replay is clean.

Verification: replay 0/0/0 for realtek; audit 47 branches / 0 issues.
Compile tests (Linux 7.3.11, device-seeded): realtek rtl838x (29 modules),
realtek rtl930x (30), mvebu cortexa53 (72).

## 2026-12-28: tooling, documentation, and payload cleanup

- `align_engine.py` and the one-command `align_upstream.py` wrapper: fetch
  retry/backoff, per-repo lock, persistent pending-failure marker with
  `--retry`, and compile-test orchestration.
- `selftest.py`, `check_tooling.py`, and `tests/test_tooling.py`: regression
  suite and cross-repo helper/docs consistency checks; fixes for `verify_carry`
  re-anchored copies, audit hunk-offset equivalence, stale accepted-manual
  entries, history owner regexes, and `compile_test --record` formats.
- `AGENTS.md` rewritten in three passes for accuracy, completeness, and
  organization; legacy-base-branch references removed from all tracked
  scripts/docs.
- Payload cleanup in the sibling 74 tree removed erroneous extra-payload
  allowances beyond `qualcommbe`; 73 had no such extras.

## 2026-12-28: upstream alignment (15 commits from openwrt/main)

Generic rebased onto `1a0bec5ae6` (15 commits, no conflicts; no generic
patch/config commits, no Kconfig sweep). Affected target: realtek.  Mechanical
copies carried the PIE/TC flower-rule rework, FDB/L3 gateway L2 wait changes,
RTL93xx RMA flood portmask and RTL839x EEE fix; package updates (linux-atm,
uqmi) arrived with the rebase.  `otto_l3.c` was ported by conflict-free 3-way
merge (upstream 72-line delta), preserving the 7.3 `sockaddr_unsized`
adaptation.  Realtek replay is clean and readme prerequisites were refreshed.

Verification: replay 0/0/0 for realtek; audit 47 branches / 0 issues.
Compile tests (Linux 7.3.11, device-seeded): realtek rtl838x (29 modules),
realtek rtl930x (30).

## 2026-12-29: upstream alignment (17 commits from openwrt/main)

Generic rebased onto `d382551e64` (17 commits, no conflicts; no generic
patch/config commits; no Kconfig sweep).  The 6.18.69-71 bumps refreshed many
target 6.18 backports; 7.3 payload changes carried: ath79 Archer-C/LED and
TL-WDR4900 DTS updates, apm821xx EMAC phylink patches, mediatek ZBT-Z8102AX V2
eMMC board/image files, realtek PCS RX calibration/L2/LAG changes, siflower
sf21 PCIe/xgmac/DTS fixes, and generic DWC Root Port MSI backports.

Review of the carry:
- bcm27xx manual `950-0048`, `950-0330`, `950-0657` kept their 7.3 context
  (upstream only refreshed 6.18 stable context); `950-0371` adopted the
  `GPIO_DEV_MAX - 1` ida range cap.
- Twelve obsolete 7.3 backports whose 6.18 counterparts were refreshed stayed
  deleted in 2/4 (1/4 copy + 2/4 delete), not restored as live patches:
  bcm27xx (8), ipq806x, mediatek, spacemit and sunxi (one each).
- Re-anchored offsets: apm821xx (713-715), ath79 900, ipq40xx 701, ipq806x
  903, mediatek 010 (deleted), octeon 000, rockchip (4), sunxi (2).

Verification: replay 0/0/0 for all 20 affected targets; audit 47 branches /
0 issues.  Compile tests (Linux 7.3.11, `--stalest --record`) passed for all
20 affected targets: airoha, apm821xx, ath79, bcm27xx, bcm53xx, econet,
ipq40xx, ipq806x, lantiq, mediatek, microchipsw, mvebu, octeon, qualcommax,
realtek, rockchip, siflower, spacemit, starfive, sunxi.

## 2026-12-29: upstream alignment (6 commits from openwrt/main)

Generic rebased onto `1eb91644f3` (6 commits; no generic patch/config carry
needed).  Realtek carried its L2/L3 unknown-unicast and IPv4 broadcast-trap
updates; `otto_l3.c` kept the 7.3 `sockaddr_unsized` adaptation.  Lantiq
carried the Vigor 2860 USB LED/VBUS DTS updates, while generic picked up the
MediaTek Gen3 PCIe PERST# backports and the vrx320_tc package RX-buffer fix.
Replay is clean and readme prerequisites regenerated.

Verification: replay 0/0/0 for realtek; audit 47 branches / 0 issues.
Compile tests (Linux 7.3.11, device-seeded): realtek rtl838x (29 modules),
realtek rtl930x (30), lantiq xrx200 (45).

## 2026-12-29: upstream alignment (1 commit from openwrt/main)

Generic rebased onto `365a1c4be6` (firewall4 package update; no target or
generic kernel changes, no compile tests needed).

## 2026-12-29: upstream alignment (16 commits from openwrt/main)

Generic rebased onto `218fac3ebf` (16 commits; no generic kernel patch/config
carry).  Qualcommax carried ipq50xx board/DTS/image updates (TP-Link
EAP650-Wall v1, I-O DATA WN-DAX5400QR, AX6000/MR7500 fixes), the
pcs-qca-uniphy XPCS mask fix, and the WAX610 UBI volume fix.  The manual
qualcommax patch `0911-arm64-cmdline-replacement.patch` adopted the upstream
exact-match fix (`strcmp(cmdline, p) == 0` instead of the f_len-prefix
comparison).  Readme prerequisites regenerated; replay is clean.

Verification: replay 0/0/0 for qualcommax; audit 47 branches / 0 issues.
Compile tests (Linux 7.3.11, device-seeded): qualcommax ipq50xx (66 modules),
qualcommax ipq807x (73).

## 2026-12-30: upstream alignment (25 commits from openwrt/main)

Generic rebased onto `4567d1d0c8` (25 commits, no conflicts; no generic
patch/config changes).  Affected target: realtek.  Mechanical carries brought
the PIE template/rule and QoS initialization rework, RTL931x L2 cache
enablement, board setup patch consolidation, and RTL839x L3/flow fixes.  The
diverged `otto_l3.c` was ported by conflict-free 3-way merge (upstream
semantic delta 37 lines across 4 commits), preserving the 7.3
`sockaddr_unsized` adaptation.  Readme prerequisites regenerated; replay is
clean.

Verification: replay 0/0/0 for realtek; audit 47 branches / 0 issues.
Compile tests (Linux 7.3.11, device-seeded): realtek rtl838x (29 modules),
rtl839x (29), rtl930x (30), rtl930x_nand (29), rtl931x (31), rtl931x_nand (30).

## 2026-12-30: upstream alignment (7 commits from openwrt/main)

Generic rebased onto `396cb9911d` (7 commits, no conflicts).  Affected targets:
mxs and realtek.  Upstream added the mxs built-in audio codec patches/config
and the DSA ageing-time backports.

Manual ports:
- mxs: carried the new `101`/`800`/`801` audio patches into `patches-7.3`,
  re-anchored `801` to zero offset, and added `# CONFIG_SND_SOC_MXS_SGTL5000
  is not set` to `config-7.3`; readme config count updated (80 new defaults).
- realtek: 3-way merged the upstream IPv4-over-IPv6-gateway trap fix (14-line
  delta) into `otto_l3.c`, preserving `sockaddr_unsized`; refreshed
  `810-add-hasivo-mcu-wdt.patch` to its 7.3 base with the upstream 2-second
  ping update.

Verification: replay 0/0/0 for mxs and realtek; audit 47 branches / 0 issues.
Compile tests (Linux 7.3.11, device-seeded): mxs generic (1 module), realtek
rtl838x (29), rtl839x (29), rtl930x (30), rtl930x_nand (29), rtl931x (31),
rtl931x_nand (30).

## 2026-12-31: upstream alignment (13 commits from openwrt/main)

Generic rebased onto `9c8efc6248` (13 commits, no conflicts).  Generic
inherited the mwifiex fixes; affected target: realtek.  Mechanical carries
brought the realtek DSA VLAN/PIE/storm-control and L3 IP-options changes.  The
diverged `realtek_multiport.c` was ported by conflict-free 3-way merge; the
7.3 ethtool-tunable implementation was preserved and the upstream RTL8214FC
change only removes the 100BASE-TX-to-fibre advertising swap for fibre mode.

Verification: replay 0/0/0 for realtek; audit 47 branches / 0 issues.
Compile tests (Linux 7.3.11, device-seeded): realtek rtl838x (29 modules),
rtl839x (29), rtl930x (30), rtl930x_nand (29), rtl931x (31), rtl931x_nand (30).

## 2026-12-31: graysky config parity

Compared `generic` with `graysky/kernel-7.3`.  The generic 7.3 patch series
(`backport-7.3`, `pending-7.3`, `hack-7.3`) was byte-identical except for our
own feed-fix hacks and `pending-7.3/830-00-mailbox-qcom-share-TME-L-QMP-client-header.patch`,
which graysky dropped from its 7.3 series but which the 7.3 qualcommax series
still needs (`0149-mailbox-tmelite-qmp-...` includes
`<linux/mailbox/tmelcom-qmp.h>`).

For parity, `config-7.3` now also answers `BOOTPARAM_WQ_STALL_PANIC`,
`SECURITY_SELINUX_AVC_HASH_BITS` and `TRACE_SYSCALL_BUF_SIZE_DEFAULT` (the
values graysky has), and `config-filter` now also filters the compiler-probed
`CC_MS_EXTENSIONS`, `CC_OPT_INLINE_MEMSET` and `RUSTC_LLVM_MAJOR_VERSION`
symbols.  The three config symbols are unreachable in our configs (their
dependencies `WQ_WATCHDOG`, `SECURITY_SELINUX` and `FTRACE_SYSCALLS` are not
enabled), so this is parity only, not a functional change.

Verification: audit 47 branches / 0 issues.  Compile tests (Linux 7.3.11,
device-seeded): mxs generic (1 module), realtek rtl839x (29 modules).

## 2026-12-31: upstream alignment (27 commits to dc90bac4ce)

Generic rebased onto `dc90bac4ce` (27 commits, no conflicts; no generic
patch/config commits).  Affected targets: ath79 (AP83 SPI driver, carried by
the engine), bmips, microchipsw and qualcommax.

- microchipsw: upstream renamed `104-...enable-QSPI.patch` to
  `0033-v7.4-arm64-dts-microchip-ev23x71a-enable-QSPI.patch` and
  `106-...add-fan-controller.patch` to
  `0034-v7.5-arm64-dts-microchip-lan969x-add-fan-controller.patch`
  (metadata/context only).  `104-...` was deleted in 2/4, `106-arm64-...` in
  3/4, and the two new names added in 3/4; `0034` and the new upstream
  `106-net-sparx5-trap-STP-BPDUs-and-LLDP-frames-to-the-CPU.patch` were
  re-anchored via `regen_patch.py` (hunk headers only).  `readme.microchipsw.md`
  regenerated (104 -> 0033/0034).
- qualcommax: upstream `f83bbf1d9b` moved `CONFIG_IPQ_CMN_PLL` to the common
  config; the root `config-7.3` now sets it and the redundant per-subtarget
  settings were dropped.  `QCOM_APM`/`REGULATOR_CPR3` do not exist in 7.3
  (CPRv4), so nothing to remove.

The `dwmac-ipq5018.c` build break was a repeat of the 2026-12-28 fix that the
mechanical `mirror` had clobbered: upstream `c52dfb983b` changed the
unversioned `target/linux/qualcommax/files/.../dwmac-ipq5018.c`, and the engine
copies unversioned files verbatim from upstream.  The durable fix keeps that
unversioned file byte-identical to `openwrt/main` (6.18 3-argument
`fix_mac_speed`) and carries the 7.3 adaptation as a versioned
`files-7.3/.../dwmac-ipq5018.c` override -- the same pattern as
`files-7.3/.../qca_ppe_scheduler.c`.  The override takes upstream's per-device
managed-clock change (`devm_clk_bulk_get_all_enabled()`) and
`.remove = stmmac_pltfr_remove`, and restores the 7.3/7.4 4-argument
`fix_mac_speed(void *priv, phy_interface_t interface, int speed, unsigned int
mode)`.  Verified by re-planning: the engine now classifies the unversioned file
as `manual` ("files-7.3 shadow overrides this unversioned file: port manually")
rather than `mirror`.

Verification: replay 0/0/0 for qualcommax and microchipsw; audit 47 branches /
0 issues.  Compile tests (Linux 7.3.11, device-seeded): microchipsw lan969x
(57 modules), qualcommax ipq807x (76), ipq60xx (63), ipq50xx (66).

## 2027-01-01: upstream alignment (9 commits to 80e89d38d9)

Generic rebased onto `80e89d38d9` (9 commits, no conflicts).  Affected target:
qualcommbe.

- qualcommbe: upstream added
  `0373-net-pcs-qcom-ipq9574-set-SGMII-MAC-mode-for-2500BASE-X.patch`, carried
  into `patches-7.3` in 3/4 (identical to upstream).
- generic-config delta: upstream dropped the explicit
  `CONFIG_ETHTOOL_NETLINK=y` from `target/linux/generic/config-6.18`; it is now
  driven by the new top-level `KERNEL_ETHTOOL_NETLINK` option (default y unless
  SMALL_FLASH).  Our `config-7.3` retains the explicit line, but the appended
  `CONFIG_KERNEL_ETHTOOL_NETLINK` setting in `.config.target` overrides it
  (checked for both `y` and `n`).  Also inherited: `KERNEL_ETHTOOL_NETLINK`
  packaging guards, dimlib/pse-pd/ethtool-full changes, mac80211 DEBUGFS
  default, dnsmasq init fix, tools/7z update.

Verification: audit 47 branches / 0 issues; verify-carry OK.  Compile test
(Linux 7.3.11, device-seeded): qualcommbe ipq95xx (71 modules).

## Upstream alignment: accepted manual items

These paths were manually ported (7.3 API adaptations rather than plain
upstream copies) and are accepted as reviewed by `align_engine.py`:

- `target/linux/qualcommax/patches-6.18/0176-pmdomain-qcom-cpr4-drop-the-open-loop-cold-margin-when-warm.patch`
  (`devm_thermal_of_cooling_device_register()` takes `u32 cdev_id` in 7.3)
- `target/linux/realtek/files-6.18/drivers/net/dsa/rtl_otto/otto_l3.c`
  (7.3 adaptation: `sockaddr_unsized`; upstream split moved PIE/table routing
  into `otto_l3pie.c`/`otto_l3tbl.c` and the ingress helper into `otto_iso.c`;
  latest re-port carries the RTL839x switch-MAC wait path, route counter, and
  IPv4-over-IPv6-gateway trap fix)
- `target/linux/realtek/files-6.18/drivers/net/phy/realtek/realtek_multiport.c`
  (7.3 ethtool tunable implementation: EDPD and downshift handled in
  `rtl8214fc_*_tunable` rather than separate `rtl821x_*_tunable` helpers)
- `target/linux/qualcommax/files-7.3/drivers/net/ethernet/stmicro/stmmac/dwmac-ipq5018.c`
  (7.3 override of the unversioned upstream driver; carries upstream's
  managed-clock change plus `.remove = stmmac_pltfr_remove`, and the 7.3/7.4
  4-argument `fix_mac_speed` prototype)
