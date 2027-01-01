---
tags:
  - aosp/device-tree
---

# Design a Device Tree

## Review a proposed tree change

Before adding a file or build flag, trace its consumer and owner:

1. **Product choice:** Does this change select an output product or customize one board? Keep product registration and product identity in product files. Put physical board and boot/image facts in `BoardConfig.mk`.
2. **Module packaging:** Does the module declare its own install partition and dependencies? Inspect the built output to confirm its destination. Do not infer the destination from the source repository path.
3. **Partition boundary:** Does the consumer cross `system`, `system_ext`, `product`, `vendor` or `odm`? Check the allowed ABI and interface for that pair. Use Stable AIDL, VINTF, typed sysprop APIs or documented configuration schemas where the boundary requires them.
4. **Configuration:** Use an existing typed interface first. For resource changes, target existing overlayable resources and follow branch-matched OverlayConfig policy. For system properties, define a typed context and permissions as documented by AOSP.
5. **Feature declarations:** Advertise only hardware and behavior the product implements. Confirm the user-visible feature works on the target SKU.
6. **Reuse:** Extract common code when multiple supported products consume the same behavior. Keep board-specific calibration, partition facts and hardware wiring in the board owner.

For AIDL, use a frozen version and compatibility checks for interfaces that cross independently updated partitions. For VINTF, compare effective manifests and matrices with the provider that the image packages. See AOSP's [Stable AIDL](https://source.android.com/docs/core/architecture/aidl/stable-aidl), [VINTF matching](https://source.android.com/docs/core/architecture/vintf/match-rules), [RRO](https://source.android.com/docs/core/runtime/rros) and [product partition](https://source.android.com/docs/core/architecture/partitions/product-partitions) guidance.

Here, *device tree* means the Android product and board configuration repository. Select the DTB or DTBO in the device tree; keep Linux hardware definitions with the kernel or board sources. See [[Kernel Device Tree Source]] for DTS ownership and validation.

Before writing a board configuration from firmware behavior, extract the matching stock boot/vendor-boot DTB and DTBO table, then compare their selected IDs and overlays with the running device's merged tree. See [[Kernel Device Tree Source#Derive the board inventory from stock images]].

For a concrete one-board layout and copyable Make files, see [[Starter Device Tree]].

## Give each setting one owner

| Layer | Put here | Check |
| --- | --- | --- |
| Product registration | `AndroidProducts.mk`: register product makefiles; add shortcuts for build targets maintainers use, with the selected branch's lunch syntax. | Build selects the intended product. |
| Product makefile | Product identity, inherited configurations and product-specific package choices. | Product resolves to the correct `PRODUCT_DEVICE`, packages and variants. |
| Device configuration | A makefile such as `device.mk` for hardware package selection, copy rules and config. This filename is a convention. | Each file has a clear destination and owner. |
| Board configuration | `BoardConfig.mk` and explicit common includes for architecture, kernel/boot integration, and image layout. | Check the resolved board configuration for device-specific values. |
| Module definitions | `Android.bp` for supported Soong modules; keep a branch-required Make definition until the branch supports its Soong equivalent. | Check dependency, visibility, ABI and intended partition. |
| Common tree | Share proven SoC or family configuration. Keep board and SKU differences with the device; keep helluvaOS product features in a helluvaOS product layer. | Build at least one other affected product when changing a common layer, or state that it is unverified. |
| Vendor and kernel | Keep vendor extraction/prebuilt generation and kernel/module production with their owners. The device configuration consumes their outputs. | Manifest and artifact identities match the selected target. |

Google's [Add a new device](https://source.android.com/docs/setup/create/new-device) explains the product/board split. Use its older examples to see which file owns each setting. Use the selected branch's lunch syntax and file definitions. See [[Google Device Tree Patterns]] for traced Pixel examples and the helluvaOS starter layout.

## Separate build products from runtime hardware SKUs

Use these terms for different choices. A single device can have multiple lunch products, multiple build variants and multiple hardware SKUs. They select different parts of the build and boot configuration.

