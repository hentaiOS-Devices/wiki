---
tags:
  - aosp/kernel
  - helluvaos/planning
status: preliminary
---

# Starter Kernel Integration

This example extends the fictional `exampletab` in [[Starter Device Tree]]. It shows how to package a **staged kernel distribution**. Choose kernel inputs and image settings from the target board's verified boot contract.

## Separate production from packaging

```text
<kernel source checkout>/                 # Selected kernel manifest and build target
<kernel distribution output>/            # Produced by the maintainer or approved supplier

<private BSP checkout>/                    # Optional: restricted modules, firmware, DTS, or build inputs

<Android source checkout>/
├── device/examplecorp/exampletab/
│   ├── BoardConfig.mk
│   └── device.mk
└── kernel/prebuilts/exampletab/          # Example staging path
    ├── kernel                           # Image in the format this board expects
    └── modules/
        ├── first_stage/
        │   ├── example_storage.ko
        │   └── example_bus.ko
        └── vendor/
            └── example_peripheral.ko
```

Use the source target documented for the selected kernel branch. Use Kleaf on branches that support it, or use a compatible prebuilt distribution. Check its full module set and load dependencies before dependent modules. Put all modules needed for first-stage mounts in the first-stage environment. See [Build kernels](https://source.android.com/docs/setup/build/building-kernels) and [[Boot and Kernel Contract]].

A kernel Repo manifest can assemble more than one kernel repository. For example, the [OnePlus SM8650 manifest](https://github.com/OnePlusOSS/kernel_manifest/tree/oneplus/sm8650) checks out common kernel source, device kernel source, modules/devicetree, and build tools into different paths. Use the exact manifest and its build script; inspect the resulting distribution rather than assuming the kernel source checkout contains every build input or final module.

GrapheneOS documents the other side of this boundary: it builds Pixel kernels and modules in a separate kernel checkout, then updates the corresponding kernel distribution files in the Android source tree. This gives the Android build a clear consumed output while keeping kernel compilation in its own build. For helluvaOS, expose the selected branch's real kernel image, DTB/DTBO and module outputs through an explicit staging or distribution path, then inspect the assembled Android images to confirm they consume that output. GrapheneOS's `common/update_*_prebuilts.sh` scripts and paths belong to its project; use the selected kernel's supported distribution target. See the [GrapheneOS build guide](https://grapheneos.org/build#kernel).

Treat the Android product manifest and kernel build manifest as separate inputs when the kernel builds in its own checkout. A DTS project listed in the Android manifest does not automatically enter the kernel checkout. Add it to the kernel manifest or the kernel build's supported source mechanism, build the DTB/DTBO there, and make the resulting artifacts available to Android image assembly at the path its board configuration consumes.

For products that support a 16 KB kernel, follow [[Support 16 KB Page Size]] for kernel configuration, userspace alignment and on-device checks.

For a kernel-version migration, including a new GKI KMI and the required module rebuild, use [[Upgrade the Kernel Version]].

Keep Linux hardware descriptions in the kernel build's source set. That set can include separate DTS or subsystem projects from the kernel implementation; list and build them through the selected kernel manifest and build rules. For DTS bindings, DTB/DTBO checks and runtime selection, see [[Kernel Device Tree Source]].

helluvaOS permits proprietary BSP inputs in an access-scoped private repository. Use that repository for restricted kernel distributions, modules, firmware, DTS sources or overlays, and packaging inputs. Add each project to the manifest used by the build that consumes it, and grant access to each maintainer who builds the product. A private DTS project used by a separate kernel checkout belongs in the kernel manifest or the kernel build's supported source mechanism; adding it only to the Android product manifest does not make it available to the kernel build. Keep the public device tree's integration rules clear about required paths and fail the build when a required input is absent.

## Select and validate the kernel input

Start with the kernel and module set used by the exact stock firmware baseline. Use the kernel branch, configuration and build target selected by the product. The build system changes by branch: current branches use Kleaf/Bazel targets, while older branches use `build.sh` configurations. Read the kernel repository's checked-in build instructions and target definitions before choosing commands. Google's [kernel build guide](https://source.android.com/docs/setup/build/building-kernels) documents the release differences.

For GKI devices, check the exact KMI branch and compare every vendor module to the ABI expected by that branch. KMI stability applies within the same Android and LTS kernel branch. Build the kernel and its modules with that branch's manifest and LLVM toolchain; toolchain mismatch can change the ABI. Run the branch-matched ABI monitoring target when kernel or module interfaces change. KMI checks cover module ABI; also test module loading, driver probe, firmware access and client-visible hardware behavior. See Google's [stable KMI requirements](https://source.android.com/docs/core/architecture/kernel/stable-kmi) and [ABI monitoring guide](https://source.android.com/docs/core/architecture/kernel/abi-monitor).

For a GKI device, keep SoC- and board-specific drivers in vendor modules. Use an existing documented vendor hook when a module must extend a core-kernel path. GKI vendor hooks attach from modules to ACK tracepoints; restricted hooks cannot be detached. Keep changes to the GKI core within its ACK branch and stable KMI contract. Qualcomm BSPs can use a downstream kernel, GKI vendor modules, or both. Identify the device's actual kernel branch and module build flow before selecting a Kleaf/DDK or legacy integration path. See Google's [GKI project](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image), [stable KMI requirements](https://source.android.com/docs/core/architecture/kernel/stable-kmi), [vendor hook guidance](https://source.android.com/docs/core/architecture/kernel/kernel-code#vendor-hooks), and [[Qualcomm Platform and BSP Sources]].

For a source module on a Kleaf branch, define a `ddk_module` against the exact `kernel_build`. Keep one target per `.ko` when module dependencies are stable, and declare dependencies and exported headers explicitly. Package a prebuilt `.ko` as a distribution input when its source is unavailable. Rebuild every required module from source for a new KMI.

### BUILD.bazel: source module with Kleaf DDK

This is a shape example for a source tree that already has a Kleaf workspace and kernel target. Replace the package path, target label, source list and output name with the selected branch's real inputs.

```python
load("//build/kernel/kleaf:kernel.bzl", "ddk_module")

ddk_module(
    name = "example_peripheral",
    kernel_build = "//common:kernel_aarch64",
    srcs = ["example_peripheral.c"],
    out = "example_peripheral.ko",
)
```

Add `deps` for DDK module or header targets that the source actually uses. On Android 16 and later ACK trees, `//common:kernel_aarch64` supplies the common architecture headers as an implicit dependency. On Android 15 and earlier, follow that branch's DDK example and declare its common-header target explicitly when required. Check the selected tree's `BUILD.bazel` and Kleaf DDK documentation for the supported label, output and configuration. The target must use the product's kernel build and configuration; compiling a module against another ACK target creates the wrong module input. See Google's [DDK module rules](https://android.googlesource.com/kernel/build/+/refs/heads/main-kernel-2026/kleaf/docs/ddk/rules.md), [common-header rules](https://android.googlesource.com/kernel/build/+/refs/heads/main-kernel-2026/kleaf/docs/ddk/common_headers.md) and [[Upgrade the Kernel Version]].

Review DDK header failures as interface findings. Qualcomm's [Kleaf/DDK report](https://www.qualcomm.com/developer/blog/2024/01/building-external-android-kernel-modules-bazel-kleaf-and-ddk-are-you-ready) describes the DDK sandbox copying public kernel headers and exposing modules that include private headers. When a module fails on a private header, port it to the target branch's exported headers and supported interfaces. Add a dependency on a documented header target only when the selected branch exposes it for DDK use. Do not widen the build's source visibility to make a private-header dependency compile. Then run ABI checks and load the module against the exact target kernel.

Before packaging, verify:

- Kernel image format, compression, header version and DTB arrangement match the bootloader contract.
- Every module was built for this kernel release and architecture; inspect module metadata and symbol dependencies.
- Module signatures meet the kernel's enforcement policy.
- First-stage modules and all their dependencies are present in the vendor ramdisk and load in dependency order.
- Later modules install through the board-supported `/vendor/lib/modules` or `/odm/lib/modules` path. Build rules can route these through DLKM images; runtime paths remain stable symlink paths.
- GKI modules belong in `system_dlkm` when the board's launch layout includes that partition. Build and package them with the exact GKI; keep their generated `modules.load` and dependency data with the same module set. Vendor modules that depend on GKI modules must resolve those dependencies through the generated cross-partition `modules.dep` data.
- Firmware files exist at each driver's expected path and match the selected board baseline.
- The final images contain the intended kernel, DTB/DTBO, module and firmware files.

For a kernel change, inspect the config diff and ABI result, then check module loading, boot, firmware access, userspace driver calls and the affected hardware feature.

## Copyable packaging templates

Choose one kernel input contract for the board. AOSP's kernel build guide documents the raw-kernel path through `TARGET_PREBUILT_KERNEL`; Android then assembles the boot image using the board's ramdisk, command line, DTB and AVB settings. The `PRODUCT_COPY_FILES` example below covers a board whose selected build rules consume a staged raw kernel at `$(PRODUCT_OUT)/kernel`. Google's Pixel GS201 Android 14 board config instead selects a complete kernel-produced `boot.img` through `BOARD_PREBUILT_BOOTIMAGE`.

| Input supplied to Android build | Integration owner | Check |
| --- | --- | --- |
| Raw kernel image | Board kernel input and the selected branch's boot-image rule (`TARGET_PREBUILT_KERNEL` or its established staged-kernel path). | Verify filename and compression, DTB placement, ramdisk source, boot header and AVB footer. Inspect the assembled `boot.img`. |
| Complete `boot.img` | Board's prebuilt boot-image configuration, such as Pixel GS201's `BOARD_PREBUILT_BOOTIMAGE` pattern. | Verify the prebuilt's kernel, ramdisk and header; check whether Android build adds the required AVB footer and target-files copy. |
| GKI plus device modules | Kernel distribution and board module packaging. | Keep GKI, device modules, DTB/DTBO and vendor-ramdisk inputs from the compatible distribution; check KMI and module loading. |

Do not set raw-kernel and complete-boot-image paths for the same image. The selected branch's `build/make/core/Makefile`, board configuration and kernel distribution define the actual contract. AOSP also supports `TARGET_PREBUILT_KERNEL` as a build-command variable for development; wire supported product builds through checked-in board/kernel integration rather than a one-off shell export. See [AOSP build kernels](https://source.android.com/docs/setup/build/building-kernels), [Pixel GS201 BoardConfig-common.mk](https://android.googlesource.com/device/google/gs201/+/refs/tags/android-14.0.0_r2/BoardConfig-common.mk) and [AOSP boot image assembly](https://android.googlesource.com/platform/build/+/refs/heads/main/core/Makefile).

### device.mk: raw kernel input

This is for a branch and board that expect a single kernel binary at the product output path `kernel` and assemble `boot.img` in the Android build. The [Android 16 build rule](https://android.googlesource.com/platform/build/+/refs/tags/android-16.0.0_r1/core/Makefile#983) shows how the build selects the kernel output name. For another output contract or a prebuilt boot image, follow the selected branch's packaging rule.

```makefile
ifeq ($(wildcard kernel/prebuilts/exampletab/kernel),)
$(error exampletab: stage the verified kernel binary before building)
endif

PRODUCT_COPY_FILES += kernel/prebuilts/exampletab/kernel:kernel
```

Set the verified staging path before adding this fragment. This check expects the kernel file to exist before the Android build starts. For a build-generated input, declare its build dependency. Use the compression and DTB layout the board expects for `kernel`.

### BoardConfig.mk: module placement

Add these statements only for the verified module groups after completing the base board configuration. These filenames are placeholders. List the required module files explicitly.

```makefile
BOARD_VENDOR_RAMDISK_KERNEL_MODULES += \
    kernel/prebuilts/exampletab/modules/first_stage/example_bus.ko \
    kernel/prebuilts/exampletab/modules/first_stage/example_storage.ko

BOARD_VENDOR_RAMDISK_KERNEL_MODULES_LOAD += \
    kernel/prebuilts/exampletab/modules/first_stage/example_bus.ko \
    kernel/prebuilts/exampletab/modules/first_stage/example_storage.ko

BOARD_VENDOR_KERNEL_MODULES += \
    kernel/prebuilts/exampletab/modules/vendor/example_peripheral.ko
```

The first list selects the modules packaged in the vendor ramdisk. The second supplies the first-stage load list; if the board already has a common list, preserve its required entries and verify the final generated list. Check the effective order after dependency processing. The last list selects vendor modules: the board's existing configuration determines whether they go into vendor or `vendor_dlkm`. Configure the runtime loading trigger separately. See [kernel module support](https://source.android.com/docs/core/architecture/kernel/kernel-module-support) and [vendor/ODM DLKM](https://source.android.com/docs/core/architecture/partitions/vendor-odm-dlkm-partition). Keep the logical partition layout defined for the board.

The `*_KERNEL_MODULES_LOAD` entries use the same source paths as the module entries. AOSP writes each entry's basename into the generated `modules.load`; inspect that output to confirm the intended order and names. Pixel's public kernel integration also supplies its extracted `modules.load` content to these variables. See AOSP's [`module-load-list-copy-paths` implementation](https://android.googlesource.com/platform/build/+/refs/heads/master/core/Makefile#502) and Google's [Pixel GS kernel configuration](https://android.googlesource.com/device/google/gs101/+/d85e1266eee0763483320387963ef6754bffd961/BoardConfig-common.mk).

### BoardConfig.mk: GKI modules in system_dlkm

Use this only when the board's partition contract includes `system_dlkm`. AOSP requires the partition for devices launching with Android 13 or later. Keep the existing launch layout for an older device unless its supported product design explicitly adds this partition. Android 14 and later branches use `BOARD_SYSTEM_KERNEL_MODULES`; Android 13 uses `BOARD_SYSTEM_DLKM_SRC`. Check the selected branch's partition build rules before choosing the variable.

```makefile
# Example for a branch whose rules use BOARD_SYSTEM_KERNEL_MODULES.
BOARD_USES_SYSTEM_DLKMIMAGE := true
BOARD_SYSTEM_DLKMIMAGE_FILE_SYSTEM_TYPE := $(TARGET_RO_FILE_SYSTEM_TYPE)
TARGET_COPY_OUT_SYSTEM_DLKM := system_dlkm

BOARD_SYSTEM_KERNEL_MODULES := \
    kernel/prebuilts/exampletab/modules/gki/example_gki_driver.ko
```

Add `system_dlkm` to the dynamic partition group and OTA partition list required by the board's build branch. Add its first-stage mount to the matching fstab when the launch layout requires it. The platform build generates module dependency metadata and exposes the runtime path through `/system/lib/modules`; module loaders should use that stable path. Keep Google's GKI modules and the exact GKI build paired because their ABI is not stable across GKI builds. For Android 13 inputs, stage the matching module directory and set `BOARD_SYSTEM_DLKM_SRC` as documented by AOSP. See [Implement a GKI module partition](https://source.android.com/docs/core/architecture/partitions/gki-partitions).

Do not move a module into `system_dlkm` because it appears generic. Put GKI modules there when the board has that partition. For a supported older layout without `system_dlkm`, follow the device's kernel packaging; Pixel 6/6 Pro place GKI modules in `vendor_dlkm` and preserve their signatures. Put board/SoC modules in the vendor or ODM module location selected by the board, and boot-critical mount dependencies in the first-stage vendor ramdisk. Check module ownership, signatures, generated `modules.dep`, load lists and final partition images as one set. Google's [GS201 board config](https://android.googlesource.com/device/google/gs201/+/refs/heads/android14-qpr3-s11-release/BoardConfig-common.mk) reads separate system and vendor module load lists and splits modules by their list; use that as a packaging example and derive actual ownership from the selected kernel distribution. See Google's [GS101 board config](https://android.googlesource.com/device/google/gs101/+/refs/heads/main/BoardConfig-common.mk) for the no-`system_dlkm` Pixel 6/6 Pro case.

For a header v4 product that uses a dedicated DLKM ramdisk fragment, the preliminary pattern is:

```makefile
BOARD_BOOT_HEADER_VERSION := 4
BOARD_KERNEL_MODULE_DIRS += exampletab
BOARD_VENDOR_RAMDISK_FRAGMENTS += example_dlkm
BOARD_VENDOR_RAMDISK_FRAGMENT.example_dlkm.KERNEL_MODULE_DIRS := exampletab
BOARD_VENDOR_RAMDISK_FRAGMENT.example_dlkm.MKBOOTIMG_ARGS := \
    --ramdisk_type DLKM \
    --board_id0 0x00000001
```

Replace the name, module directory and board ID with the values required by the selected branch and bootloader. Confirm the emitted vendor ramdisk table and the bootloader's fragment selection before relying on this packaging. First-stage modules must remain in a fragment loaded before logical mounts. See [[Inspect Build Outputs]] for the image inspection sequence.

Before a device test, inspect the packaged kernel, ramdisk module lists and vendor module locations. Check the running kernel, module load results and affected hardware function separately. See [[Maintainer Builds and Release Checks]]. Report module-load and peripheral results separately from the image build result.
