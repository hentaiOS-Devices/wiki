---
tags:
  - aosp/boot
  - aosp/triage
---

# Triage First Boot Failures

Find the earliest stage that fails. Use the same product image and device state while investigating. Start with passive inspection of the built images and available logs; use the device only through the project's approved test procedure.

## Failure stages

| Stage | First checks | Typical owner |
| --- | --- | --- |
| Bootloader rejects image | Image header version, AVB/vbmeta state, slot, image size and partition name. | Boot image build settings or device boot contract. |
| Kernel does not start | Kernel format/compression, DTB/DTBO selection, boot arguments/bootconfig and console output. | Kernel build, bootloader contract or device tree. |
| First-stage init cannot mount | First-stage fstab paths/flags, logical partition metadata, early module dependencies and firmware paths. | Ramdisk, fstab, partition config or kernel/module set. |
| Kernel driver fails | Module load result, dependency order, symbol/KMI compatibility, device-tree node status and driver probe output. | Kernel, module packaging or board DTS. |
| Android init/service fails | Parsed init action, trigger, executable path, file labels, domain transition and process exit. | Init file, installed binary or SELinux policy. |
| HAL does not register | Effective VINTF manifest/matrix, service instance, Binder/HIDL transport, lazy startup and process state. | HAL module, service declaration or VINTF config. |
| Feature fails after registration | Client request, HAL response, firmware/config use and physical result. | Interface implementation, calibration or hardware path. |

## Work from the first failure

1. Identify the first failing stage from bootloader output, kernel log, init log or framework log. Later errors can be consequences of an earlier mount or driver failure.
2. Inspect the built image that supplies the failing component. Confirm the file, destination, image format and relevant configuration.
3. Follow the component to its owner: device product, board config, vendor project, kernel tree, firmware input, init or policy.
4. Change one failing boundary. Rebuild only the affected target first, then build the product image needed to validate packaging.
5. Re-test the original action. Confirm the failed stage now passes and check one adjacent behavior that uses the same component.

Do not add a manifest entry, VINTF instance, init service, property, or SELinux allow rule to quiet a later symptom. Confirm the provider exists, is packaged, starts and implements the requested operation.

## Read logs by stage

Keep the first relevant timestamp and read forward until the first fatal error. Search for the owning subsystem and correlate its messages across kernel, init and framework logs. Common patterns:

- `VFS: Unable to mount root fs`, missing block device or repeated probe deferral: check DTB/DTBO, storage driver, early module ordering and firmware availability.
- `fs_mgr` cannot find a logical partition or mount it: check first-stage fstab device name and flags, `super` metadata, boot device path, AVB setup and slot selection.
- `init` reports an action or service failure: check rc parse errors, trigger conditions, executable path, file mode/label, and the process exit reason.
- `avc: denied`: identify source domain, target type, object class and requested permission for the failed operation. Check labels and domain transition before adding a narrow policy rule. Keep enforcing mode enabled during validation.
- `hwservicemanager` or `servicemanager` registration errors: compare instance names and interface versions with the effective VINTF files, then check whether the provider process started and stayed alive.
- Client timeout with a registered service: inspect the client request, provider logs and firmware response, then repeat the operation through the client after fixing the first failed boundary.

### The boot animation does not end

The kernel and init work, and the framework does not finish its start. If adb answers, read the state before you restart the device:

```sh
adb shell getprop init.svc.zygote
adb shell getprop sys.boot_completed
adb logcat -b all -d > boot.log
```

If `init.svc.zygote` shows `restarting`, or the process ID of `system_server` changes, the system server crashes again and again. Find the first `FATAL EXCEPTION IN SYSTEM PROCESS` in `boot.log`. The reason is often in the lines before it, not in the crash itself. If nothing crashes, look for the service or HAL that the system server waits for. If adb does not answer, use pstore.

For offline build checks, use the selected branch's VINTF host tools on target-files. For a device-only issue, inspect the exact running build and collect logs around the operation. Do not infer that a missing log means success; identify the expected event and confirm it with the relevant state or client operation.

## Recover the previous kernel log with pstore

After a failed boot or kernel panic, check for a persistent kernel log before starting another test boot. AOSP's BootReceiver reads `/sys/fs/pstore/console-ramoops` and `/sys/fs/pstore/console-ramoops-0` when available. The exact pstore filenames depend on the kernel and platform configuration.

```bash
adb shell ls -l /sys/fs/pstore
adb pull /sys/fs/pstore ./pstore-from-failed-boot
```

Use recovery or the next booted system to retrieve the files when the failed build cannot start `adbd`. Copy the available entries before repeating the boot; a later crash or reboot can replace the RAM-backed data. Read them with the kernel log and the matching boot image details, starting at the earliest fatal message.

An empty or missing pstore directory does not establish that the kernel did not panic. Ramoops requires persistent RAM reserved for its log and kernel/platform configuration that exposes the backend. Check the target kernel config for `CONFIG_PSTORE`, `CONFIG_PSTORE_CONSOLE` and `CONFIG_PSTORE_RAM`, the board's ramoops reserved-memory definition, and the selected init/recovery pstore mount. AOSP's [BootReceiver log sources](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android16-release/services/core/java/com/android/server/BootReceiver.java) and the Linux [ramoops guide](https://docs.kernel.org/admin-guide/ramoops.html) describe these inputs.

## Boot image details that affect triage

- Android 13 launch devices place the generic ramdisk in `init_boot`; an Android 12 device upgraded to Android 13 keeps its earlier layout. Check the device's launch/upgrade design in AOSP's [generic boot guide](https://source.android.com/docs/core/architecture/partitions/generic-boot).
- `vendor_boot` can contain device-specific ramdisks, early modules and DTB data. With header v4, the bootloader can select ramdisk fragments. Check which fragments it loads for normal and recovery boot. See [vendor boot partitions](https://source.android.com/docs/core/architecture/partitions/vendor-boot-partitions).
- Android 12 bootconfig can carry userspace `androidboot.*` parameters. Check `/proc/bootconfig` and kernel logs when expected properties are absent. Upgrades can retain the prior command-line scheme; follow the device launch contract. See [bootconfig](https://source.android.com/docs/core/architecture/bootloader/implementing-bootconfig).
- Dynamic partitions are created by first-stage init. A missing early driver or incorrect fstab can prevent logical mounts and stop boot before framework services start.

For image composition and kernel/module checks, see [[Boot and Kernel Contract]] and [[Starter Kernel Integration]]. For VINTF/init failures, see [[Integrate Vendor Components]]. For the full product boot sequence, see [[First Maintainer Run]].
