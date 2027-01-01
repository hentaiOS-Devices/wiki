---
tags:
  - aosp/nfc
  - aosp/hardware
  - aosp/testing
status: preliminary
---

# Bring Up NFC and Secure Element

Treat NFC reader/writer, host card emulation, off-host card emulation and secure-element access as separate capabilities. Each path can have a different controller feature, HAL, service, routing rule and product declaration. Use the interface and framework packaging from the selected Android branch.

## Map the hardware and service paths

| Path | Owner | Bring-up evidence |
| --- | --- | --- |
| NFC reader/writer | Antenna, NFC controller, firmware/config and NFC HAL | Controller initializes; tag discovery and supported NDEF operations work |
| Host card emulation (HCE) | NFC framework, controller routing and app service | Select an AID and complete a host-based APDU exchange |
| Off-host card emulation | NFC controller routing and embedded secure element (eSE) or UICC | Route an AID to the declared secure element and complete an authorized APDU flow |
| Secure element / OMAPI | Secure-element HAL, eSE/UICC transport and framework access rules | Enumerate the intended reader and open an authorized channel |
| NFC feature declaration | Product or ODM SKU config | Framework reports only the NFC, HCE and secure-element features implemented by the SKU |

The NFC stack includes framework APIs, the NFC service, JNI/NCI stack and a vendor NFC HAL. The secure-element service is a separate interface. Android 16 adds optional NFC Services Mainline packaging in the `com.android.nfcservices` APEX. The module contains the NFC Java APIs and service, `libnfc_nci_jni.so`, and the built-in NCI stack; the vendor NFC HAL, NFC controller inputs and secure-element providers remain device integrations. When the product uses this APEX, check its package and service startup alongside the selected HAL, controller config and secure-element services. Earlier and other branch products use the packaging defined by their branch. See Google's [NFC Services module guide](https://source.android.com/docs/core/ota/modular-system/nfc-services), AOSP [NFC HAL interfaces](https://android.googlesource.com/platform/hardware/interfaces/+/android16-release/nfc/aidl/) and [Secure NFC design](https://source.android.com/docs/core/connect/secure-nfc).

## Integrate by capability

1. **Identify controller and wiring.** Use the exact board BSP to identify the controller, firmware, transport, regulators, reset and interrupt path, antenna configuration and any eSE/UICC connection. Check the controller driver and boot logs before changing Android config.
2. **Select the NFC HAL.** Match the service and interface version to the framework branch. Package the HAL, init service, VINTF declaration, vendor config and firmware inputs from the supported BSP. Check that the service instance matches the effective manifest and registers after boot.
3. **Configure the NCI stack.** Keep controller-specific NCI configuration with the owning board or vendor tree. Check that the file installed into the final image matches the path the selected stack reads. Do not transplant another controller's RF, routing or polling values.
4. **Add secure-element services separately.** Identify whether the product has eSE, UICC, or both. Package only their supported HAL/services and OMAPI feature declarations. Match each declared instance and reader to real hardware and access rules.
5. **Declare features per SKU.** Put NFC, HCE, HCE-F, eSE and UICC declarations in the partition and SKU manifest used by that product. Do not infer HCE or off-host support from an NFC controller's presence. Check that Settings and applications observe the intended feature set.
6. **Check SELinux and startup.** Follow the service executable, config files, firmware, device nodes and sockets through file contexts, init transitions and policy. Run with enforcing policy and check the intended operation after service registration.

For product inclusion, init, VINTF and SELinux, use [[Integrate Vendor Components]] and [[Product Configuration and Init]]. For board/SKU ownership, use [[Design a Device Tree]] and [[Vendor Compatibility Contracts]].

## Functional test sequence

Test each advertised operation on the physical SKU with a known-good tag, card, reader or second device:

