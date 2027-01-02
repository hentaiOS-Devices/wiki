---
tags:
  - aosp/build
  - helluvaos/onboarding
---

# First Maintainer Run

Build the registered helluvaOS product on your own builder. Use the matching physical device for boot and feature checks.

## 1. Get the build inputs

[[Get the Source]] has the helluvaOS manifest and the accounts that it needs. For a new device, use [[Starter Device Tree]] to design the product and [[Add a Device]] to connect it to helluvaOS. The starter files use a fictional board; use the real product once it is registered.

| Get this from the product or project owner | Confirm before building |
| --- | --- |
| Manifest URL, ref, and manifest filename | Use the product's Android base and device projects. |
| Registered lunch target and device codename | Confirm the product, release configuration if the branch defines one, and build variant. Start development checks with the supported `userdebug` target. |
| Device model, SKU, and required stock firmware build | Match kernel and vendor binaries to that SKU and baseline. Confirm which inputs the project supplies and which the maintainer supplies separately. |
| Host and build instructions for the selected branch | Check [AOSP host requirements](https://source.android.com/docs/setup/start/requirements) and any project-specific host dependencies. Check available storage on the filesystems that hold source and output. |
| Test device and the product's install and recovery instructions | Identify the exact SKU, known-good image, data impact, and recovery path. Build and inspect on the host while device access or installation instructions are pending. |

## 2. Sync and build

For helluvaOS, use the commands in [[Get the Source#Sync the tree]] and skip the block below. For another project, on a new, empty source directory, fill in `manifest_url`, `manifest_ref`, and `manifest_file` with the published project values. Use the project's named file, or `default.xml` when that is what it publishes. Google's current plain AOSP flow uses `repo init --partial-clone --no-use-superproject` and `repo sync -c -j8`. Resolve sync failures before building. See [AOSP source download](https://source.android.com/docs/setup/download).

```bash
(
  set -e
  : "${manifest_url:?Set the published manifest URL}"
  : "${manifest_ref:?Set the published manifest ref}"
  : "${manifest_file:?Set the published manifest file}"
  repo init --partial-clone --no-use-superproject \
    -u "$manifest_url" -b "$manifest_ref" -m "$manifest_file"
  repo sync -c -j8
)
```

For an existing checkout, run [`repo status`](https://source.android.com/docs/setup/reference/repo#status) before syncing. Inspect modified projects with Git and preserve local changes. If the baseline differs, use a separate checkout for the first known-good build. Check the required product, vendor, and kernel paths and confirm that external prebuilts contain the complete binary data.

After sync, check that each required private BSP project appears at the path used by the product files. A normal sync skips projects assigned only to Repo's `notdefault` group; include any named groups in the documented `repo init --groups=...` command.

If the kernel uses a separate Repo checkout, sync and build it through its own manifest. The Android checkout's `repo sync` does not fetch kernel-manifest projects into that checkout. Confirm that the kernel build can see its DTS, modules and tools, then stage or publish the resulting distribution where Android packaging expects it. See [[Starter Kernel Integration]].

From the checkout root, set `lunch_target` to the target string defined by the product and `OUT_DIR` to a path on a filesystem with enough space and inodes. Use a new output path for the first clean baseline; reuse that path for incremental builds of the same checkout and baseline. Use a different path when comparing another platform or manifest. AOSP places product outputs below `OUT_DIR`; confirm the resolved product output after `lunch`. See Google's [build guide](https://source.android.com/docs/setup/build/building).

```bash
export OUT_DIR=/mnt/android-out/helluvaos-exampletab-android17

source build/envsetup.sh &&
  lunch "${lunch_target:?Set the verified lunch target}" &&
  test -n "$ANDROID_PRODUCT_OUT" &&
  printf 'Product output: %s\n' "$ANDROID_PRODUCT_OUT" &&
  m
```

For a failure, start at [[Build AOSP#Diagnose the first error]]. Save the first actionable error.

## 3. Inspect, test, and hand off

1. Use [[Inspect Build Outputs]] to identify the image or target-files archive for the selected product.
2. If you have the supported device and authorization to install, follow that product's installation and recovery instructions. Use the selected device's running fingerprint to confirm the image under test. See [[Verify and Release]] for boot triage and [[Hardware Bring-up Matrix]] for feature checks.
3. Report build, artifact inspection, boot, and feature results separately in [[Maintainer Builds and Release Checks#Report a check]]. If the device or install instructions are unavailable, mark device checks **not run** and name the blocker.

## Bring-up sequence for a new board

Use this sequence when the project adds a device or changes its Android base. Complete each gate before moving to the next one.

1. **Confirm the baseline.** Identify the product target, SKU, stock firmware build, kernel baseline, vendor API/FCM level, and boot layout. Check that vendor and kernel inputs match the target device and Android base.
2. **Resolve the product.** Confirm product registration, inheritance, board selection, architecture, partition sizes, and image generation. Build the smallest documented target first; inspect the generated product variables and output paths.
3. **Check cross-partition contracts.** Inspect effective device/framework manifests and matrices, VINTF versions, init service declarations, SELinux policy versions, and module install partitions. Run `assemble_vintf` through the branch's build targets and review merged output; generated XML still needs comparison with packaged providers.
4. **Validate boot prerequisites.** Match boot header and ramdisk placement to the device's launch design. Confirm DTB/DTBO selection, first-stage fstab, early module dependencies and firmware paths. Check image sizes against the bootloader limits and partition map.
5. **Boot and check recovery.** Use the project-authorized install path. Confirm the running build, encrypted data mounts and recovery access. If boot fails, report the last working stage and relevant log excerpt.
6. **Test by subsystem.** Use [[Hardware Bring-up Matrix]]. Run the defined feature operation and its recovery case after a cold boot and after suspend/resume where relevant.
7. **Run compatibility suites.** Select CTS, VTS, and other tests from the Android release and declared hardware features. Explain skipped tests by the feature or hardware that makes them inapplicable.
8. **Check update and recovery paths.** Test the supported slot/OTA path and recovery behavior on a test device with a known recovery route. Check data retention separately from first-boot behavior.
9. **Report the result.** State the build target, host build result, device test result, known failures, and unrun checks.

Google's [VTS documentation](https://source.android.com/docs/core/tests/vts) describes kernel and HAL testing. Its [VINTF tools](https://source.android.com/docs/core/architecture/vintf/resources) validate manifests and matrices, then require a human review of the generated manifest against packaged providers. Dynamic-partition products also require userspace fastboot support for partition flashing; follow the device's supported recovery instructions and Google's [fastbootd design](https://source.android.com/docs/core/architecture/bootloader/fastbootd).
