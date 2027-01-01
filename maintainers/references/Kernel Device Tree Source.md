---
tags:
  - aosp/kernel
  - aosp/device-tree
status: preliminary
---

# Kernel Device Tree Source

Use this page for Linux DTS, DTB and DTBO files. Use [[Design a Device Tree]] for Android product makefiles and board configuration.

## Keep the hardware description with the kernel

The kernel DTS describes hardware the kernel cannot discover. The bootloader loads the compiled DTB, and may apply a DTBO to select board- or SKU-specific hardware data. Keep SoC and board descriptions in the kernel build's source set. That source set may use one repository or several manifest-managed projects. Keep the kernel integration owner responsible for combining those inputs and producing the DTB/DTBO used by the selected Android product. Keep Android package selection, boot image composition and partition configuration in the Android device tree.

Follow the target kernel's existing hierarchy. Reuse the SoC `.dtsi` for shared controllers and define board wiring, panel, regulator, GPIO, interrupt and SKU differences in the board files. Add an overlay only when the boot flow selects that configuration. Do not copy a nearby device's whole DTS: verify addresses, interrupts, clocks, regulators, pin control, memory regions and compatible strings for the target board.

The upstream Qualcomm tree gives a useful layout example: [`sm8550.dtsi`](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/qcom/sm8550.dtsi) describes SoC blocks, [`sm8550-hdk.dts`](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/qcom/sm8550-hdk.dts) describes the board, and the [QCOM DTS Makefile](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/qcom/Makefile) lists base DTBs and ordered combinations with display-card or camera-card overlays. Use this as an ownership pattern. Follow the selected Android kernel branch's actual path and build target.

