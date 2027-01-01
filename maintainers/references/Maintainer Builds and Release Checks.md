---
tags:
  - aosp/build
  - aosp/ota
---

# Maintainer Builds and Release Checks

helluvaOS does not provide CI for device maintainers. Build and test supported products on your own machine or on a builder you manage. Use this guide to choose checks and report results, regardless of where you build. Choose tests based on the change and the selected release's [compatibility requirements](https://source.android.com/docs/compatibility).

| When | What the maintainer runs | Result to report |
| --- | --- | --- |
| Focused change | Check the changed product/module, run targeted host tests, and run policy or VINTF checks if that boundary changed. | Product, check result and the artifact used. |
| Image or common configuration change | Build and inspect affected target-files. Check another affected product. Mark the product **not run** when its build inputs or target are unavailable. | Installed path/config diff, partition budget, and compatibility result. |
| New baseline or clean-build claim | Build in an empty output directory. Boot the resulting image on the matching authorized device. If the device is unavailable, report the boot check as not run. | Build target and per-test results. |
| Physical device candidate | Verify the exact SKU on a known baseline. Exercise declared features and affected regressions; run the manual hardware checks for those features. | Running fingerprint, relevant firmware baseline, test conditions and observed behavior. |
| Release candidate | Verify the release's user build. Run CTS, VTS, and CTS Verifier cases for the declared features and release requirements. Test the supported install and update paths. | Build identity, suite versions, skipped cases and OTA source/target builds. |

## Report a check

State the product and build, the check you ran, and its result. For a failure, include the first actionable error or relevant log excerpt. Name a missing device, input, or tool when it blocks a check. Keep build and device results separate.

Separate reproduced failures from hypotheses. For a failure, include the first actionable error and a short reproduction. Keep raw logs and bug reports local; share the relevant excerpt or an approved artifact reference. Remove serials, account data, private paths, and credentials from shared records.

## Use the local validation ladder

Run the lowest check that answers the current question, then continue through product packaging and device checks when the change crosses those boundaries.

| Step | Command or action | Evidence | Next evidence needed |
| --- | --- | --- | --- |
| Resolve product | `source build/envsetup.sh`, `lunch <target>` | Product registration, selected product and variant resolve in this checkout. | Parse the build graph. |
| Parse build graph | `m nothing` | AOSP loads and validates the build structure without compiling targets. | Compile the changed module or build the product. |
| Build focused module | `m <module_name>` | The selected module and its build dependencies compile. | Build the product to check inclusion, partition placement and service startup. |
| Build product/image | `m` or the documented product/image target | The selected product graph builds and image assembly completes. | Inspect packaged files and test boot or hardware behavior. |
| Inspect package | `m target-files-package` where the branch exposes the target, then run the branch-matched target-files VINTF checker and inspect installed paths. | Product packaging and merged compatibility metadata for that archive. | Test bootloader acceptance and physical hardware behavior on the target SKU. |
| Exercise behavior | Run the relevant host/device suite and the defined operation on the target SKU. | The tested contract or operation on the named build and setup. | Extend coverage to each additional feature, firmware, carrier and SKU combination in the release scope. |

Use the AOSP `m` wrapper after `lunch`; use a focused module name when the change has a clear Soong/Make target. For HAL, product, partition, vendor, kernel-module or image changes, build and inspect the affected product even when the module compiles alone. `m nothing` is useful for fast product-graph validation, not as a build result. See Google's [Build Android guide](https://source.android.com/docs/setup/build/building) and [[Inspect Build Outputs]].

## Run focused compatibility tests locally

Use `atest` for a focused test module available in the checkout. After selecting the product and connecting the test device, set `test_serial` to that device's authorized serial as shown in [[Verify and Release#Find the first runtime failure]]. AOSP builds, installs and runs the named module by default:

```sh
atest -s "$test_serial" VtsHalUsbV1_1TargetTest
```

