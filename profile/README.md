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
| 2026-12-29 | [`android_hardware_mediatek`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek) | [`1caeda6`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek/commit/1caeda60a04b3215a4f24e8b92e2251bbaf3ae1f) | power: laminar: Drop EXPENSIVE_RENDERING mutex guard before gpu::vote |
| 2026-12-29 | [`android_vendor_aospa`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa) | [`8527310`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa/commit/8527310ef5e7b006762d53eb4e4a040029c1c973) | aospa-target: Switch GMS to PixelOS proprietary_vendor_pixel_gms-17 and exclude prebuilt/pixel |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`1639df0`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/1639df0346ab0b29d59f3e0c8af297751f5d439b) | Tetris: Remove LineageOS leftovers and migrate overlays into Nothing*ResTarget |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`c19df46`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/c19df4695dd1421d67d20bcb83eace29333f6491) | Tetris: Implement native HAL PickupSensor via /dev/hf_manager and drop NothingDoze |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`ac8c593`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/ac8c5936603688d8afd9af5aad3b47ad26e954d2) | Tetris: Guard reserved ext4 partition sizes with TARGET_DISABLES_GMS |
| 2026-12-29 | [`hardware_dolby`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby) | [`acc3124`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby/commit/acc3124d2cc5d3d9bcb01fa7df41e8e08d2f523f) | DolbyAtmos: Add Equalizer314 Studio DSP, expanded Volume tab, UI customization, and Maintainer page |
| 2026-12-29 | [`hardware_dolby`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby) | [`1457dfc`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby/commit/1457dfccce90ef67b5bff9d0814b468d074be853) | DolbyAtmos: Fix privapp-permissions package name to co.aospa.dolby |
| 2026-12-29 | [`.github`](https://github.com/AOSPA-ON-CMF-PHONE-1/.github) | [`2935302`](https://github.com/AOSPA-ON-CMF-PHONE-1/.github/commit/29353023415d160ce8710b97e5dc50e21a8f5b91) | profile: Update GMS reference from MindTheGapps to PixelOS GMS |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`731293d`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/731293dc0d1ad9efc0099bb541098fb21745b2fd) | manifest: Switch GMS from MindTheGapps to PixelOS proprietary_vendor_pixel_gms-17 |
| 2026-12-29 | [`.github`](https://github.com/AOSPA-ON-CMF-PHONE-1/.github) | [`71980bc`](https://github.com/AOSPA-ON-CMF-PHONE-1/.github/commit/71980bc9d43bbc653afb182ddada3f0997bc0960) | ci: Auto-trigger org home page sync every 30m and on profile updates |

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
