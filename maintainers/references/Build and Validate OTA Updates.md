---
tags:
  - aosp/ota
  - aosp/release
---

# Build and Validate OTA Updates

Treat an OTA as a contract between product configuration, partition layout, boot control, update engine, AVB and the recovery/fastboot path. Build and test the update artifacts on the maintainer's own build environment. This guide covers package generation and device validation.

## Identify the update model

Before changing OTA configuration, inspect the shipping partition map and bootloader behavior. Record whether the product uses A/B or Virtual A/B, dynamic partitions, `fastbootd`, recovery ramdisk placement, AVB and the boot control HAL. Match these to the selected Android release and device launch design. Do not convert a product to Virtual A/B by adding one product flag; partition layout, kernel, bootloader, fstab, boot control and snapshot support must agree.

For modern devices, AOSP uses Virtual A/B: boot-critical partitions use physical slots, while dynamic partition updates use snapshots and merge after a successful boot. Android 13+ launch devices use compressed snapshots and userspace merge. Snapshot merge can resume after reboot. Read the release-matched [Virtual A/B overview](https://source.android.com/docs/core/ota/virtual_ab) and [implementation guide](https://source.android.com/docs/core/ota/virtual_ab/implement) before changing a target.

## Build the package

1. Build the exact product and save its `target_files.zip` from the distribution output. The target-files archive is the input for release package generation; do not assemble an OTA by manually zipping partition images.
2. Generate a full OTA with the branch's `ota_from_target_files` tool. Validate this package first; it can be built without a source target-files archive.
3. Generate an incremental OTA only when both the source and target target-files archives are available and the intended base build matches the source archive. Test installation from that exact base.
4. Inspect the OTA metadata and package contents. Check the precondition fields against the intended source device/build and the postcondition fields against the target product/build. For an incremental, the pre-build fingerprint or incremental build value must identify the exact source target-files build. Check the partition list against the device's update model and check that required boot, vendor boot, init boot, `dtbo`, vbmeta and dynamic partition images are represented according to the product configuration.
5. If the product signs release packages, use the release signing workflow ([[Sign and Release]]). Keep signing private keys outside build output and reports. Test-key packages are for the documented development device path.

AOSP's [`ota_from_target_files` guide](https://source.android.com/docs/core/ota/ab/ab_implement) documents full and incremental package generation. The output of this process is a signed update package; the build tree does not provide distribution or client policy. AOSP's `update_engine` applies A/B payloads, while a project may use its own local install procedure or client.

Read the package metadata before installing it. AOSP puts OTA preconditions and postconditions in `META-INF/com/android/metadata`; these fields come from product device identity, build fingerprint, incremental version and related build properties. For an A/B package, also confirm that the payload and properties files exist. Use the archive listing to see which package format the selected build produced:

```sh
: "${ota_package:?Set the OTA package path}"
unzip -p "$ota_package" META-INF/com/android/metadata
unzip -Z1 "$ota_package" | rg '^(payload\.bin|payload_properties\.txt|META-INF/com/android/metadata)$'
```

Compare `pre-device`, `pre-build` or `pre-build-incremental` with the source device/build, and `post-build` or `post-build-incremental` with the intended target. A full OTA can omit pre-build identity fields that an incremental uses; check the fields present rather than expecting one fixed set. For one package to cover several SKUs, follow AOSP's dynamic-fingerprint and OTA metadata rules. Do not broaden `pre-device` or fingerprint matching to make an image install on an unverified variant. See Google's [OTA package metadata and multi-SKU guidance](https://source.android.com/docs/core/ota/tools).

## Validate Virtual A/B configuration

Check these interfaces together before package testing:

- Product configuration inherits the release's `virtual_ab_ota.mk` inputs and includes the required update components.
- `AB_OTA_PARTITIONS` and related product settings name the partitions that the target-files package must update.
- The device has the required boot control HAL and bootloader slot behavior.
- Dynamic partition groups fit the super partition layout; fstab and first-stage mounts match the layout.
- The metadata partition is available and checked as required for snapshot state.
- Kernel snapshot, dm-user and compression support match the selected Virtual A/B mode. Required early modules load from the ramdisk.
- Boot and recovery images support the device's actual ramdisk and fastbootd design.

Do not copy flags from a different device without matching these contracts. The [AOSP build definition](https://android.googlesource.com/platform/build/+/refs/heads/main/target/product/virtual_ab_ota/) shows the product defaults. Public Xiaomi trees illustrate product-level packaging: for example, [Xiaomi fire](https://github.com/TeamWin/android_device_xiaomi_fire/blob/android-12.1/device.mk) inherits `virtual_ab_ota.mk` and includes update-engine components; [Xiaomi gale](https://github.com/Mayuri-Chan/android_device_xiaomi_gale/blob/lineage-22.2/device.mk) also declares boot-control, fastbootd and post-install inputs. Study their packaging structure, then use the AOSP target branch and the device's own partition contract for helluvaOS values.

## Device test sequence

Use a dedicated authorized test device and a known working recovery path. Updating partitions is a device state change; do not run a destructive transition as part of a documentation or build-only task.

Before any manual flash or slot operation on a Virtual A/B device, query the snapshot state through the supported fastboot interface:

```sh
fastboot getvar snapshot-update-status
```

The bootloader reports `merging`, `snapshotted` or `none`. Keep the device on the documented OTA path while a merge is active. Do not issue slot changes or wipes that conflict with the reported state; use the board's supported recovery and update procedure. See AOSP's [Virtual A/B fastboot requirements](https://source.android.com/docs/core/ota/virtual_ab/implement#fastboot-tooling-changes).

1. Install or boot the baseline build and confirm the active slot, boot-control service, dynamic mounts and current build.
2. Apply the full OTA using the same supported path maintainers will use. Check package verification and update-engine result before reboot.
3. Reboot to the target build. Confirm the expected slot and build, then exercise first-stage mounts, HAL registration and core hardware functions.
4. For Virtual A/B, check snapshot state and observe merge completion. Reboot during a non-production test only if validating merge-resume behavior; after reboot, confirm the update completes without losing the target build.
5. Test rollback by using the supported failure-injection or boot-control test path for that platform. Confirm the bootloader returns to the last bootable slot after the target fails to boot. Do not simulate failure by writing arbitrary boot metadata.
6. Test an incremental OTA from its exact source build, then test the full OTA path separately. Include data retention and recovery/fastbootd access in the result.
7. Check AVB verification and rollback-index behavior through the documented build and test-key path. Keep verified boot enabled during normal validation.

Use the target release's update-engine tools and logs to locate the failing stage: package verification, payload application, post-install, slot activation, first boot, or snapshot merge. When an update fails, retain the package result and relevant `update_engine`, init, boot-control and kernel logs. See [[Triage First Boot Failures]] for boot-stage triage and [[Boot and Kernel Contract]] for image and partition checks.

## Release evidence

For each supported update path, report the source build when applicable, target build, full or incremental package, install result, boot result, merge result, data-retention result and recovery path result. Separate checks that did not run from failed checks. Do not claim OTA support from successful package generation alone.

Use [[Verify and Release]] for CTS/VTS, AVB and release gates. Use [[Inspect Build Outputs]] to inspect the target-files archive and generated images. Use [[Plan the First Manifest]] to align the Android branch, kernel, vendor inputs and product baseline.

## Sources

- Google, [OTA updates](https://source.android.com/docs/core/ota/)
- Google, [Virtual A/B overview](https://source.android.com/docs/core/ota/virtual_ab)
- Google, [Implement Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab/implement)
- Google, [Virtual A/B fastboot tooling changes](https://source.android.com/docs/core/ota/virtual_ab/implement#fastboot-tooling-changes)
- Google, [Implement A/B updates and generate OTA packages](https://source.android.com/docs/core/ota/ab/ab_implement)
- Google, [Build OTA packages and inspect metadata conditions](https://source.android.com/docs/core/ota/tools)
- Google, [Bootloader requirements for OTA updates](https://source.android.com/docs/core/architecture/bootloader/updating)
- Google, [AVB](https://source.android.com/docs/security/features/verifiedboot/avb)
- Xiaomi community examples: [fire](https://github.com/TeamWin/android_device_xiaomi_fire/blob/android-12.1/device.mk), [gale](https://github.com/Mayuri-Chan/android_device_xiaomi_gale/blob/lineage-22.2/device.mk)
