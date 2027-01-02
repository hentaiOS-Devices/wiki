---
tags:
  - aosp/vendor
  - helluvaos/planning
status: preliminary
---

# Starter Vendor Tree

This example extends the fictional `exampletab` in [[Starter Device Tree]]. It shows how to package one existing, non-executable vendor configuration file. Replace the fictional filename with the configuration file used by the target.

## Checkout layout

```text
device/examplecorp/exampletab/device.mk
vendor/examplecorp/exampletab/
├── exampletab-vendor.mk
├── Android.bp
└── proprietary/vendor/etc/exampletab/exampletab-hardware.xml
```

The vendor project supplies input files and module declarations. The device product decides whether to inherit it. The module definition selects the install partition, independently of the `vendor/` source directory. helluvaOS allows proprietary BSP content in an access-scoped private repository. This can include vendor source trees, prebuilts, firmware, configuration, DTS inputs, and build rules. Put each input in the project consumed by its build: vendor packaging inputs under the vendor checkout, and kernel DTS inputs in the kernel source set. Add each project to the manifest used by its build, at the path expected by that build. Give build maintainers access to each private project. See Google's [partition roles](https://source.android.com/docs/core/architecture/partitions) and [[Starter Kernel Integration]].

Keep the private BSP checkout read-only during Android 17+ builds. Extraction or import may prepare source inputs before the build; Soong, Make and helper commands must place generated files in the build output tree and declare them as outputs. A build rule that rewrites a proprietary file beside its input fails under AOSP's read-only source-tree build. See [[Build AOSP#Keep build-time writes in the output tree]].

## Patterns from device and BSP projects

