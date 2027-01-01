---
tags:
  - aosp/build
  - aosp/images
---

# Inspect Build Outputs

Inspect the artifact from the selected target before testing on hardware. Source files show intent; the build output shows what the product packaged.

## Pick the artifact

| Artifact | When to use it |
| --- | --- |
| Product images in the resolved product output directory | Inspect the final boot or partition image that the product's installation instructions identify. |
| Target-files archive | Inspect partition contents and metadata, run package compatibility checks, and supply input to the branch's [OTA tools](https://source.android.com/docs/core/ota/tools). Keep the exact archive used to generate a release or incremental OTA. |
| OTA package | Test the product's supported update path from its documented source build. Identify the source and target builds used in the test report. |

After lunch, read `ANDROID_PRODUCT_OUT` to find the selected product's images. Run the branch's target-files build step when you need the archive; AOSP exposes `m target-files-package` in branches with the [target-files goal](https://android.googlesource.com/platform/build/+/refs/tags/android-16.0.0_r1/core/Makefile). Use the path reported by that build or its distribution step. Select the exact archive by product and build identity; an incremental output directory can contain files from earlier runs.

## Inspect one target-files archive

Set `target_files` to the archive's absolute path. Treat the archive as data; this command lists entries without unpacking them into the checkout.

```bash
(
  set -e
  : "${target_files:?Set the absolute target-files path}"
  if ! test -f "$target_files"; then
    printf 'Missing target-files archive: %s\n' "$target_files" >&2
    exit 1
  fi
  unzip -Z1 "$target_files" | rg '^(BOOT|RECOVERY|VENDOR_BOOT|INIT_BOOT|SYSTEM|VENDOR|ODM|PRODUCT|META)/'
)
```

For example, to verify a vendor configuration installed at `/vendor/etc/exampletab/exampletab-hardware.xml`, look for the following entry in a product with a separate `VENDOR/` tree:

```bash
unzip -Z1 "$target_files" | rg -x 'VENDOR/etc/exampletab/exampletab-hardware.xml'
```

Replace this fictional path with the product's expected entry. Older or differently configured products can fold a partition under another archive root. Determine the layout from the archive and the selected branch; AOSP's [target-files VINTF checker](https://android.googlesource.com/platform/build/+/c3fa5c5a55/tools/releasetools/check_target_files_vintf.py) illustrates these path mappings.

## Read boot, AVB, and super metadata

Use the selected checkout's host tools. AOSP's [`unpack_bootimg`](https://android.googlesource.com/platform/system/tools/mkbootimg/+/refs/heads/main/unpack_bootimg.py) prints image metadata and extracts the kernel, ramdisk, DTB, and vendor ramdisk fragments supported by that image format. Run it against each image that exists in the product output:

```bash
set -eu
: "${ANDROID_PRODUCT_OUT:?Source the build environment and select the product first}"
: "${inspect_dir:?Set a new output directory for this inspection}"
mkdir -- "$inspect_dir"

for image_name in boot vendor_boot init_boot recovery; do
  image="$ANDROID_PRODUCT_OUT/$image_name.img"
  if test -f "$image"; then
    unpack_bootimg --boot_img "$image" --out "$inspect_dir/$image_name"
  fi
done
```

Compare the reported header, command line, ramdisk placement, DTB, and vendor ramdisk table with the launch design and stock image. For header v4, check each fragment's name, type and board IDs against the bootloader selection rules. Inspect extracted ramdisks for the expected fstab and recovery contents. In each module-bearing ramdisk, check `/lib/modules/modules.dep`, `modules.softdep`, `modules.alias`, `modules.options`, `modules.load` and, for recovery, `modules.load.recovery`. Confirm the first-stage load list contains the storage and bus modules required before logical mounts, with each dependency available in that ramdisk. An extracted file proves packaging, not that the bootloader selects or loads it.

For the stock DTB and individual DTBO entries, use the extraction workflow in [[Kernel Device Tree Source#Derive the board inventory from stock images]].

Use AOSP's [`avbtool info_image`](https://android.googlesource.com/platform/external/avb/+/refs/heads/main/avbtool.py) on each generated vbmeta image to inspect descriptors, chained partitions, flags, and rollback index:

```bash
for image_name in vbmeta vbmeta_system vbmeta_vendor; do
  image="$ANDROID_PRODUCT_OUT/$image_name.img"
  if test -f "$image"; then
    avbtool info_image --image "$image"
  fi
done
```

Use this output to inspect AVB descriptors, flags and rollback indexes. Confirm key trust and rollback acceptance separately from the target's verified-boot state and documented bootloader test path.

For dynamic partitions, inspect `super.img` metadata with the branch-matched `lpdump`. It accepts a raw super image or block device. If the build output is Android sparse, convert it to a separate raw file with `simg2img` first; check available disk space because the raw file uses the full expanded size. Compare partition membership and group limits with `BoardConfig.mk` and the target-files metadata. See AOSP's [dynamic partition tools](https://android.googlesource.com/platform/system/extras/+/refs/heads/main/partition_tools/README.md) and [dynamic partition implementation](https://source.android.com/docs/core/ota/dynamic_partitions/implement).

| Change | Read the package for | Check on device afterward |
| --- | --- | --- |
| HAL, init, or SELinux | The expected provider binary, init definition, manifest fragment, and relevant policy output in the correct partition. Check effective VINTF for the product and SKU. | Process start, domain, service registration, and caller operation. |
| Kernel, modules, or mounts | The correct boot or vendor-boot inputs, module lists and dependencies, first-stage fstab, and required images. | Running kernel, expected mounts, module load, and affected feature. |
| Product packages, overlays, or properties | Installed paths, packaging configuration, and product identity for the selected variant. | The actual package, resource, or property effect through the intended consumer. |
| OTA or partition change | Required images, group limits and update metadata. Compare old and new archives when the change affects upgrades. | Install or update from the supported baseline; check boot and snapshot merge where the product uses Virtual A/B. |

Run the selected branch's target-files VINTF checker against the exact archive under test:

```bash
: "${ANDROID_HOST_OUT:?Select the product build first}"
: "${target_files:?Set the target-files archive to inspect}"
m check_target_files_vintf
"$ANDROID_HOST_OUT/bin/check_target_files_vintf" "$target_files"
```

The checker validates compatibility from the merged target-files layout, including partition mappings and SKU-specific inputs. Read its output: current AOSP skips the check when `PRODUCT_ENFORCE_VINTF_MANIFEST` is not enabled, and reports that skip as a warning. Treat a skip as unverified; only a completed check validates compatibility. See the [AOSP checker](https://android.googlesource.com/platform/build/+/refs/heads/main/tools/releasetools/check_target_files_vintf.py), [[Vendor Compatibility Contracts]] and [[Verify and Release]].
