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
| 2026-12-29 | [`proprietary_vendor_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris) | [`51e266f`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris/commit/51e266fabedd5133fbacc721b4a866b840c830a0) | Tetris: Expose camera ANC and ISPHAL libs in public.libraries.txt |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`d4577f2`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/d4577f288f5d6495915976c80fa3e2460415e29b) | Tetris: Switch system, product, and system_ext to EROFS |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`d598781`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/d59878146746b1c3aed618400662fceede458e18) | Tetris: sensors: Add legacy 1.0 sensors multihal wrapper |
| 2026-12-29 | [`android_vendor_aospa`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa) | [`5fb997f`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa/commit/5fb997f6d5c127a323a0e4bece0f3b331af42a92) | Tetris: Add Nothing Camera |
| 2026-12-29 | [`android_manifest`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest) | [`d3f46fd`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest/commit/d3f46fdd0d49d89a41d97339714fc39c11e49671) | manifest: Add vendor/nothing/camera |
| 2026-12-29 | [`android_device_mediatek_sepolicy_vndr`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_mediatek_sepolicy_vndr) | [`db5757a`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_mediatek_sepolicy_vndr/commit/db5757a84bbbbb35374dbf224a0f27c182931319) | sepolicy: Label IISPModule as mtk_hal_isphal_service |
| 2026-12-29 | [`proprietary_vendor_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris) | [`54d5766`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris/commit/54d5766c517079173219e7f4f0e70927a0cca006) | Tetris: Update libntcamselector.so for moon tag |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`e0e0734`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/e0e0734c1f2df1a29f8c3c590a414cdfa4b2400f) | Tetris: Integrate standalone Nothing Camera and unset video EIS |
| 2026-12-29 | [`proprietary_vendor_nothing_camera`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_camera) | [`3d53f4c`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_camera/commit/3d53f4c2fc0ab4a1e63a2f7422edc23bde09654a) | camera: Import Nothing Camera (v1.23) |
| 2026-12-29 | [`OTA`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA) | [`6ec3d41`](https://github.com/AOSPA-ON-CMF-PHONE-1/OTA/commit/6ec3d415dda78e367303714c795eb3550fca274f) | ota: Remove __pycache__ and add .gitignore |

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
