---
tags:
  - aosp/hardware
  - aosp/usb
---

# Bring Up USB and Type-C

Bring up USB as connected paths: the controller and PHY, Type-C port and role control, USB gadget functions, Android USB HALs, init and SELinux policy, and the framework-visible features. Keep data role, power role, USB function, and charging policy as separate state. Test device mode, host mode, data-role transitions, power-role transitions, and charging independently.

## Ownership map

| Layer | Owns | Inspect |
| --- | --- | --- |
| Kernel controller and PHY | USB controller, PHY, clocks, regulators, interrupt and DMA behavior | Kernel config, driver, DTS, boot logs, controller and link state |
| Type-C and port control | Connector state, orientation, data role, power role, partner and cable events | TCPC/PD driver, role-switch provider, port status and power-supply state |
| Gadget | Device-mode functions and their configfs or vendor-specific composition | Gadget config, UDC binding, FunctionFS readiness and function state |
| Android USB HALs | Port status and role/data control; gadget function requests and results | Declared VINTF interfaces, service registration, init and service logs |
| Product and framework policy | Supported USB functions and user-facing choices | Product packages, overlays, properties and declared feature XML |

The AOSP design separates the USB HAL for port and role management from the USB Gadget HAL for device functions. Android's USB HAL reports port status and performs data-role and power-role operations. USB Gadget HAL applies requested functions. Use the interface version and service implementation selected by the target Android branch. See Google's [USB HAL guide](https://source.android.com/docs/core/permissions/usb-hal) and the AOSP [USB Gadget AIDL implementation](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/usb/gadget/aidl/default/UsbGadget.cpp).

## Bring-up sequence

1. **Prove controller enumeration.** Check that the controller and PHY drivers bind, required firmware loads, and the UDC appears in the kernel. Resolve DTS, clock, regulator, reset and interrupt faults before changing framework policy.
2. **Prove connector state.** Connect known-good host and device equipment. Check attach, detach, orientation and supported Type-C port states. Keep data role and power role observations separate.
3. **Prove device mode.** Request one supported function at a time, such as ADB or MTP. Confirm that the gadget applies the function, binds to the UDC and appears on the host. Then test the product's normal combined function set.
4. **Prove host mode.** Attach a supported USB peripheral through the required cable or adapter. Check enumeration, permissions and the Android host API path. Test power delivery and peripheral operation separately.
5. **Prove role changes and recovery.** Exercise supported data-role and power-role changes, disconnect/reconnect, screen-off/wake and reboot. Verify that the gadget detaches and returns cleanly, FunctionFS-backed functions become ready, and stale gadget state does not survive a role transition.
6. **Prove product declarations.** Add host/accessory feature XML only when the SKU supports the corresponding Android API. Check the release CDD and feature requirements for the selected Android version.

### Validate DisplayPort Alt Mode when the product supports wired video

Treat DisplayPort Alt Mode as a joint Type-C, USB-PD, lane-mux, DP controller/PHY, DRM and Android display path. The USB Type-C port alone does not provide video output. Check that the controller and partner discover the mode, agree on a supported pin assignment, switch the high-speed lanes, and report hotplug to the display stack. Keep DisplayPort activation/deactivation coordinated with USB data-role and power-role changes.

Test with a known-good USB-C-to-DisplayPort adapter and monitor. Exercise attach/detach, both connector orientations, supported display modes, suspend/resume, USB data availability in the selected lane assignment, and repeated role swaps. Confirm the external display appears and is removed in Android, and that unsupported modes are absent. Inspect `dumpsys usb`, `dumpsys display`, Type-C/PD events, DP/DRM hotplug and link-training logs, and USB HAL status around one connection.

Pixel's public [USB DP helper](https://android.googlesource.com/platform/hardware/google/pixel/+/refs/heads/android16-s1-release/usb/UsbDpUtils.cpp) waits for role swaps to settle and retries DisplayPort entry. Use the state-machine behavior as a debugging reference; derive retry timing and controls from the target controller, HAL and framework branch. Qualcomm's public [USB architecture guide](https://docs.qualcomm.com/bundle/publicresource/topics/80-80020-8/usb.html) describes its Type-C DP Alt Mode support. Confirm in the documents of the manufacturer that the model has DP_OUT, then use the exact stock/board path to identify its implementation. For external display modes and hotplug, see [[Bring Up Display]].

## Common failures

| Symptom | Check first |
| --- | --- |
| Charging works, but the host sees no device | USB data enable state, data role, UDC binding, gadget HAL result and host enumeration |
| ADB or MTP disappears after a function change | Requested versus applied gadget functions, configfs links, FunctionFS readiness and service logs |
| Port status is absent or role changes fail | USB port HAL registration, Type-C/role-switch driver, sysfs permissions and SELinux denials |
| Device mode works, host mode does not | Host role transition, controller mode, VBUS sourcing and host-controller driver |
| Role swap leaves both sides confused | Detach sequencing, outstanding FunctionFS pull-up, port-status notification and controller recovery |
| Transfer speed is lower than expected | Negotiated link speed, cable, hub, host capability, PHY state and applicable kernel logs |

Use `dumpsys usb` to inspect framework USB state and `logcat` for USB service/HAL transitions. Inspect available kernel port, role, UDC and power-supply nodes read-only; paths vary by kernel and board. Check service registration with `lshal` on HIDL branches or `service list`/`dumpsys` as appropriate for the selected AIDL service. Do not write role or gadget sysfs nodes by hand during normal bring-up; use the Android service path so the framework, HAL and controller state stay coordinated.

For Qualcomm devices, inspect the exact BSP for its USB services, role-switch provider, controller configuration, composition file and init actions. Xiaomi's public [uke Android 15 product configuration](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) is one example that packages Qualcomm USB services and configuration as product inputs. Treat those names and files as branch-specific; select modules from the target BSP and Android branch.

Google's Pixel USB source has separate AIDL/HIDL helper libraries and USB gadget monitoring code in [hardware/google/pixel/usb](https://android.googlesource.com/platform/hardware/google/pixel/+/refs/heads/main/usb/). Adopt the ownership split and explicit handling of gadget state. Do not copy Pixel implementations or product details into a non-Pixel device without matching hardware and interface contracts.

## Validation

Run the USB HAL VTS modules available in the selected branch. The AOSP USB AIDL VTS checks port query, role and data operations; the USB Gadget VTS checks function requests and callbacks. Android's [USB Port Reset API guide](https://source.android.com/docs/automotive/usb-reset) describes the reset path and its VTS test for implementations that expose that API. Use CTS and CTS Verifier checks that apply to the declared host, accessory and device features. Then repeat each supported operation on the physical SKU with real hosts, cables and peripherals.

For charging current, thermal behavior, charge limits and battery impact, use [[Trace Thermal Throttling and Charging]]. For the complete subsystem test selection, use [[Hardware Bring-up Matrix]]. For service packaging, VINTF and SELinux, use [[Integrate Vendor Components]] and [[Product Configuration and Init]].

## Sources

- Google, [Implement the USB HAL](https://source.android.com/docs/core/permissions/usb-hal)
- AOSP, [USB Gadget AIDL default implementation](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/usb/gadget/aidl/default/UsbGadget.cpp)
- AOSP, [USB AIDL VTS test](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/usb/aidl/vts/VtsAidlUsbTargetTest.cpp)
- Google, [USB Port Reset API](https://source.android.com/docs/automotive/usb-reset)
- Google Pixel, [USB support source](https://android.googlesource.com/platform/hardware/google/pixel/+/refs/heads/main/usb/)
- Xiaomi uke, [Android 15 product configuration](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
- Qualcomm, [USB and Type-C DP Alt Mode architecture](https://docs.qualcomm.com/bundle/publicresource/topics/80-80020-8/usb.html)
- Google Pixel, [USB DisplayPort Alt Mode helper](https://android.googlesource.com/platform/hardware/google/pixel/+/refs/heads/android16-s1-release/usb/UsbDpUtils.cpp)
- Google, [external display testing](https://source.android.com/docs/core/display/multi_display/testing-dev-environment) and [display hotplug](https://source.android.com/docs/core/graphics/hotplug)
- Google, [Android Compatibility Definition Document](https://source.android.com/docs/compatibility/cdd)
