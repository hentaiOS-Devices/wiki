---
tags:
  - aosp/wifi
  - aosp/hal
  - aosp/testing
status: preliminary
---

# Bring Up Wi-Fi

Trace a Wi-Fi operation from Android's framework to the radio, then test the operation through a real access point or peer. Separate station, hotspot and optional concurrency features.

## Map the Android and chipset layers

The Android Wi-Fi path includes the framework service, HAL interfaces, `wpa_supplicant` or `hostapd`, `wificond`, the kernel driver and firmware. `wificond` communicates with the driver through `nl80211`. Qualcomm products can add vendor control interfaces, firmware services and board-specific configuration around this path. The exact implementation depends on the chipset BSP and target Android release.

Android uses three Wi-Fi HAL surfaces:

| HAL surface | Role | Branch guidance |
| --- | --- | --- |
| Vendor HAL | Android-specific chip operations and capabilities. | Android 14 and later define it with stable AIDL; Android 13 and earlier use HIDL. It is optional for infrastructure station and Soft AP operation, and required for Wi-Fi Aware and Wi-Fi RTT. |
| Supplicant HAL | Framework control of `wpa_supplicant`. | AIDL starts with Android 13; earlier releases use HIDL. |
| Hostapd HAL | Framework control of `hostapd`. | AIDL starts with Android 13; earlier releases use HIDL. |

The Android 14 transition makes AIDL available for all three surfaces. Check the selected branch's interface definition, packaged service, instance name, VINTF declaration and VTS tests. Do not switch only one service or copy service names from a different Android branch.

See Google's [Wi-Fi overview](https://source.android.com/docs/core/connect/wifi-overview) and [Wi-Fi HAL guide](https://source.android.com/docs/core/connect/wifi-hal).

## Keep the product inputs together

For the target device, identify and package the compatible set:

- Kernel WLAN driver and required kernel modules.
- WLAN firmware and board configuration files.
- Vendor HAL, supplicant and hostapd implementations required by the branch.
- Init services, VINTF fragments, SELinux rules and runtime dependencies.
- Product feature declarations and only the framework overlays required by measured device behavior.

Keep firmware and vendor libraries from the same supported board baseline. Verify file paths and permissions in the built image, firmware load status in kernel/vendor logs, service registration, and framework interface selection as separate checks.

Community device trees show how product packaging varies by chipset generation. For example, the [Xiaomi uke device tree on its Android 15 branch](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) includes Qualcomm Wi-Fi libraries alongside AIDL supplicant and hostapd services. Older Qualcomm examples use different HIDL services and firmware paths. Use these repositories to study product inclusion and naming patterns; derive the actual modules and files from the target device's BSP and Android branch.

## Bring up station mode first

Use one known-good access point and a repeatable test location. Progress through these boundaries:

1. **Hardware and driver:** confirm the WLAN device probes, required modules load, firmware is found, and the kernel creates the expected network interface.
2. **HAL services:** check service process state, Binder registration, VINTF declarations and SELinux labels. Inspect init logs for service exits and dependency failures.
3. **Framework control:** confirm Wi-Fi can enable and disable. Check `dumpsys wifi` and a bugreport for interface state, scan results, association state, supplicant status and firmware diagnostics.
4. **Association:** scan, authenticate, associate and obtain an IP address. Test DNS and data traffic. Record band, channel, security mode, RSSI and AP model for comparisons.
5. **Recovery:** toggle Wi-Fi, forget and re-add the network, reboot, suspend/resume, move out of range and reconnect. Confirm the device recovers without a manual driver restart.

If the radio or interface is absent, inspect the driver, module and firmware path first. If scanning works but association fails, inspect supplicant state, authentication logs, regulatory configuration and AP security. If association succeeds without traffic, check DHCP, routing, DNS and data-path counters before changing HAL declarations.

Use a bugreport when HAL or firmware diagnostics are needed. AIDL Wi-Fi HAL diagnostics appear in the main bugreport `dumpsys` section. HIDL diagnostics can appear under `/lshal-debug/android.hardware.wifi@1.x::IWifi_default.txt`. Firmware ring buffers can identify failures below the framework. Enable verbose logging only for a focused reproduction and restore the normal logging level after capture.

## Add hotspot and optional modes independently

