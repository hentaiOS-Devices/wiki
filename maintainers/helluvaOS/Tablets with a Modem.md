---
tags:
  - helluvaos/product
  - helluvaos/telephony
---

# Tablets with a Modem

Our product files bring the apps. The hardware side comes from your device tree.

## Your device tree adds

- **The radio:** The radio HAL and the IMS service.
- **The features:** The `android.hardware.telephony.*.xml` files, and `android.hardware.telephony.euicc.xml` if you set `HELLUVA_EUICC`.
- **The kind of device:** `PRODUCT_CHARACTERISTICS`.

## Data only

Use `helluva_carrier.mk`, and set these two to `false` in the framework overlay of your device:

```
config_voice_capable
config_sms_capable
```

## Calls and messages too

Use `helluva_telephony.mk` instead. Both files go after `helluva_tablet.mk`.
