# Device Tree for Nokia 6.1 (PL2)

The Nokia 6.1 (codenamed _"plate2"_ , TLA _"PL2"_) is a mid-range smartphone from Nokia.
It was released in April 2018.

| Basic                   | Spec Sheet                                                                                                                     |
| -----------------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| CPU                     | Octa-core 2.2 GHz Cortex-A53                                                                                                   |
| Chipset                 | Qualcomm SDM630 Snapdragon 630                                                                                                 |
| GPU                     | Adreno 508                                                                                                                     |
| Memory                  | 3/4 GB RAM                                                                                                                     |
| Shipped Android Version | 8.1                                                                                                                            |
| Storage                 | 32/64 GB                                                                                                                       |
| Battery                 | Non-removable Li-Po 3000 mAh battery                                                                                           |
| Display                 | 1080 x 1920 pixels, 16:9 ratio (~403 ppi density)                                                                              |
| Camera (Back)           | 16 MP, f/2.0, 27mm (wide), 1.0µm, PDAF, Zeiss optics, dual-LED dual-tone flash, panorama, HDR, 2160p@30fps, 1080p@30fps        |
| Camera (Front)          | 8 MP, f/2.0, 1/4", 1.12µm, 1080p@30fps                                                                                         |

![Nokia 6.1](https://cdn2.gsmarena.com/vv/pics/nokia/nokia-6-2018-1.jpg)

## Building ArrowOS-HK 13.1 (ext, Linux 4.19)

This branch (`arrow-13.1-419`) builds natively against the Linux 4.19 kernel
(`Nokia-Playground/android_kernel_nokia_sdm660_419`, branch `Arrow-419`) and
`android_device_nokia_sdm660-common` branch `arrow-13.1-419`.

> **Note:** SELinux is temporarily set to `androidboot.selinux=permissive` on
> the kernel cmdline in `sdm660-common` while remaining 4.19 denials are ported.

```bash
# 1. Create and enter a fresh working folder
mkdir -p arrow_hk_ext_pl2_419 && cd arrow_hk_ext_pl2_419

# 2. Initialize ArrowOS-HK (arrow-13.1_ext)
repo init -u https://github.com/ArrowOS-HK/android_manifest.git -b arrow-13.1_ext --git-lfs --depth=1

# 3. Add the PL2 4.19 local manifest
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/Nokia-Playground/android_device_nokia_PL2/arrow-13.1-419/pl2.xml -o .repo/local_manifests/pl2.xml

# 4. Sync the source tree
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc --all)

# 5. Set up build environment
source build/envsetup.sh

# Optional: include GApps (omit for vanilla build)
export ARROW_GAPPS=true

# 6. Select target and build
lunch arrow_PL2-userdebug
m bacon -k 0 -j$(nproc --all)
```

### Switching an existing 4.4 tree to 4.19

If you already synced the 4.4 `arrow-13.1` build tree, replace `pl2.xml`,
force-sync only the changed repos, and drop stale 4.4 kernel outputs:

```bash
curl -fsSL https://raw.githubusercontent.com/Nokia-Playground/android_device_nokia_PL2/arrow-13.1-419/pl2.xml -o .repo/local_manifests/pl2.xml
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc --all) \
  device/nokia/PL2 device/nokia/sdm660-common kernel/nokia/sdm660
rm -rf out/target/product/PL2/obj/KERNEL_OBJ \
       out/target/product/PL2/boot.img \
       out/target/product/PL2/vendor.img
```

**Copyright 2019 - The LineageOS Project**
