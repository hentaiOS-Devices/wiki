---
tags:
  - aosp/kernel
  - helluvaos/bring-up
status: preliminary
---

# Upgrade the Kernel Version

This guide covers Android kernel upgrades, such as moving a device from 5.15 to 6.18: select a supported ACK/GKI or vendor kernel branch, port device support, rebuild modules, and update Android boot integration. Upstream Linux patch submission is a separate contribution workflow. An upstream Linux device port has its own driver, userspace, boot and validation work; use that route when the product target calls for upstream Linux.

## Select an Android kernel target

Use an Android Common Kernel (ACK) branch that the selected Android platform release supports. GKI uses ACK sources, which combine upstream Linux LTS with Android-specific patches. Check Google's [kernel compatibility table](https://source.android.com/docs/core/architecture/kernel/android-common) before choosing a target. The current table supports `android17-6.18` for Android 17 and `android16-6.12` as the newest Android 16 kernel line. Android 17 QPR1 and later drop support for `android13-5.10` and `android12-5.10`; Android 17 still lists the Android 13 and Android 14 5.15 branches as supported. Recheck the table when selecting a product baseline.

Google's compatibility page was last updated on 2026-12-16. The Android 17 choices below reflect that table; check the linked page again when choosing a branch for a later release.

For an Android 17 target, the listed kernel choices are:

