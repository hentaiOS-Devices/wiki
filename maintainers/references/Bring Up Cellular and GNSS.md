---
tags:
  - aosp/telephony
  - aosp/gnss
  - aosp/hal
  - aosp/testing
status: preliminary
---

# Bring Up Cellular and GNSS

Test cellular service, IMS and GNSS as separate paths. After registration, test IMS calling on the supported carrier. Validate GNSS fixes, raw measurements and assistance features independently.

## Map cellular layers

Trace each operation from framework to modem and back:

1. **Board and modem:** modem firmware, power/reset, SIM interface, antenna/RF path and modem transport.
2. **Kernel and vendor services:** transport driver, vendor modem interface and services used by the selected Qualcomm BSP.
3. **Radio HAL/RIL:** radio configuration and per-domain services for modem, SIM, network, data, messaging and voice. AOSP has AIDL interfaces under `hardware/interfaces/radio/aidl` and legacy HIDL interfaces under `hardware/interfaces/radio/1.x`. Follow the services and versions declared by the product's VINTF manifest.
4. **Telephony framework:** subscription and SIM state, network selection and registration, signal strength, data calls, SMS, voice calls and carrier configuration.
5. **IMS:** a vendor or carrier `ImsService` provides registered IMS features such as MMTEL voice/video and SMS over IMS. IMS uses its own service and provisioning path above the radio interface.

The exact Radio HAL service set depends on the Android branch and modem implementation. Read the interface definitions, service modules, VINTF entries and VTS target in the selected checkout. Do not combine AIDL and HIDL declarations for the same radio service instance. See AOSP's [Radio HAL definitions](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/radio/aidl/) and [RIL guidance](https://source.android.com/docs/core/connect/ril).

Qualcomm products often package a vendor RIL implementation, modem service processes, QMI-facing libraries, data-path services, carrier configuration and IMS components. Treat these as one BSP set. Keep proprietary services in the access-scoped private vendor project when the public product tree only needs to select their modules and configuration.

Keep the Android radio contract separate from Qualcomm extension services. A product can expose standard `android.hardware.radio` and `android.hardware.radio.config` instances and also depend on Qualcomm services such as QTI radio, IMS radio, UIM, data, or OEM hook interfaces. Those extension services do not replace the standard framework-facing Radio HAL. Copy the exact instance names, versions, init service names, libraries and dependencies from the selected BSP; do not infer them from another Qualcomm device. The public LineageOS `sm6150-common` and `sm8550-common` proprietary manifests show two real examples of QCRIL database and AIDL radio dependencies. Use them to understand packaging shape, not as module lists for helluvaOS.

## Study product ownership examples

Google Pixel's [GS201 product configuration](https://android.googlesource.com/device/google/gs201/+/refs/tags/android-14.0.0_r2/device.mk) conditionally includes vendor telephony inputs. Xiaomi's [uke Android 15 product](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) packages Radio AIDL voice components and declares IMS support. The examples show that public product configuration selects vendor functionality while the vendor-specific implementation can remain separately owned. Their service names and modules apply to their own branch and board; use the target BSP for helluvaOS.

## Bring up cellular in stages

Use an authorized test SIM and a known coverage location. Record the device SKU, SIM slot, carrier, RAT, band and network conditions for each run.

| Stage | Check |
| --- | --- |
| Modem | Confirm the modem boots, reaches the expected state and exposes the expected transport. Check modem and vendor-service logs for boot or handshake failure. |
| SIM | Confirm slot state, card presence, PIN state, subscription identity and carrier configuration. Repeat after reboot and SIM removal/reinsert when supported. |
| Registration | Check network search, selected operator, registration state, RAT, roaming state and signal strength. Compare automatic and manual selection only when required for diagnosis. |
| Data | Establish a data call, check interface and IP configuration, then test DNS and traffic. Inspect APN and data-call setup results when registration succeeds but traffic fails. |
| SMS and voice | Test outgoing/incoming SMS and circuit-switched or IMS voice paths when supported by the carrier and SKU. Confirm call state and two-way audio; see [[Bring Up the Audio HAL]]. |
| Recovery | Toggle airplane mode, reboot, move between available coverage conditions and repeat registration/data setup. Confirm services recover without manual modem-service intervention. |

