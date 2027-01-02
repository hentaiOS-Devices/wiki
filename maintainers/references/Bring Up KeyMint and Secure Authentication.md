---
tags:
  - aosp/security
  - aosp/keystore
  - aosp/testing
status: preliminary
---

# Bring Up KeyMint and Secure Authentication

Bring up hardware-backed Android keys and user authentication as one chain: framework service, HAL, trusted application, secure storage and boot-time trust inputs. The exact HAL generation and service package depend on the Android release and BSP. Use the interface required by the target branch and the vendor implementation supplied for the board.

## Map the security chain

| Component | Role | Bring-up evidence |
| --- | --- | --- |
| `keystore2` | Android system service that exposes the Keystore APIs and routes operations to a security level. | Service starts; key operations and attestation return expected results. |
| KeyMint HAL | Hardware-backed cryptographic operations, key lifecycle, authorization enforcement and attestation. Older branches can use Keymaster interfaces. | Correct AIDL or HIDL instance, supported algorithms and security level, successful operations. |
| Gatekeeper | Verifies lock-screen credentials in a trusted environment and creates hardware authentication tokens (HATs). | Enrollment, verification, throttling and HAT validation work across reboot and user lifecycle. |
| Weaver, when present | Securely verifies lock-screen credentials with fixed slots and rate limiting. Gatekeeper still provides authentication tokens. | Correct slot behavior, timeout handling and credential-change behavior. |
| TEE or secure hardware | Runs trusted applications and protects keys, secrets and secure state. | Required firmware and trusted applications load; secure storage and communication work. |
| StrongBox, when declared | Separate secure hardware security level with its own KeyMint implementation. | StrongBox instance is present and operations report the StrongBox security level. |

Android authentication tokens flow from authenticator components through `keystore2` to KeyMint. Gatekeeper, Weaver, biometric HALs and KeyMint must agree on the token format, secure boot epoch and HMAC key path. After unlock, test an authentication-bound key operation through `keystore2` and verify the result.

Read the target release's [Keystore and KeyMint architecture](https://source.android.com/docs/security/features/keystore), [authentication architecture](https://source.android.com/docs/security/features/authentication), [Gatekeeper](https://source.android.com/docs/security/features/authentication/gatekeeper) and [Weaver](https://source.android.com/docs/security/features/authentication/weaver) documentation before changing integration.

## Trace BSP inputs and product ownership

For the exact device, Android branch and BSP, identify:

1. The KeyMint or Keymaster HAL interface and instance name, service binary, init service and VINTF fragment.
2. Gatekeeper and Weaver implementations, if supplied, including interface versions and service instances.
3. TEE client libraries, trusted applications, firmware, secure storage and required kernel drivers.
4. Bootloader inputs such as the verified-boot key, boot state, OS version and patch level supplied to secure components.
5. StrongBox or remote provisioning components only when the product declares and supports them.
6. SELinux domains, executable labels, device-node access, persistent data paths and service dependencies.

Place public product configuration and device-specific policy in their owning helluvaOS device or common platform repositories. A proprietary BSP, TEE client, TA, or service binary can live in a private repository scoped to the platform or device family. Keep package names and init/VINTF declarations aligned with that BSP; do not infer that two Qualcomm devices use the same security stack because they share a SoC family.

Check the effective VINTF manifest and compatibility matrix after all product, vendor and ODM fragments are assembled. Confirm that the declared interface, version and instance match the running provider. Use `service list` or `service check` for AIDL services and `lshal` for HIDL services. Inspect process state, init logs, SELinux denials and TEE/secure-world logs when registration or operations fail.

## Integrate the product files

- Add only the service packages required by the selected BSP to the narrowest product makefile or product package list.
- Include the matching VINTF fragment and verify each HAL declaration appears once across the merged partitions.
- Add or include the vendor init configuration that starts each service after its dependencies are ready.
- Label service executables and data paths with the intended SELinux types. Grant only the device, socket and file access required by the service.
- Preserve the required boot and secure-storage dependencies. Do not replace a missing trusted application or secure firmware with a userspace mock for a shipping product.
- Keep feature declarations consistent with actual capabilities. Do not declare StrongBox, device-ID attestation or other security features based only on the presence of a similarly named package.

Use [[Integrate Vendor Components]] for VINTF, init and SELinux workflow. Use [[Bring Up Biometrics]] when biometric authentication tokens fail to authorize KeyMint operations.

## Validate operations and compatibility

Run the release-matched VTS modules for each implemented HAL and relevant CTS Keystore/security tests. Test module names vary by branch; inspect the branch's test definitions and release test plan. Use the matching CDD to determine required security levels and declared features.

On the device, check these behaviors:

