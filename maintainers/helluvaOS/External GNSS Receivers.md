---
tags:
  - helluvaos/product
  - aosp/gnss
---

# External GNSS Receivers

Some devices have no GNSS chip. This driver gets the location from a receiver on Bluetooth or USB. Apps see it as the usual `gps` location, not as a mock location.

> [!warning]
> Use it only on a device without a GNSS chip. Android uses one GNSS HAL, and this driver does not work together with a built-in receiver.

## Before you start

- **The source:** The manifest puts the driver in `hardware/helluva/gnss`. Run `repo sync`.
- **No other GNSS HAL:** Your device tree and vendor files must not add an `android.hardware.gnss` service or declare one in the VINTF manifest.
- **The receiver:** It sends NMEA 0183 over Bluetooth Classic (serial port profile) or USB serial.

## Turn it on

Add one line to each file of your device tree.

```make device.mk
$(call inherit-product, hardware/helluva/gnss/gnss.mk)
```

```make BoardConfig.mk
include hardware/helluva/gnss/BoardConfigGnss.mk
```

You need both lines. They add these parts:

| Part | What it does |
| --- | --- |
| `android.hardware.gnss-service.helluva` | The GNSS HAL on `vendor`. It reads the NMEA sentences. |
| `HelluvaGnss` | The app **External GPS** on `system_ext`. It connects to the receiver. |
| VINTF entries | They declare the HAL and the interface between the app and the HAL. |
| `android.hardware.location.gps` | Tells apps that the device has GPS. |
| SELinux policy | Only the app can send data to the HAL. |

Your kernel needs no change for USB receivers. The app drives the serial port.

## Check it without a receiver

1. Build and install. The [[Check a Build|build checks]] must pass.
2. Open **Settings > Location > External GPS**.
3. For **Location source**, select **Test data: typed position**. Type the latitude, longitude and height.
4. Open an app that asks for your location.
5. Run the command below. The `gps` provider must show your position, without `mock`.

```sh
adb shell dumpsys location
```

> [!note]
> Android stops a background app after a short time. If the positions stop, keep your test app on the screen.

## With a receiver

Pair a Bluetooth receiver in Android first. Then select **Bluetooth receiver** and **Paired receiver**. For a USB receiver, select **USB receiver** and allow access when the device asks.

For RTK, turn on **Use a correction server (NTRIP)** and type the data of your server. The server gets your position.

## What is not tested

We tested Bluetooth and NTRIP with a computer that acts as the receiver and the server. Nobody has tested a real receiver or a USB receiver. Tell us your result.

## What it does not do

- Raw measurements (`GnssMeasurement`)
- Receiver protocols of one vendor, for example UBX
- Bluetooth Low Energy receivers
- Receiver settings
