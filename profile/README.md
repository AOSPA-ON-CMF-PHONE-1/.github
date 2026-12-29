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
| 2026-12-29 | [`hardware_dolby`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby) | [`f035db6`](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby/commit/f035db627ef3af490d11e4fc10b3816cd2214e04) | DolbyAtmos: Complete Equalizer 314 Studio and polish About UI |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`a8567c3`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/a8567c37c46dbe72fcb8477cdb34e90cf95393ef) | Tetris: Polish TetrisParts UI, icons, overlays, and sensor branding |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`ebde246`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/ebde246de119691701d3472a04428090c31c3fe7) | Tetris: Rename TetrisParts package to org.aospa.settings.tetris |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`aa09cfc`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/aa09cfc1d601fb6caa4f41ccfdf781bbcdadf75a) | Tetris: Fix PenguinOS single-tap sensor type and DT2W default |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`d1008c9`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/d1008c9432e1cabe389dade57efe83d34f465ca9) | Tetris: Upgrade TetrisParts to M3E Glass UI with tools and smart suite |
| 2026-12-29 | [`proprietary_vendor_nothing_camera`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_camera) | [`e51d20c`](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_camera/commit/e51d20ccfa986254e8fe48ac9ee074a463b43765) | camera: sepolicy: Fix Nothing Camera HAL and app denials |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`ba166b8`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/ba166b87ba701c7a9a099923f519219eb2ddfef8) | Tetris: Include OrgUpdates with TetrisParts and encode prop spaces |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`17f6189`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/17f61891446006c74157584ea07e9abc491523b1) | Tetris: Add OrgUpdates organization and ROM updates app |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`5b40fb1`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/5b40fb1e333c34f148d57871be5c9648b6b78f62) | Tetris: Fix auto-brightness, touch gestures, and haptics config |
| 2026-12-29 | [`android_device_nothing_Tetris`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris) | [`54ba9d4`](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris/commit/54ba9d4778f15f40748c08c7d136082345112462) | Tetris: vibrator: Maximize RichTap strength and add composite haptics |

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
