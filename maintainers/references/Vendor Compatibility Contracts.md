---
tags:
  - aosp/treble
  - aosp/compatibility
---

# Vendor Compatibility Contracts

Record the platform SDK, device launch API, vendor API, target FCM, and kernel KMI separately. They describe different contracts. Use the value defined for each contract by the selected release and target.

| Contract | Question to answer | Evidence |
| --- | --- | --- |
| Platform and device launch APIs | What framework are we building, and what Android SDK level did the product first ship with? | Selected platform tag and original shipping product properties. Keep the device's original launch API when upgrading Android. |
| Vendor API | What system/vendor interface level is supported and required by these vendor images? | Branch-specific property generation and actual packaged properties. For branches that express the vendor API level as a date, apply the branch's rules for date-based vendor API levels. |
| Shipping/target FCM | Which vendor contracts is this device declaring to the framework? | Effective device manifest and the selected framework matrices. Check the matrix `<kernel>` requirements against the declared kernel FCM level, running kernel release and required config. |
| HAL interface version | What interface, version and instance do the client and provider both implement? | For version-frozen interfaces, inspect the frozen definitions. Check effective VINTF, registration, and client behavior. |
| Kernel KMI | Do these modules match the kernel's supported symbols and types? | Kernel and module identities, plus the ABI checks for that kernel branch; see [[Boot and Kernel Contract]]. |

