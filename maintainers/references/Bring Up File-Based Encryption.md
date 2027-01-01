---
tags:
  - aosp/storage
  - aosp/security
  - aosp/bring-up
status: preliminary
---

# Bring Up File-Based Encryption

Bring up encrypted storage across the filesystem, kernel, `fstab`, first-stage mounts, `vold`, KeyMint, Gatekeeper and Verified Boot. Use the encryption format and storage layout for the exact device launch and firmware baseline. A valid `fstab` line depends on matching kernel and trusted-service support.

## Trace the required components

| Layer | Requirement | Check |
| --- | --- | --- |
| Filesystem | ext4 or F2FS with kernel fscrypt support. | Confirm the selected filesystem and the matching kernel configuration. |
| File-based encryption | `userdata` uses the product's supported `fileencryption` mode. Android 10-and-newer launches require FBE. | Compare the shipping `fstab` and release CDD; confirm the effective fstab is packaged in the ramdisk used by first-stage init. |
| Metadata encryption | Internal storage on Android 11-and-newer launches uses metadata encryption. | Confirm a metadata partition, first-stage mount/init setup, `keydirectory` and supported `dm-default-key` kernel path. |
| Key protection | KeyMint/Keymaster protects encryption keys; Gatekeeper and the TEE protect credential-bound behavior. Verified Boot binds secure key use to the trusted boot state. | Follow [[Bring Up KeyMint and Secure Authentication]] and [[Boot and Kernel Contract]]. |
| Android storage lifecycle | `vold` manages per-user DE and CE keys and volume setup. | Check boot before unlock, user unlock, user switch, credential change and reboot. |

AOSP FBE uses Linux fscrypt on ext4 or F2FS. Device Encrypted (DE) storage is available before the user enters a credential; Credential Encrypted (CE) storage unlocks after authentication. AOSP requires KeyMint/Keymaster support, Gatekeeper and KeyMint in a TEE, and Verified Boot tied to KeyMint initialization for its secure FBE implementation. Read the release's [FBE guide](https://source.android.com/docs/security/features/encryption/file-based) and [metadata encryption guide](https://source.android.com/docs/security/features/encryption/metadata).

## Identify the effective `fstab`

1. Read the exact stock build's `fstab` from the boot or vendor ramdisk. Identify which file first-stage init consumes and whether the product also has recovery-specific entries.
2. Record the `userdata` block path, filesystem, mount stage, `fileencryption` format, `keydirectory`, metadata-encryption option and hardware-inline-crypto flags.
3. If metadata encryption is present, identify the separate `metadata` partition and its mount/format sequence. Check that the key directory named by `userdata` exists under the mounted metadata filesystem with the expected owner and mode.
4. Compare the source fstab with the extracted fstab in the built boot artifact. Check that the selected file is installed at the path used by init for this SKU.
5. Keep recovery fstab and recovery crypto implementation aligned with the firmware format only when recovery is required to mount encrypted data. Recovery can use a different ramdisk and service set; validate it independently.

The `fileencryption` option sets the FBE policy format. The `keydirectory` option points to the directory used for metadata-encryption key blobs. The `metadata_encryption` option selects the dm-default-key encryption format; hardware-wrapped formats require matching kernel and hardware support. The meaning and syntax of these options follow the selected AOSP branch's `fs_mgr` implementation.

Do not change metadata-encryption mode on a device with existing userdata as a routine OTA edit. AOSP states that metadata encryption must be set up when userdata is first formatted. Preserve the established format for upgrades and treat a format change as a separate storage migration with an explicit data transition plan. Do not remove encryption flags to make `/data` mount.

## Match kernel and product configuration

For Android common kernels, AOSP documents these kernel options for FBE and metadata encryption:

```text
CONFIG_FS_ENCRYPTION=y
CONFIG_BLK_INLINE_ENCRYPTION=y
CONFIG_FS_ENCRYPTION_INLINE_CRYPT=y
CONFIG_DM_DEFAULT_KEY=y
```

If the selected product does not use inline encryption hardware, enable the kernel's inline-encryption fallback and available CPU crypto acceleration. Use the exact ACK or BSP branch configuration as the source of truth; verify the final `.config`, not only the fragment.

For hardware-wrapped keys, check the controller, kernel driver, crypto API and vendor/TEE support as a connected path. Choose `wrappedkey` or `wrappedkey_v0` only when the hardware and shipped data format support that exact mode. AOSP defines `wrappedkey` as the modern format and reserves `wrappedkey_v0` for devices that lack support for it or already launched with v0. Keep `PRODUCT_SHIPPING_API_LEVEL` aligned with the device's actual launch API because the dm-default-key interface format changed in Android 11. Do not alter the launch API to suppress a crypto initialization error.

`BoardConfig.mk` and product files must also match the real partition map, filesystem type, first-stage module set and logical partition layout. Add the storage driver and its dependencies to the correct early ramdisk if `/data` or metadata cannot be reached without them. Use [[Boot and Kernel Contract]] and [[Starter Kernel Integration]] for image and module placement.

