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
| 2026-12-29 | [`android_vendor_aospa`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa) | [`b8090ed`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa/commit/b8090eda4d78a61e689963e0c9e36cfe77e88ba5) | aospa-target: Avoid Dialer/GoogleDialer mutual override deadlock while keeping PrebuiltBugle |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`901367d`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/901367d79e7334f7f2ff51c57b4494b162f83498) | Tetris: sepolicy: Label vendor.display.disable_rounded_corner as vendor_display_notch_prop |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`8ccc42c`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/8ccc42c4a3a71e4d4e38df31ae795b83c735e470) | Tetris: init: Pre-create /data/vendor/wifi/hostapd ctrl and sockets dirs |
| 2026-12-29 | [`android_hardware_mediatek`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek) | [`4121373`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek/commit/4121373f0c9af71e457e6bc355a75e22f7d389d2) | usb: gadget: Create mtk_rndis.gs4 after vendor_dlkm modules load and fix os_desc/ncm.gs9 perms |
| 2026-12-29 | [`external_wpa_supplicant_8`](https://github.com/AOSPA-ON-CMF-PHONE-1/external_wpa_supplicant_8) | [`586425b`](https://github.com/AOSPA-ON-CMF-PHONE-1/external_wpa_supplicant_8/commit/586425b002976b4a63640badf8e90a6ba6b75052) | hostapd: ctrl_iface: Avoid mkdir/rmdir on existing init-managed ctrl_iface dir |
| 2026-12-29 | [`external_wpa_supplicant_8`](https://github.com/AOSPA-ON-CMF-PHONE-1/external_wpa_supplicant_8) | [`fbf8b60`](https://github.com/AOSPA-ON-CMF-PHONE-1/external_wpa_supplicant_8/commit/fbf8b60b7d7840f8ee525ab748b9de1d2fc8d42f) | hostapd: acs: Fix NULL current_mode dereference in BSS-based ACS under hw_mode=any |
| 2026-12-29 | [`android_hardware_mediatek`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek) | [`1caeda6`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek/commit/1caeda60a04b3215a4f24e8b92e2251bbaf3ae1f) | power: laminar: Drop EXPENSIVE_RENDERING mutex guard before gpu::vote |
| 2026-12-29 | [`android_vendor_aospa`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa) | [`8527310`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa/commit/8527310ef5e7b006762d53eb4e4a040029c1c973) | aospa-target: Switch GMS to PixelOS proprietary_vendor_pixel_gms-17 and exclude prebuilt/pixel |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`1639df0`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/1639df0346ab0b29d59f3e0c8af297751f5d439b) | Tetris: Remove LineageOS leftovers and migrate overlays into Nothing*ResTarget |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`c19df46`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/c19df4695dd1421d67d20bcb83eace29333f6491) | Tetris: Implement native HAL PickupSensor via /dev/hf_manager and drop NothingDoze |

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
