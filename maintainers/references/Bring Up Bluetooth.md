---
tags:
  - aosp/bluetooth
  - aosp/hal
  - aosp/testing
status: preliminary
---

# Bring Up Bluetooth

Trace Bluetooth from the Android profile to the controller and back. Validate discovery, pairing, data transfer and recovery with known accessories. Test Classic, BLE and audio profiles separately.

## Map the stack and controller path

The AOSP Bluetooth app and framework communicate with the Bluetooth process through Binder. JNI connects the framework layer to the native Bluetooth stack. The stack communicates with the vendor controller implementation through the Bluetooth HAL. The controller connects over the transport selected by the board, and uses controller firmware and board configuration where required.

Use the target branch's source and interfaces. AOSP places the Bluetooth stack in `packages/modules/Bluetooth`; the HAL definitions are under `hardware/interfaces/bluetooth`. The current AOSP architecture documentation describes the vendor boundary as HIDL. Android 13 introduced an optional Bluetooth Mainline module, and Android 16 and later describe an updatable module containing the dual-mode host stack. Check whether the selected product includes that module and inspect its branch-specific module boundary before changing stack or HAL packaging.

For Qualcomm devices, inspect the exact board BSP for the controller transport, firmware/configuration loading, vendor HCI extensions and any BT configuration service. Bluetooth and WLAN can share a combo radio, firmware package, power sequence or coexistence controls. A change to one side can affect the other. Keep radio firmware and vendor components from the same supported board baseline.

