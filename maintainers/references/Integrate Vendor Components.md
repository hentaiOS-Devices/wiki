---
tags:
  - aosp/vendor
  - aosp/hal
---

# Integrate Vendor Components

## Select the source and track each prebuilt

Use a supported upstream implementation when it provides the required interface on this hardware. For a proprietary component, use a source package or stock build for the exact board. helluvaOS supports proprietary BSP content in access-scoped private repositories; include required projects in the maintainer manifest and keep public device integration pointed at their checkout paths. Keep original inputs separate from generated or changed files. When a component fails, compare its source path, installed path, ABI and consumer. See [[Starter Vendor Tree]].

1. Keep extraction rules with their owning build or script, and declare only files the product uses. Limit each transformation to its intended inputs and check its output. Re-run extraction from the same package in separate staging directories and compare outputs. If a tool runs in place, run it twice and check that the second pass leaves declarations and file contents unchanged.
2. For a missing Soong variant, check name, namespace, partition and ABI before changing a binary. For a linker error, compare ELF class, needed libraries, SONAME and exported symbol versions. If the library is present, check whether the consumer's runtime linker namespace includes it. Keep ELF checks enabled. For Android 15+ upgrades, distinguish a new vendor image built without VNDK from a framework-only update that still supports an older vendor image; use [[Vendor Compatibility Contracts#Check native-library compatibility across Android 15+]].
3. Before pruning, trace product inclusion, init references, VINTF, library dependencies and runtime loads. Change the source rule and regenerate the declaration. Confirm the affected consumer still works.

## Trace one HAL instance

Follow **client → required contract → provider module → installed binary/init → VINTF declaration → registration → client operation**. Check the interface, version, instance, transport, product and partition. Check the init service name and Binder instance separately.

For launch, vendor API and FCM selection, see [[Vendor Compatibility Contracts]].
For camera provider, stream and image validation, see [[Bring Up the Camera HAL]].