| Choice | Selected when | Put differences here | Example |
| --- | --- | --- | --- |
| Product (`PRODUCT_NAME`) | The maintainer chooses a lunch target. | Product makefile and explicit product fragments. | Separate AOSP and helluvaOS product composition, or regional package sets. |
| Board (`PRODUCT_DEVICE`) | The product resolves board configuration at build time. | `BoardConfig.mk` and board-specific includes. | Different boot header or partition layout gets a separate board configuration. |
| Build variant (`user`, `userdebug`, `eng`) | The maintainer selects the build type. | Build-type defaults and debug/release policy. | Read radio, storage and panel SKU from device and firmware inputs; the build variant selects debug/release behavior. |
| Hardware SKU | The bootloader and device report the physical configuration at runtime. | SKU-specific VINTF manifests, DTB/DTBO selection, hardware configuration and permitted runtime overlays. | A board revision or modem configuration changes the selected hardware description. |

Apply this sequence:

1. Register a product makefile for each supported software output whose package set, product identity, framework configuration or release behavior differs. Keep the same `PRODUCT_DEVICE` when products use the same board and boot/image contract.
2. Give a board its own `BoardConfig.mk` when the physical board has a different build contract, such as boot image format, partition layout, kernel target or architecture. Share SoC fragments only for settings that remain correct for every consumer.
3. Keep physical runtime selection in the bootloader, VINTF, kernel DT/DTBO or subsystem's documented configuration path. Do not create separate lunch products for hardware differences selected after boot.
4. Use a product overlay for framework resources only when the product must ship different resource values. An RRO does not select a kernel DTB, change driver wiring or replace a board-specific VINTF declaration.
5. Build every registered product and inspect its final packages, partition placement, effective VINTF files and boot artifacts. Exercise each supported physical SKU whose runtime selection differs.

