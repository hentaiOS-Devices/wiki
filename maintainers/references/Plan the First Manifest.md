---
tags:
  - aosp/manifest
  - helluvaos/planning
---

# Plan the First Manifest

> [!info] The helluvaOS manifest exists
> [[Get the Source]] has it. For helluvaOS, your device, kernel and vendor projects go into a local manifest, as that note says. Use this page to plan them, to make a manifest for another project, or to move to another Android release.

## Choose the first build baseline

| Decision | Check |
| --- | --- |
| Android base | Google recommends its moving `android-latest-release` branch for AOSP builds and contributions. On 2026-12-21, its manifest selected `android17-qpr2-release`; check the [current manifest](https://android.googlesource.com/platform/manifest/+/refs/heads/android-latest-release/default.xml) when planning a build. Select the helluvaOS platform baseline against the device's supported vendor, kernel and firmware inputs, then state that release branch or tag in the reviewed project manifest. |
| Projects | Put each device, vendor and kernel project at the path expected by its build files. Keep changes in the repository that owns them. |
| Product | Confirm the registered product, board identity, release configuration and `lunch` target. |
| Hardware | Match the device SKU, launch Android version, kernel/modules and stock vendor inputs. Add required private BSP projects to the manifest and grant build maintainers access. |
| Build environment | Use a supported host and the branch's required Repo/toolchain versions. Confirm a clean output build completes. |
| Release intent | Decide whether the first target is a development image, device test build or release candidate. Assign signing and update policy owners. |

## Keep the source delta reviewable

- Use Google's [Repo command reference](https://source.android.com/docs/setup/reference/repo) and [manifest schema](https://android.googlesource.com/tools/repo/+/HEAD/docs/manifest-format.md). A project name identifies the upstream repository; its path determines where Repo places the source in the checkout. Review both. Use an explicit manifest file when the manifest repo offers different products or baselines.
- Choose the manifest by its purpose: a local manifest for workstation experiments and a reviewed project manifest for inputs shared by builders. Use the selected manifest itself when another maintainer needs to repeat a build.
- Put features in their owning projects and keep product configuration in the product tree. Sync proprietary BSP inputs from access-scoped private projects at the paths expected by public device integration. Ensure every build maintainer can access required projects.
- Keep required firmware and kernel inputs available to the build. If a build fails, inspect the input that the failing step reports as missing or incompatible.

## Structure the shared manifest

This is a general layout. The helluvaOS manifest has other file names. Use a version-controlled manifest repository as the build entry point. Keep the selected AOSP platform project list and helluvaOS project additions in separate manifest files, then include both from the default manifest. This keeps platform baseline updates separate from helluvaOS repository additions.

```text
manifest repository
├── default.xml                 # Includes the selected AOSP baseline and helluvaOS project list.
├── aosp-android17.xml          # AOSP remotes, default branch and platform project entries.
└── helluvaos-android17.xml     # helluvaOS device, kernel, vendor and private BSP projects.
```

The top-level manifest can use Repo's `include` elements:

```xml
<manifest>
    <include name="aosp-android17.xml" />
    <include name="helluvaos-android17.xml" />
</manifest>
```

The AOSP baseline file supplies the AOSP remote and default release revision. The helluvaOS file adds its own public and private remotes and project entries. Give each project the checkout `path` expected by the product or kernel build. Use an explicit `revision` when a project follows a branch different from the manifest default. Leave required device, kernel, firmware and private-BSP projects in Repo's normal default sync selection; avoid marking them `notdefault`. Add named groups only for optional tools or products and document the matching sync command. Repo's [manifest format](https://android.googlesource.com/tools/repo/+/refs/heads/stable/docs/manifest-format.md) defines `include`, `remote`, `default`, `project`, `revision`, `path` and group behavior.

Keep the Android and kernel source manifests distinct when the kernel has its own Repo checkout. A project listed in the Android manifest does not enter the kernel checkout. List kernel source, DTS, module and build-tool projects in the manifest used by the kernel build. The Android manifest then supplies the kernel distribution or other output that Android image assembly consumes. Document and check both checkout roots. See [[Starter Kernel Integration]].

Keep the actual AOSP project list aligned to the chosen Android release. Update the AOSP baseline file from the selected AOSP manifest when moving releases, then review helluvaOS project paths and branches against that release. For a release such as Android 17 QPR2, set the default revision to `android17-qpr2-release`; keep the moving `android-latest-release` name in planning notes, not as the shared build's implicit project revision.

Repo marks projects from `.repo/local_manifests/*.xml` as `local::`; the files do not travel with the manifest repository. A supported helluvaOS device must therefore publish its local manifest with its build instructions, so that another maintainer can repeat the build. Check the assembled checkout with `repo list`, then confirm the expected product, kernel and BSP paths exist before starting the build.

## First evidence sequence

1. Before you add your device projects, record the planned host environment and the unresolved build inputs.
2. Then use [[First Maintainer Run]] to sync a clean checkout and build the registered helluvaOS product.
3. Once a physical SKU and compatible artifacts are selected, check the device tree and image contract before any device test. Resolve open decisions from evidence for the selected board.

See [AOSP build tags](https://source.android.com/docs/setup/reference/build-numbers) and [[Build AOSP]].