At each stage, follow the complete path: product package → installed binary/configuration → init startup → declared VINTF instance → framework client request → modem response. Check the first missing boundary. `service list` and `lshal` show registered Binder/HIDL services; `dumpsys -l` and the radio log show framework-side state. Compare the live service names to the product VINTF files and init rc files. A package being listed in `PRODUCT_PACKAGES` does not show that its service started or registered.

Useful state dumps during one reproduction:

```sh
adb shell dumpsys phone
adb shell dumpsys telephony.registry
adb logcat -b radio -d
adb logcat -b all -d | grep -iE 'radio|ril|qcril|ims|telephony|avc:'
```

Use the first failed stage to choose the owner. No modem state points to firmware, transport or vendor-service startup. A visible SIM with no registration points to radio/network selection, modem capability or carrier coverage. Registration without data points to data-call setup, APN or the vendor data path. Working data with failed VoLTE points to IMS registration, provisioning, carrier policy or the IMS service, rather than basic radio registration.

## Validate IMS as a separate service

The Android `ImsService` API is the framework boundary for IMS implementations. The system must select the trusted service through the appropriate carrier configuration or device overlay. Check its package, service manifest, direct-boot behavior, feature declaration, binding permission and runtime registration. Confirm the reported feature set matches the modem, carrier and implementation.

Check IMS registration and each supported MMTEL operation separately: voice, video, SMS over IMS and handover where supported. Exercise incoming and outgoing calls, call state transitions, mute and audio route. Test circuit-switched voice, IMS media and SMS over IMS as separate operations.

AOSP's IMS documentation states that general IMS conformance requires specialized equipment; Android tests validate how telephony framework responds to the `ImsService` API. Run the branch-matched telephony CTS tests, then validate carrier-specific registration and calls on the device. Use the carrier's approved test setup for network-facing tests. See Google's [IMS implementation guide](https://source.android.com/docs/core/connect/ims).

## Bring up GNSS independently

Trace GNSS receiver and antenna, kernel or transport support, firmware and vendor GNSS service, GNSS HAL, location framework and application request. The platform supports GNSS HAL versions through AIDL and HIDL; inspect the target branch's VINTF declarations and the actual service selected by the framework. AOSP's GNSS framework source checks for AIDL and then supports legacy HIDL versions, so follow the product's declared interface.

Test cold start and warm start under a clear, repeatable sky view. Record time to first fix, fix availability, horizontal accuracy, constellation/frequency support, and whether the result changes with assistance data and network connectivity. Repeat with the same location and comparable antenna orientation. Use indoor tests only when the expected signal conditions are defined; use open-sky results to assess receiver performance.

For raw measurements, use Google's [GNSS Logger](https://developer.android.com/develop/sensors-and-location/sensors/gnss) and GNSS Analysis tools. Raw fields such as pseudorange, carrier phase, AGC and multiple frequencies depend on chipset support. Compare fields the device advertises and reports; do not infer a HAL defect from an optional field the chipset does not provide.