After station mode is stable, test Soft AP separately: start a secured hotspot, connect a client, pass traffic, stop the hotspot and repeat. Test tethered and local-only modes only when the product exposes them. Check supported bands, channels, client limits and security against the HAL capabilities and firmware.

Test Wi-Fi Direct, Aware and RTT only when the hardware, firmware and product declare support. Aware and RTT depend on the vendor HAL and firmware capability. Multi-interface combinations must match the hardware and must be reported accurately by the HAL; do not declare concurrent station/AP or P2P/NAN combinations that the radio cannot sustain.

## Validate country, channels and reported capabilities

Compare the framework's advertised Wi-Fi and Soft AP capabilities with the chipset, firmware and HAL. Check the active country code and the channels available to station and AP modes. Exercise each advertised band and channel class on a controlled AP/client setup, including DFS or 6 GHz only when the device and product declare support. For Soft AP, test the configured channel, automatic channel selection and country-code changes where dynamic updates are supported. Check that the framework's channel lists and capability overlays describe the same set as the HAL and firmware; an overlay cannot enable a channel or mode the radio does not support. See AOSP's [Soft AP capability and configuration guide](https://source.android.com/docs/core/connect/wifi-softap).

For concurrency, compare `WIFI_HAL_INTERFACE_COMBINATIONS` (or the matching legacy configuration) with combinations the firmware can sustain. Test each advertised combination under traffic, then stop one interface and confirm the remaining interface recovers. Do not infer concurrency from separate STA and AP tests. AOSP describes bridged AP, including dual-band simultaneous mode, as a chip-and-firmware capability with its own channel-combination requirements; see [Wi-Fi HAL concurrency](https://source.android.com/docs/core/connect/wifi-hal) and [AP/AP concurrency](https://source.android.com/docs/core/connect/wifi-ap-ap-concurrency).

## Validate with AOSP tests and hardware

Run the Wi-Fi framework tests and release-matched CTS/VTS modules on the maintainer's builder and device. AOSP documents these framework test targets:

```sh
atest FrameworksWifiApiTests
atest FrameworksWifiTests
```

Wi-Fi CTS requires the DUT to be associated with an access point when the test run starts. Use the test requirements from the selected release. For Soft AP, the AOSP guide lists `atest android.net.wifi.cts.WifiManagerTest` and the matching Hostapd VTS target. Resolve the exact AIDL or HIDL VTS module from the target branch before running it; the interface family determines the target.

Repeat each claimed feature on hardware. Framework tests do not prove radio firmware behavior, range, roaming, suspend recovery or real traffic. Keep test conditions stable when comparing a change.

For Wi-Fi Aware and Wi-Fi Direct, include a second compatible peer and verify discovery, session/data-path setup, traffic and teardown. Check the selected branch's Wi-Fi HAL, supplicant interface, VTS modules and firmware requirements. The AIDL chip VTS covers NAN interface operations but does not prove peer discovery or data transfer.

See Google's [Wi-Fi debug and test guide](https://source.android.com/docs/core/connect/wifi-debug), [Soft AP guide](https://source.android.com/docs/core/connect/wifi-softap), and [[Integrate Vendor Components]], [[Starter Vendor Tree]] and [[Hardware Bring-up Matrix]].

## Sources

- Google, [Wi-Fi architecture overview](https://source.android.com/docs/core/connect/wifi-overview)
- Google, [Wi-Fi HAL interfaces](https://source.android.com/docs/core/connect/wifi-hal)
- Google, [Wi-Fi test, debug and tuning](https://source.android.com/docs/core/connect/wifi-debug)
- Google, [Wi-Fi hotspot / Soft AP](https://source.android.com/docs/core/connect/wifi-softap)
- Google, [Wi-Fi Direct](https://source.android.com/docs/core/connect/wifi-direct)
- AOSP, [Android 17 Wi-Fi chip AIDL VTS](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/wifi/aidl/vts/functional/wifi_chip_aidl_test.cpp)
- Google, [Wi-Fi Aware integration](https://source.android.com/docs/core/connect/wifi-aware)
- Google, [Wi-Fi AP/AP concurrency](https://source.android.com/docs/core/connect/wifi-ap-ap-concurrency)
- Community example, [Xiaomi uke Android 15 device product](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