For Android 17 and later, include Audio Managed SCO (AMSCO) in the HFP call path. The audio framework owns SCO routing and the audio HAL starts or suspends the HFP stream from audio routing and stream state. Check that the Bluetooth and audio HALs use the target branch's AMSCO-compatible interfaces, then test call start, route changes, codec renegotiation, disconnect and teardown. See [[Bring Up the Audio HAL]] and Google's [AMSCO integration guide](https://source.android.com/docs/core/audio/sco-audio-mgmt).

See Google's [Bluetooth architecture](https://source.android.com/docs/core/connect/bluetooth), [Bluetooth Mainline module](https://source.android.com/docs/core/ota/modular-system/bluetooth) and [HCI requirements](https://source.android.com/docs/core/connect/bluetooth/hci_requirements).

## Check product integration

Verify that the product packages the expected Bluetooth host stack/module, HAL implementation, vendor libraries, init services, firmware/configuration files and feature declarations. Then check:

1. The controller transport and device node come up with the expected power, reset and clock sequence.
2. The driver or transport service loads the controller firmware and board configuration from the installed path.
3. The HAL implementation registers and the Bluetooth process can open the transport.
4. The controller completes reset and HCI initialization without timeout or repeated reset.
5. The framework reports only Bluetooth features and profiles the complete stack and controller support.

Inspect the installed image and runtime logs. Test controller initialization, advertising, GATT, Classic pairing and each supported audio profile through their framework clients.

Community trees show branch-specific packaging. For example, the [Xiaomi uke Android 15 device tree](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) includes a Qualcomm BT configuration-store service and a Bluetooth feature declaration. Older Xiaomi Qualcomm trees package different vendor HAL modules and configure board-specific Bluetooth headers. Use these as examples of where product inputs are selected, then use the target BSP to identify the actual service, firmware and config paths. Do not copy module names across chip generations.

Google's [GS201 product file](https://android.googlesource.com/device/google/gs201/+/fd5f4d54/device.mk) groups its Bluetooth HAL package and vendor config with Bluetooth and BLE feature declarations and a board overlay. Treat this as a product-organization example: the HAL and file names belong to GS201, and another board needs its own BSP-supported inputs.

## Test the features independently

Use one known-good accessory for each supported role. Keep the test distance and radio environment stable when comparing builds.

| Feature | Operation and recovery check |
| --- | --- |
| Discovery and pairing | Discover, pair, remove the bond, pair again and reboot. Confirm the expected device identity and bond state. |
| BLE scanning | Scan for a known advertiser, connect where supported, discover GATT services and exchange data. Repeat after Bluetooth toggle and suspend/resume. |
| Classic profiles | Test each declared profile with a matching accessory, such as HID or PAN. Confirm the profile connects and transfers its expected input or data. |
| Bluetooth audio | Test A2DP playback and HFP call audio when supported. Confirm codec negotiation, route selection, mute/volume and disconnect recovery. On Android 17 and later, test AMSCO call routing across the Bluetooth and audio HALs. See [[Bring Up the Audio HAL]]. |
| BLE advertising | Advertise the supported service, discover from a second device and connect if the product exposes that operation. |
| Coexistence | Test WLAN traffic during Bluetooth scan and active profiles. Compare throughput, packet loss and reconnect behavior with Bluetooth off under the same setup. |

Do not infer profile support from a successful HCI reset. Check the Android feature declarations, controller capability, stack configuration and end-to-end operation. The release CDD defines requirements for declared Bluetooth and BLE features; use the CDD for the target release.

## Debug the first failing boundary

Capture a focused log during one repeatable operation:

```sh
adb shell dumpsys bluetooth_manager
adb logcat -b all -d | grep -iE 'bluetooth|bt_stack|bt_vendor|hci|avc:'
adb bugreport bluetooth-bugreport.zip
```

Use service and process state to determine whether failure occurs before controller open, during HCI initialization, during discovery, during pairing/security, or in profile setup. Check kernel and transport logs for UART/USB/IPC errors, firmware load failures, timeouts and controller resets. Check the Bluetooth bugreport for stack state and controller diagnostics.

Enable HCI snoop logging only for a focused reproduction. Snoop files contain device identifiers and connection metadata; some captures can include sensitive traffic. Restrict access and remove captures after analysis. Restore normal logging after the test. Compare packet traces with stack logs and accessory behavior, then test profile completion through the connected accessory.

If Bluetooth audio fails after pairing, inspect profile negotiation and audio routing separately. If Bluetooth and Wi-Fi fail together, check shared combo-radio firmware, power sequencing and coexistence before making independent framework changes.

## Run release-matched tests

Run the target release's Bluetooth CTS modules and applicable CTS Verifier multidevice tests. CTS setup can require nearby BLE beacons. CTS Verifier requires a second compatible Android device for several Bluetooth and proximity tests. Follow the exact release test instructions and CDD for features the product declares.

Android 16 and Android 17 CTS Verifier host-side suites include Bluetooth multidevice coverage. Use the matching CTS package and its host-side setup instructions for those releases. Test profiles and recovery on physical accessories after automated checks; CTS results do not replace device-specific coexistence and suspend tests.

See Google's [CTS setup requirements](https://source.android.com/docs/compatibility/cts/setup), [CTS Verifier requirements](https://source.android.com/docs/compatibility/cts/verifier), [Bluetooth multidevice CTS Verifier](https://source.android.com/docs/compatibility/cts/ctsv-multidevice-bt) and [Android 16 CDD](https://source.android.com/docs/compatibility/16/android-16-cdd).

## Sources

- Google, [Bluetooth architecture](https://source.android.com/docs/core/connect/bluetooth)
- Google, [Bluetooth Mainline module](https://source.android.com/docs/core/ota/modular-system/bluetooth)
- Google, [Bluetooth HCI requirements](https://source.android.com/docs/core/connect/bluetooth/hci_requirements)
- Google, [Audio Managed SCO integration](https://source.android.com/docs/core/audio/sco-audio-mgmt)
- Google, [GS201 product Bluetooth integration](https://android.googlesource.com/device/google/gs201/+/fd5f4d54/device.mk)
- Google, [CTS physical setup](https://source.android.com/docs/compatibility/cts/setup)
- Google, [Bluetooth CTS Verifier host-side tests](https://source.android.com/docs/compatibility/cts/ctsv-multidevice-bt)
- Community example, [Xiaomi uke Android 15 device product](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