Xiaomi MiCode publishes kernel source and kernel device trees in separate repositories. Its [`kernel_devicetree` index](https://github.com/MiCode/kernel_devicetree) maps device branches to Android release and Qualcomm baseline. Fairphone's [Gen. 6 kernel index](https://code.fairphone.com/projects/fairphone-gen-6/kernel.html) lists common and subsystem device-tree projects separately from its kernel modules. These layouts show that source ownership can span projects. Check the selected manifest, DTS build rules and output paths before deciding which files the Android product must package.

## Derive the board inventory from stock images

Use the matching stock firmware build to locate the board's DTB and DTBO inputs. Record which partition contains the base DTB, the `dtbo.img` entry order and metadata, and the board/SKU values the bootloader uses. Keep this binary inspection separate from source authoring: decompiled DTS is a readable view of a compiled tree, while the kernel source and binding schemas own changes.

From the selected AOSP checkout, use its host tools against the extracted stock images:

```sh
set -eu
: "${ANDROID_HOST_OUT:?Select a product or build the host tools first}"
: "${stock_images:?Set the directory containing extracted stock images}"
: "${dt_inspect_dir:?Set a new directory for extracted DT files}"
mkdir -p "$dt_inspect_dir"

for image_name in boot vendor_boot; do
  image="$stock_images/$image_name.img"
  if test -f "$image"; then
    unpack_bootimg --boot_img "$image" --out "$dt_inspect_dir/$image_name"
  fi
done

if test -f "$stock_images/dtbo.img"; then
  mkdtimg dump "$stock_images/dtbo.img" \
    -o "$dt_inspect_dir/dtbo-table.txt" \
    -b "$dt_inspect_dir/overlay"
fi
```

`unpack_bootimg` prints the header information and extracts a DTB when that boot image format contains one. `mkdtimg dump -b` writes each DTBO payload as `overlay.0`, `overlay.1`, and so on, while the text output records the matching table metadata. AOSP also supplies `mkdtboimg`; use the branch's supported utility for the table version. For compressed version 1 entries, its `dump --decompress` option writes decompressed FDTs:

```sh
mkdtboimg dump "$stock_images/dtbo.img" \
  --output "$dt_inspect_dir/dtbo-table.txt" \
  --dtb "$dt_inspect_dir/overlay" --decompress
```

Use the branch-matched `dtc` to decompile each extracted FDT when a text view helps:

```sh
: "${base_dtb:?Set the extracted DTB path reported by unpack_bootimg}"
dtc -I dtb -O dts "$base_dtb" \
  -o "$dt_inspect_dir/stock-base.dts"
dtc -I dtb -O dts "$dt_inspect_dir/overlay.0" \
  -o "$dt_inspect_dir/overlay.0.dts"
```

Adjust the DTB path to the file reported by `unpack_bootimg`; boot images and DTB placement vary by header and board. Repeat the overlay command for the entries that exist. If the stock package uses compression or a vendor wrapper around an image, identify and unpack that container with its documented tool before running AOSP image tools.

On a matching device where `/sys/firmware/fdt` is readable, capture the bootloader's merged tree as a separate artifact:

```sh
adb exec-out cat /sys/firmware/fdt > "$dt_inspect_dir/runtime-merged.dtb"
dtc -I dtb -O dts "$dt_inspect_dir/runtime-merged.dtb" \
  -o "$dt_inspect_dir/runtime-merged.dts"
```

Compare the stock table IDs, revisions, compatible strings and overlay order with the corresponding kernel build inputs and bootloader selection rules. Use the running device's `ro.boot.dtbo_idx` and merged live tree to confirm which overlays the bootloader applied. The extracted stock tree shows a built artifact; the live tree shows the result on that SKU. Both are inputs to source review and DTS validation. See Google's [DTB/DTBO partition guide](https://source.android.com/docs/core/architecture/dto/partitions), [boot image tools](https://android.googlesource.com/platform/system/tools/mkbootimg/+/refs/heads/main/unpack_bootimg.py), and AOSP's [`mkdtimg` dump and extraction implementation](https://android.googlesource.com/platform/system/libufdt/+/refs/heads/main/utils/src/mkdtimg_dump.c) and [`mkdtboimg.py` dump implementation](https://android.googlesource.com/platform/system/libufdt/+/refs/heads/main/utils/src/mkdtboimg.py).

## Identify the overlay flow

Trace each overlay through the build and boot flow to identify who applies it before adding a file:

| Flow | What happens | Integration owner |
| --- | --- | --- |
| DTB built into or alongside the kernel | Kbuild compiles the board DTS into a DTB; the kernel image or bootloader loads that DTB. | DTS source project or projects, manifest and kernel build target. |
| Android DTBO partition | The Android build packages DTBO entries and metadata; the bootloader selects matching overlays and passes the merged tree to Linux. | Kernel overlay source/build plus Android image packaging and bootloader matching rules. |
| BSP build-time overlay merge | A BSP build tool merges out-of-tree overlays into a base DTB before image creation. Qualcomm's Linux kernel guide documents this flow using `fdt_overlay`. | BSP build system and its base/overlay input definitions. |

Qualcomm's `fdt_overlay` example belongs to its Qualcomm Linux BSP flow and gives downstream board additions a separate source owner. That Yocto flow differs from AOSP Android DTBO packaging. For helluvaOS, use the Android boot contract and selected kernel BSP's build target. See Qualcomm's [kernel development guide](https://docs.qualcomm.com/bundle/publicresource/topics/80-70030-3/kernel-development.html) and Google's [Android DTO model](https://source.android.com/docs/core/architecture/dto).

For an Android DTBO flow, compile the overlay with symbol support (`dtc -@`) so fixups can resolve labels in the base DT. Each overlay must target nodes from the base DT. Do not make an overlay reference a node added by another overlay; the Android overlay application model does not merge symbol tables between overlays. Apply overlays in the tested bootloader order, report that order with `androidboot.dtbo_idx`, and validate the resulting tree. See Google's [overlay compile and validation rules](https://source.android.com/docs/core/architecture/dto/compile).

Use a `compatible` string documented by a binding supported in the selected kernel. If the hardware needs a new property or compatible, add or update its binding in the kernel build's source set and validate the schema before relying on it in DTS. Keep the binding and its DTS consumer on compatible revisions, whether one project or separate projects own them. For vendor properties, define the type and a precise description in the schema; reference `schemas/types.yaml` for non-boolean values. Keep the binding's example limited to the described device. See Linux's [binding schema guide](https://docs.kernel.org/devicetree/bindings/writing-schema.html) and [DTS coding style](https://docs.kernel.org/devicetree/bindings/dts-coding-style.html).

## Validate bindings and compiled trees

Use the kernel branch's toolchain and configuration. From a configured kernel source checkout, a Kbuild tree with schema support can run:

```sh
make O=out ARCH=arm64 dt_binding_check
make O=out ARCH=arm64 dtbs_check
```

Set `DT_SCHEMA_FILES` to limit a check to the binding being changed, for example:

```sh
make O=out ARCH=arm64 dt_binding_check DT_SCHEMA_FILES=binding.yaml
make O=out ARCH=arm64 dtbs_check DT_SCHEMA_FILES=binding.yaml
```

Replace `binding.yaml` with the changed schema filename or a supported path pattern.

`dt_binding_check` validates the schema. `dtbs_check` validates compiled DT instances against schemas and can skip bindings that have schema errors, so run both when changing a binding. Use the kernel repository's configured Kleaf or downstream build target when that repository uses a different build entry point. Review schema errors and new DT warnings alongside the DTB build result.

## Check Android packaging and runtime selection

Trace the output into the actual boot flow: identify whether the board loads a DTB from `boot`, `vendor_boot`, a separate DTB partition, or another documented location, and whether it selects a DTBO from `dtbo`. Check the built image and DTBO table against the bootloader's board ID, revision and SKU selection rules. Keep DTB and DTBO packaging aligned with the selected kernel and boot image configuration. Google's [device tree overlay guide](https://source.android.com/docs/core/architecture/dto) documents the bootloader/DTB/DTBO model and partition integration.

Inspect the packaged table, not only the source list. AOSP's `mkdtimg dump` reports the table entry order, IDs, revisions, custom fields, and each entry's compatible string:

```sh
mkdtimg dump "$PRODUCT_OUT/dtbo.img"
```

Match every entry to the build input and bootloader selection rule. Check that the image fits the target partition and that any AVB footer or descriptor matches the product's AVB configuration. Pixel device configuration demonstrates one packaging pattern: `BOARD_PREBUILT_DTBOIMAGE` points at a kernel-distribution output, and the AOSP build copies it into `dtbo.img` and adds the AVB footer when AVB is enabled. Derive the path and packaging flags from the selected product's build rules. See Google's [redbull BoardConfig](https://android.googlesource.com/device/google/redbull/%2B/48abffd/BoardConfig-common.mk) and [DTB/DTBO partition guide](https://source.android.com/docs/core/architecture/dto/partitions).

For a multi-SKU board, identify the selection rules before changing the overlay list. AOSP's [multiple-DT guide](https://source.android.com/docs/core/architecture/dto/multiple) describes selecting one base DT by SoC ID, then selecting compatible overlays by board ID. A board can use several overlays in a defined order. Keep one base-plus-overlay set for each supported hardware configuration, and check the bootloader's selection behavior against the DTBO table.

When the bootloader loads a DTBO partition, report the applied zero-based overlay indexes with `androidboot.dtbo_idx` in the order applied. On Android, check `ro.boot.dtbo_idx`; this property is populated from the boot parameter. Run the release-matched VTS DTBO checks to validate the reported indexes, partition and resulting DT. On Android 12 with kernel 5.10 or later, the parameter is passed through bootconfig. Inspect the live DT after boot and confirm that the nodes changed by the selected overlays reached the kernel. See AOSP's [DTO compile and verification guide](https://source.android.com/docs/core/architecture/dto/compile).

On the matching device, inspect the live tree exposed by `/proc/device-tree` or `/sys/firmware/devicetree/base` where available. Check the selected `compatible` values and the nodes changed by the patch. Then check the driver's probe result and the client-visible hardware operation. Compare the source schema result, packaged DTB/DTBO table, reported selected indexes and live nodes as separate checkpoints.

For a DTBO change, save these outputs together in the maintainer's normal build notes:

1. The `mkdtimg dump` output for the packaged image.
2. The device's `ro.boot.dtbo_idx` value and the corresponding entries in the dump.
3. The relevant live-tree properties and the driver's probe or bind result.
4. The hardware operation that uses the changed node.

This sequence catches an overlay that compiles and packages but is absent, selected in the wrong order, or ineffective in the merged tree. A successful `dtbs_check` does not establish that the bootloader selected the image entry.

For changes to boot image contents, DTB/DTBO layout or selection, follow [[Boot and Kernel Contract]] and [[Inspect Build Outputs]]. For subsystem behavior, use [[Hardware Bring-up Matrix]].

For a kernel-version upgrade, port DTS and bindings against the target kernel's schema and driver set. Use [[Upgrade the Kernel Version]] for the wider migration sequence.

## Sources

- Linux, [Writing Devicetree Bindings in json-schema](https://docs.kernel.org/devicetree/bindings/writing-schema.html)
- Linux, [Devicetree Sources (DTS) Coding Style](https://docs.kernel.org/devicetree/bindings/dts-coding-style.html)
- Linux, [Submitting Devicetree binding patches](https://docs.kernel.org/devicetree/bindings/submitting-patches.html)
- Google, [Device tree overlays](https://source.android.com/docs/core/architecture/dto)
- Google, [Multiple device trees and overlays](https://source.android.com/docs/core/architecture/dto/multiple)
- Google, [Compile and verify device tree overlays](https://source.android.com/docs/core/architecture/dto/compile)
- Qualcomm, [Kernel device-tree and overlay build flow](https://docs.qualcomm.com/bundle/publicresource/topics/80-70030-3/kernel-development.html)
- Xiaomi MiCode, [Kernel device-tree branches and device baselines](https://github.com/MiCode/kernel_devicetree)
- Qualcomm, [Shipping multiple devicetrees and board identification](https://www.qualcomm.com/developer/blog/2024/05/request-for-comment-about-shipping-multiple-devicetrees--identif)