Google's AOSP device guide uses the `marlin`/`sailfish` Pixel family to show two product makefiles registered from one device configuration. Google's public [Pixel 8 family tree](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/AndroidProducts.mk) similarly registers multiple products and keeps per-device board configuration under the shared family tree. Adopt explicit registration and shared hardware ownership; keep each helluvaOS lunch target limited to products maintainers build and validate. See the [AOSP product/board guide](https://source.android.com/docs/setup/create/new-device), [[Product Configuration and Init]], [[Integrate Vendor Components#Split common and SKU-specific manifests]] and [[Kernel Device Tree Source]].

## Keep Soong namespace scope explicit

Use a Soong namespace when independent trees need the same module name. Use module `visibility` to control which packages can depend on a module; namespace and visibility solve different problems. Add a namespace to `PRODUCT_SOONG_NAMESPACES` only when Make-based product configuration must reference Soong modules inside it. Make has no namespace model, so exposing two namespaces that define the same module name can fail the build. Keep the exported namespace list limited to the product's required modules. See Google's [Android.bp namespace guidance](https://source.android.com/docs/setup/reference/androidbp#namespace-modules) and the branch's [Soong README](https://android.googlesource.com/platform/build/soong/+/refs/heads/android17-qpr2-release/README.md#referencing-modules-in-makefiles).

## Enforce partition ownership

Use the selected branch's interface checks to catch packages and dependencies that cross partition boundaries without a declared contract. Google's [product partition guidance](https://source.android.com/docs/core/architecture/partitions/product-interfaces) defines three separate controls:

| Control | What it checks | Adoption rule |
| --- | --- | --- |
| `PRODUCT_ENFORCE_ARTIFACT_PATH_REQUIREMENTS := strict` | Keeps modules inside the artifact paths owned by the makefile that includes them. | Enable it with the matching system/product makefile ownership. Resolve path failures by moving module inclusion to the owning makefile or installing to the correct partition. Keep exceptions explicit and small. |
| `PRODUCT_PRODUCT_VNDK_VERSION := current` | Selects product variants and native product-interface checks in branches that use this setting. | Follow the branch default. Current AOSP build source sets it to `current` from Android V. Fix missing product variants or dependencies at their module definitions. Do not add legacy VNDK properties to Android 15+ vendor/product images; AOSP removed the VNDK version properties for those images. |
| `PRODUCT_ENFORCE_PRODUCT_PARTITION_INTERFACE := true` | Enforces product-partition Java API restrictions. | Check the branch's default before setting it. Current AOSP build logic derives it from shipping API rules. Product apps and libraries must use public or system APIs. |

With the branch's checks active, build the product and inspect linker behavior. An allow-list entry must name the module and have an owner-approved partition reason. Do not use an allow-list to conceal an incorrect module owner or an unsupported cross-partition dependency. See AOSP's [VNDK deprecation rules](https://source.android.com/docs/core/architecture/vndk), [product interface enforcement procedure](https://source.android.com/docs/core/architecture/partitions/product-interfaces), and the Android 17 QPR2 [`product_config.mk`](https://android.googlesource.com/platform/build/+/refs/heads/android17-qpr2-release/core/product_config.mk) for branch behavior.

For a new product or a tree that still has broad cross-partition dependencies, establish the boundaries in stages:

1. Define the system-owned packages in a system product makefile. Enable artifact-path requirements for the paths that makefile owns. Move modules into their owning makefile or correct their install partition before considering an allow-list.
2. Enable product native variants with `PRODUCT_PRODUCT_VNDK_VERSION := current` when the branch uses this setting. Add `product_available: true` or `product_specific: true` only to modules that are valid product dependencies. Move HIDL modules that must be visible to system into `system_ext` when the interface owner allows it.
3. Build, boot, and inspect runtime linker failures. Resolve missing `shared_libs` or `required` declarations at the module that consumes them. Confirm affected services and apps run after the change.
4. Enable Java product interface checks with `PRODUCT_ENFORCE_PRODUCT_PARTITION_INTERFACE := true` when the branch does not already enable them. Fix hidden API use or incorrect `sdk_version` boundaries, then test the affected app path.
5. Keep the checks enabled after the product passes build and runtime validation. Repeat the affected boot and feature checks after changes to module availability, install partition, or dependencies.

For helluvaOS, inherit the selected branch's AOSP base definitions for the target's form factor and add only the project features and hardware configuration that the product needs. Define hardware once and keep product settings separate from board flags. If a local change needs to modify AOSP platform code, record why the product, overlay, module, or vendor layers cannot own it.

If two regional products share a board, register each product makefile in `AndroidProducts.mk`. Both set the same `PRODUCT_DEVICE` so the build selects one `BoardConfig.mk`. The two products inherit the same hardware packages and select their own regional overlays. If a third product uses a different board and partition layout, give its board a separate configuration and share only the SoC settings that still apply.

## Establish the boot and partition contract

1. Identify board revision, original launch Android version, target platform, stock build, slot scheme, boot image layout, filesystem types and logical partition groups. For an existing device, derive these from known stock artifacts and supported source for the exact model.
2. Assign each component to its owner. Use vendor for SoC components. Use ODM for board-specific components on devices with an ODM partition. Put platform and product customization in the framework-side partition defined for it. Check the allowed interface when a native dependency crosses a partition. See [partition roles](https://source.android.com/docs/core/architecture/partitions).
3. Match fstab, first-stage mount inputs, boot ramdisks, partition group limits and OTA configuration to that contract. For dynamic partitions, check the actual group capacities and distinguish logical partitions inside `super` from bootloader-read physical partitions. See [dynamic partition implementation](https://source.android.com/docs/core/ota/dynamic_partitions/implement).
4. If using GKI, match the kernel branch and KMI to the vendor modules. Verify the module locations, load lists, dependencies and first-stage requirements. Check module ABI compatibility against the actual kernel build. See the [GKI overview](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image).

## Build in reviewable steps

Register the product, then establish the [[Boot and Kernel Contract]], then add hardware subsystems by owner. Use [[Product Configuration and Init]] to select a configuration mechanism. Keep profile-only packages and debug settings out of common production configuration. Use [[Integrate Vendor Components]] for subsystem integration and [[Hardware Bring-up Matrix]] to select acceptance checks.
