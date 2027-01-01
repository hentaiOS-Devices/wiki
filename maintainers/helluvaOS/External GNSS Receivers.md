---
tags:
  - helluvaos/product
  - aosp/gnss
---

# External GNSS Receivers

No GNSS chip in your device? This driver takes the location from a Bluetooth or USB receiver instead. Apps get it as normal `gps` location, not as a mock location.

> [!warning]
> This is only for devices without a GNSS chip. Android uses one GNSS HAL, so the driver can't run next to a built-in receiver.

## Before you start

- **The source:** It's in the manifest. Run `repo sync`, and you find the driver in `hardware/helluva/gnss`.
- **No other GNSS HAL:** Check that your device tree and vendor files don't add an `android.hardware.gnss` service or declare one in the VINTF manifest.
- **The receiver:** You need one that sends NMEA 0183 over Bluetooth Classic (serial port profile) or USB serial.

## Turn it on

Your device tree needs two lines, one in each of these files.

```make device.mk
$(call inherit-product, hardware/helluva/gnss/gnss.mk)
```

```make BoardConfig.mk
include hardware/helluva/gnss/BoardConfigGnss.mk
```

Together they add:

| Part | What it does |
| --- | --- |
| `android.hardware.gnss-service.helluva` | The GNSS HAL on `vendor`. It reads the NMEA sentences. |
| `HelluvaGnss` | The **External GPS** app on `system_ext`. It connects to the receiver. |
| VINTF entries | Declare the HAL, and how the app talks to it. |
| `android.hardware.location.gps` | Tells apps that the device has GPS. |
| SELinux policy | Lets only the app send data to the HAL. |

USB receivers need no kernel change, because the app drives the serial port itself.

## Check it without a receiver

You can try the whole path with a position that you type in.

1. Build and install. The [[Check a Build|build checks]] must pass.
2. Open **Settings > Location > External GPS**.
3. Under **Location source**, select **Test data: typed position**. Type the latitude, longitude and height.
4. Open an app that asks for your location.
5. Run this command. You should see your position under the `gps` provider, without `mock`.

```sh
adb shell dumpsys location
```

> [!note]
> Android stops background apps after a short time. If the positions stop, keep your test app on the screen.

## With a receiver

For Bluetooth, pair the receiver in Android first. Then select **Bluetooth receiver**, and pick it under **Paired receiver**. For USB, select **USB receiver** and allow access when the device asks.

If you want RTK, turn on **Use a correction server (NTRIP)** and fill in your server's details. Keep in mind that the server gets your position.

## What is not tested

We tested Bluetooth and NTRIP with a computer that played both the receiver and the server. Nobody has tried a real receiver yet, or anything over USB. If you do, tell us how it went.

## What it does not do

- Raw measurements (`GnssMeasurement`)
- Vendor protocols, for example UBX
- Bluetooth Low Energy receivers
- Receiver settings
