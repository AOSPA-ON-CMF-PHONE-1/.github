# AOSPA on CMF Phone 1

Community open-source AOSPA (Paranoid Android) port for the CMF Phone 1
(`Tetris`, MT6878), built on top of LineageOS and AOSP work.

## Build

```bash
mkdir aospa-tetris && cd aospa-tetris
curl -fsSL https://raw.githubusercontent.com/AOSPA-ON-CMF-PHONE-1/android_manifest/calcite/setup-tetris.sh | bash
./rom-build.sh Tetris --gms -j$(nproc)
```

## Repositories

- [Build manifest](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest)
- [Device tree](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris)
- [Prebuilt kernel](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris-kernel)
- [Kernel device modules](https://github.com/AOSPA-ON-CMF-PHONE-1/android_kernel_device_modules_6.1_nothing_mt6878)
- [Vendor files](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris)
- [MediaTek hardware](https://github.com/AOSPA-ON-CMF-PHONE-1/android_hardware_mediatek)
- [MediaTek policy](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_mediatek_sepolicy_vndr)
- [AOSPA vendor](https://github.com/AOSPA-ON-CMF-PHONE-1/android_vendor_aospa)
- [Lineage compatibility](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_lineage_compat)
- [Dolby](https://github.com/AOSPA-ON-CMF-PHONE-1/hardware_dolby)
- [Build system (Soong)](https://github.com/AOSPA-ON-CMF-PHONE-1/build_soong)
- [Tinycompress](https://github.com/AOSPA-ON-CMF-PHONE-1/android_external_tinycompress)
- [Recovery](https://github.com/AOSPA-ON-CMF-PHONE-1/bootable_recovery)
- [WPA supplicant](https://github.com/AOSPA-ON-CMF-PHONE-1/external_wpa_supplicant_8)

The ROM uses the prebuilt kernel and matching modules from
[android_device_nothing_Tetris-kernel](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris-kernel).
The manifest also syncs the Linux 6.1 kernel source and MT6878 device-module
trees for kernel rebuilds. The build is not yet hardware-tested. Proprietary
vendor files must be redistributed only where legally permitted.

## License & credits

This open-source project is maintained by **Anshuman Ahirwar**
([@anshumanahirwar](https://github.com/anshumanahirwar)) and is based on the
work of [AOSPA / Paranoid Android](https://github.com/AOSPA) and
[LineageOS](https://github.com/LineageOS), along with AOSP and community
contributors. Thanks to **Lucy** and **Sreelekshman** for the base device tree,
and to **Roronoa ZORO** for help with the port. See
[LICENSE.md](https://github.com/AOSPA-ON-CMF-PHONE-1/.github/blob/main/LICENSE.md)
for details.
