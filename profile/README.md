<p align="center">
  <img src="https://raw.githubusercontent.com/AOSPA-ON-CMF-PHONE-1/.github/main/assets/banner.png" alt="AOSPA on CMF Phone 1 (Tetris)" width="100%" />
</p>

# AOSPA on CMF Phone 1

Community open-source AOSPA / Penguin OS (Android 17, `calcite` / `celerity`)
port for the Nothing CMF Phone 1 (`Tetris`, MediaTek Dimensity 7300 / MT6878).

## Highlights

- **Android 17 / Penguin OS 17.1.1** base with SELinux Enforcing and MindTheGapps (`--gms`) support
- **AOSPA Recovery** built into `vendor_boot` with FocalTech touchscreen modules, MediaTek boot control (`ufs-bsg`), health HAL, and `fastbootd`
- **Pure-Rust MediaTek Power HAL + Laminar ADPF** with native `/proc/gpufreqv2` GPU floor voting and MT6878 cluster/DVFSRC/GED tuning
- **Dolby Atmos** with integrated system Volume control tab in the bottom navigation pill
- **Left-side volume panel** default matching CMF Phone 1's physical button placement
- **Automated changelogs** tracked across every organization repository at [AOSPA-ON-CMF-PHONE-1/changelogs](https://github.com/AOSPA-ON-CMF-PHONE-1/changelogs)

## Latest Changes

<!-- CHANGELOG_BOT:START -->
| Date | Repository | Commit | Change |
| :--- | :--- | :--- | :--- |
| 2026-12-29 | [`.github`](https://github.com/AOSPA-ON-CMF-PHONE-1/.github) | [`a9b924e`](https://github.com/AOSPA-ON-CMF-PHONE-1/.github/commit/a9b924ef99c92c7b8f55f68d202a3899f1622339) | profile: Wire organization home page Latest Changes to changelogs bot |
| 2026-12-29 | [`.github`](https://github.com/AOSPA-ON-CMF-PHONE-1/.github) | [`888d8bd`](https://github.com/AOSPA-ON-CMF-PHONE-1/.github/commit/888d8bd31e6f8441ad621109816d1e32dab3cc2e) | profile: Update org README with latest Android 17 port highlights and changelogs repo |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`63bc791`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/63bc791b9a48011f2f2e899ca3283ce35c65f1b7) | manifest: Replace private vendor/gms with MindTheGapps and update docs |
| 2026-12-29 | [`hardware_dolby`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby) | [`c364d0a`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby/commit/c364d0a0e48bfbd28c7037c0c4c7a53c5ec44354) | dolby: Replace LineageOS copyright headers with Paranoid Android 2026 |
| 2026-12-29 | [`hardware_dolby`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby) | [`e2f676a`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby/commit/e2f676a69f10726663627afed7a5588344eaec27) | DolbyAtmos: Add Volume control tab to bottom pill with all-system-volumes page |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`7cda265`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/7cda265294ec08104c01e600d0d1dbe30e1ea4f6) | Tetris: Replace LineageOS copyright headers with Paranoid Android 2026 and add README Copyright |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`0417b3e`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/0417b3ea3666da2a906c934945f122a1133807cb) | Tetris: Eliminate QS blur lag via EXPENSIVE_RENDERING CPU floor, Kawase blur, and Laminar tuning |
| 2026-12-29 | [`android_hardware_mediatek`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek) | [`f442bc0`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek/commit/f442bc02d116f76dc4ab7c76896c7138abfa9992) | mediatek: Replace LineageOS copyright headers with Paranoid Android 2026 |
| 2026-12-29 | [`android_hardware_mediatek`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek) | [`6ba639d`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek/commit/6ba639d5852598a6aef94acc21e08d990313b2c2) | wlan: Provide vendor wpa_supplicant.conf prebuilt_etc for MediaTek |
| 2026-12-29 | [`android_hardware_mediatek`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek) | [`451d667`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek/commit/451d667134b259f922f9ad325286637dee1ac853) | power: laminar: Vote GPU floor immediately on EXPENSIVE_RENDERING |

*Auto-updated by [`AOSPA-ON-CMF-PHONE-1/changelogs`](https://github.com/AOSPA-ON-CMF-PHONE-1/changelogs) bot · [Full Changelog](https://github.com/AOSPA-ON-CMF-PHONE-1/changelogs/blob/main/CHANGELOG.md) · [Latest Batch](https://github.com/AOSPA-ON-CMF-PHONE-1/changelogs/blob/main/changelogs/latest.md)*
<!-- CHANGELOG_BOT:END -->

## Build

```bash
mkdir aospa-tetris && cd aospa-tetris
curl -fsSL https://raw.githubusercontent.com/AOSPA-ON-CMF-PHONE-1/android_manifest/calcite/setup-tetris.sh | bash
./rom-build.sh Tetris --gms -j$(nproc)
```

## Repositories

- [Changelogs (Automated Bot)](https://github.com/AOSPA-ON-CMF-PHONE-1/changelogs)
- [Build manifest](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest)
- [Device tree](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris)
- [Prebuilt kernel](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris-kernel)
- [Kernel device modules](https://github.com/AOSPA-ON-CMF-PHONE-1/android_kernel_device_modules_6.1_nothing_mt6878)
- [Vendor files](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris)
- [MediaTek hardware](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek)
- [MediaTek policy](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_mediatek_sepolicy_vndr)
- [AOSPA vendor](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa)
- [Lineage compatibility](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_lineage_compat)
- [Dolby Atmos](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby)
- [Build system (Soong)](https://github.com/AOSPA-ON-CMF-PHONE-1/build_soong)
- [Tinycompress](https://github.com/AOSPA-ON-CMF-PHONE-1/android_external_tinycompress)
- [Recovery](https://github.com/AOSPA-ON-CMF-PHONE-1/bootable_recovery)
- [WPA supplicant](https://github.com/AOSPA-ON-CMF-PHONE-1/external_wpa_supplicant_8)

The ROM uses the prebuilt kernel and matching modules from
[android_device_nothing_Tetris-kernel](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris-kernel).
The manifest also syncs the Linux 6.1 kernel source and MT6878 device-module
trees for kernel rebuilds. Proprietary vendor files must be redistributed only
where legally permitted.

## License & credits

This open-source project is maintained by **Anshuman Ahirwar**
([@anshumanahirwar](https://github.com/anshumanahirwar)) and is based on the
work of [AOSPA / Paranoid Android](https://github.com/AOSPA),
[Project-PenguinOS](https://github.com/Project-PenguinOS), and
[LineageOS](https://github.com/LineageOS), along with AOSP and community
contributors. Thanks to **Lucy** and **Sreelekshman** for the base device tree,
and to **Roronoa ZORO** for help with the port. See
[LICENSE.md](https://github.com/AOSPA-ON-CMF-PHONE-1/.github/blob/main/LICENSE.md)
for details.

## Copyright

```
Copyright (C) 2026 Paranoid Android

SPDX-License-Identifier: Apache-2.0
```
