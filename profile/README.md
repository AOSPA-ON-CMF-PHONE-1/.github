# AOSPA on CMF Phone 1

Community PenguinOS/AOSPA port for the CMF Phone 1 (`Tetris`, MT6878).

## Build

```bash
mkdir aospa-tetris && cd aospa-tetris
curl -fsSL https://raw.githubusercontent.com/AOSPA-ON-CMF-PHONE-1/android_manifest/celerity/setup-tetris.sh | bash
./rom-build.sh Tetris --gms -j$(nproc)
```

## Repositories

- [Build manifest](https://github.com/AOSPA-ON-CMF-PHONE-1/android_manifest)
- [Device tree](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris)
- [Prebuilt kernel](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_nothing_Tetris-kernel)
- [Vendor files](https://github.com/AOSPA-ON-CMF-PHONE-1/proprietary_vendor_nothing_Tetris)
- [MediaTek policy](https://github.com/AOSPA-ON-CMF-PHONE-1/android_device_mediatek_sepolicy_vndr)

The build uses a prebuilt kernel and is not yet hardware-tested. Proprietary
vendor files must be redistributed only where legally permitted.
