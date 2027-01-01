---
tags:
  - aosp/testing
  - aosp/release
---

# Verify and Release

## Compatibility and update evidence

Build and hardware checks answer different questions. AOSP's compatibility process separates implementation, CDD compliance and CTS results. Use the release-matched CDD to identify requirements, CTS to test framework/API compatibility, and VTS to test HAL and kernel contracts. Run the VTS compliance plan for compliance results; report optional VTS quality tests separately. CTS Verifier adds manual checks and its setup guide requires a DUT that has passed CTS. Map each applicable CDD requirement to a named automated test or physical operation in [[Hardware Bring-up Matrix#Map CDD requirements to evidence]]. A suite pass does not cover a physical condition that the test does not exercise. See Google's [compatibility overview](https://source.android.com/docs/compatibility/overview), [CDD and compatibility](https://source.android.com/docs/compatibility), [CTS](https://source.android.com/docs/compatibility/cts), [VTS](https://source.android.com/docs/core/tests/vts), [VTS HAL testability](https://source.android.com/docs/core/tests/vts/hal-testability), and [CTS Verifier requirements](https://source.android.com/docs/compatibility/cts/verifier).

### Check VTS HAL test selection

VTS decides which HAL compliance tests apply from the effective vendor manifest, including the ODM manifest selected for the device SKU. A declared provider is in the compliance test scope. Before treating a HAL test as inapplicable, inspect the merged manifest and confirm whether the device provides that interface and instance. Do not remove a provider declaration to suppress a failing test; fix the provider or correct an inaccurate declaration at its owner. Check the framework compatibility matrix as well: it states which HALs the selected framework requires, while the device manifest states which providers the vendor image supplies.

For a HIDL HAL, use the release-matched VTS package's `vts_testability_check` to see whether the compliance plan considers that HAL testable:

```bash
vts_testability_check -c -b 64 android.hardware.example@1.0
```

Replace the example HAL with the exact interface and version under investigation. The checker reports manifest-derived testability. Confirm runtime registration and a real client operation separately. Use the selected release's VTS test module and manifest tools for AIDL HALs. See AOSP's [HAL testability workflow](https://source.android.com/docs/core/tests/vts/hal-testability), [[Vendor Compatibility Contracts]] and [[Integrate Vendor Components]].

For OTA support, derive the update model from the device's partition and bootloader design. Virtual A/B writes dynamic-partition changes through snapshots and merges them after a successful boot. Test package verification, installation, slot transition, first boot, merge completion, rollback behavior and data retention as separate observations. Check the update partition list against the built images and the actual product's update configuration. See [Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab), [A/B implementation](https://source.android.com/docs/core/ota/ab/ab_implement) and [[Boot and Kernel Contract]].

Use [[Build and Validate OTA Updates]] for target-files inputs, full and incremental package generation, and the device test sequence.

For an AVB failure, inspect vbmeta descriptors, verification state and rollback-index behavior on the image under test. Do not publish private signing material. Validate test-key images only through the project's documented test-device flow. See Google's [AVB documentation](https://source.android.com/docs/security/features/verifiedboot/avb).

## SELinux and signing release gates

Build the exact release product's SELinux policy and require all `neverallow` checks to pass. Review new denials against the operation, process domain, object label, class and requested permission. Correct labeling or domain transitions at their owner. Add narrow rules only for the documented actor-object operation. Keep vendor policy under the device/vendor policy inputs and use platform-public policy as a compatibility API. New public types add a compatibility obligation and need the branch-required mapping. See [SELinux customization](https://source.android.com/docs/security/features/selinux/customize), [policy compatibility](https://source.android.com/docs/security/features/selinux/compatibility) and [[Integrate Vendor Components]].

Use your own release keys for release builds and test keys for development builds. See [[Sign and Release]]. A key rotation or OTA certificate change needs an upgrade test from an image that trusts the previous key. Keep private key paths and secret material out of logs and shared artifacts. See Google's [release signing guide](https://source.android.com/docs/core/ota/sign_builds).

Use results from the product and artifact you are reporting on. Mark unavailable checks **not run**, failed checks **failed**, and out-of-scope checks **not applicable**.

| Layer | Check | Verify separately |
| --- | --- | --- |
| Host | Compile the changed module or run the focused fixture. For a regression, compare a known failing input with the fixed input. If either input is missing, record which one. | Installed files and the feature on the device. |
| Packaging | Build the product under test. Inspect target-files or the final image for changed files, install paths, properties, labels or fragments. Check VINTF against those same target files. | Service startup and hardware behavior. |
| Physical | Identify authorized device and running build; record boot, registration and the caller's feature result. Exercise a nearby unaffected path. | Compatibility testing and upgrades from supported releases. |
| Release | Use the release's CDD and declared features to select CTS, VTS, and manual checks. Run those checks on the release build. Test the install and update paths included in the release checks. | Configurations and OEM variants outside the tested set. |

Google publishes release-specific [Android compatibility requirements](https://source.android.com/docs/compatibility), [VTS coverage](https://source.android.com/docs/core/tests/vts), and [Atest](https://source.android.com/docs/core/tests/development/atest) for focused local tests. CTS tests Android compatibility; VTS targets vendor interfaces, kernel and related requirements. Record the exact suite coverage. Track GMS approval separately from AOSP compatibility.

## Find the first runtime failure

For excess CPU work or latency, use [[Trace CPU and Scheduling]]. For retained allocations, growing buffers, or memory pressure, use [[Find Memory Growth and Leaks]].

For late frames or graphics regressions, start with [[Profile GPU and Frame Drops]]. For increased power use, start with [[Measure and Trace Battery Drain]].

For a booted device, list attached devices with [ADB](https://developer.android.com/tools/adb), then enter the authorized device's serial. ADB's `-s` option and Atest's `-s` option both select one device by serial; [`ANDROID_SERIAL`](https://developer.android.com/tools/variables#android_serial) selects that device for ADB-based tools that do not take an explicit serial. Keep these commands in the same shell session as later test commands. Check the device and running fingerprint against the product and artifact you intended to test. Use the product's approved method to confirm the hardware SKU separately. Keep serials out of shared reports.

```bash
adb devices -l
read -r -p 'Authorized test device serial: ' test_serial
test -n "$test_serial" || { printf 'A device serial is required.\n' >&2; exit 1; }
export ANDROID_SERIAL="$test_serial"
adb -s "${test_serial:?Set the authorized test device serial}" shell getprop ro.product.device &&
  adb -s "$test_serial" shell getprop ro.build.fingerprint &&
  adb -s "$test_serial" shell getprop sys.boot_completed
```

A device with working ADB still needs a framework boot check and the affected feature test. If ADB is unavailable, record the last observable stage and start at [[Boot and Kernel Contract]].

1. Record the scenario, product, fingerprint, boot/time, and last working state. Use an existing report first. Select the actual test device before collecting logs.
2. Inspect the first evidence of failure at each layer: boot/mount logs for a first-stage failure; init and tombstones for a crash loop; registration for a missing service; a matching AVC for permissions. Symbolize a native crash with files whose build IDs match the crash. Keep prior-boot records separate from the current boot.
3. Re-run the same operation after the fix. Verify the result and the original failure signature. Report exactly what the test exercised.

## Check release artifacts and updates

For maintainer build, suite selection and update checks, see [[Maintainer Builds and Release Checks]].

Before installing a candidate, inspect the exact files with [[Inspect Build Outputs]]. Confirm the supported install procedure for the exact SKU, including the required firmware baseline, data impact, and recovery path. For data you need to keep, verify the backup and how you would restore it before proceeding. For erase tests, use a device with disposable data. If the install or recovery procedure is missing, mark the install test **not run**.

- Use the product's supported release signing pipeline and reserve test keys for development builds. Keep private keys out of shared artifacts. See [Sign builds for release](https://source.android.com/docs/core/ota/sign_builds).
- Check partition/group size limits, expected signed artifacts, compatibility, and the update preconditions of the actual installed baseline. Test a clean install and supported upgrades separately on authorized devices. For incremental OTA, test from the exact supported source build. For Virtual A/B, confirm the new build boots and the snapshot merge completes. If the release test plan includes interrupted or rejected updates, follow the supported recovery procedure and record the result. See [Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab).
- Keep an identified previous-good artifact and approved recovery path. Verify that the device supports a downgrade before using an older image. Use project authorization before changing a device, signing setup, or release state.

## Record the outcome

Use one row per check: **claim · product/build/artifact · test or observation · result · remaining gap**. Include the known-good comparison when the claim is a regression fix. If hardware is unavailable, name the first blocked check and state what it measures.
