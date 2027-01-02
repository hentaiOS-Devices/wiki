---
tags:
  - aosp/input
  - aosp/touch
  - aosp/testing
status: preliminary
---

# Bring Up Input and Touch

Trace input from the kernel event device through Android's InputReader and InputDispatcher to the focused window. Fix driver capabilities first, then add device-specific mappings and calibration.

## Map event devices to Android behavior

The kernel input driver reports capabilities and events. Android InputReader classifies each device and maps its events into Android key or motion events. InputDispatcher then sends them to the correct window. Built-in touch devices usually need an input device configuration (`.idc`) because Android needs to know whether an absolute multi-touch device is a touchscreen, touchpad or pointer and how its raw axes map to touch behavior.

Use the file that owns the behavior:

| File or layer | Purpose | Typical product location |
| --- | --- | --- |
| Kernel driver and device tree | Report correct event types, axes, ranges, tool types and buttons. | Kernel source and board DTS. |
| Input device configuration (`.idc`) | Classify and calibrate touch device behavior, orientation, pressure, size and related properties. | `/vendor/usr/idc/` or `/odm/usr/idc/`. |
| Key layout (`.kl`) | Map Linux key and axis codes to Android codes and policy flags. Internal buttons require a device-specific mapping. | `/vendor/usr/keylayout/` or `/odm/usr/keylayout/`. |
| Key character map (`.kcm`) | Map Android keyboard key/modifier combinations to characters. | `/vendor/usr/keychars/` or `/odm/usr/keychars/`. |
| Framework policy/configuration | Display association, navigation, key behavior or other platform policy. | Product overlay or the owning framework policy. |

Place the mapping at the partition and path expected by the device and branch. Android searches ID-based and sanitized input-device-name filenames in defined paths. Do not edit `Generic.kl` or `Generic.kcm` to fix one device. See Google's [input architecture](https://source.android.com/docs/core/interaction/input), [input-device configuration](https://source.android.com/docs/core/interaction/input/input-device-configuration-files), [key layout](https://source.android.com/docs/core/interaction/input/key-layout-files) and [key character map](https://source.android.com/docs/core/interaction/input/key-character-map-files) guides.

## Inspect the driver before calibrating

List devices, capabilities and live events:

```sh
adb shell dumpsys input
adb shell getevent -lp
adb shell getevent -lt
```

`getevent -lp` exposes the kernel-reported event capabilities and ranges. `getevent -lt` captures a live event stream. On builds that restrict access, use the authorized development shell/root path for the device. Record the input device name, event node, bus/vendor/product identifiers, supported axes, min/max ranges and key codes.

For a touchscreen, verify that the driver reports the expected multi-touch protocol and that contacts produce coherent tracking IDs, positions and release events. For keys, verify the kernel code and press/release sequence before changing `.kl`. For a stylus digitizer, inspect pen tool type, proximity/hover, tip contact, pressure, tilt, distance, eraser and button codes when the hardware supports them.

If the driver advertises the wrong axes or tool type, correct the kernel driver or its hardware description. `.idc` calibrates reported data; it cannot create missing hardware events or repair a driver that reports invalid ranges.

## Configure touchscreen mapping and calibration

Use a per-device `.idc`. Set `touch.deviceType = touchScreen` for an integrated screen and confirm orientation behavior against the panel's natural orientation. Set calibration properties from the controller's reported units and physical behavior. Avoid copying pressure, size or orientation scale values from a different panel or controller.

Validate a regular grid of taps across the full panel in portrait and landscape. Check center and edge alignment, rotation, multi-touch tracking, pinch/drag, palm rejection, edge rejection, touch release and behavior during display sleep/wake. Compare raw coordinates with Android-delivered coordinates so driver range errors remain separate from Android calibration errors.

The Android input system applies orientation-aware coordinate remapping for touchscreens. The device axes are calibrated into display coordinates; app code should receive the correct location after rotation. Use a fixed visual grid and repeat taps at the same physical points after changing `.idc` or panel mode.

## Map keys and stylus behavior

For internal power, volume, camera or headset-media keys, add a device-specific `.kl` that maps the driver's Linux key codes to Android key names. Check press and release, long press, simultaneous keys and screen-off wake behavior where the product supports it. Use `VIRTUAL` only for actual virtual or capacitive keys that need the corresponding behavior.

