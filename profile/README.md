<p align="center">
  <img src="https://raw.githubusercontent.com/AOSPA-ON-CMF-PHONE-1/.github/main/assets/banner.png" alt="AOSPA on CMF Phone 1 (Tetris)" width="100%" />
</p>

# AOSPA on CMF Phone 1

Community open-source AOSPA / Penguin OS (Android 17, `calcite` / `celerity`)
port for the Nothing CMF Phone 1 (`Tetris`, MediaTek Dimensity 7300 / MT6878).

## Highlights

- **Android 17 / Penguin OS 17.1.1** base with SELinux Enforcing and PixelOS GMS (`--gms`, `vendor/pixel/gms`) support
- **AOSPA Recovery** built into `vendor_boot` with FocalTech touchscreen modules, MediaTek boot control (`ufs-bsg`), health HAL, and `fastbootd`
- **Pure-Rust MediaTek Power HAL + Laminar ADPF** with native `/proc/gpufreqv2` GPU floor voting and MT6878 cluster/DVFSRC/GED tuning
- **Dolby Atmos** with integrated system Volume control tab in the bottom navigation pill
- **Left-side volume panel** default matching CMF Phone 1's physical button placement
- **Automated changelogs** tracked across every organization repository at [AOSPA-ON-CMF-PHONE-1/changelogs](https://github.com/AOSPA-ON-CMF-PHONE-1/changelogs)

## Latest Changes

<!-- CHANGELOG_BOT:START -->
| Date | Repository | Commit | Change |
| :--- | :--- | :--- | :--- |
| 2026-12-29 | [`OTA`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA) | [`55ff04a`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA/commit/55ff04adbcb56e894a4e2aed96abafb7f720c776) | ota: Remove compiled __pycache__ artifacts and add .gitignore |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`ce33cc3`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/ce33cc33916ceb8cc54ebaf0d87a3eef980de2cc) | manifest: Default Tetris.xml to clean upstream AOSPA vendor (aospa-calcite) and add OTA docs |
| 2026-12-29 | [`OTA`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA) | [`6782776`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA/commit/6782776e6b18e32489a0c615bdccb5838e681e16) | ota: Add ParanoidHub feed (aospa/Tetris.json) and dual-ROM publish_ota.sh support |
| 2026-12-29 | [`OTA`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA) | [`1fd90da`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA/commit/1fd90da57cd067464b9df2cf2f72aff4ac8f50b9) | ota: Initialize Tetris OTA feed, whatsnew metadata, and publish_ota tooling |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`75dea0e`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/75dea0e39eb37ae1f128f3947901e695eb377bfd) | manifest: Scope local manifest explicitly to CLO / AOSPA-based ROMs |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`acf45f1`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/acf45f179730028992f61e5cd18f6548be4498c6) | manifest: Make Tetris.xml ROM-agnostic and split AOSPA/PenguinOS overrides into Tetris-aospa.xml |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`3350c67`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/3350c674798dc008905fadb30a6fdc334702fc1a) | manifest: Switch signing keys to vendor/aospa-priv/keys and document user release-key builds |
| 2026-12-29 | [`android_vendor_aospa`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa) | [`b8090ed`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa/commit/b8090eda4d78a61e689963e0c9e36cfe77e88ba5) | aospa-target: Avoid Dialer/GoogleDialer mutual override deadlock while keeping PrebuiltBugle |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`901367d`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/901367d79e7334f7f2ff51c57b4494b162f83498) | Tetris: sepolicy: Label vendor.display.disable_rounded_corner as vendor_display_notch_prop |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`8ccc42c`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/8ccc42c4a3a71e4d4e38df31ae795b83c735e470) | Tetris: init: Pre-create /data/vendor/wifi/hostapd ctrl and sockets dirs |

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
