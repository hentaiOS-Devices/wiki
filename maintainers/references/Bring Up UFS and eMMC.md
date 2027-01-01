---
tags:
  - aosp/hardware
  - aosp/storage
  - aosp/kernel
  - aosp/testing
status: preliminary
---

# Bring Up UFS and eMMC

Use this page for the physical storage controller and the boot path that depends on it. Keep filesystem policy and user-data encryption in [[Bring Up File-Based Encryption]]. Keep partition layout and kernel image selection in [[Boot and Kernel Contract]].

## Ownership boundary

The kernel owns the storage host controller, PHY, link and block device. On Qualcomm platforms, UFS commonly depends on the UFS host driver, a Qualcomm host layer, the UFS PHY, clocks, regulators, interconnect votes and optional inline-crypto support. The device tree describes the board's controller instance and its supplies, clocks, resets, interconnects, PHY and power properties. Use the binding and driver in the selected kernel branch; Qualcomm driver names and DT properties change between BSP generations.

The Android product owns first-stage module placement and load configuration, ramdisk fstab, boot-device identification, logical partition setup and recovery module loading. The bootloader owns the initial storage access needed to load boot images and verify them.

Public examples show why storage belongs in the kernel module and boot contract. Qualcomm's RB5 guide treats UFS controller configuration, provisioning and power modes as separate topics. Qualcomm-derived SM8550 and SM8750 community module lists name the UFS host, PHY and inline-crypto modules as distinct inputs. Use the target board's kernel sources and stock images to identify its actual drivers and layout.

## Bring-up sequence

1. **Identify the actual medium and boot path.** Confirm UFS or eMMC, controller instance, logical units, partition names, A/B layout, `super` layout and recovery path from the target hardware and stock images.
2. **Port the kernel support.** Check the target kernel's host, PHY and crypto drivers; Kconfig dependencies; compatible strings; DT bindings; clock, regulator, interconnect and reset definitions. Validate binding changes with `dt_binding_check` and the compiled board tree with `dtbs_check` when the branch supports these targets.
3. **Build early modules into the right image.** If a module is needed before first-stage mounts, place it in the vendor ramdisk and list it in `modules.load` after its dependencies. Add a recovery load list for recovery boot. Inspect generated `modules.dep`, `modules.alias`, and load lists in the image.
4. **Set the boot-device path.** On Android 12+ launch devices, pass `androidboot.boot_devices` through bootconfig. Match its value to the platform component of the actual `/dev/block/platform/.../by-name` symlink. First-stage `init` uses it to create by-name links.
5. **Mount partitions from ramdisk fstab.** For dynamic partitions, place fstab in the ramdisk and mark applicable logical partitions with `logical,first_stage_mount`. Keep fstab entries out of DTS and DT overlays. Verify slot selection, AVB descriptors, filesystem type and mount flags against the product layout.
6. **Exercise normal and recovery boot.** Cold boot, reboot, enter recovery, mount required partitions, and run an OTA update/rollback path where the product supports it. Check that each path loads its own required modules and resolves the same partition map.
7. **Check storage behavior after boot.** Read and write representative files, exercise app/data workloads, and inspect kernel logs for link resets, command timeouts, I/O errors and crypto failures. Repeat under sustained I/O and screen-off suspend/resume. Compare latency and throughput with a stable workload and thermal state when performance is in scope.

Useful observations on a device:

```sh
adb shell cat /proc/cmdline
adb shell getprop ro.boot.boot_devices
adb shell ls -l /dev/block/platform/*/by-name
adb shell dmesg | grep -Ei 'ufshcd|ufs|mmc|scsi|inline.?crypt|I/O error|timeout|reset'
adb shell dumpsys diskstats
```

Use paths and commands supported by the target build. Recovery has its own ramdisk and module set, so check it from recovery as well as Android.

## Failure isolation

| First failing layer | Inspect |
| --- | --- |
| Controller never probes | DT compatible, register range, interrupt, clocks, regulators, PHY and kernel config. |
| Controller probes but no logical unit appears | Link startup, PHY lane/rate configuration, device power, controller logs and the physical medium. |
| Block device exists but first-stage mount fails | `androidboot.boot_devices`, by-name links, ramdisk fstab location, module load order, slot and AVB flags. |
| Android boots but recovery cannot mount | Recovery ramdisk module set, `modules.load.recovery`, recovery fstab and image/DTB selection. |
| I/O errors appear under load or resume | UFS/eMMC error and reset counters, PHY/power transitions, interconnect/clock state, inline crypto and suspend recovery. |
| Encryption or unlock fails after storage works | Follow [[Bring Up File-Based Encryption]] and inspect `vold`, KeyMint and fscrypt separately from controller enumeration. |

Google documents the first-stage storage contract in [kernel module support](https://source.android.com/docs/core/architecture/kernel/kernel-module-support), the [generic boot partition](https://source.android.com/docs/core/architecture/partitions/generic-boot), and [dynamic partition implementation](https://source.android.com/docs/core/ota/dynamic_partitions/implement). Qualcomm's [RB5 UFS guide](https://docs.qualcomm.com/bundle/publicresource/topics/80-88500-4/89_UFS.html) describes controller configuration and UFS power states. Linux documents [DT binding validation](https://docs.kernel.org/devicetree/bindings/writing-schema.html).

See [[Hardware Bring-up Matrix]], [[Kernel Device Tree Source]], [[Boot and Kernel Contract]], and [[Bring Up File-Based Encryption]].
