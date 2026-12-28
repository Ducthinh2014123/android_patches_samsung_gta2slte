# android_patches_samsung_gta2slte

> **Notice:** Thank you for your support! **Android 11 (LineageOS 18.1)** is officially no longer supported. Please switch to the latest **LineageOS 24.0** releases for ongoing support. Thank you!
>
> **Thông báo:** Cảm ơn các bạn đã đồng hành cùng mình! **Android 11** chính thức không còn được hỗ trợ nữa nhé, các bạn có thể chuyển sang **LineageOS 24.0** bản mới nhất để được support nhé. Cảm ơn các bạn!

Source patches, helper scripts, and manifest notes for **LineageOS 24.0 (`android-17.0.0_r1`)** on **Samsung Galaxy Tab A 8.0 2017 LTE (`SM-T385`, `gta2slte`, `msm8917`)** running **Linux 4.19.325**.

> **Community & Testing:** Join the [gta2slte / msm8937 Telegram Group](https://t.me/gta2slte_community) for ROM builds, patches, bug reports, and logs.

## Repositories (`lineage-24.0`)

- **Device tree:** `https://github.com/Ducthinh2014123/android_device_samsung_gta2slte` (`device/samsung/gta2slte`)
- **Vendor blobs:** `https://github.com/Ducthinh2014123/proprietary_vendor_samsung_gta2slte` (`vendor/samsung/gta2slte`)
- **Kernel (4.19):** `https://github.com/Ducthinh2014123/android_kernel_samsung_msm8937_` (`kernel/samsung/msm8937`)
- **Patches:** `https://github.com/Ducthinh2014123/android_patches_samsung_gta2slte`

> **Also Available — Ubuntu 24.04 (Desktop & Server) for SM-T385 (`gta2slte`):**
> > Want to run mainline Linux (**`7.1.3-msm89x7+`**) standalone or alongside **LineageOS 24.0** (**Dual-Boot / Triple-Boot** on microSD or eMMC)? Check out our
> > Ubuntu 24.04 repositories:
> > - **Kernel & DTS:** [`ubuntu_kernel_samsung_msm8937`](https://github.com/Ducthinh2014123/ubuntu_kernel_samsung_msm8937) (`ubuntu-24.04` /
> >   `ubuntu-24.04-server`)
> > - **Device configs & multi-boot scripts:** [`ubuntu_device_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_device_samsung_gta2slte)
> >   (`ubuntu-24.04` / `ubuntu-24.04-server`)
> > - **Patches, Releases & full install guide:** [`ubuntu_patches_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_patches_samsung_gta2slte)
> >   (`ubuntu-24.04` / `ubuntu-24.04-server`)
> > - **Firmware extractor & switcher APKs:** [`ubuntu_vendor_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_vendor_samsung_gta2slte) (`ubuntu-24.04` /
> >   `ubuntu-24.04-server`)
> >
> > *Tip: Use a rooted LineageOS 24.0 release (tag ending in **`.1`**, e.g. `beta.1.1` / `beta.2.1`) for 1-tap switching via **`VaoUbuntu.apk`** /
> > **`VaoUbuntuServer.apk`**.*
> >
> > **Hỗ trợ thêm — Ubuntu 24.04 (Desktop & Server) cho SM-T385 (`gta2slte`):**
> > Bạn có thể chạy **Ubuntu 24.04** (kernel mainline **`7.1.3-msm89x7+`**) độc lập hoặc **Dual-Boot / Triple-Boot** chung với **LineageOS 24.0** trên thẻ nhớ hoặc
> > bộ nhớ máy — xem hướng dẫn chi tiết từ A–Z tại [`ubuntu_patches_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_patches_samsung_gta2slte). Để dùng
> > app chuyển nhanh 1 chạm **`VaoUbuntu.apk`** / **`VaoUbuntuServer.apk`**, hãy cài bản LineageOS 24.0 có sẵn root (đuôi **`.1`**, ví dụ `beta.1.1` / `beta.2.1`).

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
