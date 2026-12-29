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
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`6fd06e7`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/6fd06e78692a9784667714b30ce04426dfe743c5) | Tetris: sensors: Add self-contained sensors.mtk.subhal 1.0->2.0 multihal bridge |
| 2026-12-29 | [`android_vendor_aospa`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa) | [`93f15c6`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa/commit/93f15c63ef69d18b9d23cf12e1cdfcca6574ea97) | Tetris : add Nothing Camera |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`bcfa05c`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/bcfa05c83b151ce8ffa0ca4cf56de5e4a3b6b4d7) | manifest: Add standalone vendor/nothing/camera (Nothing Camera) |
| 2026-12-29 | [`android_device_mediatek_sepolicy_vndr`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_mediatek_sepolicy_vndr) | [`a26802b`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_mediatek_sepolicy_vndr/commit/a26802b7eee2c2ef405b5f948221c9bbb4089008) | sepolicy_vndr: Label IISPModule/internal/1 as mtk_hal_isphal_service for Enforcing priv_app access |
| 2026-12-29 | [`proprietary_vendor_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris) | [`7ef02a2`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris/commit/7ef02a23bf600ad437f718e088b47f05f8b027e0) | Tetris: Update libntcamselector.so with AI moon vendor tag support |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`23dec03`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/23dec03f525627becdef597ca7a007dbee82ca17) | Tetris: Integrate standalone vendor/nothing/camera and unset forced video EIS |
| 2026-12-29 | [`proprietary_vendor_nothing_camera`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_camera) | [`0d32297`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_camera/commit/0d32297b1b39f096c24b790b70f273c8f6a78429) | camera: Import deduplicated Nothing Camera (NtCam v1.23) as standalone vendor/nothing/camera |
| 2026-12-29 | [`OTA`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA) | [`55ff04a`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA/commit/55ff04adbcb56e894a4e2aed96abafb7f720c776) | ota: Remove compiled __pycache__ artifacts and add .gitignore |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`ce33cc3`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/ce33cc33916ceb8cc54ebaf0d87a3eef980de2cc) | manifest: Default Tetris.xml to clean upstream AOSPA vendor (aospa-calcite) and add OTA docs |
| 2026-12-29 | [`OTA`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA) | [`6782776`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA/commit/6782776e6b18e32489a0c615bdccb5838e681e16) | ota: Add ParanoidHub feed (aospa/Tetris.json) and dual-ROM publish_ota.sh support |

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