| ACK branch | Google ACK EOL | Selection note |
| --- | --- | --- |
| `android17-6.18` | 2030-07-01 | New Android 17 kernel line; Google lists 16 KB GKI support from June 2026. The 16 KB release binaries remain uncertified until 2027. Device page-size support requires compatible product configuration, vendor modules and userspace. Check the current [GKI release page](https://source.android.com/docs/core/architecture/kernel/gki-releases) for the binary's qualification state and [[Support 16 KB Page Size]] for product-level migration and validation. |
| `android16-6.12` | 2029-07-01 | Earlier GKI line supported by Android 17. |
| `android15-6.6` | 2028-07-01 | Earlier GKI line supported by Android 17. |
| `android14-6.1` | 2029-07-01 | Older supported line; check the device's vendor module sources before choosing it. |
| `android14-5.15`, `android13-5.15` | 2028-07-01 | Older supported lines; check the device's vendor module sources before choosing one. |

The EOL dates come from Google's ACK support table. They describe Google ACK maintenance; device BSP and module support have separate owners and schedules.

For a 16 KB target, select the matching page-size GKI artifact as well as its ACK branch. Google's [GKI release process](https://source.android.com/docs/core/architecture/kernel/gki-releases) publishes 16 KB variants on the quarterly release cadence; the 4 KB and 16 KB variants use the same source tag and kernel build ID, but they are separate kernel artifacts. As of Google's 2026-12-18 update, Android 17/`android17-6.18` 16 KB release binaries are available but remain uncertified until 2027. Check the current release page for certification status before treating an artifact as qualified. Google recommends updating the 4 KB and 16 KB variants together, although it does not require synchronized updates. Build and validate the matching module set for each kernel artifact. See [[Support 16 KB Page Size]].

### Check the ACK branch and KMI lifecycle

Treat the Android release/kernel pair as the ABI target. Check the selected ACK branch's support status and EOL, then inspect the branch's KMI generation and ABI definition before porting modules. Google describes ACK KMI branches as moving through development, stabilization and KMI-frozen phases. In the frozen phase, Google keeps the existing KMI stable; when an exceptional KMI change increments the generation, modules built for the previous generation must be rebuilt and updated with the kernel. See Google's [ACK branch lifecycle and support table](https://source.android.com/docs/core/architecture/kernel/android-common) and [GKI versioning](https://source.android.com/docs/core/architecture/kernel/gki-versioning).

On the target device, capture `uname -r` and compare the full kernel release and KMI generation with the modules you plan to use. A matching `5.15` or `6.18` prefix does not establish a matching GKI KMI. For a 5.15-to-6.18 port, treat `android17-6.18` as a new module ABI target: rebuild or replace every device module and validate its userspace-facing driver contract. For a downstream kernel without GKI, follow its own release and module ABI rules.

After selecting an Android-supported kernel branch, validate the target device's vendor modules, firmware, bootloader and userspace drivers on the exact SKU.

## Choose the kernel migration route

Use the device's current kernel architecture and the target product's support requirements to choose the route. Android developers often use *mainlining* informally for a newer kernel port. Name the actual target branch in the migration plan.

| Route | Kernel base | What the team must carry forward | Completion boundary |
| --- | --- | --- | --- |
| Newer vendor kernel | A device or SoC vendor branch with its downstream changes | Rebase or port board drivers, DTS, build targets, modules and userspace-facing interfaces to the vendor branch's APIs | Android product works with the selected vendor image and kernel package. |
| ACK/GKI upgrade | A supported Android Common Kernel branch such as `android17-6.18` | Move SoC/board drivers into compatible vendor modules, use the branch's Kleaf build, meet its KMI, and rebuild the complete module set | Android product boots and declared hardware works with the selected ACK and matching modules. |
| Upstream Linux bring-up | An upstream Linux release or tree | Add or adapt drivers and DTS for upstream APIs, then supply Android-specific integration and any required vendor modules separately | A kernel shell is an early milestone. Android boot, HAL integration and product feature validation remain separate gates. |

Android's ACK compatibility table covers Android platform support for ACK branches. Upstream Linux needs its own Android product integration and validation. GKI KMI stability applies within a particular kernel branch. Google's Pixel upstream-kernel guide describes a supported path that reaches a shell; Android home-screen boot and product feature support remain separate targets. See [Android common kernels](https://source.android.com/docs/core/architecture/kernel/android-common), [stable KMI](https://source.android.com/docs/core/architecture/kernel/stable-kmi), and Google's [upstream Pixel kernel instructions](https://source.android.com/docs/setup/build/building-pixel-kernels#build-and-flash-the-upstream-pixel-kernel).

For an ACK/GKI route, identify whether the product is actually using GKI before applying KMI-specific steps. A kernel version such as 5.15 alone does not identify the image contract. Inspect the shipping kernel source/build target, boot image, module set and vendor integration; follow [[Boot and Kernel Contract]]. For a non-GKI downstream route, keep its kernel-specific module ABI and build rules together rather than applying GKI KMI checks as a substitute for validating that vendor kernel.

## Compare public kernel integration layouts

Public Pixel and OEM kernel sources show different repository layouts around the same integration problem. Use the layout that matches the source owner and build system; preserve the explicit separation of inputs and outputs.

| Example | Public structure | helluvaOS takeaway |
| --- | --- | --- |
| Google Pixel / ACK | Google's [Pixel kernel build guide](https://source.android.com/docs/setup/build/building-pixel-kernels) describes the Pixel kernel build flow. Google's public [GS kernel build script](https://android.googlesource.com/kernel/gs/+/ece9004cf6fbebea41cd09e2fabfa769d9b84778/build_mixed.sh) accepts either GKI source or GKI prebuilts plus a device-kernel build config, then builds device components and combines distribution artifacts. Google's guide documents Pixel 6 and 6 Pro upstream Linux support that reaches a shell using upstream drivers; that target does not boot to the Android home screen. | Treat the selected GKI and device kernel/module build as explicit inputs. Verify that the distribution contains the kernel and modules built from the intended source. Classify shell access as the kernel and boot milestone; run the product feature gates below for full Android bring-up. Follow the selected branch's current Kleaf flow rather than copying the older script. |
| OnePlus SM8650 | The public [OnePlus 12 kernel manifest](https://github.com/OnePlusOSS/kernel_manifest/blob/oneplus/sm8650/oneplus_12_v.xml) assembles common kernel source, downstream `msm-kernel`, and a modules/device-tree project, with shared build rules from CodeLinaro. | Model the kernel input as a small set of cooperating source projects when the BSP has those ownership boundaries. Keep the manifest/build definition with the kernel integration and expose a clear output contract to the Android product tree. |
| Xiaomi MiCode | The public [kernel source](https://github.com/MiCode/Xiaomi_Kernel_OpenSource) has a branch for each device, with its Linux version, build variants and module lists. The matching [kernel device tree](https://github.com/MiCode/kernel_devicetree) keeps DTS and overlays in a separate project. | Keep the existing device source as the hardware inventory. Do not assume downstream 5.15 drivers or modules transfer to 6.18; map each driver to the target ACK, a compatible vendor module, or a replacement implementation. |
| Xiaomi 13 Pro community 6.18 port | The public [SM8550 / Xiaomi 13 Pro port](https://github.com/JiaqiLi404/android_kernel_618_for_sm8550) identifies an Android 17 / ACK 6.18.32 target and separates kernel source, device modules, patches, profiles, scripts, tools and documentation. Its README reports adapting clock, UFS, USB, interconnect, power, display, camera, video, DSP, touch and audio support; it also describes a 406-module payload and a module-layer ramdisk. The README says physical-device validation is pending and scopes the main target to one Xiaomi 13 Pro/vendor combination. | Use this as a concrete work breakdown for a 5.15-to-6.18-class port: driver/API adaptation, module matching, boot packaging and validation are separate workstreams. Treat hardware support and performance claims as unverified until the target device passes its feature tests. Do not copy its module set, patches or tuning into another board. |
| Xiaomi Redmi Note 12 Pro Speed community 6.18 port | The public [redwood device tree](https://github.com/suvojeet-sengupta/device_xiaomi_redwood_clo/tree/6.18) builds an Android 17 CLO-based ROM for a Snapdragon 778G device. Its [README](https://github.com/suvojeet-sengupta/device_xiaomi_redwood_clo/blob/6.18/README.md) describes an ACK `android17-6.18` kernel with Qualcomm's `lahaina` platform carried from 6.12, stock HyperOS vendor blobs, separate kernel/module/device-tree projects, and modules placed in the vendor ramdisk. Its [BoardConfig](https://github.com/suvojeet-sengupta/device_xiaomi_redwood_clo/blob/6.18/BoardConfig.mk) records device-specific fixes for clock/power-domain handoff, deferred probe and a netlink SELinux-policy mismatch. | Study the source as a migration case. Keep kernel, modules, device tree and vendor inputs as explicit products, then trace each compatibility workaround to its failure and remove it when a correct driver, policy or interface fix replaces it. Reproduce and validate the reported behavior on the helluvaOS target before adopting any fix. |

These examples support a practical migration boundary: Android product configuration consumes a kernel distribution; the kernel integration owns the kernel source set, DTS inputs, module build and kernel-specific packaging. The source set can span manifest-managed repositories, as MiCode, OnePlus and Fairphone show. Keep the manifest and build rules explicit about how each DTS project contributes to the final DTB/DTBO. Keep proprietary BSP inputs in helluvaOS's access-scoped private project when the public source does not contain them. See [[Starter Kernel Integration]] and [[Starter Vendor Tree]].

KMI compatibility applies within one GKI kernel branch. Android's documented compatibility rules require rebuilding all vendor modules when changing to another GKI kernel version. A 5.15-to-6.18 move needs a complete module build for the 6.18 KMI; old 5.15 module binaries cannot serve as the new module build. See [ACK compatibility](https://source.android.com/docs/core/architecture/kernel/android-common) and [GKI versioning](https://source.android.com/docs/core/architecture/kernel/gki-versioning).

Keep these interfaces separate:

| Interface | What the version upgrade changes | Migration action |
| --- | --- | --- |
| GKI KMI | Kernel-to-module ABI. A new kernel line has a different KMI. | Build each vendor module against the selected ACK branch and its config. Check symbols, module metadata, signatures and load order. |
| Kernel/userspace interface | Device-specific ioctl, sysfs, netlink, device-node and firmware expectations. These contracts sit outside the kernel-to-module KMI. | Find each userspace consumer and verify its calls and expected values against the new driver. Preserve a compatible interface or update the consumer in the same product. |
| Android vendor interface | VINTF, HAL, system properties and partition contracts between Android framework and vendor userspace. | Keep the vendor image and framework contract intact unless the port also changes a provider. Run the branch's VINTF and compatibility checks for any changed interface. |
| Boot contract | Kernel image, DTB/DTBO, vendor ramdisk, module locations and boot header. | Preserve the device bootloader's expected layout. Change packaging only when the selected kernel or platform requires it, then inspect the generated images. |

## Inventory the current device before porting

Build a migration table from the working kernel and product. This gives each required behavior an owner and a test:

Capture the baseline from the same device build that currently works. These read-only commands expose the running kernel contract; run them from a host with the device attached:

```sh
adb shell uname -a
adb shell cat /proc/version
adb shell cat /proc/cmdline
adb shell cat /proc/bootconfig
adb shell cat /proc/modules
```

`/proc/bootconfig` may be absent on devices that do not expose bootconfig. `/proc/config.gz` is available only when the kernel enables `IKCONFIG_PROC`; when present, read it with `adb shell 'zcat /proc/config.gz'`. Otherwise, use the final `.config` from the successful kernel build output. Do not treat a defconfig as the effective config: fragments, defaults and dependencies change the final values. Record the active slot and boot image set from the product's build and partition metadata, then inspect the exact `boot`, `vendor_boot`, `init_boot`, `dtbo` and recovery inputs with the matching AOSP `unpack_bootimg` and `mkdtimg` tools. `unpack_bootimg` reports image arguments and extracts kernel, ramdisk, DTB and vendor ramdisk fragments; `mkdtimg dump` reports DTBO table entries. Compare the extracted artifacts with the product's BoardConfig and kernel distribution. See AOSP's [`unpack_bootimg.py`](https://android.googlesource.com/platform/system/tools/mkbootimg/+/refs/heads/main/unpack_bootimg.py), the Linux [`/proc/config.gz` reference](https://man7.org/linux/man-pages/man5/proc_config.gz.5.html), [[Boot and Kernel Contract]] and [[Kernel Device Tree Source]].

The running module list is only the loaded subset. Extract `modules.load` and `modules.load.recovery` from the vendor ramdisk, then inspect module load lists and `modules.dep` metadata in vendor/ODM DLKM images. These lists identify first-stage and recovery modules and their intended order; first-stage init follows that order while satisfying hard and soft dependencies. For each listed module, classify its provider as built into the target kernel, supplied by the matching GKI, or built as a device/vendor module. Check that every required provider is present in the correct image and that each load-list entry resolves to a compatible module. If the target builds a required function into the kernel, remove its obsolete `.ko` entry from the generated load list and test the built-in function. Use the shipped lists as the device baseline, then remove other entries only when the new kernel's provider and boot or recovery path prove they are no longer needed. `lsmod` misses built-in drivers and modules loaded only during recovery or later startup. A module name in a directory does not prove that it belongs to this board or supports the target KMI.

| Area | Capture from the working device | Needed for the new kernel |
| --- | --- | --- |
| Kernel build | Kernel release, defconfig fragments, build target, compiler and enabled drivers | A supported ACK/Kleaf target, merged config and explicit feature owners |
| Boot | `boot`, `vendor_boot`, `init_boot`, recovery, DTB/DTBO location and selection | Matching boot image assembly, first-stage modules and DTB/DTBO outputs |
| Modules | Built-in drivers, module files, dependencies, signatures, load lists and firmware | Rebuilt modules or in-tree replacements, with complete dependency and load configuration |
| Device tree | Board DTS, included SoC files, overlays, bindings and selected SKU | DTS and bindings supported by the new kernel, plus correct bootloader overlay selection |
| Runtime userspace | HALs and services that access kernel interfaces, nodes or firmware | Working drivers and matching userspace expectations on the preserved vendor baseline |
| Hardware behavior | Boot storage, display, touch, audio, camera, connectivity, sensors, charging, thermal and suspend | A per-feature test on the target SKU |

Use the same device and vendor baseline for the old-kernel and new-kernel comparisons. Keep the first port focused on the device's declared features; omit dead drivers and unused configuration instead of carrying the whole downstream tree forward.

### Classify each required driver before porting it

For every device function, find the current kernel provider and the target 6.18 provider. Require evidence for the target driver's binding and interfaces; a similar SoC or driver name alone is insufficient. Select one of these outcomes for each function:

| Target finding | Migration action | Required check |
| --- | --- | --- |
| The target kernel already has the driver and the device uses a supported binding. | Enable the target driver and port only the board DTS, configuration or firmware path that differs. | Build the driver, check the target DTS schema, confirm probe, then exercise the device function. |
| The target has a driver, but the device tree or firmware contract differs. | Port the board description or adapt the binding to the target driver's supported interface. | Check DT binding and compiled tree; verify resource names, firmware lookup and runtime probe. |
| The function is supplied by a downstream source module. | Port the source to the 6.18 kernel API and build it against the exact target GKI/KMI and final config. | Run module ABI checks, inspect dependencies and signatures, load it, then test the userspace caller and hardware operation. |
| The function depends on private source or an opaque module. | Obtain a 6.18-compatible BSP module/source for the exact device baseline, or select a different kernel route that supports the feature. | Check module release/KMI, required symbols, firmware, load path and the real client operation. Use a module built for the target kernel. |
| No target implementation or usable source exists. | Keep the function out of the supported feature set until an implementation is available, or stop the kernel migration. | Confirm support with the driver and its client-visible hardware operation; DTS nodes, module filenames and compilation alone are insufficient. |

Use a small working table while porting. Record the component, current provider, selected target provider, interface changes, dependency owner and the check that proves the feature.

| Component | Current provider | Target provider | Interface or dependency to resolve | Check that proves the function |
| --- | --- | --- | --- | --- |
| Example panel | Downstream DSI module and board overlay | Target DRM/DSI driver plus rebuilt vendor module | Panel compatible, regulator/clock names, panel commands and userspace brightness/HBM nodes | Probe, display modes, brightness range, refresh changes, suspend/resume and frame pacing |
| Example touch controller | Downstream SPI/I2C module | Target input driver or ported module | IRQ/reset GPIOs, firmware path, input events and gesture controls | Probe, multi-touch, pen or gesture path if present, suspend/resume and wake behavior |
| Example UFS host | Target SoC driver or downstream module | Target UFS/QCOM driver | PHY, ICE, interconnect and clock dependencies; boot-critical module placement | Cold boot, repeated storage I/O, encryption, recovery and suspend/resume |

The examples show the fields to compare; replace them with the device's actual driver names, interfaces and hardware checks. Xiaomi's public SM8550/ACK 6.18 port describes combining ACK, OnePlus and MiCode sources for SoC, display, camera, audio, touch and other functions. Its page marks additional device variants and panel behavior as awaiting device tests. Use that project as a migration work breakdown; validate each adaptation on the target SKU. See its [port overview](https://github.com/JiaqiLi404/android_kernel_618_for_sm8550) and [validation scope](https://github.com/JiaqiLi404/android_kernel_618_for_sm8550/blob/main/docs/VALIDATION.en.md).

## Keep the boot and update artifacts coherent

Treat the kernel migration as a compatible artifact set. Depending on the device's boot-header version and partition layout, that set can include `boot`, `vendor_boot`, `init_boot`, `dtbo`, `vendor_dlkm`, `odm_dlkm`, `vendor`, recovery and the OTA package. The DTB can live in `vendor_boot` or another bootloader-selected location. Confirm actual placement from the device's boot header, product build rules and partition map; do not infer it from the Linux version alone. See AOSP's [boot image header](https://source.android.com/docs/core/architecture/bootloader/boot-image-header), [DTB image](https://source.android.com/docs/core/architecture/bootloader/dtb-images) and [vendor/ODM DLKM](https://source.android.com/docs/core/architecture/partitions/vendor-odm-dlkm-partition) documentation.

For the target build, inspect the generated boot images and target-files package. Confirm that the kernel, DTB/DTBO selection, ramdisk contents, first-stage modules, module dependency metadata and later-loaded modules all come from the target kernel build. Check the OTA package includes the matching partitions and preserves the product's slot and recovery behavior. Check AVB descriptors and signing inputs for every changed verified partition. On an A/B device, validate the update and boot path for both slots using the maintainer's supported installation workflow. Keep the former known-good image set available for recovery during bring-up.

## Keep kernel ABI and Android interface checks separate

The GKI KMI governs the interface between a GKI kernel and its vendor kernel modules. VINTF governs the framework-to-vendor userspace interface, including HAL compatibility. A kernel-only port requires module ABI and load checks. Re-run VINTF, FCM, SELinux and CTS/VTS checks when the port also changes a HAL, service, vendor interface, framework release or policy input. A VINTF pass does not validate kernel-module compatibility; a KMI pass does not validate HAL behavior. See Google's [VINTF overview](https://source.android.com/docs/core/architecture/vintf) and [stable KMI](https://source.android.com/docs/core/architecture/kernel/stable-kmi).

## Port in dependency order

### 1. Build the target kernel before integrating the board

Start from the selected ACK branch's documented source and build target. Build its supported reference configuration and artifacts first. Then add the device's minimum config and module packaging. Use the branch's Kleaf/Bazel targets where provided; a command from an older vendor kernel branch does not define the new branch's build interface. See Google's [kernel build guide](https://source.android.com/docs/setup/build/building-kernels) and [[Starter Kernel Integration]].

For an ACK/GKI port, inspect the branch's `//common` mixed-build targets before defining a device-specific `kernel_build`. Current Kleaf guidance recommends building on the common Android kernel; define a custom kernel target only when the device's source and build inputs require one. Build external board and subsystem drivers as DDK modules against the selected `kernel_build`, then include them in the matching module-install and distribution targets. This keeps the ACK base, device modules and their build dependencies explicit. See Kleaf's [kernel build and module guidance](https://android.googlesource.com/kernel/build/+/refs/heads/main-kernel-2026/kleaf/docs/impl.md) and [DDK workspace guide](https://android.googlesource.com/kernel/build/+/refs/heads/main-kernel-2026/kleaf/docs/ddk/workspace.md).

Check that the selected target builds the source you changed. Google's [Pixel kernel workflow](https://source.android.com/docs/setup/build/building-pixel-kernels) notes that production build scripts can use a prebuilt GKI by default, while a source-development build selects the local kernel. For each helluvaOS target, inspect the branch's `BUILD.bazel`, build script and dependencies; confirm the produced `DIST_DIR` kernel and modules correspond to the intended source before packaging them. A successful packaging step can otherwise carry an unchanged kernel beside newly built modules.

Keep a clean distinction between GKI core, GKI modules and device vendor modules. Put SoC or board support in vendor modules when the GKI model expects it. A vendor module can use only symbols exported for its KMI. Check that required core-kernel behavior is supported by the selected ACK branch and its [GKI architecture](https://source.android.com/docs/core/architecture/kernel/kernel-code).

## Migrate the kernel configuration

Treat the old `.config` as an inventory of enabled behavior. The target ACK's defconfig and build rules define the new configuration. Do not copy the complete old defconfig into the new branch.

1. Save the old effective `.config` from the successful device build. Include its kernel build target and final module list in the working migration notes.
2. Start from the new branch's supported GKI or device `kernel_build` target and its base defconfig.
3. For each required old config item, classify it as built-in, an in-tree module, an external module, or unused. Check the target branch's Kconfig for renamed, removed, changed-dependency, or changed-default options.
4. Put required device settings in the branch's supported `pre_defconfig_fragments` or `post_defconfig_fragments` on the owning `kernel_build`. Keep GKI base settings in the GKI target and board/module settings in the device target.
5. Build the target's configuration and inspect its final `.config`. Confirm each required item has the intended `y`, `m`, or unset value; a config compile pass alone can leave dropped or dependency-disabled settings.
6. Rebuild and test the modules and hardware paths that depend on each changed setting.

Use the selected branch's checked-in Kleaf documentation and `BUILD.bazel` as the source of truth for target names and fragment order. Google documents `_config` targets for interactive configuration and `kernel_build` fragment behavior in its [Kleaf configuration guide](https://android.googlesource.com/kernel/build/+/refs/heads/main/kleaf/docs/kernel_config.md). The debug-only `--gki_build_config_fragment` option is for temporary GKI configuration experiments; use normal `kernel_build` configuration for a product build. See Google's [Kleaf build-config mapping](https://android.googlesource.com/kernel/build/+/refs/heads/main-kernel-2026/kleaf/docs/build_configs.md).

### 2. Bring up boot-critical hardware

Port storage, regulators, clocks, pin control, interrupt controllers and other dependencies needed to reach the first-stage mount. Build their dependencies into the kernel or package them in the correct vendor ramdisk fragment. Confirm that first-stage module metadata and load order are generated for the new module set. Boot to a shell before adding higher-level device features.

Check the actual kernel release, boot image header, command line and bootconfig at runtime. Inspect `dmesg` from the first error onward. Confirm that the bootloader selected the intended image and that first-stage drivers mounted the partitions.

### 3. Port device description and drivers

Use the target branch's driver frameworks and device-tree bindings. Port the binding before DTS nodes that depend on a new compatible or property. Validate with `dt_binding_check` and `dtbs_check` when supported, then verify the selected runtime tree. Follow [[Kernel Device Tree Source]].

Port drivers in hardware dependency order: power and clocks, storage and buses, display and input, audio and DSP, camera, wireless and radio, sensors, then charging and thermal controls. The exact order depends on the board. For each driver, track its Kconfig and build target, DT compatible, firmware files, module dependencies, kernel/userspace interface and a physical operation that exercises it.

Avoid carrying obsolete compatibility layers by default. When the new kernel already has an upstream driver, test that driver with the board's DT and firmware before porting a duplicate downstream implementation. When a driver depends on vendor-only APIs, isolate the dependency and either adapt it to the new kernel framework or keep that functionality out of the target until a compatible implementation exists.

### 4. Rebuild and integrate every module

Build every kernel module against the target branch and final kernel configuration. For each module, check `vermagic`, architecture, symbol dependencies, module signatures and whether the function is already built into GKI. Rebuild the module dependency metadata and load lists. Compare each final package against the ordered load lists by resolved provider, not only by `.ko` basename: a listed driver can come from GKI, be built into the kernel, or come from a separate device-module target. Put boot-critical mount modules in the vendor ramdisk, GKI modules in `system_dlkm` when the launch layout includes that partition, and board/SoC modules in the board's vendor or ODM module path and DLKM image when used. For a supported older layout without `system_dlkm`, follow the device's published packaging; Pixel 6/6 Pro place GKI modules in `vendor_dlkm`. Keep GKI modules paired with the exact GKI build. See AOSP's [kernel module support](https://source.android.com/docs/core/architecture/kernel/kernel-module-support), [GKI module partition guide](https://source.android.com/docs/core/architecture/partitions/gki-partitions), Google's [GS101 board config](https://android.googlesource.com/device/google/gs101/+/refs/heads/main/BoardConfig-common.mk) and [[Boot and Kernel Contract]].

For a GKI device target, build the module set first and run the branch's ABI checks for the new kernel. The Android 16-and-newer common-kernel example target is `tools/bazel run //common:kernel_aarch64_abi_dist`; a device kernel can define its own `kernel_abi` target and include its external module targets. Check the branch's `BUILD.bazel` and ABI documentation for the exact target. The common-kernel ABI target compares its build with that branch's reference ABI. Treat it as reference ABI compliance; build and load the device module set separately and test the hardware operation. Include the device modules in the device ABI workflow, rebuild every required module against the new KMI, and test module loading on the device. Rebuild all 5.15 module binaries against 6.18. See Google's [ABI monitoring instructions](https://source.android.com/docs/core/architecture/kernel/howto-abi-monitor) and [KMI symbol-list guide](https://source.android.com/docs/core/architecture/kernel/howto-symbol-lists).

When a device module needs a core-kernel symbol outside the target KMI, first check whether the driver can use a supported KMI symbol or a public GKI vendor hook. Do not treat an exported symbol as KMI merely because it links in a local build. If the module has a justified dependency on a new KMI symbol and helluvaOS builds and owns the GKI source, track the device modules with the branch's `kernel_abi` target, generate the device symbol list with its `*_abi_update_symbol_list` target, and add that list to the GKI build's `additional_kmi_symbol_lists`. Rebuild the GKI and modules together, update the owned branch's reference ABI with its supported ABI update target, review the ABI report, and test every consuming module. This updates the KMI contract for the custom GKI distribution. Official prebuilt GKIs retain their published KMI; adapt or replace the module, or build a matching custom GKI. Keep this work in the kernel integration project; upstream patch submission sits outside this kernel upgrade workflow. See Google's [device symbol-list workflow](https://source.android.com/docs/core/architecture/kernel/howto-symbol-lists), [ABI monitoring instructions](https://source.android.com/docs/core/architecture/kernel/howto-abi-monitor) and [KMI rules](https://source.android.com/docs/core/architecture/kernel/stable-kmi).

Build a matching 6.18 module, obtain source to rebuild, or replace the old-kernel proprietary module. Keep supplied BSP inputs in the access-scoped private project allowed by helluvaOS; keep public device integration in the device tree and define the paths and packaging interface consumed by the build.

### 5. Check userspace against the new driver behavior

Keep existing vendor userspace unchanged in the first migration pass. Exercise each HAL and service that calls a driver, reads a sysfs node, opens a device node, loads firmware or depends on a kernel event. Compare requested and returned values, error behavior, permissions and startup timing. The KMI check covers module ABI; these userspace contracts need their own tests.

If the port also changes the Android platform or vendor image, track that as a separate migration dimension. Validate the combined target with the selected release's VINTF, CTS/VTS and device tests. See [[Upgrade the System and Vendor Boundary]] and [[Vendor Compatibility Contracts]].

## Acceptance gates

Mark the port complete only after each applicable gate passes on the target SKU:

1. **Build:** the selected ACK target and all required modules build with the product's final configuration.
2. **Boot:** the expected kernel and DTB/DTBO boot; first-stage storage, verified mounts and recovery paths work.
3. **Module loading:** required modules load in order, resolve symbols and access their firmware.
4. **Device functions:** every declared feature in [[Hardware Bring-up Matrix]] completes its physical test, including suspend/resume and charging/thermal checks where supported.
5. **Android integration:** affected services register, VINTF matches, SELinux remains enforcing and clients complete the relevant operation.
6. **Stability and performance:** repeat boot and feature tests; compare CPU and scheduling in [[Trace CPU and Scheduling]], memory in [[Find Memory Growth and Leaks]], frame pacing in [[Profile GPU and Frame Drops]], drain in [[Measure and Trace Battery Drain]], and sustained thermal behavior in [[Trace Thermal Throttling and Charging]] when the kernel change can affect them.
7. **Release image:** inspect target-files and boot artifacts to confirm that the kernel, DTB/DTBO, vendor ramdisk modules, `system_dlkm`, vendor/ODM modules and firmware form the intended set. Check generated `modules.load` and `modules.dep` data and verify the GKI/module pair. Check changed AVB descriptors and signing inputs, OTA contents, slot behavior and recovery.

Report each gate as **passed**, **failed**, **not run** or **not applicable**. A host build confirms compilation. A boot test confirms that artifact's boot path; run the feature tests for the remaining hardware paths. Use [[Maintainer Builds and Release Checks]] for maintainer-run verification.

## Sources

- Google, [Android common kernels and compatibility](https://source.android.com/docs/core/architecture/kernel/android-common)
- Google, [Kernel overview](https://source.android.com/docs/core/architecture/kernel)
- Google, [GKI versioning](https://source.android.com/docs/core/architecture/kernel/gki-versioning)
- Google, [GKI release process and supported kernel lines](https://source.android.com/docs/core/architecture/kernel/gki-releases)
- Google, [GKI development](https://source.android.com/docs/core/architecture/kernel/kernel-code)
- Google, [Kernel module support](https://source.android.com/docs/core/architecture/kernel/kernel-module-support)
- Google, [Kernel build guide](https://source.android.com/docs/setup/build/building-kernels)
- Google, [Pixel kernel build workflow](https://source.android.com/docs/setup/build/building-pixel-kernels)
- Google, [Build and flash the upstream Pixel kernel](https://source.android.com/docs/setup/build/building-pixel-kernels#build-and-flash-the-upstream-pixel-kernel)
- Google, [public GS kernel mixed-build example](https://android.googlesource.com/kernel/gs/+/ece9004cf6fbebea41cd09e2fabfa769d9b84778/build_mixed.sh)
- OnePlus, [SM8650 / OnePlus 12 kernel manifest](https://github.com/OnePlusOSS/kernel_manifest/blob/oneplus/sm8650/oneplus_12_v.xml)
- Xiaomi, [kernel source](https://github.com/MiCode/Xiaomi_Kernel_OpenSource) and [matching kernel device tree](https://github.com/MiCode/kernel_devicetree)
- Community, [Xiaomi 13 Pro SM8550 ACK 6.18 port and stated validation scope](https://github.com/JiaqiLi404/android_kernel_618_for_sm8550)
- Community, [device-specific Android 17 / ACK 6.18 porting notes](https://github.com/iasnezhkov/android_kernel_ikko_mindone/blob/android17-6.18/docs/PORTING.md). The maintainer starts from the shipped vendor-ramdisk and DLKM module lists, then separates GKI providers from device modules and checks the built set by module name. This is a MediaTek project; use it as a module-inventory example, not as a Qualcomm driver or packaging template.
- Google, [Kleaf kernel configuration](https://android.googlesource.com/kernel/build/+/refs/heads/main/kleaf/docs/kernel_config.md)
- Google, [Kernel ABI monitoring](https://source.android.com/docs/core/architecture/kernel/howto-abi-monitor)
- Google, [Boot image header](https://source.android.com/docs/core/architecture/bootloader/boot-image-header), [DTB images](https://source.android.com/docs/core/architecture/bootloader/dtb-images), and [vendor/ODM DLKM partitions](https://source.android.com/docs/core/architecture/partitions/vendor-odm-dlkm-partition)
- AOSP, [`unpack_bootimg`](https://android.googlesource.com/platform/system/tools/mkbootimg/+/refs/heads/main/unpack_bootimg.py) and [`mkdtimg`](https://android.googlesource.com/platform/system/libufdt/+/refs/heads/main/utils/src/mkdtimg_dump.c)
- Google, [VINTF overview](https://source.android.com/docs/core/architecture/vintf)
- Linux, [Writing Devicetree bindings in json-schema](https://docs.kernel.org/devicetree/bindings/writing-schema.html)
- Linux, [Devicetree sources coding style](https://docs.kernel.org/devicetree/bindings/dts-coding-style.html)
