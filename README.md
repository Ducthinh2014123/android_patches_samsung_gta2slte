# android_patches_samsung_gta2slte

> **Notice:** Thank you for your support! **Android 11 (LineageOS 18.1)** is officially no longer supported. Please switch to the latest **LineageOS 24.0** releases for ongoing support. Thank you!
>
> **Thông báo:** Cảm ơn các bạn đã đồng hành cùng mình! **Android 11** chính thức không còn được hỗ trợ nữa nhé, các bạn có thể chuyển sang **LineageOS 24.0** bản mới nhất để được support nhé. Cảm ơn các bạn!

Source patches, helper scripts, and manifest notes for **LineageOS 24.0 (`android-17.0.0_r1`)** on **Samsung Galaxy Tab A 8.0 2017 LTE (`SM-T385`, `gta2slte`, `msm8917`)** running **Linux 4.19.325**.

## Repositories (`lineage-24.0`)

- **Device tree:** `https://github.com/Ducthinh2014123/android_device_samsung_gta2slte` (`device/samsung/gta2slte`)
- **Vendor blobs:** `https://github.com/Ducthinh2014123/proprietary_vendor_samsung_gta2slte` (`vendor/samsung/gta2slte`)
- **Kernel (4.19):** `https://github.com/Ducthinh2014123/android_kernel_samsung_msm8937_` (`kernel/samsung/msm8937`)
- **Patches:** `https://github.com/Ducthinh2014123/android_patches_samsung_gta2slte`

## Included Patches (`patches/`)

| Patch | Target Project | Purpose |
| --- | --- | --- |
| `bootable_recovery.patch` | `bootable/recovery` | Updater `Android.mk` compatibility adjustments for legacy recovery/OTA packaging. |
| `frameworks_av.patch` | `frameworks/av` | `libaudiohal` HIDL `DevicesFactoryHalHidl` support for legacy primary/QTI audio HALs. |
| `hardware_interfaces.patch` | `hardware/interfaces` | `audio/core` HIDL `DevicesFactory` compatibility for legacy audio HALs. |
| `hardware_qcom_bt.patch` | `hardware/qcom/bt` | `msm8909/libbt-vendor` Bluetooth initialization fix in `bt_vendor_qcom.c`. |
| `hardware_ril.patch` | `hardware/ril` | Disable conflicting `reference-ril/Android.mk` module when using Samsung/QTI RIL. |
| `packages_apps_Settings.patch` | `packages/apps/Settings` | Guard `ConnectedDeviceDashboardFragment` against ANR when `config_nearby_devices_slice_uri` points to a missing or non-privileged slice provider. |

## Scripts (`scripts/`)

- `scripts/apply_patches.sh` — Legacy helper for alpha2 patch sets.
- `scripts/patch_binder_abi.py` — Binder/ABI compatibility helper script.

## Applying Patches Manually

From the root of your LineageOS 24.0 source tree:

```bash
git -C bootable/recovery apply /path/to/patches/bootable_recovery.patch
git -C frameworks/av apply /path/to/patches/frameworks_av.patch
git -C hardware/interfaces apply /path/to/patches/hardware_interfaces.patch
git -C hardware/qcom/bt apply /path/to/patches/hardware_qcom_bt.patch
git -C hardware/ril apply /path/to/patches/hardware_ril.patch
git -C packages/apps/Settings apply /path/to/patches/packages_apps_Settings.patch
```

## Build Target

```bash
source build/envsetup.sh
breakfast gta2slte
mka bacon
```
