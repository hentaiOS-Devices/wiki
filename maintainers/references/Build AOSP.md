---
tags:
  - aosp/build
---

# Build AOSP

For the first checkout and build commands, start with [[First Maintainer Run]]. Use this page to select the build scope or diagnose a failure.

## Select the baseline

| Decision | What to check |
| --- | --- |
| Platform | Use the project manifest and its selected release branch. |
| Product | Product, release configuration on branches that define one, and build variant. Use branch-local definitions. |
| Host | Host image or distribution, required tool versions, disk and inode headroom, RAM, and output directory. |
| Physical inputs | Device and SKU, required vendor/firmware baseline, kernel source or prebuilt, and proprietary artifacts. |

For helluvaOS, use its supported manifest and matching platform and firmware versions. Use the same project manifest when repeating a build; inspect the manifest diff when comparing changed inputs. Assign each active checkout a clear `OUT_DIR` on a filesystem with enough space and inodes. Reuse it for incremental work on that baseline; use another directory for a clean baseline or a different platform/manifest comparison. See [host requirements](https://source.android.com/docs/setup/start/requirements), [source download](https://source.android.com/docs/setup/download), [build tags](https://source.android.com/docs/setup/reference/build-numbers), and the [Repo manifest format](https://android.googlesource.com/tools/repo/+/HEAD/docs/manifest-format.md).

## Build helluvaOS

1. Find the manifest URL, branch or tag, and any named manifest file in the project's build configuration. Use its matching device, vendor and kernel inputs. For an existing checkout, inspect its active manifest and local changes before syncing.
2. Find the product in the checked-out `AndroidProducts.mk` and the release configuration in that branch's build configuration. Read the local build setup for the accepted `lunch` format. For a new physical product, use [[Design a Device Tree]] to define and register its own target.
3. From the checkout root, run `source build/envsetup.sh`, then `lunch` with the verified target, then `m`. Inspect the images as described in [[Verify and Release]].
4. Run the required checks on the maintainer's own build infrastructure. Report the target, result, and any check that could not run as described in [[Maintainer Builds and Release Checks]].

## Keep build-time writes in the output tree

Android 17 and later run builds with the AOSP source tree read-only. Build rules, product configuration and helper scripts must write generated files under the selected output directory, such as `$(OUT_DIR)` or the module's generated intermediates, not beside source files. Keep checked-in files as inputs and use explicit build dependencies for generated outputs.

When a build reports a read-only filesystem error, find the command and path that attempted the write. Change that rule to use the build output tree and pass the generated path to its consumers. Do not use `BUILD_BROKEN_SRC_DIR_IS_WRITABLE=true` or `BUILD_BROKEN_SRC_DIR_RW_ALLOWLIST` as the product fix; AOSP documents these as ways to temporarily permit writes while resolving the issue. See Google's [read-only source tree guidance](https://source.android.com/docs/setup/build/building#read-only-file-system-errors-android-17-and-higher) and [[Starter Vendor Tree]].

> [!important] Use the helluvaOS manifest
> [[Get the Source]] has the manifest and its branch. [[Build helluvaOS]] has the lunch target and the release build.

## Choose the build and check scope

Use a focused module build to check compiler or dependency changes. Build the product images for packaging and cross-partition changes. Inspect the first failure before repeating the build.

Use `userdebug` for routine bring-up, `eng` only when you need its development behavior, and `user` to verify production behavior. If a check fails only on `user`, compare the installed modules, properties, and policy between variants. Use the production variant for release artifacts.

> [!important] Check inputs outside the manifest
> Check local changes, external BSP access, kernel inputs and signing mode when they affect the build under test. Keep credentials and private keys out of logs and shared reports.

## Diagnose the first error

- **Sync:** Identify the first failed project and whether access, network, naming or local checkout state caused it. Inspect changed projects before a sync mode that moves local work.
- **Lunch:** Check the branch's product registration, device path and release configuration. Confirm that the active checkout registers the product you are building.
- **Build graph:** Inspect the named module, its product inclusion, namespace visibility, dependency variants, and architecture/partition. For Soong definitions, use the selected branch's [Soong README](https://android.googlesource.com/platform/build/soong/+/refs/heads/main/README.md) and generated module docs. Use the linked main branch README as a reference.
- **Image assembly:** Check the actual package, partition capacity and VINTF result. Use [[Inspect Build Outputs]] to identify the archive and check its contents.

## Move to a new Android release

Keep old and new build outputs separate while comparing them. Compare the manifest, product flags, branch build interfaces, kernel requirements, and vendor inputs before rebasing local work. Re-check the effective product and the same feature on both baselines; name other changed inputs when they affect the result.
