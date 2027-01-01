---
tags:
  - aosp/hardware
  - aosp/lights
  - aosp/testing
status: preliminary
---

# Bring Up Lights and LEDs

Bring up logical lights through the Android Lights HAL and the product's actual LEDs or backlight controls. This interface covers logical light IDs exposed by the HAL. Camera torch and flash are controlled through the Camera HAL; follow [[Bring Up the Camera HAL]] for that path.

## Map ownership

| Layer | Responsibility |
| --- | --- |
| LED/backlight driver | Device-tree description, driver, regulator, PWM/current control, triggers and brightness interface |
| Lights provider | Report supported logical light IDs and translate framework state to the correct hardware control |
| Framework and product policy | Select notification, battery, attention, keyboard or backlight state and apply priority/behavior |
| Product config | Package service/implementation, init, VINTF, policy and any light-specific config |

The AIDL `ILights` interface returns the supported logical lights and accepts a state for a light ID. It supports multiple lights of the same type. The interface must report IDs that the implementation can control; test the returned list against the board's actual hardware. See AOSP's [Lights AIDL](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/light/aidl/android/hardware/light/ILights.aidl) and [AIDL HAL guidance](https://source.android.com/docs/core/architecture/aidl/aidl-hals).

Use the interface version selected by the target framework and product. Android's AIDL direction does not make older HIDL vendor implementations invalid when the target contract still uses HIDL. Check the effective VINTF manifest and matrix before selecting a provider.

## Bring up the hardware path

1. Inspect the driver and sysfs or device control path for each physical light. Confirm the kernel reports the correct device and that the normal owner can set its state.
2. Map each framework-visible ID to one hardware control. For multiple lights of one type, assign unique stable IDs and ordinals according to the interface version.
3. Package the service or implementation in the owning product layer. Add its init, VINTF and SELinux inputs with the service module, then confirm registration and access to the intended nodes.
4. Report only supported light IDs and state features. Verify brightness, color, flashing or low-persistence behavior only where the hardware and HAL implement them.
5. Define and test priority when multiple framework clients request the same physical LED. After client exit, service restart and reboot, verify the light returns to the intended framework-controlled state.

Keep light mappings with the board when the hardware differs by SKU. Put shared provider code in a common layer only when the control semantics and device nodes match. For init, VINTF and policy checks, use [[Integrate Vendor Components]] and [[Product Configuration and Init]].

## Test the user-visible behavior

Run the branch-matched Lights VTS target. AOSP's AIDL VTS checks the returned light set, ID uniqueness, supported light types, valid/invalid IDs and state operations; its teardown restores lights so the test leaves the device usable. Run applicable CTS or CTS Verifier checks for the declared product behavior.

On the matching device, check:

- Each reported light responds to its assigned state and does not activate another light.
- Notification, charging, attention and keyboard/backlight behavior works where the product exposes those functions.
- Timed flashing uses the requested on/off periods and stops when the owner clears the request.
- Screen brightness remains under the display/backlight path expected by the product and does not regress when the Lights service changes.
- Suspend, resume, reboot and user-visible mode changes restore the expected state.
- Camera torch works through the camera path independently of the Lights HAL and releases correctly when camera resources conflict.

Use `dumpsys lights` where available in the selected branch to inspect logical state. Check framework and service logs alongside driver state. Compare the requested and applied state, then confirm the visible light output on hardware.

## Separate flashlight from logical lights

The camera torch is part of the Camera HAL. Camera 2.4 added torch-mode support for flash units, and Android 13 added multilevel torch strength APIs for supported Camera AIDL implementations. Test torch availability, strength, conflict with an open camera and release through the camera provider. Do not implement flashlight by exposing the flash LED as an unrelated Lights HAL entry. See Google's [Camera torch mode](https://source.android.com/docs/core/camera/versioning) and [torch strength control](https://source.android.com/docs/core/camera/torch-strength-control).

## Public product patterns

Google's older Qualcomm-based [bonito product change](https://android.googlesource.com/device/google/bonito/+/eccf4dcb351d7cebc5deda6c45de38ef81126aca) selects a Qualcomm light implementation and the standard Light HAL service. It shows separate product selection for the board implementation and framework interface.

Xiaomi's [uke Android 15 product file](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) packages the branch's vendor Light AIDL interface library. Use the example to understand product dependency wiring; resolve the registered service and implementation in the exact BSP and branch.

## Sources

- AOSP, [Lights AIDL interface](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/light/aidl/android/hardware/light/ILights.aidl)
- AOSP, [Lights HAL VTS](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/light/aidl/vts/functional/VtsHalLightTargetTest.cpp)
- Google, [Camera torch mode](https://source.android.com/docs/core/camera/versioning)
- Google, [Torch strength control](https://source.android.com/docs/core/camera/torch-strength-control)
- Google Pixel, [bonito Qualcomm Lights HAL product selection](https://android.googlesource.com/device/google/bonito/+/eccf4dcb351d7cebc5deda6c45de38ef81126aca)
- Xiaomi community, [uke Android 15 Lights product selection](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
