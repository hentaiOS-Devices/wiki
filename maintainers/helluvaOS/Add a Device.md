---
tags:
  - helluvaos/devicetree
---

# Add a Device

One makefile puts it together: Android, your device, then helluvaOS.

## Your makefile

```make helluva_<device>.mk
# Android
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit_only.mk)
$(call inherit-product, $(SRC_TARGET_DIR)/product/generic_system.mk)
$(call inherit-product, $(SRC_TARGET_DIR)/product/handheld_system_ext.mk)
$(call inherit-product, $(SRC_TARGET_DIR)/product/handheld_product.mk)
$(call inherit-product, $(SRC_TARGET_DIR)/product/handheld_vendor.mk)

# Your device
$(call inherit-product, device/<vendor>/<device>/device.mk)

# helluvaOS
$(call inherit-product, vendor/helluva/products/helluva_tablet.mk)

PRODUCT_NAME := helluva_<device>
PRODUCT_DEVICE := <device>
```

## Add it to lunch

```make AndroidProducts.mk
PRODUCT_MAKEFILES := \
  $(LOCAL_DIR)/helluva_<device>.mk

COMMON_LUNCH_CHOICES := \
  helluva_<device>-cp4a-userdebug \
  helluva_<device>-cp4a-user
```

## Shared HALs

Before you add a HAL to your device tree, look for it in the shared repositories, for example `hardware/xiaomi` and `hardware/google/pixel`. If it is there, use it:

1. Add the repository to your [[Get the Source#Your own repositories|local manifest]]. A normal sync doesn't include these repositories. Some are private, so ask us for the name and for access.
2. Add the namespace of the repository to `PRODUCT_SOONG_NAMESPACES`.
3. Add the module to `PRODUCT_PACKAGES`.
4. Change how it behaves through the hooks it has. The Xiaomi fingerprint HAL, for example, loads your `libudfpshandler.so`.

Do not copy the module into your tree. Your copy falls behind, and your fixes never reach the next device.

> [!warning]
> Export the namespace of every library that your HAL links to. If you miss one, the build can still pass, but the library is not in the image and the HAL does not start.

### If you change a shared repository

- It must build with AOSP and itself only. Do not add LineageOS modules or interfaces. Soong reads every `Android.bp` in the tree, so one missing dependency can stop the build for every device.
- Keep what phones and foldables need, also when your device is a tablet.
- Use frozen AIDL for a new interface.

### Limits

- **Qualcomm:** `hardware/qcom-caf/common` starts at SM8450. Older chips are not supported.
- **Xiaomi optical fingerprint:** `hardware/xiaomi` has no `UdfpsExtension`. It needs a SurfaceFlinger hook that our `frameworks/native` does not have.
- **Pixel:** `hardware/google/pixel` has the HALs, not the whole device. You still need a device tree, vendor files and a kernel. The LineageOS touch, health and PowerShare services are not there.

## Good to know

> [!warning]
> Leave out `aosp_product.mk` and `AllAudio.mk`. The build keeps the first copy of a file, so the AOSP sounds would replace ours.

`cp4a` is the release configuration. It changes with the Android release.

## Product files

- **Tablet:** `helluva_tablet.mk`
- **Phone:** `helluva_phone.mk`
- **Foldable phone:** `helluva_foldable.mk`

A tablet with a modem gets one more. See [[Product Files|Product files]].

## If a value has no effect

Our overlays win over the overlays on `vendor` and `odm`. If a value from your device tree does nothing, look for it in `vendor/helluva/overlay` first.

With the system modules of Google, some apps have another package name, for example `com.google.android.wifi.resources`. An overlay for such an app needs a second version with that name. Install only the one that matches.