For a stylus, check event classification and the full tool lifecycle: hover enter/move/exit, tip down/move/up, pressure range, tilt, eraser identity and stylus buttons. Android maps Linux pen tool and button events into MotionEvent tool types and button states. Verify each advertised capability with a test app that records MotionEvent fields; check both palm rejection and finger/stylus coexistence. If a pen uses Bluetooth for buttons or remote features, test the Bluetooth path separately from the digitizer path. When the pen or keyboard of your device works, [[Pen and Keyboard Settings]] gives it a page in Settings.

For keyboards, use `.kcm` only when the physical layout needs a character mapping. Validate the exact `.kl`, `.kcm`, `.idc` and virtual key files with AOSP's `validatekeymaps` tool:

```sh
m frameworks/base/tools/validatekeymaps
validatekeymaps path/to/device.kl path/to/device.idc
```

After syntax validation, check coordinate calibration and physical behavior on the target device.

## Package device files with product configuration

Keep input files with the device that owns their hardware. Add `PRODUCT_COPY_FILES` entries that install each file under the correct vendor or ODM path, or use the product's established subdirectory copy rule. Check that the final image contains the filename Android resolves for the actual device name or VID/PID. Then inspect `dumpsys input` to confirm Android loaded the intended configuration and key layout.

Community Xiaomi trees commonly package an FPC fingerprint sensor's `.idc` and `.kl` next to the device product configuration. For example, [Xiaomi scorpio on LineageOS 22.2](https://github.com/LineageOS/android_device_xiaomi_scorpio/blob/lineage-22.2/device.mk) installs both files under vendor input directories, while [Xiaomi surya](https://github.com/LineageOS/android_device_xiaomi_surya/blob/lineage-22.2/device.mk) packages device `.idc` files and GPIO key layout. This demonstrates per-device ownership and product installation. Use the target board's device names, codes and branch paths.

## Diagnose by stage

| Symptom | First check |
| --- | --- |
| Device absent from Android | Kernel probe, input device registration, event node permissions and uevent/driver logs. |
| Raw events absent or malformed | Driver, controller firmware, interrupt path, protocol and kernel axis ranges. |
| Raw touch works but coordinates are offset or rotated | Loaded `.idc`, calibration values, display association and natural orientation. |
| Key produces the wrong Android action | Actual kernel code, matching `.kl` resolution and Android key name. |
| Stylus appears as finger or misses hover | Kernel tool-type/proximity events and loaded input configuration. |
| Events reach a different window or fail while screen is off | InputDispatcher/window focus, display state, wake policy and the event's policy flags. |

Capture a focused trace and correlate the kernel event with Android's resolved device configuration and delivered event. Change one layer at a time. See [[Integrate Vendor Components]], [[Bring Up Display]] and [[Hardware Bring-up Matrix]].

## Run release-matched validation

Run applicable input CTS tests and the CTS Verifier touchscreen tests for the target Android release. Exercise the physical panel, buttons, keyboard and stylus capabilities the product declares. Check multi-touch and rotation manually on the device after validating syntax. CTS Verifier includes manual touchscreen tests because physical alignment and interaction require a person to operate the device.

See Google's [input pipeline](https://source.android.com/docs/core/interaction/input), [getevent](https://source.android.com/docs/core/interaction/input/getevent), [touch devices](https://source.android.com/docs/core/interaction/input/touch-devices), [validatekeymaps](https://source.android.com/docs/core/interaction/input/validate-keymaps) and [CTS Verifier setup](https://source.android.com/docs/compatibility/cts/verifier).

## Sources

- Google, [Input architecture](https://source.android.com/docs/core/interaction/input)
- Google, [Input device configuration](https://source.android.com/docs/core/interaction/input/input-device-configuration-files)
- Google, [Touch device behavior](https://source.android.com/docs/core/interaction/input/touch-devices)
- Google, [Key layout files](https://source.android.com/docs/core/interaction/input/key-layout-files)
- Google, [getevent tool](https://source.android.com/docs/core/interaction/input/getevent)
- Google, [validatekeymaps tool](https://source.android.com/docs/core/interaction/input/validate-keymaps)
- Community example, [Xiaomi scorpio product](https://github.com/LineageOS/android_device_xiaomi_scorpio/blob/lineage-22.2/device.mk)
- Community example, [Xiaomi surya product](https://github.com/LineageOS/android_device_xiaomi_surya/blob/lineage-22.2/device.mk)
