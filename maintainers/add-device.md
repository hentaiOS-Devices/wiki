---
title: Add a device
description: "One makefile: Android, your device, then our product file."
group: From start to release
order: 3
next: build
art:
  Product files: [tablet_android, smartphone, devices_fold]
---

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

## Good to know

> [!WARNING]
> Leave out `aosp_product.mk` and `AllAudio.mk`. The build keeps the first copy of a file, so the AOSP sounds would replace ours.

`cp4a` is the release configuration. It changes with the Android release.

## Product files

- **Tablet:** `helluva_tablet.mk`
- **Phone:** `helluva_phone.mk`
- **Foldable phone:** `helluva_foldable.mk`

A tablet with a modem gets one more. See [Product files](product-files.md).

## If a value has no effect

Our overlays win over the overlays on `vendor` and `odm`. If a value from your device tree does nothing, look for it in `vendor/helluva/overlay` first.

With the system modules of Google, some apps have another package name, for example `com.google.android.wifi.resources`. An overlay for such an app needs a second version with that name. Install only the one that matches.
