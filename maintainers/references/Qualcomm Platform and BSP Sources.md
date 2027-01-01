---
tags:
  - aosp/research
  - aosp/vendor
  - aosp/kernel
---

# Qualcomm Platform and BSP Sources

Treat a Qualcomm platform as a set of inputs: kernel and drivers, Android userspace components, reference-board configuration, and firmware. The device tree selects and configures those inputs for one product. Keep the SoC layer separate from the board's panel, calibration, boot layout, and feature declarations.

## Where to look

| Source | What to use it for |
| --- | --- |
| [Code Aurora archive notice](https://bye.codeaurora.org/) and [CodeLinaro](https://git.codelinaro.org/clo/la/platform) | Qualcomm Innovation Center (QUIC) moved its repositories from Code Aurora Forum (CAF) to CodeLinaro. Use the CodeLinaro project and selected branch. Trace `qcom-caf` checkout paths through the active manifest when resolving a source issue. |
| [Qualcomm's kernel module build article](https://www.qualcomm.com/developer/blog/2024/01/building-external-android-kernel-modules-bazel-kleaf-and-ddk-are-you-ready) | QUIC describes building external modules with Kleaf and the Driver Development Kit (DDK), including display, audio, and WLAN subsystems. Follow the selected kernel branch's build targets. |
| [Google's reference-board documentation](https://source.android.com/docs/setup/create/devices) and [Linaro's Android 15 board report](https://www.linaro.org/blog/linaro-devboards-power-up-android-15-right-on-launch-day) | Linaro reports booting Android 15 on SM8550-HDK, RB5, and DragonBoard 845c. Google directs readers to the board manufacturer for BSPs. Use Linaro's results for the boards it tested. |
| [Qualcomm's RB5 release comparison](https://www.qualcomm.com/news/onq/2021/07/running-upstream-linux-qualcomm-robotics-rb5-platform) | Qualcomm distinguishes its RB5 release, which includes proprietary components, from Linaro's upstream Linux builds with open-source userspace. Select inputs from the distribution that supports the target board. |

## Example: SM8550 reference-board layout

At the Android 15 tag, Linaro's [`sm8x50.mk`](https://android.googlesource.com/device/linaro/dragonboard/+/refs/tags/android-15.0.0_r1/sm8x50/sm8x50.mk) inherits AOSP base products, selects shared graphics modules, and selects the `sm8x50` device. Its [`BoardConfig.mk`](https://android.googlesource.com/device/linaro/dragonboard/+/refs/tags/android-15.0.0_r1/sm8x50/BoardConfig.mk) includes common board settings and adds board-specific kernel and image settings. Its [`device.mk`](https://android.googlesource.com/device/linaro/dragonboard/+/refs/tags/android-15.0.0_r1/sm8x50/device.mk) references a vendor package selected by the board configuration.

Adopt that separation: a short product definition, an explicit board configuration, and external inputs selected by the product manifest. For a shipping device, derive boot and partition settings from its stock layout. Select console settings, partition values, and graphics and audio packages for the target board.

## Xiaomi source example

MiCode lists each device with its Android release and its Qualcomm baseline in its [kernel source index](https://github.com/MiCode/Xiaomi_Kernel_OpenSource), [kernel device-tree index](https://github.com/MiCode/kernel_devicetree), and [Qualcomm display device-tree index](https://github.com/MiCode/vendor_qcom_proprietary_display-devicetree). This shows separate Xiaomi repositories for kernel source, kernel DTS, and Qualcomm display DTS under the same device/release baseline. For an Android kernel build, include each DTS project required by the kernel's build targets in the kernel source manifest; the Android product manifest alone cannot supply files to a separate kernel checkout. Confirm the source links, generated DTB/DTBO and packaged boot artifacts. For a newer Android build, select and test the kernel, modules, firmware and vendor userspace as one supported set; each entry describes one source line.

## Choose a revision for each subsystem

Use a source-owner order for each HAL or driver. This keeps the AOSP interface, Qualcomm implementation and board payload in separate roles.

| Role | Source to select | What the device tree owns |
| --- | --- | --- |
| Android contract | Interface and framework implementation from the selected AOSP release. | The product's VINTF declaration and provider selection for the interface the BSP supplies. |
| Qualcomm implementation | Matching CodeLinaro/Qualcomm Android project when the component uses a Qualcomm implementation. | Module/package inclusion, init and configuration hooks required by the selected target branch. |
| Board payload | The matching device BSP's firmware, calibration and proprietary libraries, in helluvaOS's private scoped project when required. | Expected project path and explicit package dependencies. |
| Kernel implementation | The kernel/BSP branch's in-tree driver or external module source and its supported build target. | Kernel distribution and module packaging inputs required by the Android product. |
| Community example | Public device projects for package names and ownership patterns. | No provider version or binary baseline without a match to the target device and release. |

For one component, trace **AOSP interface → implementation source → runtime dependency → product module → init/VINTF → client operation**. A public HAL source can still depend on a proprietary service, firmware image, calibration file or kernel module. Keep each dependency with its actual source owner. Use `device.mk` to select the product inputs; use Soong module definitions to set install location and module dependencies; use VINTF and init to describe the service the product starts.

Choose Qualcomm branches from the board's source baseline, not the SoC family name alone. Release labels can identify a different subsystem family than the board nickname or kernel branch. MiCode's entries, for example, associate a device branch with a Qualcomm `LA.VENDOR...KAILUA` baseline. Check each repository's files and build targets before combining projects, then validate the HAL, firmware, kernel modules and userspace libraries as one set.

The Qualcomm [PAL project](https://git.codelinaro.org/clo/la/platform/vendor/qcom/opensource/arpal-lx) has board configuration under `configs/`. Its CodeLinaro web view blocks automated inspection, so use the active manifest's branch and inspect the checked-out target files before using a subsystem from another branch or board configuration.

## Map BSP inputs to AOSP build owners

Qualcomm BSP source projects can contain kernel code, HALs, services, prebuilts, firmware, calibration and product configuration. Assign each input to the AOSP build owner that consumes it; a Qualcomm project name or directory does not decide the Android install partition.

| BSP input | AOSP integration owner | Build and runtime check |
| --- | --- | --- |
| Kernel platform, in-tree driver or DTS | Kernel source manifest and kernel build target. | Build the selected kernel distribution and DTB/DTBO. Check KMI, boot placement, overlay selection, module dependencies and driver probe. |
| External Qualcomm technology-pack module | Its kernel/module project, with a Kleaf `ddk_module` against the selected `kernel_build` when that branch uses DDK. | Declare source, public headers and module dependencies. Build the exact `.ko`, package it through the device's module lists and test loading and hardware operation. |
| Vendor HAL, service or library source | Its Soong module and the product fragment that selects it. | Declare direct dependencies, install partition, init and VINTF ownership. Inspect target-files, runtime registration and a client operation. |
| Proprietary executable or shared library | `cc_prebuilt_binary` or `cc_prebuilt_library_shared` in the private BSP project, selected by the vendor/product makefile. | Check ELF architecture, SONAME, direct shared-library dependencies, partition variant, linker namespace and caller behavior. |
| Firmware loaded by a kernel driver | Firmware module in the private vendor project, installed at the path the driver requests. | Match the requested firmware name and loader path; confirm the driver loads it and the hardware function completes. |
| Board configuration, calibration or tuning data | A device/product module or `prebuilt_etc` input under the partition and SKU path its consumer reads. | Resolve the runtime consumer and SKU selector; inspect the packaged destination and verify the feature with that data. |
| BSP-specific packaging helper | The kernel or Android build owner that consumes its output. | Keep the helper's generated files under the build output tree. Connect its declared outputs to the AOSP module/image target and inspect the final artifact. |

Work one component at a time: identify the source revision and expected consumer, select the AOSP module or kernel target, add the product dependency, inspect the installed path, then test the consumer. Qualcomm's tech-pack example keeps external module source in its own repository and uses DDK dependency declarations; Google's Pixel product makefiles select separately owned vendor inputs; Fairphone Gen. 6 publishes release-specific QSSI/target blob packages and explicit extraction destinations. Those are examples of ownership boundaries. helluvaOS keeps one selected AOSP product build and places proprietary BSP inputs in the access-scoped private repository. See [[Starter Vendor Tree]], [[Integrate Vendor Components]] and [[Starter Kernel Integration]].

## Qualcomm's external-module ownership pattern

Qualcomm's [Kleaf and DDK migration article](https://www.qualcomm.com/developer/blog/2024/01/building-external-android-kernel-modules-bazel-kleaf-and-ddk-are-you-ready) describes two source owners: a kernel-platform project owns the common kernel build and in-tree modules; technology-pack projects own external display, audio, WLAN, Bluetooth and other modules. Each converted technology pack defines a Kleaf `ddk_module` target. During the described migration, an Android `Android.mk` target remains as the AOSP entry point and invokes the Bazel module target. The DDK build exposes public kernel headers in a sandbox, so use of a private header fails at build time rather than silently becoming an unsupported dependency.

For helluvaOS, keep a module's `BUILD.bazel` beside the source owner when that project uses Kleaf. Declare its matching `kernel_build`, source files, exported header dependencies and module dependencies. Keep the Android product hook in the device or vendor integration layer that owns installation. Follow the current kernel branch's build definitions and interface rules; Qualcomm's article documents its migration and workspace layout. See AOSP's [DDK rules](https://android.googlesource.com/kernel/build/+/refs/heads/main-kernel-2026/kleaf/docs/ddk/rules.md) and [[Starter Kernel Integration]].

### Partner source layout: Fairphone Gen. 6

Fairphone's public [kernel repository index](https://code.fairphone.com/projects/fairphone-gen-6/kernel.html) lists kernel and module projects by subsystem, then lists Qualcomm device-tree projects separately. Examples include `kernel/qcom`, `platform/vendor/opensource/display-drivers`, `platform/vendor/qcom/opensource/audio-kernel-ar`, and `platform/vendor/qcom/proprietary/display-devicetree`, `camera-devicetree` and `audio-devicetree`.

This layout makes two build inputs explicit: a kernel or technology-pack source builds drivers/modules, while the matching device-tree source supplies board descriptions consumed by that kernel build. For helluvaOS, add both project sets to the manifest that owns kernel compilation; do not rely on the Android product manifest to populate a separate kernel checkout. Keep the manifest branch set, driver/module build targets, DTS includes, and final DTB/DTBO and `.ko` outputs aligned. A synced project is not integrated until the kernel build consumes its files and the packaged images contain its outputs. Compare with the board's own vendor baseline before adopting this layout; Fairphone's project paths and QSSI build architecture belong to that product. See [[Starter Kernel Integration]], [[Kernel Device Tree Source]] and [[Community Bring-up Practices]].

Qualcomm Linux 2.0 is an upstream-first Yocto/Linux product. Qualcomm describes one shared base, validated open-source and Qualcomm-value-add image configurations, independently selectable capability overlays, and OEM layers for product hardware and image definitions. The overlays package selected kernel modules and userspace libraries as Yocto recipes. See Qualcomm's [Linux 2.0 overview](https://www.qualcomm.com/developer/blog/2026/06/qualcomm-linux-2-now-available) and [architecture description](https://dragonwingdocs.qualcomm.com/archives/2.1/Key-Documents/System-Software-Architecture/system-software-architecture).

Use the ownership pattern for helluvaOS: share SoC support where the hardware and interfaces match, keep board/product configuration in the public device project, and place proprietary BSP inputs and their build rules in the scoped private project. Keep each capability's Android module and product inclusion explicit. Qualcomm Linux's Yocto recipes, image names and overlay mechanisms describe that product's build system; helluvaOS uses AOSP manifests, Soong modules, product makefiles and Android partition rules.

## Qualcomm bring-up workflow

Before changing integration, identify the SoC, board/SKU, Android release, vendor security patch level, kernel release, boot layout and firmware baseline for the device under test. Match each component to that baseline and verify binary compatibility for the target board and release.

When a component fails, inspect its live integration path:

| Component | Check |
| --- | --- |
| Kernel and modules | Kernel release/config, KMI or symbol compatibility, module dependencies, load order, and actual packaged paths. |
| Display/GPU | Panel and kernel display path, Composer, allocator/mapper and GPU inputs; confirm rendering and mode changes on device. See [[Bring Up Display]]. |
| Audio/DSP | HAL/service, DSP firmware and calibration, interface-specific policy route; test physical playback and capture. See [[Bring Up the Audio HAL]]. |
| Sensors | Driver, sensor hub firmware, calibration and HAL/sub-HAL composition; verify event metadata and physical response. See [[Bring Up Sensors]]. |
| Camera | Sensor configuration, tuning, HAL metadata and advertised streams; capture with the supported app path. |
| WLAN/Bluetooth | Driver, firmware and service interfaces; test connection and recovery after suspend. See [[Bring Up Wi-Fi]] and [[Bring Up Bluetooth]]. |
| Modem and GNSS | Modem/RIL services, SIM and data path, IMS package, GNSS service and receiver baseline. Test cellular and location end to end; see [[Bring Up Cellular and GNSS]]. |

Use the source branch's build system. Newer Qualcomm module work may use Kleaf/DDK, while older BSP branches may use legacy scripts or integrated kernel builds. Read the branch's checked-in build targets and module examples before adding integration. For a Kleaf DDK module, name its `kernel_build`, list its source and header dependencies, and express stable module dependencies in `deps`. AOSP recommends one `ddk_module` per `.ko` when dependencies are stable. Build the kernel and external modules as a matched set; inspect module metadata, symbol dependencies and load logs on the device. See AOSP's [DDK rules](https://android.googlesource.com/kernel/build/+/refs/heads/main-kernel-2026/kleaf/docs/ddk/rules.md), Qualcomm's [Kleaf and DDK overview](https://www.qualcomm.com/developer/blog/2024/01/building-external-android-kernel-modules-bazel-kleaf-and-ddk-are-you-ready), and [[Starter Kernel Integration]].

Classify the target kernel before choosing a source strategy. For a GKI target, keep Qualcomm and board drivers in vendor modules and preserve the branch's KMI contract. For a device kernel that does not use GKI, follow the board's kernel source and release build target. Do not infer GKI support from the SoC generation or from an Android version alone; verify the shipping kernel branch, module set and image contract for the device. See [GKI](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image) and [stable KMI](https://source.android.com/docs/core/architecture/kernel/stable-kmi).

Stage failures by layer: source/build output, packaged file, boot/module load, service startup, interface registration, then user-visible operation. Find the first failing boundary and inspect the responsible file or service. Avoid broad property, init, SELinux, or VINTF changes until the failing owner is identified.

## Apply this to helluvaOS

1. Add selected SoC projects to the product manifest. Put restricted BSP inputs in a private, access-scoped project as described in [[Starter Vendor Tree]]. Keep board-specific configuration in the device project.
2. For a source replacement, compare the interface version, linked libraries and ABI, codec or display configuration, init and VINTF declarations, and calls from the client. Verify which provider the product actually packages. Use [[Integrate Vendor Components]].
3. Keep board firmware separate from public source. Use files that match the device's stock baseline, DTS and kernel module set.
4. Build on the maintainer's builder. Inspect the packaged module and repeat the affected operation on the supported device. Record the build result and hardware result separately in [[Maintainer Builds and Release Checks]].
