---
tags:
  - aosp/tracing
  - aosp/kernel
  - aosp/performance
---

# Use BPF for Targeted Tracing

Use eBPF when a trace identifies a subsystem and the next question needs an in-kernel count, latency histogram, or filtered event. Start with [[Trace CPU and Scheduling]] for the timeline. Add one probe to answer one question, such as “Which kernel execution contexts wake this thread after teardown?”

## Choose the hook and collection path

| Need | Start here |
| --- | --- |
| Scheduler, block I/O, or allocation event already exposed by the kernel | Use the named [kernel tracepoint](https://docs.kernel.org/trace/tracepoints.html). Inspect its fields on the target kernel; match the schema before running a probe. |
| Specific function entry or return | Use typed `fentry`/`fexit` when the function and its [BTF](https://docs.kernel.org/bpf/btf.html) are available. Use a documented kprobe/kretprobe when the kernel exposes the symbol and you accept build-specific arguments. Recheck hooks after a kernel update. |
| Count, size distribution, or latency distribution | Filter by the target and aggregate in a bounded map. For pairs of events, handle missing starts, task exit and ID reuse; report the number of matched and unmatched events. |
| A short sequence with timestamps | Emit filtered records through a bounded [BPF ring buffer](https://docs.kernel.org/bpf/ringbuf.html). Count failed reservations or dropped records. Use timestamps from the correct clock when comparing with Perfetto. |

An Android build's [BPF loader workflow](https://source.android.com/docs/core/architecture/kernel/bpf) builds objects into the image, loads them at boot, and pins supported objects in bpffs. A tracepoint program still needs an attachment. Check the selected branch's object locations, loader and SELinux policy. For a one-off capture, use an authorized lab kernel and a compatible frontend. Keep platform networking or accounting programs and their pinned maps intact.

The [Android kernel release notes](https://source.android.com/docs/core/architecture/kernel/release-notes#improved-berkeley-packet-filter-bpf-capabilities-and-support) describe CO-RE toolchain support and a new AOSP loader for kernel 6.12. Verify support on the running kernel and Android build before choosing CO-RE or typed function probes. Check for `/sys/kernel/btf/vmlinux` when the target exposes kernel BTF, then confirm that the required function or tracepoint is available.

Check the device or lab host's BPF support, target tracepoint, and attach permissions before starting. If an attach fails, save the tool error, verifier message, or matching SELinux denial and check the corresponding constraint. Keep enforcement enabled; use existing Perfetto or ftrace sources when the build blocks an exploratory attach.

## Example: count wakeups targeting one thread

Run this on a Linux lab system with a compatible [bpftrace](https://bpftrace.org/docs/release_024/language) build and approved tracing privileges. Run it on the machine whose kernel executes the workload. The Android device needs its own approved frontend and privileges to run this on Android. First inspect the probe fields with `bpftrace -lv 'tracepoint:sched:sched_waking'` and confirm that `args.pid` identifies the target thread. Set `target_tid` to the numeric thread ID on that machine. Confirm that the thread stays alive for the capture.

```bash
bpftrace -e '
tracepoint:sched:sched_waking /args.pid == $1/ {
  @[comm] = count();
}
interval:s:10 {
  exit();
}
' "$target_tid"
```

The probe groups the ten-second count by the current execution context's command name. Distinct tasks with the same name share a bucket, and an interrupt can run in the context of an unrelated task. Use this result to select a time window and inspect the Perfetto waking event and subsequent scheduling. To measure wake-to-run delay, pair the wake event with the next run of that thread, in the same clock domain. Report how many times the hook fired during the capture.

## Check the measurement

- Use a short capture window and fixed scenario. Bound map sizes and filter before collecting stacks or emitting records. Inspect the verifier output when a program fails to load.
- Test the probe with a known event. A zero count has meaning only after confirming the attachment, event support, and target identity. If the workload behaves differently with the probe attached, compare against the lower-overhead baseline.
- End the tracing process after the window. Close or detach its own probe handles and remove only pin paths it owns, if it created any. For memory investigations, start with [[Find Memory Growth and Leaks]] and use targeted kernel probes only for the layer that grows.
