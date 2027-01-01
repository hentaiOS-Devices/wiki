---
tags:
  - aosp/performance
  - aosp/graphics
---

# Profile GPU and Frame Drops

Start with the frame that arrived late. Trace it from the app through GPU execution, SurfaceFlinger composition, and display presentation. Use the timing at each stage to find where the frame missed its deadline.

## Capture the missed deadline

1. Repeat the same scroll, animation, game scene, or playback segment. Record the build and GPU driver, app version, render resolution, refresh mode, app frame-rate target, battery state, and thermal conditions. Compare runs with the same workload and display mode. For adaptive refresh, record transitions as part of the trace.
2. On Android 12 and later, add this source to the scheduler config in [[Trace CPU and Scheduling]]. Record with the same local capture workflow. Select the affected app frame in [Perfetto FrameTimeline](https://perfetto.dev/docs/data-sources/frametimeline) and follow its flow to the matching display frame. Compare expected and actual timelines, present type, and jank classification.
3. Compare present intervals and counts for the same layer and workload window. Report the sample count, late or dropped-frame counts, and tail latency or the present-interval distribution. Keep the app's frame target separate from the panel mode. At a fixed 60 Hz the display period is about 16.67 ms; at 120 Hz it is 8.33 ms. Use the trace's expected deadlines to judge individual frames.

```textproto
data_sources { config { name: "android.surfaceflinger.frametimeline" } }
```

If the renderer or build lacks app FrameTimeline records for the surface, use the display timeline and [SurfaceFlinger TimeStats](https://developer.android.com/topic/performance/issues/slow-session) present-to-present data for that layer. The TimeStats procedure changes a device-wide diagnostic and clears its history; use a dedicated test session and restore the collector state after the run. For View-based UI, [`dumpsys gfxinfo`](https://developer.android.com/topic/performance/vitals/render) provides app render timings. Check which rendering path each tool covers before using its results as the denominator.

## Follow the stage that ran late

| Observation | Next check |
| --- | --- |
| App misses its deadline and UI or RenderThread spends most of the interval running | Inspect app trace slices and use Simpleperf on the hot thread. For runnable delay or a blocked thread, trace the competing work or the wakeup first. |
| App submits on time but corresponding GPU work or fence completes late | Check queue occupancy and render-stage slices for the same context and frame. Compare GPU frequency, thermal state and counter activity in the same interval. |
| SurfaceFlinger misses its CPU or GPU composition deadline | Check the compositor's main thread and composition mode. For client composition, inspect the compositor's GPU work separately from the app's GPU work. |
| SurfaceFlinger finishes on time but the frame presents late | Inspect the display-frame timeline, refresh transition, and present fences or Composer evidence. Use the FrameTimeline classification to choose which stage to inspect first. |
| Frames arrive at a regular cadence but input feels delayed | Check buffer stuffing, dequeue waits, and the number of frames already queued for presentation. Compare input-to-present latency as well as FPS. |

## Profile the GPU only after locating the frame

- Use [GPU render stages and counters in Perfetto](https://perfetto.dev/docs/data-sources/gpu) or [Android Performance Analyzer](https://developer.android.com/android-performance-analyzer/analyze/frame-times) to correlate GPU work with the system timeline. Google [recommends Android Performance Analyzer for system profiling](https://developer.android.com/agi/sys-trace/system-profiler). Select the sources and counters exposed by the device; GPU data-source names can carry a hardware suffix. Missing GPU tracks mean the capture lacks that evidence.
- Qualcomm render-stage instrumentation can add substantial CPU and some GPU overhead. Keep it to a short diagnostic capture and compare with a low-overhead system trace before attributing a frame-time change to the application or kernel.
- Use [Android GPU Inspector's frame profiler](https://developer.android.com/agi/frame-trace/frame-profiler) on an eligible app and compatible driver to inspect draw calls, pipelines, render passes, and resources in a representative frame. Capture a short system trace separately to compare real presentation timing, since a detailed frame capture changes the workload.
- Treat utilization, bandwidth, and shader or texture counters as clues. Check the counter scope and the GPU queue before attributing system-wide activity to an app. On supported configurations, compare one controlled change at a time, such as render resolution or pass complexity. Verify both the shorter GPU stage and the improvement in the affected present intervals.

### Qualcomm Adreno and KGSL evidence

On Qualcomm devices, inspect the ftrace events exposed by the running kernel before adding them to a Perfetto config. KGSL event names vary by kernel and driver; the standard `power/gpu_frequency` event may be absent even when KGSL reports frequency. From the host, list the visible event names:

```sh
adb shell 'for e in /sys/kernel/tracing/available_events /sys/kernel/debug/tracing/available_events; do [ -r "$e" ] && cat "$e"; done | grep -E "^(kgsl/|power/gpu_frequency$)"'
```

If the kernel exposes them, capture command-batch submission, retirement and GPU frequency in a short trace. If the event list is unreadable, treat event availability as unknown and use the trace service's diagnostics; an empty result does not establish that the event is absent.

```textproto
data_sources {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "kgsl/adreno_cmdbatch_submitted"
      ftrace_events: "kgsl/adreno_cmdbatch_retired"
      ftrace_events: "kgsl/gpu_frequency"
    }
  }
}
```

Remove any event that the device does not expose. The submitted/retired events show command-batch lifetime and queue behavior; they do not measure per-shader utilization or isolate GPU execution from queueing. Correlate them with FrameTimeline and the actual present fence. Check for a registered counter or render-stage source with `adb shell perfetto --query | grep -E 'gpu\.(counters|renderstages)'`. The human-readable query confirms source registration; it does not describe the full counter set. When a source is present, inspect the counter descriptor in a short capture before selecting names, IDs or sampling rates. Do not paste counter IDs from another Adreno generation. Qualcomm-specific KGSL events can also be inspected in Perfetto's Ftrace Events panel when the build emits them but does not produce parsed GPU slices. See Perfetto's [GPU tracing guide](https://perfetto.dev/docs/data-sources/gpu), [CLI query reference](https://perfetto.dev/docs/reference/perfetto-cli), and AOSP's [Qualcomm KGSL/Adreno tracepoint definitions](https://android.googlesource.com/kernel/msm-modules/graphics/+/refs/heads/android-msm-eos-5.15-android14-wear/adreno_trace.h).

If smoothness improved but average power rose, use [[Measure and Trace Battery Drain]] to compare energy for the same work.

## Sources

- Perfetto, [GPU tracing, counters, render stages and frequency](https://perfetto.dev/docs/data-sources/gpu)
- Perfetto, [`perfetto --query`](https://perfetto.dev/docs/reference/perfetto-cli)
- AOSP Qualcomm kernel, [KGSL/Adreno tracepoint definitions](https://android.googlesource.com/kernel/msm-modules/graphics/+/refs/heads/android-msm-eos-5.15-android14-wear/adreno_trace.h)
- Google, [Android Performance Analyzer frame timing](https://developer.android.com/android-performance-analyzer/analyze/frame-times)
- Google, [Android GPU Inspector frame profiler](https://developer.android.com/agi/frame-trace/frame-profiler)