- Generate, use, delete and recreate symmetric and asymmetric keys with the algorithms the product advertises.
- Sign and verify data, encrypt and decrypt data, and check that invalid authorizations fail.
- Confirm hardware-backed keys report the expected security level. Check attestation only when the product supports the requested attestation path.
- Create an authentication-bound key. Verify it fails before authentication and succeeds after the required credential or biometric authentication.
- Enroll and verify credentials; exercise wrong credentials, retry throttling, credential changes, user removal, reboot and factory reset. These erase data, so use a test device and ask its owner first.
- If Weaver is present, test slot lifecycle and rate limiting. VTS does not cover every long timeout; inspect the trusted implementation and run suitable device tests for all configured timeout tiers.
- If StrongBox is declared, request a StrongBox-backed key and verify that operations use that security level instead of silently falling back to the TEE.
- Check file-based encryption and user data unlock after clean boot, credential change and OTA upgrade.

Keep service discovery, successful cryptographic operations, security-level claims and end-to-end user-data unlock as separate results. A service can register while its trusted application, secure storage or auth-token path is broken.

## Triage common failures

| Symptom | First checks |
| --- | --- |
| HAL instance is missing | Compare VINTF instance and version with init service registration; inspect service startup and linker dependencies. |
| Service starts but KeyMint operations fail | Check TEE driver, trusted-app loading, secure storage, boot parameters and vendor service logs. |
| Credential unlock works but auth-bound keys fail | Check HAT delivery, per-boot HMAC key agreement, authenticator IDs and KeyMint authorization state. |
| Failures begin after OTA or kernel change | Check TEE driver ABI, firmware/TA compatibility, vendor interface version and secure-storage migration behavior. |
| StrongBox request fails | Confirm StrongBox is declared, its separate service is present, and hardware provisioning and HAL instance match the release contract. |
| FBE data does not unlock | Correlate Gatekeeper/Weaver results, `vold` logs, KeyMint operations and secure-storage state; do not reset persistent security data as a first diagnostic step. |

For boot-stage ordering and vendor service failures, see [[Boot and Kernel Contract]] and [[Triage First Boot Failures]]. For OS/vendor version changes, see [[Upgrade the System and Vendor Boundary]].

## Public implementation examples

Google's public [GS201 product configuration](https://android.googlesource.com/device/google/gs201/+/76de5fed8dbf841c9c04abed461dce17c985568e/device.mk) shows product-level KeyMint-related feature configuration, while its [init file](https://android.googlesource.com/device/google/gs201/+/28382ce693c825190a271d418ea2af698e01c20f/conf/init.gs201.rc) creates a Gatekeeper data path. The corresponding [GS201 SELinux policy](https://android.googlesource.com/device/google/gs201-sepolicy/+/eaeec28/whitechapel_pro/file_contexts) labels Trusty Gatekeeper and KeyMint service executables. Read these as examples of coordinated product, init and policy ownership, not as a universal Pixel recipe.

For a Qualcomm community example, the public [Xiaomi uke Android 15 product tree](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) and its associated vendor repository show BSP-specific HAL packaging. Another public [SM6225 Xiaomi device repository](https://github.com/sapphire-sm6225/device_xiaomi_sapphire/blob/14.0/proprietary-files.txt) lists QTI KeyMint and Gatekeeper service binaries. These examples show how vendor services enter a device build; the exact interface and secure-world dependencies must come from the target BSP.

## Sources

- Google, [Keystore and KeyMint](https://source.android.com/docs/security/features/keystore)
- Google, [Authentication architecture](https://source.android.com/docs/security/features/authentication)
- Google, [Gatekeeper](https://source.android.com/docs/security/features/authentication/gatekeeper)
- Google, [Weaver](https://source.android.com/docs/security/features/authentication/weaver)
- Google, [AIDL HALs](https://source.android.com/docs/core/architecture/aidl/aidl-hals)
- Google, [Compatibility Test Suite](https://source.android.com/docs/compatibility/cts) and [Vendor Test Suite](https://source.android.com/docs/core/tests/vts)
- Pixel, [GS201 product configuration](https://android.googlesource.com/device/google/gs201/+/76de5fed8dbf841c9c04abed461dce17c985568e/device.mk), [init configuration](https://android.googlesource.com/device/google/gs201/+/28382ce693c825190a271d418ea2af698e01c20f/conf/init.gs201.rc) and [SELinux labels](https://android.googlesource.com/device/google/gs201-sepolicy/+/eaeec28/whitechapel_pro/file_contexts)
- Qualcomm/Xiaomi examples, [uke Android 15 device tree](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) and [sapphire Android 14 proprietary file list](https://github.com/sapphire-sm6225/device_xiaomi_sapphire/blob/14.0/proprietary-files.txt)
