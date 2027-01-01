---
tags:
  - aosp/performance
  - aosp/memory
---

# Find Memory Growth and Leaks

Measure what stays allocated after the workload stops. A burst of allocations, a high one-time memory reading, and sustained retained growth each call for a different test.

## Measure retention first

1. Pick one repeatable operation, such as opening and closing a camera session. Record the device, build, process identity, and the number and duration of cycles. Capture idle after warm-up, each workload cycle, and the same quiet period after teardown.
2. Sample system memory and the suspect process at the same checkpoints. If the process restarts, separate the samples by process lifetime. Keep the sampler lightweight. Compare with a no-workload run and repeat the workload before blaming a change.
3. Compare post-teardown values across cycles. Report the growth in MiB per cycle or per minute, plus pressure or kill events. A plateau points to a bounded cache or pool; a repeated rise after the same teardown points to retained resources worth tracing. Show an owner, an allocation or reference path, and a repeat run after the fix.

For quick checkpoints, select the authorized device using [[Verify and Release#Find the first runtime failure]], then export `ANDROID_SERIAL="$test_serial"`. Set `pid` to the verified target process. Read each command's output and preserve its timestamp. If a kernel counter is missing or denied, record that separately from a zero value.

```bash
adb shell dumpsys meminfo "$pid"
adb shell cat /proc/meminfo
adb shell cat /proc/pressure/memory
adb shell cat /sys/block/zram0/mm_stat
```

Use [`dumpsys meminfo`](https://developer.android.com/tools/dumpsys) for a point-in-time process breakdown. RSS includes resident shared mappings; PSS apportions those mappings across the sharing processes. Keep the metric and units fixed between runs. For continuous system and process trends, use Perfetto's [memory counters](https://perfetto.dev/docs/data-sources/memory-counters) and [Android memory case study](https://perfetto.dev/docs/case-studies/memory).

## Trace the layer that grows

| Growth or symptom | Start here | Evidence to collect |
| --- | --- | --- |
| Native heap in a process | Perfetto [heapprofd](https://perfetto.dev/docs/data-sources/native-heap-profiler), one eligible process, with periodic heap snapshots during repeated cycles. | Compare **unreleased bytes** across post-teardown snapshots and group them by allocation stack. Treat the sampled profile as allocation attribution, then confirm process-level growth with matching `dumpsys meminfo` or memory-counter readings. Total allocated bytes measure allocation traffic. Match unstripped symbols to the recorded build IDs. Start collection before the allocation you want to study. |
| Java or Kotlin objects stay live | Perfetto [ART heap dumps](https://perfetto.dev/docs/data-sources/java-heap-profiler) or an authorized heap capture from the same app. | Compare live counts and retained size after equivalent workload phases. Trace a path to a GC root, such as a registered listener, a static cache, or a running task. Use Java allocation stacks for churn and the heap graph for retention. |
| RSS grows while sampled live heap stays flat | Memory maps and process breakdown, plus allocator or buffer accounting. | Check mappings, allocator caches/fragmentation, shared memory, and GPU/DMA buffers. Compare these readings with the sampled heap. Count shared or overlapping memory once. |
| Slab or kernel page use grows | Compare slab caches, page counters and the target driver or subsystem. Use [page owner](https://docs.kernel.org/mm/page_owner.html) on a lab kernel configured for it when page allocation stacks are needed. | Identify the growing cache or page class first. Use bounded allocation/free observations to find live objects and document the events before capture or after event loss that the trace cannot reconcile. |
| DMA-BUF/GPU growth after camera, graphics or video teardown | Use available exporter/importer and per-process FD data. See the kernel's [DMA-BUF accounting](https://docs.kernel.org/driver-api/dma-buf.html). | Count distinct shared buffers before and after the cycle; identify the exporter and the process or driver that still holds a reference. Multiple handles can refer to the same allocation. |
| Swap, stalls, or kills while a service slows down | Read [PSI](https://docs.kernel.org/accounting/psi.html), [zram statistics](https://docs.kernel.org/admin-guide/blockdev/zram.html), and [LMKD](https://source.android.com/docs/core/perf/lmkd) events together. | PSI measures stalled time. In zram's `mm_stat`, `mem_used_total` measures memory used by the device including overhead; configured disk size describes capacity. Correlate kill and pressure timing with the workload, then trace the growing owner separately. |

## Profile without changing the workload

Check the build's profiler permissions and SELinux policy before selecting a target. Keep enforcement enabled. Start with snapshots and counters on restricted or critical processes. Use an authorized lab build for heap profiling or kernel diagnostics that need extra access. Keep heap dumps and full traces local; review allocations, process metadata, and logs before sharing excerpts.

Treat a changed PID, empty capture, or service restart as a capture failure for that workload. Repeat baseline counters without the profiler and use an eligible target to localize the growth.

Record the same metric before and after the fix and verify resource cleanup plus normal operation on the next cycle. For CPU attribution or memory-pressure-induced scheduling delays, continue at [[Trace CPU and Scheduling]].