- Use the interface supported by the target release and its clients. For an AIDL HAL crossing the system/vendor boundary, use stable AIDL and follow the version, stability and backend rules. Use HIDL where the upstream contract still requires it. Treat an adapter as a compatibility implementation: verify a supported operation and an unsupported operation with the correct failure response. See [AIDL for HALs](https://source.android.com/docs/core/architecture/aidl/aidl-hals).
- A manifest describes what a side provides; a compatibility matrix describes what the other side requires. Compare effective merged outputs, including ODM/SKU inputs and module fragments. Declare only implemented instances. Do not raise or lower the shipping FCM, alter a matrix, or add a dummy service to hide a mismatch. Android 16 and later do not support `<hal optional="true">`; use the selected branch's matrix and FCM rules. Change a requirement only when the owning product really changes its contract. See [VINTF manifests](https://source.android.com/docs/core/architecture/vintf/objects), [framework and device matrices](https://source.android.com/docs/core/architecture/vintf/comp-matrices), and [matching rules](https://source.android.com/docs/core/architecture/vintf/match-rules).
- At runtime, check init state and process exit before diagnosing registration. Inspect Binder services for AIDL and use `lshal` for HIDL on builds that include it. If the build lacks the tool, mark the HIDL registration check **not run**. Account for lazy startup and caller visibility. Test the feature through its client after checking registration. See [VINTF tools](https://source.android.com/docs/core/architecture/vintf/resources).

## Package and validate a provider

Follow each provider from the selected product into the final image. Check its Soong module, product inclusion, installed partition/path, init service, interface and instance, VINTF fragment, SELinux domain, runtime dependencies, and client operation. Confirm package presence in target-files, runtime registration, and a successful client operation.

Attach the service's `init_rc` and `vintf_fragments` to its installed executable module. AOSP uses these properties on HAL service modules such as `cc_binary` and `rust_binary`; Soong installs the files with the module. Current Soong's common properties also apply to `cc_prebuilt_binary`; confirm support in the selected branch's [common module](https://android.googlesource.com/platform/build/soong/+/refs/heads/master/android/module.go) and [prebuilt module](https://android.googlesource.com/platform/build/soong/+/refs/heads/master/cc/prebuilt.go) definitions. Declare each HAL instance once, either in the service's fragment or the main device manifest. For service packaging in an APEX or another container, use that container's ownership mechanism. See Google's [VINTF fragment guidance](https://source.android.com/docs/core/architecture/vintf/objects) and the AOSP [AIDL Health service example](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/health/aidl/default/Android.bp).

1. Resolve the module in the selected branch and check its namespace, enabled variant, architecture and partition-specific dependencies.
2. Inspect the packaged image for the binary, configuration, firmware, VINTF fragment and init file. Check the final merged manifests and matrices with the branch's VINTF build tools.
3. Check service startup conditions, executable and file labels, property permissions, Binder service name and interface instance. Review denial logs only after confirming the process and object labels.
4. Boot the exact artifact set. Check process state and registration, then perform a supported client operation and verify the returned result or physical behavior.
5. Retest after changing a dependency, firmware package, interface version or partition placement. Compare the result with the same hardware operation on the previous working build when the change can affect behavior.

For system/vendor-crossing properties, use the sysprop API mechanism documented by the platform branch and declare the ownership, type, access and stability contract. A property name that works at runtime can still violate the partition boundary. See Google's [system properties as APIs](https://source.android.com/docs/core/architecture/configuration/sysprops-apis).

## Build a stable AIDL HAL

For an AIDL interface that crosses the system/vendor boundary, mark each parcelable and interface type `@VintfStability`, and set `stability: "vintf"` on the `aidl_interface` module. Vendor-native services use the NDK backend and `libbinder_ndk`; do not link a vendor service to the unstable C++ `libbinder` API. Add the service instance to VINTF and associate its fragment with the service module. Freeze released interface versions and test the provider with `vts_treble_vintf_vendor_test`. See Google's [AIDL HAL requirements](https://source.android.com/docs/core/architecture/aidl/aidl-hals) and [Stable AIDL version rules](https://source.android.com/docs/core/architecture/aidl/stable-aidl).

For VINTF, manifests describe providers and matrices describe requirements. Build-time `assemble_vintf` validates XML, injects variables and checks the counterpart; inspect the generated effective files and verify them against the providers actually packaged. See [VINTF resources](https://source.android.com/docs/core/architecture/vintf/resources).

## Split common and SKU-specific manifests

Put common SoC HAL declarations in the vendor manifest. Put board or product HAL declarations in ODM manifests when the product uses an ODM partition. Use the SKU-specific manifests only for real hardware variants, and make each declared instance match a packaged service.

The runtime VINTF object selects files using two separate properties:

| Manifest | SKU property | SKU-specific path | Fallback path |
| --- | --- | --- | --- |
| Vendor | `ro.boot.product.vendor.sku` | `/vendor/etc/vintf/manifest_<sku>.xml` | `/vendor/etc/vintf/manifest.xml` |
| ODM | `ro.boot.product.hardware.sku` | `/odm/etc/vintf/manifest_<sku>.xml` | `/odm/etc/vintf/manifest.xml` |

The device manifest combines vendor and ODM manifests and their fragments. On the target, read both properties and inspect the matching image paths before debugging a missing or duplicate service; the properties select different manifests.

For generated SKU manifests, the AOSP build accepts `ODM_MANIFEST_SKUS` and per-SKU inputs such as `ODM_MANIFEST_SKU1_FILES`; `assemble_vintf` writes the resulting `/odm/etc/vintf/manifest_sku1.xml`. Follow the selected branch's variable definitions and inspect the generated image. Keep common entries in the common manifest instead of repeating them in each SKU file. See Google's [manifest file selection and merge order](https://source.android.com/docs/core/architecture/vintf/objects) and [VINTF build resources](https://source.android.com/docs/core/architecture/vintf/resources).

## Start SELinux work with the actor and object

Match an AVC denial to the failed operation by process, time, source context, target context and class. Check the actual domain and object label. If a label or domain transition is wrong, fix it at its owner before considering an allow rule. If labels are correct, grant only the permissions the calling domain needs. If a reference crosses the platform/vendor policy boundary, check which partition owns the rule and which interfaces are public.

Collect the live state from the exact build under test. Replace the process name and object paths with the values from the denial and subsystem. `ps` and `ls` show current labels; they do not replace the AVC that identifies the denied operation.

```sh
adb shell getenforce
adb shell ps -A -Z | grep -F 'service-process-name'
adb shell ls -Z /dev/example-device /sys/devices/example-node
adb logcat -b all -d | grep -F 'avc: denied'
```

Use this sequence for a policy change:

1. Identify the process domain and the exact object type, class and permission from the denial. Confirm the object has the label the driver, service or framework owner expects.
2. Put device-specific policy in the vendor or ODM policy inputs selected by `BoardConfig.mk`. Vendor policy may use exported platform-public, `system_ext`-public or product-public types. Do not reference platform-private types or copy their rules into device policy.
3. Assign each file, property, service and socket a clear labeling owner. Check for platform/vendor label collisions; one object cannot have two effective labels, and a later platform update can change which rule wins.
4. Build the selected product's complete policy with all `neverallow` checks enabled. If the platform policy owner adds a public type, update its branch-required compatibility mapping in the owning policy tree and check the vendor policy version that consumes it.
5. Repeat the original operation on the enforcing image. Confirm the operation succeeds and the same denial no longer occurs. Do not use permissive mode as evidence.

Build the complete selected product policy and its policy checks after a policy change. In the public Android 17 QPR2 AOSP tree, `system/sepolicy/Android.bp` defines `sepolicy_test` for merged file-context and precompiled-policy checks, and `sepolicy_neverallows` for the full platform, vendor and ODM policy inputs. From the configured AOSP checkout, use:

```sh
m sepolicy_test sepolicy_neverallows
```

The module names can change by branch. Check the selected checkout's `system/sepolicy/Android.bp` and build the product policy before relying on these targets. A pass checks the policy build and declared static constraints; it does not prove the runtime object has the intended label or that the feature works. Verify both on the enforcing device. See AOSP's [Android 17 QPR2 policy build definitions](https://android.googlesource.com/platform/system/sepolicy/+/refs/heads/android17-qpr2-release/Android.bp).

Use the policy source file that owns the failure:

| File | Owns | Start here when |
| --- | --- | --- |
| `*.te` | Domains, types, attributes and access rules. | A correctly labeled actor needs a specific operation on an object. |
| `file_contexts` | Labels assigned to paths at image creation or relabel. | An executable, config file, socket path or persistent file has the wrong type. |
| `property_contexts` | Property names mapped to SELinux property types; `.te` rules control access. | A property has an incorrect type or a read/write is denied. |
| `service_contexts` | Binder service names mapped to service-manager types; `.te` rules control registration and lookup. | A service cannot register or a client cannot find the expected Binder service. |
| `hwservice_contexts` | HIDL hardware-service names mapped to hwservicemanager types; `.te` rules control registration and lookup. | A HIDL provider's registration or lookup fails. |
| `genfs_contexts` | Labels for kernel pseudo-filesystems such as sysfs and procfs. | A sysfs/proc node keeps a generic or incorrect label after boot. |
| `seapp_contexts` | App process and data labels selected by package, seinfo and app attributes. | An application launches in the wrong domain or receives an unexpected data label. |

For Android 8 and later, place device vendor policy in the directories named by `BOARD_VENDOR_SEPOLICY_DIRS` in `BoardConfig.mk`. Use `BOARD_ODM_SEPOLICY_DIRS` only when policy belongs in `odm` and the selected branch's product-policy split supports it; current AOSP policy build rules require `PRODUCT_SEPOLICY_SPLIT` when this variable is used. Keep `system_ext` and product public/private policy in their own branch-supported variables. The deprecated `BOARD_SEPOLICY_DIRS` name belongs to older layouts; use the selected branch's `system/sepolicy/README.md` for accepted inputs and output locations.

Do not add multiple directories with duplicate context filenames without checking merge order. AOSP processes context files by combining matching names from the configured search path; the first matching path affects ordering. Inspect the generated policy input and the final image's context files when a duplicate rule or unexpected label appears. Pixel's public [Shusky SELinux project](https://android.googlesource.com/device/google/shusky-sepolicy/) shows that Google can give policy a separate repository and wire per-device policy from the device tree. A public [Xiaomi spes policy](https://github.com/Evolution-X-Devices/device_xiaomi_spes/blob/bka/sepolicy/vendor/file_contexts) groups explicit executable, device-node and sysfs labels by subsystem. Use that as a review example for label ownership and path specificity; derive actual paths and types from the target hardware and AOSP policy. Keep a separate helluvaOS policy repository only when it has a distinct owner or review boundary.

> [!warning] Test the action with SELinux enforcing
> Keep enforcement intact. Do not weaken neverallow rules or paste generated allow rules into policy. Compile the selected product's policy; then repeat the original action on the matching enforcing image and confirm both the result and the relevant denials.

See Google's [device policy guidance](https://source.android.com/docs/security/features/selinux/device-policy), [policy customization](https://source.android.com/docs/security/features/selinux/customize), [policy compatibility rules](https://source.android.com/docs/security/features/selinux/compatibility), and [policy build layout](https://source.android.com/docs/security/features/selinux/build). See the branch-specific [AOSP system/sepolicy README](https://android.googlesource.com/platform/system/sepolicy/+/android17-release/README.md) and [[Verify and Release]].
