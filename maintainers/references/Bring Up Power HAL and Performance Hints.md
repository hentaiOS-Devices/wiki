---
tags:
  - aosp/power
  - aosp/performance
  - aosp/testing
status: preliminary
---

# Bring Up Power HAL and Performance Hints

The Power HAL connects Android framework requests to device-specific performance controls. Keep the framework interface, HAL implementation, hint policy, kernel controls and thermal limits aligned. Trace CPU, GPU and memory frequency or residency during each workload to verify the requested response.

## Map the control path

| Layer | Responsibility | Evidence |
| --- | --- | --- |
| Framework client | Power mode, boost or ADPF hint session request | Framework trace/log and caller workload |
| Power Manager and Power HAL | Report supported modes/boosts and handle requests | Service registration, AIDL/HIDL interface, VTS result |
| Policy implementation | Map requests to perf locks, hint manager actions, properties or another supported vendor interface | Configuration loaded, action applied and action reset |
| Kernel and firmware | Apply CPU/GPU/devfreq, scheduler, interconnect and latency controls | Driver state, trace events and frequency/idle observations |
| Thermal policy | Limit operation to the device's safe sustained envelope | Thermal HAL state and throttling trace |

Use the interface version selected by the target Android branch. Android prefers AIDL for HALs when upstream supplies it; retain HIDL when the upstream contract still requires it. The current AOSP [Power AIDL implementation](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/power/aidl/default/Power.cpp) shows the core mode, boost and hint-session methods. Check its branch-matched interface and VTS sources before integration.

## Product integration

1. Identify the vendor's Power HAL or the AOSP-compatible implementation used by the BSP. Check its Android interface version, service instance, init service, VINTF fragment, SELinux domain, dependencies and supported SoC controls.
2. Add the service and its configuration through the product layer that owns the board's policy. Keep SoC-common actions in a common platform layer only when the nodes and semantics match across those boards. Keep panel-, SKU- and board-specific actions in the device layer.
3. Confirm the service reports support only for modes and boosts that it implements. AIDL VTS checks the advertised Power HAL operations and hint-session contract; passing VTS does not validate the tuning or its thermal behavior.
4. Verify configuration parse and startup order. The service must load valid configuration, access its intended nodes and properties, and reset temporary actions when requests end or the service restarts.
5. Trace one framework request to one measured control response. Confirm release of that request restores the expected baseline.

On Qualcomm platforms, the implementation may use a QTI performance service, libperfmgr, vendor perf locks or another BSP-provided interface. Resolve the actual implementation from the selected BSP. Do not package two services that both own the Android Power HAL instance. Do not assume that a `powerhint.json` file uses the same schema or node paths across branches.

Public examples show the ownership pattern. Google's [GS201 product file](https://android.googlesource.com/device/google/gs201/+/dcce2385289d24ea94e4fb3ec1b1487ac00b98e7/device.mk) selects the Pixel Power HAL integration and packages `powerhint.json` plus revision-specific hint files. Its [init rules](https://android.googlesource.com/device/google/gs201/+/7b4f21e8/conf/init.gs201.rc) choose `powerhint_a0.json` or `powerhint_a1.json` from `ro.boot.hw.soc.rev`. This is a useful pattern when a product has measured, real hardware revisions with distinct controls: package each policy and select it from a boot property the device sets reliably. GS201 uses Exynos; its nodes and tuning do not transfer to Qualcomm. Xiaomi's [uke Android 15 product file](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) selects a libperfmgr service, a QTI perf client and a board powerhint file. These examples use different implementations; adopt the ownership and packaging boundaries, then use the exact target BSP's service and configuration.

## Tune one workload at a time

Start with a repeatable user-visible workload. Use [[Trace CPU and Scheduling]], [[Profile GPU and Frame Drops]], [[Measure and Trace Battery Drain]] and [[Trace Thermal Throttling and Charging]] to capture the baseline. Keep build, display mode, battery level, ambient temperature, workload and starting thermal state consistent.

For each change:

1. State the measured problem: missed frame deadlines, long interaction latency, slow loading, excess idle drain or poor sustained throughput.
2. Trace which framework mode, boost or ADPF session reaches the HAL. Confirm its start, duration, end and overlap with other requests.
3. Change one policy action or duration. Keep the action within the controls supported by the kernel and BSP.
4. Repeat the same workload and compare latency or frame-time distribution, CPU/GPU behavior, energy use and temperature. Include a sustained run long enough to reach the normal thermal steady state.
5. Check idle, suspend/resume and unrelated workloads for regressions. Confirm expired hints release their controls and that thermal throttling remains effective.

Do not use maximum frequency locks as a general response to poor performance. First identify whether the limit comes from CPU scheduling, GPU work, memory bandwidth, I/O, a driver wait, thermal policy or an incorrect hint. Use [[Triage First Boot Failures]] only when the service or driver fails to start; use tracing for runtime behavior.

## Android performance interfaces

