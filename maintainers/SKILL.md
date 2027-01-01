---
name: aosp-build-device-tree
description: Build helluvaOS or upstream AOSP using Google's build workflow. Bring up and maintain Android products and boards, diagnose device integration failures, and review Android release migrations.
---

# Build AOSP and maintain device trees

Use Google's documentation and the selected AOSP release's source as the baseline. For helluvaOS, derive the actual manifest, product, release configuration, and device inputs from the project's source or build configuration. Keep helluvaOS-specific choices in the project layer. Keep public device integration separate from proprietary BSP content, which helluvaOS permits in access-scoped private repositories synced by the maintainer manifest. Use only the product inheritance, packages, and build wrappers declared by the helluvaOS project. Use the kernel binding documentation for Linux DTS and the device's own instructions for flashing.

1. Identify the product, build variant, device/SKU when relevant, and expected result. Inspect local checkout state and identify the repositories that own the change. Name any missing input and the step it blocks.
2. Read only the note for the current decision:

   - The helluvaOS manifest, product files, variables, build and signing: [Get the Source](helluvaOS/Get%20the%20Source.md), [Add a Device](helluvaOS/Add%20a%20Device.md), [Product Variables](helluvaOS/Product%20Variables.md), [External GNSS Receivers](helluvaOS/External%20GNSS%20Receivers.md), [Build helluvaOS](helluvaOS/Build%20helluvaOS.md) and [Sign and Release](helluvaOS/Sign%20and%20Release.md).
   - Manifest planning: [Plan the First Manifest](references/Plan%20the%20First%20Manifest.md).
   - First checkout and build: [First Maintainer Run](references/First%20Maintainer%20Run.md). For build errors: [Build AOSP](references/Build%20AOSP.md).
   - Product inheritance, board flags, or image layout: [Design a Device Tree](references/Design%20a%20Device%20Tree.md). For a new board skeleton, see [Starter Device Tree](references/Starter%20Device%20Tree.md). For public reference implementations, see [Google Device Tree Patterns](references/Google%20Device%20Tree%20Patterns.md).
   - Proprietary inputs, HALs, VINTF, or policy: [Integrate Vendor Components](references/Integrate%20Vendor%20Components.md).
   - Platform upgrade against an existing vendor image, or a vendor API/FCM/HAL mismatch: [Upgrade the System and Vendor Boundary](references/Upgrade%20the%20System%20and%20Vendor%20Boundary.md) and [Vendor Compatibility Contracts](references/Vendor%20Compatibility%20Contracts.md).
   - Kernel-version migration, including a downstream-to-ACK/GKI port: [Upgrade the Kernel Version](references/Upgrade%20the%20Kernel%20Version.md). For boot image and module packaging, also see [Boot and Kernel Contract](references/Boot%20and%20Kernel%20Contract.md) and [Starter Kernel Integration](references/Starter%20Kernel%20Integration.md).
   - 16 KB kernel or userspace support: [Support 16 KB Page Size](references/Support%2016%20KB%20Page%20Size.md).
   - Linux DTS, DTB, DTBO, or binding schemas: [Kernel Device Tree Source](references/Kernel%20Device%20Tree%20Source.md).
   - Artifact inspection and boot: [Inspect Build Outputs](references/Inspect%20Build%20Outputs.md) and [Verify and Release](references/Verify%20and%20Release.md). Maintainers run their own builds and release checks; see [Maintainer Builds and Release Checks](references/Maintainer%20Builds%20and%20Release%20Checks.md).
   - Authority, OEM examples, or rules to generalize: [Research and Sources](references/Research%20and%20Sources.md).

3. Fix the first failed boundary in its owning source. Distinguish a missing module, missing packaged file, failed process, missing service registration, and failed client operation. Keep compile, compatibility, and security checks active while fixing the failure.
4. Use the smallest check that tests the failure the fix addresses. For image changes, inspect actual outputs. Keep build, packaging, and physical-device results separate. State the result and next check for each affected layer.

This folder is a portable skill package and an Obsidian vault. Use the files together so the relative reference links remain valid.
