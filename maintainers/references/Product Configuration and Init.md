---
tags:
  - aosp/product
  - aosp/init
---

# Product Configuration and Init

Use the simplest mechanism that lets the owner set the value and the consumer read it. Use the product's existing setting when one is available.

| Need | Mechanism | Verify |
| --- | --- | --- |
| Select packages or product identity | Product inheritance and module selection. Define a real module in Soong when it needs build metadata, dependencies or install behavior. | Confirm product selection, module variant and packaged partition. |
| Change an exposed app resource | Runtime resource overlay (RRO) that names the target package and the resource it permits the overlay to change. | Confirm installation, enabled state for the user running the test, resource mapping, and visible result. |
| Share a runtime configuration value | Use the existing typed config interface if the component provides one. For a new system property, define its type, owner, namespace and SELinux property context. | Test the actual reader/writer, including default or unset behavior; check partition access. |
| Report a hardware fact to Android clients | Expose the fact through the HAL that owns the hardware. Do not use a system property as a side channel between HALs. | Query the HAL through its client and compare the result with the physical device or driver state. |
| Start a native device service | Install the module, its matching init file and policy with the owning partition. Attach `init_rc` and `vintf_fragments` to the installed service module when the selected branch supports them. Declare VINTF only for a service contract the product provides. | Check init parsing, trigger or lazy start, domain transition, registration, then client behavior. See [[Integrate Vendor Components#Package and validate a provider]]. |
| Declare a feature | Install the relevant feature declaration only if the shipping product implements it. | Test the feature through its public surface and inspect what the product advertises. |

See Google's [product definitions](https://source.android.com/docs/setup/create/new-device), [product partition interfaces](https://source.android.com/docs/core/architecture/partitions/product-interfaces), [RRO rules](https://source.android.com/docs/core/runtime/rros), [configuration guidance](https://source.android.com/docs/core/architecture/configuration), [system property rules](https://source.android.com/docs/core/architecture/configuration/add-system-properties), and the [init language README](https://android.googlesource.com/platform/system/core/+/refs/heads/main/init/README.md). For implementation details, read the versions in the selected source branch.

## Define the service lifecycle

Choose eager or lazy startup from the service contract and client behavior. Do not invent a property trigger when servicemanager or hwservicemanager already owns lazy startup.

| Startup model | Init configuration | Check |
| --- | --- | --- |
| Eager HAL | Put the service in its intended class, commonly `class hal`; omit `disabled` when class startup should launch it. | Confirm class startup, process lifetime, interface registration and a client operation. |
| Lazy AIDL HAL | Use the branch's lazy-service pattern: `disabled`, `interface aidl <registered-instance>`, and `oneshot`. | Call the interface through its normal client and confirm init starts the service and the service stops cleanly after clients release it. |
| Lazy HIDL HAL | Use `disabled` and `interface <fully-qualified-HIDL-interface> <instance>` with the branch's lazy-service pattern. | Request the interface through hwservicemanager and confirm the expected instance starts. |
| Charger/recovery service | Give the mode its own service definition, class, binary arguments and policy as the device requires. | Test recovery or charger mode separately from the normal Android service. |

Set the service user and groups to the documented minimum for its interfaces. Let SELinux assign the service domain from the executable's `file_contexts` entry and policy transition. Add an explicit `seclabel` only when the branch's boot or service design requires it. Reserve `critical` for a service whose repeated crash must reboot the device; init applies that device-level failure action to critical services.

Init's `start` command is asynchronous. Gate client requests on the HAL's service-manager readiness and retry contract, or on an explicit synchronization mechanism documented by the service. Do not add sleeps as a readiness protocol.

For a failure, inspect the service state and provider path in order:

```sh
adb shell getprop init.svc.<service-name>
adb logcat -b all -d -s init
adb shell ps -AZ | grep '<service-name>'
adb shell service list
```

Use `lshal` for HIDL on branches that provide it. For an AIDL service, check the registered instance with `service list` or the framework's relevant `dumpsys` output. A process marked `running` can still fail registration or its client operation.

Google Pixel GS201 keeps normal Health and charger service definitions separate in its [init file](https://android.googlesource.com/device/google/gs201/+/4305bf7c/health/android.hardware.health-service.gs201.rc): the regular provider uses the HAL class, while the charger uses `class charger`, a mode-specific argument and a charger security domain. Use it to inspect ownership and lifecycle; select the service definitions required by the target branch and device.

## Keep init files with their partition owner

Put a service definition beside the partition that contains its executable: system services in `/system/etc/init`, vendor services in `/vendor/etc/init`, and board-specific services in `/odm/etc/init` when the product uses ODM. This keeps a service entry with the binary and configuration it starts. A `vendor` or `odm` init script runs filesystem and property commands under the restricted `vendor_init` SELinux context.

When a vendor init command fails, read both the init failure and its AVC denial. Then choose the correct owner:

1. For a system-owned file or property, replace the access with a stable system/vendor interface or move the operation to its system-side owner.
2. For a vendor-owned resource, define the right vendor label and grant only the required `vendor_init` permission when policy permits it.
3. For hardware facts needed by framework clients, expose them through the owning HAL instead of using system properties as an undocumented side channel.

Do not bypass Treble neverallow checks to keep a vendor script writing system-owned state. See Google's [vendor init model](https://source.android.com/docs/security/features/selinux/vendor-init) and [system property guidance](https://source.android.com/docs/core/architecture/configuration/add-system-properties).

## Initialize early hardware variants on Android 17+

Android 17 adds the built-in `init_dev_config` path for configuration that must be selected during `early-init`, before `apexd-bootstrap` and dependent services. Use this path when one system/vendor image supports hardware variants whose values cannot be selected at build time. The system `init.rc` already owns the service; the vendor supplies the implementation binary.

Integration steps:

1. Build a small vendor binary that detects the hardware variant from early-available data and writes only the declared vendor configuration properties.
2. Install the binary under `/vendor/bin` and set `ro.vendor.init_dev_config.path` through `PRODUCT_VENDOR_PROPERTIES`.
3. Mark an Android.bp binary module `bootstrap: true` because APEX-provided Bionic libraries are unavailable at this stage.
4. Label the binary `init_dev_config_exec` and grant the `init_dev_config` domain permission to set only the property types the binary owns.
5. Boot each supported SKU and verify the selected property values before consumers start. Test the service's unset-path behavior, which skips the optional binary and continues boot.

Use the target branch's [device configuration guide](https://source.android.com/docs/core/architecture/configuration) for the exact module, property and policy contract. Use this hook only for values that depend on hardware and must be available before normal service startup. Use typed configuration APIs for runtime hardware facts, and overlays or product properties for values selected at build time or during normal boot.

## Read failures in configuration order

1. Is the source selected in this product and built for its ABI/partition? Resolve the module through the product makefiles and Soong dependencies.
2. Is it actually installed? Check the final image for the selected target. For RRO, also check the target resource name and overlay policy. For properties, identify the effective writer and whether it runs before the reader.
3. Does the service start? Separate an absent init definition, an unmet trigger, a failed executable or label transition, and a process that exits after startup. Check the init service name, process name, and Binder instance separately.
4. Does it work as the caller? A visible overlay package, present property, or running service is only intermediate evidence. Test the user-visible feature or client operation.

See [[Integrate Vendor Components]] for provider and policy triage.
