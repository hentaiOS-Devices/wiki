---
tags:
  - aosp/security
  - aosp/biometrics
  - aosp/testing
status: preliminary
---

# Bring Up Biometrics

Bring up each biometric modality through its hardware path, HAL, secure environment, framework service and user-facing enrollment flow. Fingerprint is the common device-tree example in this guide. Apply the same contract-driven method to face or another modality only when the hardware and Android release provide a supported interface.

## Identify the interface and security class

Start with the Android release's biometric HAL interface and CDD. AIDL is the preferred HAL interface where upstream provides it; use HIDL when the upstream contract for that target still requires HIDL. Do not replace a supported vendor HAL with a different interface solely because a newer interface exists. Check the sensor strength class declared by the implementation and confirm it matches the device's security evaluation and the release CDD. The class controls which framework and application authentication flows can use the sensor.

Map these owners before editing product files:

| Layer | Responsibility |
| --- | --- |
| Sensor and kernel path | Sensor power, reset, interrupt, bus, display/touch coordination and suspend behavior |
| Trusted execution environment or secure element | Biometric acquisition, matching, template protection and authentication-token flow |
| Vendor HAL and service | Android interface implementation, operation lifecycle, callbacks and sensor properties |
| Android framework | Biometric service discovery, enrollment, lockout, user switching and `BiometricPrompt` |
| Product integration | Service package, VINTF declaration, init, SELinux, feature declaration and overlays |

See Google's [Biometrics architecture and implementation guidance](https://source.android.com/docs/security/features/biometric), [authentication architecture](https://source.android.com/docs/security/features/authentication), and [AIDL HAL guidance](https://source.android.com/docs/core/architecture/aidl/aidl-hals).

## Trace the service into the product

1. Find the provider and configuration in the BSP for the exact board and Android branch. Identify the interface version, instance, service binary, dependencies, firmware, init file, data path and device nodes.
2. Add the provider to the narrowest correct product or common product file. Add a hardware feature declaration only when the physical SKU supports it. Do not advertise fingerprint or face from a package name alone.
3. Check VINTF ownership and registration. AIDL and HIDL use different service managers and inspection tools. Compare the declared instance with the provider's registered instance and the framework's expected interface.
4. Check init triggers and user-data paths. Confirm the process runs in its intended domain, opens only the required devices and files, and handles user changes and service restart.
5. Test the framework path: enrollment after device-credential confirmation, authentication from lock screen and `BiometricPrompt`, cancellation, timeout, lockout, user switch, reboot and removal of a user with enrolled templates.

For packaging and VINTF checks, use [[Integrate Vendor Components]]. For device nodes, labels and policy build, follow its SELinux workflow and verify on an enforcing build. After service registration, test enrollment, authentication and secure token use through the framework.

## Keep biometric data in the secure path

Keep raw biometric data and derived templates inside the sensor's secure isolated environment, such as the TEE or secure element, according to the implementation and CDD. Use the secure communication path required by the hardware. Protect device nodes with narrow ownership and SELinux rules. If the implementation stores encrypted metadata outside the secure environment, use a device-specific key and bind records to the user and sensor as required by the interface. Remove a user's biometric data when that user is removed or the device is wiped.

The HAL must return authentication tokens that the platform's secure authentication components can validate. Check the sensor, TEE, KeyMint and Gatekeeper contracts as a unit when authentication succeeds in the UI but auth-bound keys or protected operations fail. Do not change a biometric's declared strength to bypass framework policy or compatibility tests. Consult the release CDD and Google's [biometric security measurement guidance](https://source.android.com/docs/security/features/biometric/measure) for class and security requirements.

## Validate real operations

Use the release-matched compatibility tests. Google's biometric guidance lists CTS `BiometricManager`, CTS `BiometricPrompt`, CTS Verifier biometric tests for every supported modality, and the relevant VTS suite for interfaces with an AOSP VTS test. Check the selected branch's available modules rather than assuming test names remain unchanged.

On hardware, verify:

- Enrollment completes, reports progress and persists across reboot.
- Authentication succeeds for enrolled users and rejects a non-matching finger or face.
- Cancellation, sensor removal, timeout and lockout return the expected framework state.
- Credential confirmation, lock-screen unlock and app `BiometricPrompt` flows obey the declared strength class.
- Auth-bound KeyMint operations succeed only after the required authentication.
- User switching, user deletion, factory reset and data restore follow the platform's template lifecycle.
- Under-display sensors coordinate with display illumination and touch; side or rear sensors continue to work across suspend/resume when supported.

Keep a successful service-registration check separate from user-visible and security-behavior results. Use [[Verify and Release]] for release gates and [[Hardware Bring-up Matrix]] for the wider product check set.

## Public implementation patterns

Pixel's public [GS101 SELinux policy](https://android.googlesource.com/device/google/gs101-sepolicy/+/3be06b2/whitechapel/vendor/google/file_contexts) assigns explicit executable labels to Goodix and FPC fingerprint service variants. This demonstrates that vendor-specific binaries need device policy and labels alongside product packaging.

Xiaomi's public [uke product configuration](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) selects its fingerprint service, handler library, init file and fingerprint feature declaration together. Use this as a packaging example; select module names and configuration from the target BSP.

## Sources

- Google, [Biometrics](https://source.android.com/docs/security/features/biometric)
- Google, [Fingerprint HAL](https://source.android.com/docs/security/features/authentication/fingerprint-hal)
- Google, [Authentication](https://source.android.com/docs/security/features/authentication)
- Google, [Measure biometric unlock security](https://source.android.com/docs/security/features/biometric/measure)
- Google, [AIDL for HALs](https://source.android.com/docs/core/architecture/aidl/aidl-hals)
- AOSP, [Biometric HAL interfaces](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android16-release/biometrics/)
- Pixel, [GS101 fingerprint service labels](https://android.googlesource.com/device/google/gs101-sepolicy/+/3be06b2/whitechapel/vendor/google/file_contexts)
- Xiaomi community, [uke Android 15 fingerprint packaging](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
