---
tags:
  - aosp/sensors
  - aosp/low-power
  - aosp/hal
  - aosp/testing
status: preliminary
---

# Bring Up Context Hub and CHRE

Use this guide when the product has a low-power processor that runs CHRE nanoapps and exposes Android's Context Hub HAL. A vendor sensor hub can supply Sensors HAL data without implementing CHRE; confirm Context Hub support from the actual BSP and product before adding these packages.

## Keep the layers separate

| Layer | Owner and role |
| --- | --- |
| Sensor hub or low-power processor | Board/BSP hardware, firmware, transport, power and recovery. It can also serve the Sensors HAL. |
| CHRE framework and nanoapps | Vendor-specific processor runtime plus nanoapps using the CHRE API. The low-power target can require its own compiler/toolchain and build system. |
| Context Hub HAL | Vendor implementation at `hardware/interfaces/contexthub`; exposes hub discovery, nanoapp listing, messages, and load/unload operations to Android. |
| Android ContextHubService and APIs | Framework service and restricted system APIs used by trusted applications. |
| Product integration | HAL service, feature declaration, daemon, nanoapp payloads, init/VINTF/policy and test clients selected for this SKU. |

Google's Pixel GS201 Android 14 product is a public integration example. It selects `android.hardware.contexthub-service.generic`, installs `android.hardware.context_hub.xml`, enables the CHRE daemon, and includes `chre` plus `preloaded_nanoapps.json`. It includes `chre_test_client` and `chre_power_test_client` in `userdebug` and `eng` builds. Follow the ownership pattern; take service versions, nanoapp binaries, init and policy from the target branch and BSP.

## Bring-up sequence

1. Confirm the board's CHRE-capable processor, firmware, transport, reset and power behavior. Identify the vendor HAL version, CHRE API version, supported sensor/GNSS/Wi-Fi/audio capabilities, nanoapps and the matching build toolchain.
2. Build the target-specific CHRE runtime and nanoapps using the BSP-supported toolchain. AOSP's `system/chre` provides the reference framework and a simplified nanoapp build system; integrate the platform PAL and target variant for the actual processor.
3. Package the Context Hub HAL and its service registration, init, VINTF and SELinux policy in the owning vendor project. Keep board firmware and proprietary CHRE binaries in the access-scoped private BSP project when required.
4. Select the HAL, CHRE daemon, nanoapp payload and context-hub feature declaration in the product configuration. Include the feature declaration only when the product exposes a working Context Hub.
5. Boot Android and check that `getHubs()` returns the expected hub promptly. This call runs once during service initialization; a slow or incorrect response delays startup or leaves the framework with an incomplete hub list.
6. Query preloaded nanoapps, load and unload a test nanoapp, send and receive messages, and verify enable/disable behavior. If a nanoapp is persisted in nonvolatile memory, verify that it starts disabled until Android enables it.
7. Restart CHRE through the supported recovery condition and verify that the HAL sends `RESTARTED` only after the processor can accept new requests. Confirm ContextHubService re-discovers usable nanoapps without rebooting Android.
8. Measure AP wakeups, processor residency and battery impact for the same context task with and without CHRE offload. Exercise sensor data, host messages and radio/GNSS or audio capabilities only when the hardware and nanoapp support them.

## Device checks

```sh
adb shell dumpsys contexthub
adb logcat -b all -d | grep -iE 'ContextHub|CHRE|nanoapp|contexthub|avc:'
```

For development builds, include AOSP's `chre_test_client` and `chre_power_test_client` when the target branch provides them. Use the clients supported by the BSP to check hub discovery, nanoapp enumeration, message exchange, load/unload, restart behavior and power use. Keep privileged Context Hub access limited to trusted system clients.

## Failure isolation

| Symptom | Inspect |
| --- | --- |
| No hub appears | Context Hub service package, init/VINTF registration, permission declaration, `getHubs()` result, transport and processor boot. |
| Hub appears but nanoapps are absent | Nanoapp manifest and payload packaging, supported processor ABI, CHRE version, preload list and `queryApps()` response. |
| Nanoapp loads but receives no data | CHRE PAL, sensor-hub subscriptions, firmware capability, message routing and permissions. |
| Load/unload works only until restart | Persistent nanoapp state, required disabled-on-boot behavior, processor reset and HAL restart event order. |
| AP wakes for work expected on CHRE | Nanoapp state and event path, host message frequency, sensor batching, power-test output and processor residency. |
| Context Hub HAL VTS fails | Run the test against the branch's declared HAL version and inspect callbacks, hub IDs, transaction results and service lifetime. |

Run `VtsAidlHalContextHubTargetTest` for an AIDL provider when the selected branch includes it. For a HIDL provider, use the VTS module matching the declared HIDL version. Run the branch's CHRE clients and physical power/feature checks as separate tests; HAL VTS validates the interface contract, while nanoapp behavior and low-power benefit need device-level evidence.

Use the AOSP [CHRE overview and HAL contract](https://source.android.com/docs/core/interaction/contexthub), [CHRE reference project](https://android.googlesource.com/platform/system/chre/+/HEAD/README.md), and [CHRE porting guide](https://android.googlesource.com/platform/system/chre/+/refs/tags/android-17.0.0_r1/doc/porting_guide.md). See [[Bring Up Sensors]], [[Measure and Trace Battery Drain]], [[Use BPF for Targeted Tracing]], and [[Hardware Bring-up Matrix]].