For products with multiple hardware SKUs, check the vendor and ODM VINTF selectors separately: `ro.boot.product.vendor.sku` selects the vendor manifest, while `ro.boot.product.hardware.sku` selects the ODM manifest. See [[Integrate Vendor Components#Split common and SKU-specific manifests]].

See Google's [Vendor API level](https://source.android.com/docs/core/architecture/api-flags), [FCM lifecycle](https://source.android.com/docs/core/architecture/vintf/fcm), [VINTF match rules](https://source.android.com/docs/core/architecture/vintf/match-rules) and [stable AIDL rules](https://source.android.com/docs/core/architecture/aidl/stable-aidl).

## Set the target FCM for the right migration

For a new device, choose a published target FCM and implement its required HAL set before setting `manifest.target-level`. For an existing device, keep its shipping target FCM while changing the framework or porting the device. Raise the target FCM only as part of a vendor-image upgrade that implements the new level's required HALs and removes deprecated HALs. A framework upgrade alone does not rewrite the vendor contract.

Keep the device manifest's `target-level` aligned with the framework compatibility matrix level that the vendor image satisfies. Framework matrices requested for a shipping level can include optional HALs from newer FCM levels, but the shipping level itself must match. Android 16 and later do not support the `<hal optional="true">` attribute. Follow the selected branch's match rules instead of relying on that attribute. Use the level definitions in the selected branch's `system/libvintf/include/vintf/Level.h` and matrix XML files; do not carry a numeric level from another Android release.

For a framework-only upgrade, retain the vendor image's target FCM and check whether the selected framework branch still includes that matrix. Google's lifecycle page states that Android 15's `202404` FCM and later levels support the current level and six earlier levels. This window is release-scoped; inspect the selected branch's matrices and `Level.h` before relying on it. Raise `target-level` only with a vendor image that implements the new contract. Follow [[Upgrade the System and Vendor Boundary#Decide whether the vendor image must change]] for the three upgrade paths.

The public [FCM lifecycle page](https://source.android.com/docs/core/architecture/vintf/fcm) currently lists mappings through Android 16. The public [`android17-release` matrix build file](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/compatibility_matrices/Android.bp) selects level `202604` in its Android 17 release group; it adds `202704` to the Android 18 development group when `RELEASE_AIDL_USE_UNFROZEN` selects that group. Use the checked-out release's build selection, matrix XML and `Level.h` for a product decision.

Use this sequence when the build reports an FCM or HAL mismatch:

1. Read the actual vendor and ODM manifest selected for the device SKU. Check `target-level`, HAL names, versions, instances and transport using the selected branch's VINTF rules.
2. Read the selected framework, product and `system_ext` compatibility matrices. Identify the exact required provider and whether that requirement applies to the product's target level. For each matrix `<kernel>` section, check its branch, version and config requirements against the device manifest's `<kernel target-level>`, the running kernel and the kernel config.
3. Read the device compatibility matrix and framework manifest for the opposite pair. Confirm system-side services and properties have matching vendor requirements.
4. Check the packaged service binary, init entry, VINTF fragment and runtime registration. A declaration cannot supply a missing implementation.
5. Run the branch's build-time VINTF checks and inspect the final merged manifests and matrices. On a device or extracted image, run the branch's `checkvintf --check-compat` against the complete metadata root and pass the relevant SKU properties. Check both VINTF pairs and the kernel requirements selected by the target FCM.
6. Change the owning service or requirement, then rebuild and rerun the compatibility check. Do not change `target-level` or mark a HAL optional to hide a missing implementation.

AOSP checks VINTF compatibility during build, OTA package generation, boot and VTS. Host-side `assemble_vintf` validates and generates metadata; `checkvintf --check-compat` checks a complete image/device metadata root. VINTF kernel matching checks framework-declared kernel branch, version and config requirements. Kernel module KMI remains a separate kernel-to-module ABI check. Use the selected branch's `checkvintf --help` for its exact options and supply `ro.boot.product.hardware.sku` and `ro.boot.product.vendor.sku` when those selectors affect the files under test. See Google's [manifest and matrix matching rules](https://source.android.com/docs/core/architecture/vintf/match-rules), [device manifest development](https://source.android.com/docs/core/architecture/vintf/dm) and [VINTF tools](https://source.android.com/docs/core/architecture/vintf/resources).

## Read vendor API properties by release

From Android 14 QPR3, the vendor API level uses `YYYYMM` and has a release schedule separate from the SDK API level. Check the properties generated by the selected branch: `ro.board.api_level` describes the chipset software level, `ro.product.first_api_level` preserves the device's launch SDK, and `ro.vendor.api_level` describes the vendor image contract. Do not derive one value from another by hand. Vendor freeze applies to devices in the Android compatibility program when the chipset is qualified for it; do not treat it as a general ROM setting. See Google's [vendor API level rules](https://source.android.com/docs/core/architecture/api-flags).

## Separate mismatch classes

- **Manifest or matrix:** Compare the device manifest with the framework matrix and the framework manifest with the device matrix. Inspect the merged outputs, including SKU selection. Identify the exact absent, conflicting or incompatible instance before editing declarations.
- **Native dependency:** Soong module visibility, image installation, and runtime linker namespace are separate. Check whether the consumer's linker namespace exposes the installed file. Compare ABI, dependencies, symbols and partition permissions. Read the branch's [linker namespace rules](https://source.android.com/docs/core/architecture/vndk/linker-namespace) and [VNDK release notes on deprecation](https://source.android.com/docs/core/architecture/vndk); use the rules for the selected branch.
- **HIDL/AIDL migration:** Follow the interface supported by the target framework and vendor. Check frozen API definitions and test actual client requests, failures and callbacks for migrations or adapters.
- **GSI comparison:** Use a matching Generic System Image to test the system/vendor boundary on an authorized device that supports the GSI test. Test device features separately on the helluvaOS build. Follow the [GSI and CTS-on-GSI guidance](https://source.android.com/docs/core/tests/vts/gsi).

For the step-by-step workflow, use [[Integrate Vendor Components]].

## Check native-library compatibility across Android 15+

Android 15 deprecates VNDK for vendor and product images built for Android 15. Those images install vendor-available libraries in their owning vendor or product partition instead of packaging them in a new VNDK APEX. The build removes `ro.vndk.version` and `ro.product.vndk.version` for those images, and vendor snapshots no longer provide the old cross-release library set. Android keeps VNDK APEXes for vendor images built against Android 14 and earlier so a newer system can support those existing images. LL-NDK remains a supported boundary. Read the [release guidance](https://source.android.com/docs/core/architecture/vndk) for the exact framework/vendor pairing.

For a framework-only upgrade with an older vendor image, keep the vendor image's expected compatibility path and validate the actual linker configuration generated by the new system. For a vendor image rebuilt at Android 15 or later, build and install each vendor-available library from that vendor source set; do not add a new VNDK version property to recreate the old model. In both cases, do not infer compatibility from a successful link at build time.

When a native service fails to load after an upgrade, use this sequence:

1. Identify the failing executable, its partition, ELF class, `DT_NEEDED` entries, SONAME and unresolved symbol from the linker log.
2. Find the library in the built image and target-files package. Confirm the library's owning partition and the product that installs it.
3. On the running target, inspect `/linkerconfig/ld.config.txt` and the service's namespace configuration. Confirm that its namespace can reach the library through a permitted path or namespace link.
4. Compare the provider library's exported symbols and ABI with the consumer's requirements. Check whether the dependency crosses system/vendor or product/vendor boundaries and whether that edge uses a supported interface.
5. Fix module ownership, declared dependency, ABI, or interface at its source owner. Rebuild, inspect target-files, restart the service and exercise a real client operation.

Do not copy arbitrary libraries into a partition or broaden namespace search paths to hide an undeclared dependency. A linker namespace grants runtime visibility; it does not make an unstable cross-partition ABI compatible. Google documents runtime namespace generation under `/linkerconfig` in its [linker namespace guide](https://source.android.com/docs/core/architecture/vndk/linker-namespace). Public Xiaomi/Lineage device configurations show vendor libraries and VINTF inputs split into common and device-owned projects; use those trees to study packaging, then validate namespace behavior against the helluvaOS branch. See the [SM8250 common product configuration](https://github.com/LineageOS/android_device_xiaomi_sm8250-common/blob/lineage-24.0/BoardConfigCommon.mk) and [[Community Bring-up Practices]].
