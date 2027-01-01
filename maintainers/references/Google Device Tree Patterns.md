---
tags:
  - aosp/device-tree
  - helluvaos/planning
---

# Google Device Tree Patterns

**Give product, board, and subsystem settings separate owners.** Start with one thin product and one identifiable board. Extract common code when there is a second real consumer or an already supported shared hardware layer.

## Public Google examples and their scope

The Pixel 8 examples below are public Android 15 source snapshots. Use them to study product composition and ownership, not as a current Pixel checkout recipe. Google's Android 16 and Android 17 AOSP release manifests omit Pixel product device-tree projects. They still list other Google device projects. Pixel source published outside the platform manifest must be obtained by the documented build/tag path and checked against that exact device release.

| Source | What the files do | What to adopt |
| --- | --- | --- |
| AOSP release manifests: [Android 16](https://android.googlesource.com/platform/manifest/+/refs/heads/android16-release/default.xml) and [Android 17 QPR2](https://android.googlesource.com/platform/manifest/+/refs/heads/android17-qpr2-release/default.xml) | These manifests select platform and some Google device projects. Pixel 8 product and kernel sources are published through Google's build-number source path. | Treat the Pixel 8 product examples below as historical public snapshots. Use Google's build-number source instructions to obtain Pixel source for the matching device release. |
| Pixel 8 family, Android 15: [product registration](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/AndroidProducts.mk) and [AOSP shiba product](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/aosp_shiba.mk) | One family tree registers multiple lunch products. The AOSP shiba target inherits the Zuma AOSP common product and a shiba-specific generic fragment, then selects product identity and the shiba board. | Keep registration explicit and leaf product files short. Reuse the board configuration across product variants that share the hardware. Register only targets maintainers intend to support. |
| Pixel 8 family: [shiba board config](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/shiba/BoardConfig.mk) and [separate shiba policy wiring](https://android.googlesource.com/device/google/shusky-sepolicy/+/refs/tags/android-platform-15.0.0_r22/shiba-sepolicy.mk) | The board pulls inputs from family and SoC layers, vendor board fragments, board-specific policy, and Wi-Fi configuration. | Keep a single board entry point and explicit includes. Separate shared hardware settings from board differences. A separate policy repository is optional; give policy to the owner responsible for its review and tests. |
| Pixel 8 family: [shiba_generic.mk](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/shiba_generic.mk) and [device-shiba.mk](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/device-shiba.mk) | The generic fragment connects the thin AOSP product to its device configuration. That configuration composes the shared shipping base, camera and audio fragments, shared Bluetooth and touch logic, and conditional vendor inputs. | Split out a subsystem when it has its own configuration or owner. Use conditional inclusion only for optional inputs. Fail the physical target build when a required vendor input is missing. |
| Pixel 8 AOSP vendor inputs: [Android 15 shiba device configuration](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/device-shiba.mk) | `device-shiba.mk` includes vendor inputs under `vendor/google_devices/zuma`, `vendor/google_devices/shusky` and `vendor/google_devices/shiba`. The paths distinguish SoC-family, device-family and board/SKU inputs, with separate prebuilt and proprietary product fragments. | Keep public device configuration and restricted BSP payloads in separate projects. Split private projects by real source/build ownership, then declare each project in the maintainer manifest at the path expected by product integration. |
| Pixel 8 page-size variants: [shiba device configuration](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/device-shiba.mk) | The file selects a 16 KB kernel path for a page-agnostic product variant, configures the filesystem, and enables the prebuilt ELF alignment check. | Model page-size support as a product/kernel capability and verify the packaged kernel and user-space flags. Do not copy Google's product suffix convention. See [[Support 16 KB Page Size]]. |
| Separately published Pixel kernel source: [Google shusky kernel project, Android 16](https://android.googlesource.com/kernel/devices/google/shusky/+/refs/tags/android-16.0.0_r0.8/) | This kernel project contains `BUILD.bazel`, `build_shusky.sh`, device constants and display module build definitions. It is separate from the platform manifest. | Keep kernel production in its own source/build project. Integrate its distribution and modules using the target branch's documented interface. |
| Pixel kernel build workflow: Google's [Pixel kernel guide](https://source.android.com/docs/setup/build/building-pixel-kernels) and [kernel build guide](https://source.android.com/docs/setup/build/building-kernels) | Pixel 6 and later use kernel projects with per-device build scripts and Kleaf on Android 13+ branches. Google's guide says GKI lets those supported kernels be updated independently; Pixel 5 and earlier need vendor-module updates that depend on the Android platform build. The guide also requires a matching vendor ramdisk for Pixel 6/6 Pro/6a and describes `vendor_kernel_boot` for Pixel 7 and later. | Separate kernel compilation from Android image assembly only when the board's KMI, module delivery and boot contract support it. Keep the kernel branch, ramdisk, device modules and platform build aligned, then integrate and inspect the produced distribution in the Android product. |
| Pixel ownership and local checks: [OWNERS](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/OWNERS) and [PREUPLOAD.cfg](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/PREUPLOAD.cfg) | `OWNERS` routes thermal/performance files and product makefiles to named reviewers. The project enables a built-in JSON check for upload. | Give board, kernel, vendor, policy and subsystem changes an identifiable reviewer. Add only focused checks that a maintainer can run locally. |

Google's [device creation guide](https://source.android.com/docs/setup/create/new-device) describes the product, board and architecture layers for company build and product teams. For helluvaOS, use its ownership model: product files select software, board files describe the physical build target, and modules declare their build and packaging contracts. Resolve lunch syntax and implementation details from the selected branch's [build guide](https://source.android.com/docs/setup/build/building) and source tree. Adapt the Pixel sample to the target board and release.

## Find the Pixel source that matches a device build

Google publishes Pixel source by device build number and corresponding Git tag. Read the build number from the device, map it through Google's [Pixel source instructions](https://support.google.com/pixelphone/answer/13202895), then use the linked source download instructions for that tag. Do not use a product tree from one Android platform tag with a kernel or vendor input selected from another device release. The Android 16 and Android 17 platform manifests do not list the Pixel 8 `device/google/shusky` product project or its `kernel/devices/google/shusky` project; platform-manifest sync alone does not provide those sources.

For a Pixel kernel project, use Google's [device-specific kernel build instructions](https://source.android.com/docs/setup/build/building-pixel-kernels) and the exact kernel branch's build script. On production branches, the script uses a prebuilt GKI by default; Google's guide sets `BUILD_AOSP_KERNEL=1` when the build must compile the GKI core from the local source. Confirm that the produced distribution contains the kernel and modules you intend to test. Google also publishes supported platform/kernel combinations because vendor UAPI and module coupling vary by device and release. Use this as a release-matching pattern, not as evidence that every Android device can update its kernel independently.

## First helluvaOS tree: what goes where

| Location or layer | Owns | Keep out |
| --- | --- | --- |
| `device/<vendor>/<board>/AndroidProducts.mk` | Map each supported product to its product makefile. Add shortcuts for targets maintainers run. Use the branch's lunch syntax. | Board rules, package lists, and untested product variants. |
| Product makefile | Product identity, AOSP form-factor base, board selection, and helluvaOS product choices. | Partition geometry, CPU ABI, hardware calibration, and driver selection. |
| `BoardConfig.mk` | Architecture, boot/image layout, kernel integration and board-specific includes. | Branding, user-facing app selection, and unowned product defaults. |
| Device product fragment (for example `device.mk`) | Modules and configuration needed for the board's hardware: init files, overlays, permissions, manifests for declared interfaces, and packages for supported features. | Generic helluvaOS app or UI defaults that also apply to unrelated devices. |
| Soong modules and subsystem fragments | Build and install each component, set its partition and visibility, and keep the service, init and VINTF files aligned. | Duplicate module names, redundant raw copy rules, and false feature declarations. |
| Vendor and kernel inputs | Vendor and kernel inputs selected for the board. | Untracked desktop files, mixed stock releases, and implicit dependencies on another maintainer's checkout. |

Follow the two paths separately when reviewing a product: **registration → product inheritance → selected packages** and **product device → board config → image/boot configuration**. Check the built images to see the result of both paths. For example, the Android 16 [AOSP board lookup](https://android.googlesource.com/platform/build/+/refs/tags/android-16.0.0_r1/core/board_config.mk#223) rejects zero or multiple matching board configs in its normal discovery path. Use one board configuration for all products that share the physical board. When debugging a service, start with the owning module and installed path. See [[Product Configuration and Init]] and [[Boot and Kernel Contract]].

## Review ownership and local checks

Google's Pixel tree uses per-file ownership for product makefiles and thermal/performance files. Its `PREUPLOAD.cfg` enables JSON linting. AOSP Repo hooks run during `repo upload` and can also run locally through the pre-upload tool; the hook configuration is opt-in by project. See the [AOSP pre-upload hook guide](https://android.googlesource.com/platform/tools/repohooks/+/refs/heads/main/README.md).

For helluvaOS, assign review ownership by subsystem or file pattern using the hosting platform's supported `OWNERS` mechanism. Keep pre-upload checks fast and local: JSON/XML formatting, generated-file checks with known producers, and policy/VINTF validation where the changed files need them. Maintainers still build and run device tests themselves; the review system does not replace those checks.

## Google product and board ownership in practice

Google's public trees show an important boundary: a product selects a hardware configuration, while board configuration owns image and hardware build parameters. Common board support should express facts shared by the hardware family. Product files should express which software product is assembled for a SKU. Keep the mapping visible in `AndroidProducts.mk` and keep product inheritance shallow enough that a maintainer can follow it from lunch target to installed image.

Use this review path for each proposed file:

1. Name the consumer: product selection, Soong module, init, VINTF, kernel build, or image assembly.
2. Put the file with the owner that changes it. Put reusable board facts in a common board directory only when at least two actual products share them.
3. Check the final merged configuration and installed path. Make inclusion conditional only when the input is optional; fail clearly when a required source or binary is absent.
4. Check the selected branch's build definitions and verify the resulting product and installed files.

Pixel trees are strong examples of explicit composition, partition-aware modules, shipping-common configuration, and release-matched manifests. They also include Google product requirements and proprietary integration. Copy their ownership patterns, then validate every setting against the helluvaOS branch and target hardware.

## Device-tree review gates

Before merging a device tree, require evidence for these gates:

- **Product resolution:** `AndroidProducts.mk` exposes the intended target, inheritance resolves, and the product builds from a clean checkout using the documented manifest.
- **Partition placement:** each module installs to its intended partition; system/vendor dependencies follow the branch's stable-interface rules.
- **Hardware declarations:** fstab, init, ueventd, permissions, overlays, VINTF and kernel modules match observed hardware and the exact vendor release.
- **Compatibility:** run the branch's applicable VINTF checks, SELinux policy checks and compatibility tests. Keep declared HALs and features aligned with implemented behavior.
- **Vendor inputs:** keep proprietary BSP content in its authorized repository and include the project in the build manifest. Inspect packaged files when debugging an integration issue.
- **Runtime proof:** verify boot, encryption, display, input, audio, connectivity, sensors, suspend/resume and OTA-relevant behavior on the target device. Separate build success from device evidence.

For image and vendor boundaries, see [[Vendor Compatibility Contracts]] and [[Boot and Kernel Contract]]. For the subsystem evidence matrix, see [[Hardware Bring-up Matrix]].

## When to extract common code

1. Keep hardware configuration local for the first board unless there is an existing, verified shared input.
2. On a second consumer, compare what both boards actually ship. Move only the statements both boards use. Keep fstab differences, panel tables, calibration, SKU declarations and image geometry in each board's configuration. Share only the files and settings that match in both inputs and behavior.
3. Keep dependencies one-way: the board consumes shared family, SoC, or subsystem configuration; the shared layer stays independent of individual boards.
4. Review the resulting installed-file and VINTF differences for both products. Build both affected targets. Mark untested targets **not run**. See [[Maintainer Builds and Release Checks]].

> [!note] Choose inputs for the target board
> Derive release variables, vendor paths, factory products, launch properties, and partition sizes from the target's requirements and artifacts. Document any required debug or check exception. Obtain the target's vendor inputs and verify boot on that board.
