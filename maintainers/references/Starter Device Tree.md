---
tags:
  - aosp/device-tree
  - helluvaos/planning
status: preliminary
---

# Starter Device Tree

## File ownership rules

Follow the branch's [AOSP new-device structure](https://source.android.com/docs/setup/create/new-device): `AndroidProducts.mk` registers product definitions, the product makefile names the product and inherits shared configuration, `device.mk` selects device-specific packages and files, and `BoardConfig.mk` sets board build and image properties. Keep those roles visible in the real tree. Add shared fragments only when products on the same hardware family use them; give each shared fragment a clear owner.

Use `Android.bp` for new native modules and declare module namespace, visibility, architecture, partition variant and dependencies. If Make product configuration must reference a Soong namespace, add the namespace to the branch-required `PRODUCT_SOONG_NAMESPACES` list. Check the selected branch's [Android.bp reference](https://source.android.com/docs/setup/reference/androidbp) because conversion and module rules change over time.

Do not infer image settings from a nearby product's codename. Derive boot header, `vendor_boot`/`init_boot`, DTB/DTBO, recovery, slot and dynamic partition settings from the target's boot contract and stock images. AOSP's [boot header reference](https://source.android.com/docs/core/architecture/bootloader/boot-image-header) defines release-specific formats; the device launch design determines which one applies.

These four templates use a fictional tablet: manufacturer `examplecorp`, board codename `exampletab`, and product `helluva_exampletab`. The two Make errors stop the build until you fill in the missing inputs.

## First board layout

Read these paths from the root of the future Android checkout. Start with these four files. Add hardware files and external projects only when there is a specific consumer.

```text
device/examplecorp/exampletab/
├── AndroidProducts.mk       # Register the lunch product.
├── helluva_exampletab.mk    # Compose the product and select the board.
├── BoardConfig.mk           # Define the board and its image/boot contract.
└── device.mk               # Select hardware packages and configuration.
```

The two paths through the build are:

- **Product:** `AndroidProducts.mk` → `helluva_exampletab.mk` → selected AOSP base and `device.mk`.
- **Board:** `PRODUCT_DEVICE := exampletab` → `device/examplecorp/exampletab/BoardConfig.mk`.

The directory and the product's `PRODUCT_DEVICE` must agree for this conventional layout. Register another product for a different feature set only if it represents a supported target. If it runs on the same board, share the existing `BoardConfig.mk`. See Google's [Add a new device](https://source.android.com/docs/setup/create/new-device) and [[Google Device Tree Patterns]].

Extend this example with [[Starter Vendor Tree]] when the device needs vendor inputs and [[Starter Kernel Integration]] once the kernel and boot contract is known.

## Copyable Make templates

### AndroidProducts.mk

```makefile
PRODUCT_MAKEFILES := $(LOCAL_DIR)/helluva_exampletab.mk
```

Register the product first. Add a `COMMON_LUNCH_CHOICES` shortcut only after the branch's accepted release configuration and variant are known. Register the product in the file above before adding its lunch shortcut.

### helluva_exampletab.mk

```makefile
# Replace this line with the inherit-product calls for the selected AOSP base.
$(error exampletab: select the AOSP product base for this branch and device)

$(call inherit-product, device/examplecorp/exampletab/device.mk)
$(call inherit-product, vendor/helluva/products/helluva_tablet.mk)

PRODUCT_NAME := helluva_exampletab
PRODUCT_DEVICE := exampletab
PRODUCT_BRAND := ExampleCorp
PRODUCT_MODEL := Example Tablet
PRODUCT_MANUFACTURER := ExampleCorp
```

[[Add a Device]] has the complete file with the AOSP base for helluvaOS, and [[Product Files]] has the file for a phone or a foldable. Put the choices for this device in `device.mk`.

### BoardConfig.mk

```makefile
# Replace this error with the verified board configuration before building.
$(error exampletab: define the board ABI kernel boot and partition contract)

# Board inputs to record before enabling the target:
# - Target architecture and supported userspace ABIs.
# - Kernel distribution output or prebuilt, modules, and DTB/DTBO inputs.
# - Boot image format, ramdisk placement, and recovery layout.
# - Partition sizes, filesystems, logical groups, and update scheme.
```

Use [[Boot and Kernel Contract]] to decide which settings apply. Verify the target's GKI settings, boot header version, launch API level, and partition sizes before replacing the error with the board configuration.

### device.mk

```makefile
# Enable only modules defined for this board and selected branch.
# PRODUCT_PACKAGES += exampletab_confirmed_module

# An explicit install destination for a plain configuration file, if needed:
# PRODUCT_COPY_FILES += \
#     device/examplecorp/exampletab/configs/hardware.xml:$(TARGET_COPY_OUT_VENDOR)/etc/hardware.xml

# If the physical target requires the example vendor product fragment:
# $(call inherit-product, vendor/examplecorp/exampletab/exampletab-vendor.mk)
```

Replace the example names in the comments with the target's actual files and interfaces. Add a real `Android.bp` when a component needs a module definition. For a HAL, verify the client contract and if the branch supports module-owned init and VINTF files, attach both to the module. Add manifests, policy, feature declarations, and packages for the components that use them.

## Add files when the board needs them

| Add when | Example location | Check before use |
| --- | --- | --- |
| An actual module needs a build or install rule | Board or subsystem `Android.bp` | Name resolves in the selected graph; module lands in its intended partition. |
| Board-specific configuration has a verified consumer | `configs/<subsystem>/`, or the owning module directory | Correct file and destination; actual consumer reads it. |
| A board-specific overlay or policy is needed | `overlay/` or `sepolicy/`, wired by the selected branch's mechanisms | Resource mapping or policy applies to the intended product without weakening a check. |
| The device requires proprietary or kernel inputs | Separate source or prebuilt paths selected by the manifest | Inputs match the target SKU, firmware, and kernel contract. Fail the build when a required input is missing. |

## First check on a maintainer's checkout

1. Once the manifest and board are selected, substitute the real vendor, board, and product names consistently. Replace both Make errors with verified inputs. Check that the manifest supplies matching firmware and kernel inputs.
2. On the maintainer's own builder, source `build/envsetup.sh` and use `lunch` with the registered product and the branch-supported target syntax. Confirm the selected product, device and variant. Run `m nothing` if the branch supports it to check build graph parsing and validation; then use `m` for the first image build. See Google's [build guide](https://source.android.com/docs/setup/build/building).
3. Inspect the actual image or target-files before any device test. Record the result under [[Maintainer Builds and Release Checks]]. Record image assembly and hardware results separately from build graph checks.