Run release-matched GNSS CTS/VTS tests and provide the GNSS signal required by the CTS setup. AOSP VTS includes `VtsHalGnssTargetTest`; confirm the exact target and interface versions in the selected branch. Use the GNSS measurement report and repeated physical fixes to diagnose signal and measurement quality. See [CTS test environment setup](https://source.android.com/docs/compatibility/cts/setup), [AOSP GNSS HAL tests](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/gnss/) and [raw GNSS measurements](https://developer.android.com/develop/sensors-and-location/sensors/gnss).

## Bring up eSIM and Multiple Enabled Profiles

Treat eSIM as a hardware, modem, framework and product-package feature. The eUICC chip and modem must expose the required profile and slot operations. Android discovers a Local Profile Assistant (LPA) system app through `EuiccService`; the LPA handles profile operations and may provide the management UI. Follow Google's [eSIM implementation guide](https://source.android.com/docs/core/connect/esim-overview) for the target release and the modem's supported Radio/RadioConfig interfaces.

For a product with eSIM, check these layers:

1. Confirm the eUICC slot and card status appear through the Radio/RadioConfig implementation. Check default-profile boot, SIM power, card ID, slot mapping and modem support for profile operations.
2. Confirm the LPA package is installed as a system app and the framework resolves its `EuiccService` implementation. Check its required binding permission and the LPA UI activities when the product provides a management UI.
3. Check the product advertises only eUICC capabilities implemented by the hardware and modem. For Android 13 and later, Multiple Enabled Profiles (MEP) needs matching eUICC, modem and Radio HAL support. Google GS201 conditionally packages `android.hardware.telephony.euicc.mep.xml`; follow the same declaration rule and install it only when the product implements MEP.
4. With a carrier-approved test profile, check card discovery, profile listing, download, enable/disable, switch and delete operations supported by the product. Test physical-SIM/eSIM combinations and dual-SIM standby when the device advertises them.
5. Repeat after reboot and SIM-slot changes. Confirm the active profile reaches telephony registration, data and voice checks; profile management success alone does not test the radio path.

Run release-matched telephony CTS and applicable eUICC tests. Test profile operations with a valid lab/carrier profile and supported provisioning environment. See Google's [eSIM API overview](https://source.android.com/docs/core/connect/esim-euicc-api), [Multiple Enabled Profiles](https://source.android.com/docs/core/connect/esim-mep) and Pixel's [GS201 MEP product declaration](https://android.googlesource.com/device/google/gs201/+/refs/tags/android-14.0.0_r8/device.mk).

## Keep release checks specific

Run the branch-matched Radio HAL VTS and telephony CTS tests, then test the actual SIM, carrier and supported RATs. AOSP names its AIDL radio target `VtsHalRadioTargetTest`; the suite covers separate radio service instances and includes cases that require a present SIM. Use the test configuration and prerequisites from the selected branch. Report each operation and network condition separately: SIM detection, registration, packet data, SMS, CS voice, IMS registration, IMS voice and GNSS.

For a failure report, include the first failing stage and the relevant `dumpsys phone`, radio buffer, service registration and kernel/modem log excerpt. Keep carrier/network failures distinct from a HAL contract failure. Test each supported carrier profile, modem firmware combination and RF condition on the target device in addition to the VTS-covered interface behavior.

See [[Integrate Vendor Components]], [[Vendor Compatibility Contracts]], [[Upgrade the System and Vendor Boundary]], [[Hardware Bring-up Matrix]] and [[Verify and Release]].

## Sources

- AOSP, [Radio AIDL interfaces](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/radio/aidl/)
- Google, [RIL guidance](https://source.android.com/docs/core/connect/ril)
- AOSP, [Radio AIDL VTS](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/radio/aidl/vts/)
- Google, [IMS implementation](https://source.android.com/docs/core/connect/ims)
- AOSP, [GNSS HAL interfaces and tests](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/gnss/)
- Google, [GNSS raw measurement tools](https://developer.android.com/develop/sensors-and-location/sensors/gnss)
- Google, [eSIM implementation](https://source.android.com/docs/core/connect/esim-overview)
- Google, [eUICC APIs](https://source.android.com/docs/core/connect/esim-euicc-api)
- Google, [Multiple Enabled Profiles](https://source.android.com/docs/core/connect/esim-mep)
- Google Pixel, [GS201 product configuration](https://android.googlesource.com/device/google/gs201/+/refs/tags/android-14.0.0_r2/device.mk)
- Google Pixel, [GS201 MEP product declaration](https://android.googlesource.com/device/google/gs201/+/refs/tags/android-14.0.0_r8/device.mk)
- Community example, [Xiaomi uke Android 15 product](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
- Community examples, [LineageOS Xiaomi SM6150 common proprietary inputs](https://github.com/LineageOS/android_device_xiaomi_sm6150-common/blob/lineage-23.2/proprietary-files.txt) and [OnePlus SM8550 common radio inputs](https://github.com/LineageOS/android_device_oneplus_sm8550-common/blob/lineage-24.0/proprietary-files.txt)
