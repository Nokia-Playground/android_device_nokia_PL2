# Device Tree for Nokia 6.1 (PL2)

The Nokia 6.1 (codenamed _"plate2"_ , TLA _"PL2"_) is a mid-range smartphone from Nokia.
It was released in April 2018.

| Basic                   | Spec Sheet                                                                                                                     |
| -----------------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| CPU                     | Octa-core 2.2 GHz Cortex-A53                                                                                                   |
| Chipset                 | Qualcomm SDM630 Snapdragon 660                                                                                                 |
| GPU                     | Adreno 508                                                                                                                     |
| Memory                  | 3/4 GB RAM                                                                                                                     |
| Shipped Android Version | 8.1                                                                                                                            |
| Storage                 | 32/64 GB                                                                                                                       |
| Battery                 | Non-removable Li-Po 3000 mAh battery                                                                                           |
| Display                 | 1080 x 1920 pixels, 16:9 ratio (~403 ppi density)                                                                              |
| Camera (Back)           | 16 MP, f/2.0, 27mm (wide), 1.0µm, PDAF, Zeiss optics, dual-LED dual-tone flash, panorama, HDR, 2160p@30fps, 1080p@30fps        |
| Camera (Front)          | 8 MP, f/2.0, 1/4", 1.12µm, 1080p@30fps                                                                                         |

![Nokia 6.1](https://cdn2.gsmarena.com/vv/pics/nokia/nokia-6-2018-1.jpg)

## Building LineageOS 17.1 (LineageOS-Revived)

This branch is configured to build **LineageOS-Revived 17.1 (Android 10)** with the custom `Nokia-Playground/android_frameworks_base` override.

### What `pl2.xml` Includes

- `device/nokia/PL2` — `Nokia-Playground/android_device_nokia_PL2` (`lineage-17.1`)
- `device/nokia/sdm660-common` — `Nokia-Playground/android_device_nokia_sdm660-common` (`lineage-17.1`)
- `kernel/nokia/sdm660` — `Nokia-Playground/android_kernel_nokia_sdm660` (`lineage-17.1`)
- `vendor/nokia` — `Nokia-Playground/proprietary_vendor_nokia_10` (`lineage-17.1`)
- `frameworks/base` — replaces `LineageOS-Revived/android_frameworks_base` with `Nokia-Playground/android_frameworks_base` (`lineage-17.1`)

(`device/qcom/sepolicy-legacy-um` is already pulled in by `LineageOS-Revived/android`'s `snippets/lineage.xml`.)

### Build Commands

Assumes an Android 10-supported build environment (Python 2.7 for `python`, `libncurses5`/`libtinfo5`, and `kmod`).

```bash
mkdir -p los17_pl2 && cd los17_pl2

repo init -u https://github.com/LineageOS-Revived/android.git -b lineage-17.1 --git-lfs --depth=1

mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/Nokia-Playground/android_device_nokia_PL2/lineage-17.1/pl2.xml -o .repo/local_manifests/pl2.xml

# Cap -j (e.g. -j16) on high-core-count servers to avoid GitHub throttling
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j16

# Ensure TAS2557 SmartAmp DSP firmware is present in vendor
FIRMWARE_TARGET="vendor/nokia/sdm660-common/proprietary/vendor/firmware/TAS2557MSSMono.bin"
if [ ! -f "$FIRMWARE_TARGET" ] && [ -f "device/nokia/PL2/TAS2557MSSMono.bin" ]; then
    mkdir -p "$(dirname "$FIRMWARE_TARGET")"
    cp device/nokia/PL2/TAS2557MSSMono.bin "$FIRMWARE_TARGET"
fi

# Build environment flags
export ALLOW_MISSING_DEPENDENCIES=true
export SOONG_ALLOW_MISSING_DEPENDENCIES=true
export WITHOUT_CHECK_API=true
export SKIP_ABI_CHECKS=true
export SELINUX_IGNORE_NEVERALLOWS=true

source build/envsetup.sh
lunch lineage_PL2-userdebug
mka bacon -j$(nproc --all)
```

> **Note:** On hosts missing legacy ncurses 5 or `depmod`, install `libncurses5`, `libtinfo5`, and `kmod` before building. Output zip will be in `out/target/product/PL2/`.

**Copyright 2019 - The LineageOS Project**
