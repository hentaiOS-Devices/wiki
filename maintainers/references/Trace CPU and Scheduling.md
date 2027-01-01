---
tags:
  - aosp/performance
  - aosp/tracing
---

# Trace CPU and Scheduling

Use **Perfetto** to find when a thread runs, waits, or wakes. Use **Simpleperf** to count work and find the functions that consume it. For a report of “leaking CPU cycles,” name the actual symptom: sustained work after teardown, periodic idle wakeups, more work per operation, or longer waits on the critical path.

## Set up the comparison

Record the authorized device, fingerprint, workload and operation count, warm-up and cooldown, display state, charging state, and thermal conditions. Match these between builds. Capture a short idle window and the same workload on the baseline and candidate. For work that continues after teardown, keep recording through the stop action and a fixed quiet period. Repeat the same scenario before attributing a change to a patch. Run heavy logging and profiling in separate passes when either affects timing.

## Record the timeline with Perfetto

Save this text config as `cpu.pbtxt`. The 15-second capture collects scheduling and CPU power-state events with a 32 MiB ring buffer. Adjust duration to include the event; check the resulting time range before drawing conclusions.

```textproto
buffers { size_kb: 32768 fill_policy: RING_BUFFER }
duration_ms: 15000
data_sources {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "sched/sched_switch"
      ftrace_events: "sched/sched_waking"
      ftrace_events: "power/cpu_frequency"
      ftrace_events: "power/cpu_idle"
    }
  }
}
data_sources {
  config {
    name: "linux.process_stats"
    process_stats_config { scan_all_processes_on_start: true }
  }
}
```

Select the test device using [[Verify and Release#Find the first runtime failure]], then export `ANDROID_SERIAL="$test_serial"` before recording. ADB-based tools use that selected device. Use a fresh output filename for each capture. Open the file locally in the Perfetto UI and inspect the trace information for dropped data or absent sources. Increase the buffer or narrow the event set if events drop. For a missing track, check event support and permissions on the device. Frequency events record transitions; a trace can start after the most recent transition and leave the initial state unknown. For short controlled comparisons that need the starting frequency, add this optional polling source. It samples the exposed `scaling_cur_freq` files every 250 ms; remove it from low-overhead or suspend tests where polling can change the behavior under study.

```textproto
data_sources {
  config {
    name: "linux.sys_stats"
    sys_stats_config { cpufreq_period_ms: 250 }
  }
}
```

Perfetto documents event transition limits and sysfs polling in its [CPU frequency guide](https://perfetto.dev/docs/data-sources/cpu-freq). Treat the polling value as a sampling interval; it does not set a request for the CPU governor.

```bash
adb shell perfetto --txt -c - -o /data/misc/perfetto-traces/helluva-cpu.perfetto-trace < cpu.pbtxt
adb pull /data/misc/perfetto-traces/helluva-cpu.perfetto-trace .
```

See the [Perfetto CLI](https://perfetto.dev/docs/reference/perfetto-cli), [CPU scheduling](https://perfetto.dev/docs/data-sources/cpu-scheduling), [frequency and idle](https://perfetto.dev/docs/data-sources/cpu-freq), and [buffers and data loss](https://perfetto.dev/docs/concepts/buffers) docs.

| What the trace shows | Next check |
| --- | --- |
| Long **Running** slices | Record a Simpleperf call graph on the hot thread or process. |
| Long **Runnable** gaps before running | Inspect competing threads on the eligible CPUs, priorities, affinity, and frequency. Runnable time is scheduler wait. |
| Sleeping or blocked thread on the critical path | Follow the wakeup, Binder peer, I/O request, or lock owner. Add the matching trace data source for the next short capture. |
| Repeated idle wakeups after the workload stops | Compare wakeup cadence with expected timers, callbacks, or retries. Follow the waking thread and confirm whether deep idle returns. Add suspend and wakeup-source events to measure system suspend. |

For a quick ranking, run this in [Trace Processor](https://perfetto.dev/docs/analysis/trace-processor). It sums completed running slices across the whole capture, excludes idle threads, and groups by Perfetto's thread identity (`utid`) so reused Linux TIDs stay separate. Use the same trace window for comparisons; summed CPU time across cores can exceed elapsed time.

```sql
SELECT t.utid, t.tid, p.pid, t.name,
       ROUND(SUM(s.dur) / 1000000.0, 2) AS running_ms
FROM sched_slice AS s
JOIN thread AS t USING (utid)
LEFT JOIN process AS p USING (upid)
WHERE s.dur > 0 AND t.tid != 0
GROUP BY t.utid, t.tid, p.pid, t.name
ORDER BY running_ms DESC
LIMIT 20;
```

## Count and attribute work with Simpleperf

First run `adb shell simpleperf list`. Use `stat` to count cycles, instructions, and CPU time in a fixed window. Use `record` and `report` to locate the call paths. Set `pid` to the process ID on the selected device; confirm the process identity before and after every run. The example assumes a target the shell is allowed to profile. Use the documented app workflow for a debuggable or shell-profileable app; for a platform process use an authorized development build with access to that process. Record unsupported or denied counters as unavailable.

```bash
adb shell simpleperf stat -p "$pid" -e cpu-cycles,instructions,task-clock --duration 15
adb shell simpleperf record -p "$pid" -e cpu-cycles -f 400 -g --duration 15 \
  -o /data/local/tmp/helluva-cpu.data
adb shell simpleperf report -g -i /data/local/tmp/helluva-cpu.data
adb pull /data/local/tmp/helluva-cpu.data .
```

Use `task-clock` in a separate run when PMU cycles are unavailable. Task-clock measures CPU time; cycles depend on frequency and CPU context. Compare cycles and instructions **per completed operation**, along with CPU time and latency. Match event settings and CPU/thermal conditions, and check for PMU multiplexing or scaled counts. Compare profiles with matching symbols and build IDs; missing frames and truncated stacks limit attribution. Use `-g` for DWARF call graphs, or `--call-graph fp` when the target reliably preserves frame pointers. See the [Simpleperf command reference](https://android.googlesource.com/platform/system/extras/+/refs/heads/main/simpleperf/doc/executable_commands_reference.md).

When the call stacks must line up with exact trace events, use Perfetto's [CPU profiling data source](https://perfetto.dev/docs/getting-started/cpu-profiling) on a supported build. Keep the target and sample rate narrow. For a blocked thread or repeated wakeup, follow the [scheduling blockage guide](https://perfetto.dev/docs/case-studies/scheduling-blockages) to capture the call stack at the blocking or waking event.

Use [[Use BPF for Targeted Tracing]] to collect a custom filtered count or latency distribution.

For example, if CPU time after closing the camera grows, first locate the surviving thread in Perfetto. Then profile it and trace the hot callback to its owner. Verify the fix by repeating open/close, comparing the quiet-period CPU time, and checking that the next camera session still works. For screen-off wakeups, measure their effect on suspend and discharge with [[Measure and Trace Battery Drain]]. For late frames, follow the same frame through [[Profile GPU and Frame Drops]].

Record the process identity and collect logs from the test window. Store raw traces locally and review them for identifiers or workload data before sharing.