1. Toggle NFC off and on, reboot, and confirm service and controller recovery.
2. Read supported tag technologies and NDEF records. Repeat discovery and removal to check field-off behavior and ensure the service returns to idle.
3. Test each advertised HCE mode with a reader that supports the relevant technology. Verify AID selection, APDU responses, timeout and app/service switching.
4. For Secure NFC, confirm the controller supports NCI 2.0 and add only the supported `ro.boot.hardware.sku` values to the NFC overlay's `config_skuSupportsSecureNfc` resource. Test the Settings control and verify off-host card emulation is blocked while the screen is locked, the screen is off, or the device is powered off. Pixel shiba's [NFC overlay](https://android.googlesource.com/device/google/shusky/+/66faa9c/shiba/overlay/packages/apps/Nfc/res/values/config.xml) shows the SKU resource pattern; use helluvaOS target SKU values and hardware support.
5. Test eSE and UICC access independently. Verify reader enumeration, access-rule enforcement, channel open/close and expected failures for unauthorized access.
6. Repeat key operations after suspend/resume, screen-off, airplane mode, user switch and system update where the product supports those transitions.

Use CTS and the branch's NFC and Secure Element VTS modules. CTS Verifier includes manual NFC tests and may require a second Android device with a known HCE implementation; follow the matching [CTS Verifier setup](https://source.android.com/docs/compatibility/cts/verifier). NFC VTS includes behavior-change tests on branches that provide them. Run Secure Element VTS with NFC in the state required by that branch's test instructions; AOSP test changes explicitly disable NFC before Secure Element VTS cases to avoid controller contention.

## Triage by layer

| Symptom | Inspect |
| --- | --- |
| NFC toggle fails or service is absent | Product package, Mainline branch packaging, init, VINTF, SELinux and service logs |
| HAL starts but controller does not initialize | Firmware/config paths, transport, reset/IRQ, regulators, kernel driver and NCI logs |
| Reader works but HCE fails | Declared HCE feature, AID routing, NCI routing config, screen state and application service |
| HCE works but off-host path fails | eSE/UICC service, OMAPI reader, AID route, access rules and controller routing |
| Duplicate or missing secure-element readers | Effective vendor/ODM manifests, service instances, SKU properties and feature XML |
| Behavior differs after NFC service update | NFC Services module version, vendor HAL compatibility and controller-specific config |

Capture `dumpsys nfc`, NFC service logs and available kernel/controller logs around one operation. Match timestamps to an actual tag/card transaction. Do not use successful UI toggling as proof that RF discovery, HCE or secure-element access works.

## Public product patterns

Google's [Pixel pantah product file](https://android.googlesource.com/device/google/pantah/+/3cc2927e27b1adb26434616c2cb366804c79055d/device-panther.mk) packages the NFC service and controller configuration, secure-element services, separate OMAPI feature declarations, and separate NFC and secure-element VINTF manifests. This is a clear example of splitting NFC and secure-element ownership.

Xiaomi's [uke Android 15 product file](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) separately selects NFC and secure-element interfaces/services, NXP components, overlays and eSE/UICC/NFC feature declarations. Treat these names as specific to that board and branch. For helluvaOS, preserve the same capability separation and use the target BSP's provider.

## Sources

- Google, [NFC Services Mainline module](https://source.android.com/docs/core/ota/modular-system/nfc-services)
- Google, [Secure NFC](https://source.android.com/docs/core/connect/secure-nfc)
- Pixel, [shiba Secure NFC SKU overlay](https://android.googlesource.com/device/google/shusky/+/66faa9c/shiba/overlay/packages/apps/Nfc/res/values/config.xml)
- Google, [CTS Verifier tests and setup](https://source.android.com/docs/compatibility/cts/verifier)
- AOSP, [NFC AIDL interface](https://android.googlesource.com/platform/hardware/interfaces/+/android16-release/nfc/aidl/)
- AOSP, [Secure Element VTS](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/secure_element/aidl/vts/)
- Pixel, [pantah NFC and secure-element product config](https://android.googlesource.com/device/google/pantah/+/3cc2927e27b1adb26434616c2cb366804c79055d/device-panther.mk)
- Xiaomi community, [uke Android 15 NFC product config](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
