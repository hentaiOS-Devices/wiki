---
name: aosp-build-device-tree
description: Build helluvaOS or upstream AOSP, and bring up and maintain Android devices. Use for device trees, product makefiles, vendor blobs, kernel, GKI and DTBO work, HAL, VINTF and FCM errors, SELinux denials, boot loops and first-boot failures, OTA packages and signing, and for hardware that does not work, such as display, touch, pen, keyboard, audio, camera, Wi-Fi, Bluetooth, sensors or biometrics.
---

# Build AOSP and maintain device trees

Use Google's documentation and the selected AOSP release's source as the baseline. For helluvaOS, derive the actual manifest, product, release configuration, and device inputs from the project's source or build configuration. Keep helluvaOS-specific choices in the project layer. Keep public device integration separate from proprietary BSP content, which helluvaOS permits in access-scoped private repositories synced by the local manifest of the device. Use only the product inheritance, packages, and build wrappers declared by the helluvaOS project. Use the kernel binding documentation for Linux DTS and the device's own instructions for flashing.

> [!important] Ask a person first
> Get approval before each unlock, flash, reboot, wipe, push and release. Do not make, read or use release keys. Never tell anyone to lock the bootloader again. The other rules are in [Maintainer Requirements](helluvaOS/Maintainer%20Requirements.md#coding-agents).

1. Identify the product, build variant, device/SKU when relevant, and expected result. Inspect local checkout state and identify the repositories that own the change. Name any missing input and the step it blocks.
2. Read only the note for the current decision. [Start Here](Start%20Here.md) lists all of them, for the case that none of these fits:

   - The helluvaOS manifest, product files, variables, build and signing: [Get the Source](helluvaOS/Get%20the%20Source.md), [Add a Device](helluvaOS/Add%20a%20Device.md), [Product Variables](helluvaOS/Product%20Variables.md), [External GNSS Receivers](helluvaOS/External%20GNSS%20Receivers.md), [Build helluvaOS](helluvaOS/Build%20helluvaOS.md) and [Sign and Release](helluvaOS/Sign%20and%20Release.md).
   - Manifest planning: [Plan the First Manifest](references/Plan%20the%20First%20Manifest.md).
   - First checkout and build: [First Maintainer Run](references/First%20Maintainer%20Run.md). For build errors: [Build AOSP](references/Build%20AOSP.md).
   - Product inheritance, board flags, or image layout: [Design a Device Tree](references/Design%20a%20Device%20Tree.md). For a new board skeleton, see [Starter Device Tree](references/Starter%20Device%20Tree.md). For public reference implementations, see [Google Device Tree Patterns](references/Google%20Device%20Tree%20Patterns.md).
   - Proprietary inputs, HALs, VINTF, or policy: [Integrate Vendor Components](references/Integrate%20Vendor%20Components.md).
   - Platform upgrade against an existing vendor image, or a vendor API/FCM/HAL mismatch: [Upgrade the System and Vendor Boundary](references/Upgrade%20the%20System%20and%20Vendor%20Boundary.md) and [Vendor Compatibility Contracts](references/Vendor%20Compatibility%20Contracts.md).
   - Kernel-version migration, including a downstream-to-ACK/GKI port: [Upgrade the Kernel Version](references/Upgrade%20the%20Kernel%20Version.md). For boot image and module packaging, also see [Boot and Kernel Contract](references/Boot%20and%20Kernel%20Contract.md) and [Starter Kernel Integration](references/Starter%20Kernel%20Integration.md).
   - 16 KB kernel or userspace support: [Support 16 KB Page Size](references/Support%2016%20KB%20Page%20Size.md).
   - Linux DTS, DTB, DTBO, or binding schemas: [Kernel Device Tree Source](references/Kernel%20Device%20Tree%20Source.md).
   - Hardware that does not work, or a new hardware block: [Hardware Bring-up Matrix](references/Hardware%20Bring-up%20Matrix.md), then the note for that hardware in [Start Here](Start%20Here.md#bring-up-hardware). For touch, keys and stylus: [Bring Up Input and Touch](references/Bring%20Up%20Input%20and%20Touch.md). For a Settings page for the pen or keyboard of the device: [Pen and Keyboard Settings](helluvaOS/Pen%20and%20Keyboard%20Settings.md).
   - A boot loop, a hang or a first boot that stops: [Triage First Boot Failures](references/Triage%20First%20Boot%20Failures.md).
   - An OTA package that is wrong or does not install: [Build and Validate OTA Updates](references/Build%20and%20Validate%20OTA%20Updates.md).
   - Slow, hot, leaking or draining devices: the tracing notes in [Start Here](Start%20Here.md).
   - Artifact inspection and boot: [Inspect Build Outputs](references/Inspect%20Build%20Outputs.md) and [Verify and Release](references/Verify%20and%20Release.md). Maintainers run their own builds and release checks; see [Maintainer Builds and Release Checks](references/Maintainer%20Builds%20and%20Release%20Checks.md).
   - Authority, OEM examples, or rules to generalize: [Research and Sources](references/Research%20and%20Sources.md).

3. Fix the first failed boundary in its owning source. Distinguish a missing module, missing packaged file, failed process, missing service registration, and failed client operation. Keep compile, compatibility, and security checks active while fixing the failure.
4. Use the smallest check that tests the failure the fix addresses. For image changes, inspect actual outputs. Keep build, packaging, and physical-device results separate. State the result and next check for each affected layer.

This note is also a skill for coding agents, and its folder is an Obsidian vault. The links need the whole folder. To install it, copy `maintainers` from `https://github.com/hentaiOS-Devices/wiki.git` into the skills folder of your agent, and name the copy `aosp-build-device-tree`.