| Project | Observed structure | helluvaOS pattern |
| --- | --- | --- |
| Google Pixel 8, shiba | The public [device configuration](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/device-shiba.mk) includes several `vendor/google_devices/...` product and proprietary makefiles from separate vendor inputs. | Keep public product composition in the device repository. Put binary inputs and their module definitions in the vendor project and preserve the include paths that the product expects. |
| GrapheneOS Pixel builds | GrapheneOS uses [`adevtool generate-all -d <codename>`](https://grapheneos.org/build#extracting-vendor-files-for-pixel-devices) to download, extract and prepare the Pixel vendor files consumed by its device build. | Keep vendor import as a separate, repeatable preparation step. Generate modules from the matching device inputs, then inspect the generated module definitions and packaged paths. `adevtool` and its generated layout are GrapheneOS-specific; helluvaOS should use its selected import tool and private BSP project. |
| Xiaomi MiCode | The public [MiCode organization](https://github.com/MiCode) publishes kernel, kernel device-tree, Qualcomm audio-kernel, WLAN, camera-kernel and vendor device-tree projects as separate repositories. | Separate kernel, DTS and subsystem inputs when their source/build ownership differs. Let the product manifest assemble the required projects for a board. |
| Fairphone Gen. 6 | Its [Android 16 build guide](https://code.fairphone.com/projects/fairphone-gen-6/build-instructions.html) separates QSSI and target source manifests and provides separate binary packages extracted into explicit source-tree destinations. | Keep restricted BSP inputs in the project and checkout consumed by the selected AOSP build. Name the expected paths in public product integration; keep kernel inputs in the kernel source set. |
| Qualcomm Linux 2.0 | Qualcomm describes a shared BSP base with separately selectable capability overlays for graphics, camera, audio, sensors and video in its [upstream-first Yocto/Linux platform](https://www.qualcomm.com/developer/software/qualcomm-linux). | Keep optional subsystem packages separate from the shared base when they have independent build rules or consumers. Use Soong modules and product makefiles for Android; do not copy Yocto recipes into the AOSP tree. |
| Sony Open Devices | Sony's [device manifest](https://github.com/sonyxperiadev/local_manifests/blob/master/devices.xml) places `device-sony-common` beside separate model repositories. | Share only verified common device code. Keep model-specific product configuration in the model project. |

For helluvaOS, begin with one public device project and one private BSP project per device or genuinely shared hardware family. Split a subsystem into another project when it has an independent source/build owner or more than one real product consumer. The product manifest selects projects; public makefiles name the paths they consume.

## Private project manifest entry

Add the project to the [[Get the Source#Your own repositories|local manifest]] of your device. Use a repository path that matches the inheritance line in the device product. For example:

```xml
<remote name="helluva-private" fetch="ssh://git.example.org/helluva" />

<project
    name="bsp/exampletab"
    path="vendor/examplecorp/exampletab"
    remote="helluva-private"
    revision="android-release-branch" />
```

The remote URL and project name are examples. The default maintainer sync checks out the private project at the path expected by the device tree. Repo defines `path` as the project checkout location and `revision` as the project revision to sync; see the [manifest format](https://android.googlesource.com/tools/repo/+/HEAD/docs/manifest-format.md).

Keep required device and private BSP projects in Repo's default sync group. Repo skips a project assigned only to `notdefault` during a normal sync. If the project uses a named group, include that group in the maintainer's documented `repo init --groups=...` command. After sync, confirm the checkout path and required product fragment exist before building.

## Copyable templates

### Device product hook

Keep this in `device/examplecorp/exampletab/device.mk`. For a physical product that requires these inputs, add the vendor project to the manifest and enable required inheritance. A missing fragment then stops the build.

```makefile
# Enable after the corresponding vendor project is in the manifest.
# $(call inherit-product, vendor/examplecorp/exampletab/exampletab-vendor.mk)
```

### Export a private Soong namespace to Make

Add a namespace only when the vendor project defines `soong_namespace`. Make product configuration can select modules from that namespace only when it exports the namespace through `PRODUCT_SOONG_NAMESPACES`. Use the checkout path, not the Git project name.

At the top of `vendor/examplecorp/exampletab/Android.bp`:

```bp
soong_namespace {
}
```

In `device/examplecorp/exampletab/device.mk`:

```makefile
PRODUCT_SOONG_NAMESPACES += \
    vendor/examplecorp/exampletab
```

Now `PRODUCT_PACKAGES += exampletab_vendor_hardware_config` can resolve a module defined in that vendor project. Keep the namespace path explicit when a product uses more than one vendor project. Verify it with `m nothing`, then inspect target-files to confirm the selected module and installed path. If the vendor project has no `soong_namespace`, it belongs to Soong's default namespace; do not add a namespace block or export path without a real namespace. See Google's [Soong namespace rules](https://source.android.com/docs/setup/reference/androidbp#namespace-modules) and Pixel shusky's [product namespace wiring](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/device-shiba.mk).

### exampletab-vendor.mk

```makefile
PRODUCT_PACKAGES += exampletab_vendor_hardware_config
```

### Android.bp

```bp
prebuilt_etc {
    name: "exampletab_vendor_hardware_config",
    src: "proprietary/vendor/etc/exampletab/exampletab-hardware.xml",
    filename: "exampletab-hardware.xml",
    relative_install_path: "exampletab",
    vendor: true,
}
```

With the corresponding input and branch support, the selected module installs as `/vendor/etc/exampletab/exampletab-hardware.xml`. Replace this example with a file used by a known consumer. Check the selected branch's module properties; this example uses the [AOSP Soong prebuilt definition at Android 16](https://android.googlesource.com/platform/build/soong/+/refs/tags/android-16.0.0_r1/etc/prebuilt_etc.go#113).

### Package an existing vendor shared library

Use this pattern for a prebuilt shared library that a vendor service or HAL already needs. Replace the example name, source path, ABI and dependencies with the actual interface contract. Keep the binary and its `Android.bp` in the private BSP project.

In `exampletab-vendor.mk`:

```makefile
PRODUCT_PACKAGES += libexample_vendor
```

In the vendor project's `Android.bp`:

```bp
cc_prebuilt_library_shared {
    name: "libexample_vendor",
    arch: {
        arm64: {
            srcs: ["proprietary/lib64/libexample_vendor.so"],
        },
    },
    compile_multilib: "64",
    vendor: true,
}
```

This declares a 64-bit vendor variant and installs the module under `/vendor/lib64`. Add the `arm` variant and set `compile_multilib: "both"` only when the product has a 32-bit consumer and the BSP provides a matching 32-bit library. Declare the prebuilt's actual `DT_NEEDED` libraries in this module's `shared_libs`; ensure each dependency is available in a partition this vendor library can load from. The HAL or service that links to this prebuilt must also declare its direct module dependency.

Keep the Soong ELF checks enabled. Resolve a build or link failure by checking ELF class, SONAME, needed libraries, undefined symbols, partition variant and runtime linker namespace. Reserve `check_elf_files: false` for a documented known mismatch, then verify ABI and dependency availability through other checks. Google's Pixel [GS201 GNSS prebuilts](https://android.googlesource.com/device/google/gs201/+/8aea924b79d3d2422ba4615e614b3026fff22139/gnss/47765/Android.bp) show architecture-specific `cc_prebuilt_library_shared` and `cc_prebuilt_binary` modules, vendor placement and declared runtime dependencies. Follow the selected branch's Soong module definitions.

For executable or ELF inputs, use a Soong binary or library prebuilt. Reserve `prebuilt_etc` for configuration files in this example. Establish ABI, partition, dependencies and expected exported interface before including it. For a real HAL, also trace its init and VINTF files to the matching module. If you transform a file, keep the fixup deterministic and inspect the installed result. See [[Integrate Vendor Components]].

### Package firmware for a kernel driver

Use `prebuilt_firmware` for a firmware file that a kernel driver loads from the Android filesystem. With `soc_specific: true`, Soong installs the file under `/vendor/firmware`; `relative_install_path` adds a directory below that location. The module below installs as `/vendor/firmware/exampletab/radio.mbn`.

Add the module to `exampletab-vendor.mk`:

```makefile
PRODUCT_PACKAGES += exampletab_radio_firmware
```

Add it to the vendor project's `Android.bp`:

```bp
prebuilt_firmware {
    name: "exampletab_radio_firmware",
    src: "proprietary/firmware/radio.mbn",
    filename: "radio.mbn",
    relative_install_path: "exampletab",
    soc_specific: true,
}
```

Set the module destination from the real consumer. Check the driver's `request_firmware()` name, any platform firmware-loader path or symlink, and the target kernel's firmware search behavior. A correct package name does not make a wrong destination usable. Keep board- or SKU-specific files in the matching product module. Inspect target-files to confirm the destination, then check kernel logs and the feature that uses the firmware on the target device.

## Package a vendor AIDL HAL service

Keep the service binary, init file and VINTF fragment in one vendor-owned module. AOSP's default Health AIDL service attaches `init_rc` and `vintf_fragments` to its `cc_binary`; the module owns the binary install path and product inclusion. Replace the template's fictional descriptor, frozen version, instance, implementation source and dependencies with the exact interface in the selected AOSP branch.

In `exampletab-vendor.mk`:

```makefile
PRODUCT_PACKAGES += android.hardware.example-service.exampletab
```

In the vendor project's `Android.bp`:

```bp
cc_binary {
    name: "android.hardware.example-service.exampletab",
    vendor: true,
    relative_install_path: "hw",
    srcs: ["service.cpp"],
    shared_libs: [
        "libbinder_ndk",
        "android.hardware.example-V1-ndk",
    ],
    init_rc: ["android.hardware.example-service.exampletab.rc"],
    vintf_fragments: ["android.hardware.example-service.exampletab.xml"],
}
```

In `android.hardware.example-service.exampletab.rc`:

```text
service vendor.example-service /vendor/bin/hw/android.hardware.example-service.exampletab
    class hal
    user system
    group system
```

In `android.hardware.example-service.exampletab.xml`:

```xml
<manifest version="1.0" type="device">
    <hal format="aidl">
        <name>android.hardware.example</name>
        <version>1</version>
        <fqname>IExample/default</fqname>
    </hal>
</manifest>
```

Before using this shape, check the selected branch's generated AIDL NDK module name and frozen version, service Binder registration name, VINTF stability, and instance. Set the init user, groups, capabilities, and SELinux domain from the actual service requirements. Confirm the service binary installs under `/vendor/bin/hw`, its VINTF fragment is included in the merged device manifest, init starts it, and a framework client completes an operation. Define matching SELinux executable, service-manager and file/property rules in their owning policy inputs. See [[Integrate Vendor Components]] and Google's [AIDL HAL requirements](https://source.android.com/docs/core/architecture/aidl/aidl-hals).

## First check

From the checkout root, confirm that Repo lists the project and that the expected product fragment exists:

```sh
repo list | grep 'vendor/examplecorp/exampletab'
test -f vendor/examplecorp/exampletab/exampletab-vendor.mk
```

The maintainer builds the selected module, then inspects the product's target-files for the exact destination and compares the packaged file to the expected input or transformed output. Check the real consumer separately on the matching device.

## Vendor baseline update procedure

Treat a firmware update as a new input set. Xiaomi, Qualcomm, and other suppliers can update components on separate schedules, so use a firmware package that matches the target device and SKU. Store restricted files and extraction/build rules in the private BSP repository. Grant build maintainers access and include its project path in the manifest used to build the product.

1. Extract the new package into a clean staging directory or update the private BSP repository's input.
2. Compare changed files directly with the previous package when investigating a regression. For ELF files, compare ABI, SONAME, dependencies and exported symbols. For firmware/configuration, check the driver, parser or service that consumes it.
3. Update module declarations and build rules with the input change. Keep extraction output generated where practical; avoid hand-maintained duplicate file inventories.
4. Build the target product and inspect target-files for the expected destination. Check VINTF and init declarations for providers that changed.
5. Test affected functions on the exact device SKU. Report the build, changed component, observed behavior and relevant logs.

## Sources

- AOSP, [Health AIDL default service Soong module](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/health/aidl/default/Android.bp)
- AOSP, [Health AIDL example VINTF fragment](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/health/aidl/default/android.hardware.health-service.example.xml)
- Google, [AIDL HAL requirements](https://source.android.com/docs/core/architecture/aidl/aidl-hals)
- Google, [VINTF manifests and fragments](https://source.android.com/docs/core/architecture/vintf/objects)
- AOSP Soong, [`prebuilt_firmware` install behavior and prebuilt subdirectory properties](https://android.googlesource.com/platform/build/soong/+/refs/heads/main/etc/prebuilt_etc.go)

Keep one compatible vendor baseline for each product build. If its package omits a required component, use a matching source or BSP input before building.