Replace the example with the VTS module that exists in the selected release and applies to the changed interface. Check the generated test configuration when the module has special device requirements. VTS modules can request root or stop Android framework services; use the module's configuration rather than adding ad hoc setup. A VTS result checks its declared test scope, so also exercise the real client operation and hardware path. See Google's [Atest usage](https://source.android.com/docs/core/tests/development/atest) and [VTS test setup](https://source.android.com/docs/core/tests/vts/setup11).

For a downloaded CTS package, use the package that matches the platform release and device ABI. Start its Trade Federation console and run a focused module during investigation:

```text
./android-cts/tools/cts-tradefed
cts-tradefed > run cts -m CtsVideoTestCases
```

The CTS module name is an example; confirm the module and any external test data required by the selected package. Run the full release CTS plan and applicable CTS Verifier cases for release qualification. Focused module passes support diagnosis; they do not replace full suite and manual feature coverage. See Google's [CTS setup](https://source.android.com/docs/compatibility/cts/setup), [CTS run guide](https://source.android.com/docs/compatibility/cts/run) and [[Verify and Release]].

For release-level VTS checks, use the matching VTS package or build its host-side package from the selected source release. Start the console and choose the plan that matches the change:

```text
./android-vts/tools/vts-tradefed
tf > run vts-hal
tf > run vts-kernel
```

Run the first line from the directory that contains the extracted `android-vts` package. When the host package was built from the Android source tree, use `out/host/linux-x86/vts/android-vts/tools/vts-tradefed` instead.

`vts-hal` runs the default HAL plan; `vts-kernel` runs the default kernel plan. Run `vts` for the default full plan. The test configuration controls requirements such as root access and framework state. Check module-level results and the target release's plan list before treating coverage as complete. See Google's [VTS system testing guide](https://source.android.com/docs/core/tests/vts/systems), [VTS test setup](https://source.android.com/docs/core/tests/vts/setup11) and [[Verify and Release]].

## Compare two maintainer builds

Use this procedure when two maintainers report different outputs or a change needs a clean-build check.

1. Use the same product/build variant. Check `repo status` so local edits do not silently change the comparison.
2. Use the same host setup, build command and signing mode. Keep credentials and signing keys out of logs.
3. Build into fresh output directories. Compare the files that matter to the reported difference: installed paths, VINTF output, module lists, boot images or release artifacts.
4. If outputs differ, inspect source changes, environment differences and signing inputs. Report the difference that affects target behavior. Claim bit-for-bit reproducibility only after testing it.

## Compare a device regression

Use this comparison when a device operation changes after a kernel, vendor, firmware or product update:

1. Run the same operation on the last passing and candidate builds on the same device SKU. Keep firmware, peripheral state, network or accessory setup, power state and test steps the same.
2. Include one nearby operation that should remain unaffected. For a display change, check the affected mode or refresh rate and a normal mode; for a radio change, check the affected band or mode and an unaffected supported path.
3. Repeat the failing operation to determine whether the result is stable. Separate a repeatable product failure from a setup or environment failure; keep suite retries separate from manual reproduction.
4. If the candidate also changes firmware, kernel and vendor inputs, report the combined result. Use separate builds that change one baseline at a time before assigning the regression to one layer.

Record the device build, firmware build, operation, conditions that affect the result, and the outcome on each build. A passing nearby operation narrows the failure; use controlled comparisons to attribute its cause. CTS setup requires a physical test environment and device configuration, while VTS can stop framework services for tests that do not need them to reduce device instability. Use the selected release's [CTS setup guide](https://source.android.com/docs/compatibility/cts/setup) and [VTS test setup guidance](https://source.android.com/docs/core/tests/vts/setup11) when interpreting suite results.

## Review a platform or vendor upgrade

Keep the last passing checkout available. Update one baseline at a time where practical: platform release, vendor firmware set, kernel/module set, or device-tree changes. Review the change set by layer:

- Platform/API and build-system changes: re-check product registration, module visibility, partition rules and release-specific CDD requirements.
- Vendor changes: compare the affected files, ELF dependencies, HAL versions, init services and configuration schemas.
- Kernel changes: compare config, ABI reports, module set, DTB/DTBO and first-stage loading requirements.
- Image/update changes: compare boot headers, AVB descriptors, partition list, dynamic group sizes and OTA payload inputs.
- Runtime behavior: repeat the affected hardware operation plus nearby regressions on the exact product SKU.

If several baselines changed together, say so in the report and avoid attributing a regression to one layer without a controlled comparison. Include the old and new build identities when available.

For a focused framework or platform test, use [Atest](https://source.android.com/docs/core/tests/development/atest) or select the relevant module in Trade Federation. For example, from the CTS package directory, `./tools/cts-tradefed run cts -m <module>` runs one CTS module; `--collect-tests-only` checks test discovery and setup without running test cases. Use the CTS package for the selected Android release. Run its complete `cts` plan for release coverage, then retry and triage persistent failures instead of treating a first environmental failure as a product defect. See Google's [CTS run guide](https://source.android.com/docs/compatibility/cts/run) and [Trade Federation dry-run guide](https://source.android.com/docs/core/tests/tradefed/testing/through-tf/dry-run). Run CTS Verifier with the matching release package after CTS passes on the DUT; use [[Hardware Bring-up Matrix]] for manual feature checks during earlier bring-up. Use [VTS](https://source.android.com/docs/core/tests/vts) for HAL and kernel contract checks with the VTS package matched to that Android release. Separate the VTS compliance plan from optional quality tests. Record GSI vendor checks separately from helluvaOS image qualification.

## Treat OTA as an artifact and a transition

- Use the branch's [OTA tooling](https://source.android.com/docs/core/ota/tools) with the intended target-files archive. For an incremental update, use the target-files archive for the supported source build. Identify the source and target builds and signing mode. Use the approved [release signing process](https://source.android.com/docs/core/ota/sign_builds). Keep private keys separate from logs and build metadata.
- Check that update partition lists, payload metadata and logical group budgets agree with the boot contract. Test each update path the product supports: full and incremental. For [Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab), verify both the successful boot and the completed snapshot merge.
- Keep reports explicit: **passed**, **failed**, **not run**, or **not applicable**. If a build, lab, or release input is missing, record the missing input and the next check. Mark release checks complete only for the release artifact you tested.

Use [[Verify and Release]] for check selection and runtime triage.