For internal metadata encryption, verify the init ordering as well as the fstab flags. The metadata filesystem must be ready before userdata setup. Start `vold` early enough for metadata-key setup, and make the selected init flow wait for KeyMint readiness before the late `mount_all` that mounts `/data`. Check the branch's init service and trigger definitions against the effective first-stage fstab. During this mount sequence, init waits for `vold` to create the encrypted userdata mapping; avoid a service dependency that makes `vold` wait on an init property operation blocked by the same mount sequence. A KeyMint startup deadlock can therefore appear as a userdata mount failure. Follow the release-matched [metadata encryption sequence](https://source.android.com/docs/security/features/encryption/metadata#changes-to-the-init-sequence).

## Validate the full user-data lifecycle

Use a disposable device for format or encryption-transition tests. Keep normal boot validation on the supported encryption path.

- Clean format using the product's supported initialization path; confirm `userdata` mounts and encryption initializes.
- Cold boot before credential entry; verify Direct Boot-aware system behavior and DE access while CE remains locked.
- Unlock with the device credential; verify CE access, app data and user services.
- Repeat for secondary users or work profiles supported by the product.
- Change the credential through Android's supported flow; reboot and verify existing user data remains available.
- Apply an OTA that preserves the data format; verify key access, user unlock and data retention after the upgrade.
- Test recovery access separately when the product supports it; verify the recovery uses the matching filesystem, crypto libraries, KeyMint/Gatekeeper path and firmware.
- Check logs from `vold`, `fs_mgr`, KeyMint, Gatekeeper, the TEE client and the kernel for the first error in time order.

Run release-matched VTS encryption and kernel tests where available, then verify the user-visible storage lifecycle on the device. Check the test modules in the selected branch; names and coverage vary by release. A successful mount verifies the mount path. Validate Direct Boot separation, credential binding, multi-user key isolation and OTA retention through their own lifecycle checks.

On a debuggable test build, inspect the active userdata device-mapper table and run the kernel encryption VTS test:

```sh
adb root
adb shell dmctl table userdata
atest vts_kernel_encryption_test
```

The device-mapper table should show the expected `default-key` target when internal metadata encryption uses `dm-default-key`. The test checks kernel encryption behavior; keep the Direct Boot, credential, recovery and OTA lifecycle checks above as separate product tests. Use a build that supports `adb root` for the table inspection and the VTS package matched to the selected branch.

## Triage failures by layer

| Symptom | First checks |
| --- | --- |
| `/data` is absent before Android starts | Effective first-stage fstab, block path, filesystem driver, early module dependencies, metadata mount and `dm-default-key` support. |
| `vold` cannot create or load keys | Metadata key directory, filesystem permissions, KeyMint service registration, TEE/TA availability, Verified Boot state and `vold` logs. |
| Boot reaches lock screen but user data is unavailable | Gatekeeper/Weaver credential result, CE key installation, user lifecycle and `vold` logs. |
| Errors begin after a kernel update | fscrypt and dm-default-key config, inline-crypto API, storage driver, module ABI and crypto firmware. |
| Errors begin after changing fstab | Compare old and new encryption options and mount stage; restore the known data format before testing other variables. |
| Recovery cannot decrypt data but Android can | Compare recovery and normal-boot fstab, crypto libraries, KeyMint interface, TEE dependencies and vendor firmware. |

Use [[Triage First Boot Failures]] for early mount failures, [[Measure and Trace Battery Drain]] for storage-related wakeups, and [[Bring Up KeyMint and Secure Authentication]] for hardware-backed key failures.

## Public implementation examples

Google's public [Crosshatch fstab](https://android.googlesource.com/device/google/crosshatch/+/12b500667e5440345a7bd8237c38fa2839329c11/fstab.hardware) shows a Pixel userdata entry using FBE and a metadata key directory. It is an Android 12-era example; use the current target branch and device launch contract for actual flags.

The public [Xiaomi SM8550 common fstab](https://github.com/fuxi-dev/android_device_xiaomi_sm8550-common/blob/lineage-22.2/fstab.qcom) shows a Qualcomm device-family entry with F2FS, inline crypto, a wrapped-key FBE format, a metadata partition and the metadata key directory. Treat it as a community packaging example. Validate each flag against the actual Xiaomi BSP and stock fstab before use.

Xiaomi's [MIUI 12 Security White Paper](https://trust.mi.com/pdf/MIUI_Security_White_Paper_EN_May_2021.pdf) describes Qualcomm-device FBE and TEE-backed key handling. Use it for Xiaomi's documented security model; use the device's actual framework, TEE and firmware sources to determine implementation details.

## Sources

- Google, [File-based encryption](https://source.android.com/docs/security/features/encryption/file-based)
- Google, [Metadata encryption](https://source.android.com/docs/security/features/encryption/metadata)
- Google, [Hardware-wrapped keys](https://source.android.com/docs/security/features/encryption/hw-wrapped-keys)
- Google, [Crosshatch Pixel fstab](https://android.googlesource.com/device/google/crosshatch/+/12b500667e5440345a7bd8237c38fa2839329c11/fstab.hardware)
- Xiaomi, [MIUI 12 Security White Paper](https://trust.mi.com/pdf/MIUI_Security_White_Paper_EN_May_2021.pdf)
- Qualcomm community example, [Xiaomi SM8550 common fstab](https://github.com/fuxi-dev/android_device_xiaomi_sm8550-common/blob/lineage-22.2/fstab.qcom)