- **Modes and boosts:** Check the target AIDL/HIDL interface for supported operations and the framework paths that request them. Android 13 introduced `GAME_LOADING`; Android 14 added `GAME` mode through ADPF. Implement a mode only when the selected branch and product use it. Google documents [game performance modes and tests](https://source.android.com/docs/core/perf/boost).
- **ADPF hint sessions:** Applications report target work duration and measured work duration through the performance hint API. The system uses the session to adapt performance for the workload. Validate session creation, updates and close behavior using branch VTS and a representative application workload. Follow the Android [Dynamic Performance Framework guidance](https://developer.android.com/games/optimize/adpf).
- **Sustained performance:** If the product advertises sustained performance support, check the framework API and HAL mode as well as steady-state throughput. Google describes the expected behavior in its [performance management guide](https://source.android.com/docs/core/power/performance).
- **Power statistics:** Keep `IPowerStats` measurement separate from Power HAL hinting. Use the [Power Stats HAL](https://source.android.com/docs/core/power/power-stats-hal) where implemented to inspect subsystem energy and state data. See [[Measure and Trace Battery Drain]] for the distinction between entity residency, energy consumers, measured rails and modelled estimates.

## Validation and failure isolation

Run the selected branch's Power HAL VTS target (AIDL branches currently provide `VtsHalPowerTargetTest`) and applicable CTS tests for advertised framework APIs. Run the test on the maintainer's own build and matching device. Then test physical behavior; interface tests cannot establish workload quality, power draw or thermal stability.

| Symptom | Inspect |
| --- | --- |
| Service missing | Product inclusion, init, VINTF, Binder registration and SELinux startup denials |
| Mode request has no effect | Framework trace, service support response, policy match, configuration parse and kernel control availability |
| Performance improves but idle drain rises | Hint release path, overlapping requests, reset-on-init behavior and idle policy |
| Short benchmark passes but sustained run slows | Thermal state, cooling-device state, sustainable policy and workload repeatability |
| New tuning has no measurable effect | Verify the mapped node is active, writable by the service domain and controls the tested workload |
| Behavior changes after service restart | Check startup defaults and whether every temporary policy action resets to a safe baseline |

Use `dumpsys power` and the branch's service diagnostics to inspect framework state. Use Perfetto power, scheduler and frequency tracks to correlate requests and responses. Inspect available kernel controls read-only; avoid manual writes during a measured run because they bypass normal policy. For a list of available trace events and targeted kernel probes, see [[Use BPF for Targeted Tracing]].

## The helluvaOS Power HAL

Qualcomm and Pixel devices can use the same HAL: `power-libperfmgr` in `hardware/google/pixel`. Your device supplies its own `powerhint.json`.

### End the touch boost early

A touch starts a boost. The HAL ends it when the screen stops drawing, and needs one of these to know that:

- An `idle_state` node from the display driver. Older Pixels have one.
- The `retire_frame_event` nodes of the Qualcomm display driver. The HAL uses them when there is no `idle_state`, and ends the boost after 160 ms without a new frame.

With neither, every boost runs for its full time, at least 1.4 s by default.

For the Qualcomm nodes:

1. Label each `retire_frame_event` node in `genfs_contexts`, for example as `vendor_sysfs_graphics`, and let `hal_power_default` read it.
2. Do not set `vendor.powerhal.disp.idle_support=false`. It turns off the whole mechanism.
3. To change the 160 ms, set `vendor.powerhal.disp.frame_quiet_ms`. Use `0` to get the old timer back. The HAL reads it when it starts.

On one SM8550 device this cut boost time by about 40% for taps on a still screen, and about 13% for flings in a list. That is boost time, not battery life.

### CPU and GPU headroom

Games ask for headroom to learn how much CPU and GPU capacity is left. Turn it on with:

```make
PRODUCT_VENDOR_PROPERTIES += ro.vendor.powerhal.headroom=true
```

> [!warning]
> Only set this on an Adreno GPU. Tensor GPUs give the HAL no reliable busy time, so leave it off on Pixel.

The property turns on both or neither, because the CTS headroom tests expect both. We have not run CTS with it.

### Check your device

- `dumpsys android.hardware.power.IPower/default` lists how long each hint was active. Read the `INTERACTION` time before and after a fixed set of taps.
- To compare old and new behavior, change `frame_quiet_ms` on one build and restart the HAL. Keep the same screen in every run: a stray tap that opens another page ruins the comparison.
- `dumpsys performance_hint` shows both headroom values. The first reading is `NaN`. Read again after a few seconds.

## Sources

- AOSP, [Power HAL AIDL default implementation](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/power/aidl/default/Power.cpp)
- AOSP, [Power HAL AIDL VTS](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/power/aidl/vts/VtsHalPowerTargetTest.cpp)
- Google, [Android game performance modes](https://source.android.com/docs/core/perf/boost)
- Google, [Sustained performance management](https://source.android.com/docs/core/power/performance)
- Google, [Power Stats HAL](https://source.android.com/docs/core/power/power-stats-hal)
- Android Developers, [Dynamic Performance Framework](https://developer.android.com/games/optimize/adpf)
- Pixel, [GS201 Power HAL product integration](https://android.googlesource.com/device/google/gs201/+/f310a6d2/device.mk)
- Pixel, [GS201 hardware-revision power policy selection](https://android.googlesource.com/device/google/gs201/+/7b4f21e8/conf/init.gs201.rc)
- Xiaomi community, [uke Power HAL product integration](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
- LineageOS community, [Qualcomm Power HAL source layout](https://github.com/LineageOS/android_vendor_qcom_opensource_power/tree/lineage-23.2) (repository organization example; resolve implementation behavior against the target BSP and AOSP branch)
