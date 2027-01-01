---
tags:
  - aosp/performance
  - aosp/power
---

# Measure and Trace Battery Drain

Measure the discharge first. Then use traces and Android accounting to identify the work that coincides with it. Take separate measurements for screen-off idle and for a repeatable foreground task.

## Make the comparison repeatable

- Use the same device, starting charge range, system and app configuration, brightness, refresh mode, radios and network conditions, temperature, and test duration or operation count. Record charger and USB state. For standby, unplug the cable: USB activity and charging can change idle behavior and the discharge reading.
- For a screen-off baseline, run the measurement without a high-rate profiler, polling loop, or persistent host connection. Prepare a bounded on-device trace before disconnecting when the build supports it. Reconnect after the measurement window to retrieve it. Run the shorter diagnostic trace separately and check that the observed suspend behavior agrees with the low-overhead baseline.
- Repeat matching runs. For idle, compare discharge per elapsed hour and suspend residency. For a task, compare charge or energy per completed operation at the same workload quality and throughput. Use the same counter and report its units, start and end readings, and elapsed time.

## Choose a measurement

| Evidence | Report | Use it for |
| --- | --- | --- |
| [Battery charge counter and current](https://developer.android.com/reference/android/os/BatteryManager) | Charge in µAh; current in µA. Android's battery current convention is positive into the battery and negative during discharge. | Whole-device discharge over a matched unplugged window. For a decreasing charge counter, discharge in mAh is `(start_µAh - end_µAh) / 1000`. Divide by elapsed hours for average current in mA. Use the charge counter for finer resolution than the reported percentage. |
| [Battery energy counter](https://developer.android.com/reference/android/os/BatteryManager#BATTERY_PROPERTY_ENERGY_COUNTER) | Remaining energy in nWh on devices that expose it. Convert the start-minus-end difference to mWh by dividing by 1,000,000. | Whole-device energy for the window. Keep energy and charge in separate columns. |
| [Power rail counters](https://perfetto.dev/docs/data-sources/battery-counters) | Raw [rail packets](https://perfetto.dev/docs/reference/trace-packet-proto#powerrails-energydata) report cumulative µW·s (µJ) since boot. Subtract samples for the same rail and boot; divide ΔµJ by elapsed seconds for average µW. | Compare measured subsystems on hardware with rails exposed through PowerStats. Rails may feed multiple components. Attribute the delta to the rail first, then correlate it with scheduled work, display, or GPU activity. |
| [Batterystats](https://developer.android.com/topic/performance/power/setup-battery-historian) | UID and system activity, wakelocks, jobs, radio activity, and Android's battery attribution over its reported history window. | Identify activity to investigate. Compare equivalent history windows and keep resets or intervening charging separate. Android marks Battery Historian as unmaintained; use current tracing and keep the raw Batterystats report. |

For example, a drop of 120,000 µAh over 2 hours is 120 mAh, or 60 mA on average. A whole-device counter includes the display, radios, and other active subsystems even when one app drives the test. For compatible hardware, Android Studio's [Power Profiler](https://developer.android.com/studio/profile/power-profiler) shows available rail tracks. Use an external meter when the device counters lack the required accuracy or coverage, and record the power boundary the meter measures.

## Read Power Stats evidence correctly

Android's Power Stats HAL (`IPowerStats`) exposes three different kinds of evidence. Keep each type separate when naming a result:

| Power Stats data | What it reports | How to use it |
| --- | --- | --- |
| `PowerEntity` state residency | Time and transition counts in named subsystem states, accumulated since boot | Explain whether the modem, GPU or SoC spent more time in an active or idle state. Report residency and energy as separate metrics. |
| `EnergyConsumer` | Energy reported for a named consumer, accumulated since boot | Use the HAL's consumer mapping and implementation to determine whether the value is directly measured or derived. Do not label it rail-measured without evidence from the provider. |
| Energy-meter channel / power rail | Accumulated energy measured for a channel or rail, when the device has suitable monitoring hardware | Compare start and end values for the same channel and boot. One rail can supply more than one component. |

The AOSP [Power Stats HAL](https://source.android.com/docs/core/power/power-stats-hal) supplies data to Statsd, Perfetto and Batterystats. It can improve battery attribution with measured data instead of estimates from `power_profile.xml`. Power Stats readings are event-driven and may not be periodic. Perfetto `android.power` can collect counters, rails and entity state residency when the HAL and device support them. Set `collect_power_rails: true` only when rails are exposed. `collect_entity_state_residency: true` is available from Android U; check the target branch's Perfetto config schema before adding it. `collect_energy_estimation_breakdown` produces an estimated subsystem breakdown and must remain separate from measured rails.

If implementing or changing a Power Stats provider, check the kernel/provider boundary as well as the framework service. AOSP requires stable accumulated energy data that does not clear on reads, prevents accumulator overflow, and recommends low-latency reads that do not create extra wakeups or measurable power drain. Keep each component's measurements consistent in the provider interface. Validate the reported rail and entity set with the branch's Power Stats VTS target, then compare representative deltas against an external measurement where the hardware supports it. See [[Bring Up Power HAL and Performance Hints]] for the boundary between Power HAL hints and Power Stats measurements.

Public product files show that products can package different Power Stats providers. Google Pixel GS201 packages `android.hardware.power.stats-service.pixel` in its [product configuration](https://android.googlesource.com/device/google/gs201/+/76de5fed8dbf841c9c04abed461dce17c985568e/device.mk). A Qualcomm-based Xiaomi community tree for [mojito](https://github.com/NusantaraROM-Devices/device_xiaomi_mojito/blob/11/device.mk) packages a QTI Power HAL alongside `android.hardware.power.stats@1.0-service.mock`. Inspect the actual provider, its declared entities and rails, and trace output to determine which measurements the device supplies.

## Find what kept the device active

Take [`adb shell dumpsys batterystats`](https://developer.android.com/develop/background-work/background-tasks/awake/wakelock/debug-locally) snapshots before and after the unplugged measurement window. Keep existing history. For a short attribution trace, add `power/suspend_resume` to the ftrace events in [[Trace CPU and Scheduling]]. On builds that expose them, add [kernel wakelock or wakeup sources](https://perfetto.dev/docs/reference/traced_probes) supported by the trace configuration. For foreground power correlation, add the following source to that config. Enable `collect_power_rails: true` inside `android_power_config` only on a device that exposes rails. A one-second poll is an example for short captures; verify the impact before using periodic polling in standby tests.

```textproto
data_sources {
  config {
    name: "android.power"
    android_power_config {
      battery_poll_ms: 1000
      battery_counters: BATTERY_COUNTER_CHARGE
      battery_counters: BATTERY_COUNTER_CURRENT
      battery_counters: BATTERY_COUNTER_VOLTAGE
    }
  }
}
```

| What changes | Test next |
| --- | --- |
| Screen is off but the system stays awake | Compare awake and suspended durations. Match failed suspend attempts or held intervals to an active wakeup source, service, or device. Keep CPU idle residency separate from system suspend. |
| The device suspends but resumes repeatedly | Group wakeup reasons and timestamps. Check the matching alarm, scheduled job, radio event, or driver activity. Compare wakeups per hour and time awake after each wake. |
| The device suspends normally but still drains | Check the available subsystem residency or rail measurements and repeat with one controlled difference, such as radio conditions. CPU sampling provides evidence only while the CPU runs. |
| Foreground energy rises | Match display mode and brightness, then align CPU and GPU execution, composition, radio transfers, and thermal state with the power window. Use [[Profile GPU and Frame Drops]] when presentation timing or GPU work changes. |

Use the same counter, window, and device state to verify the fix. Report the observed discharge change and the related wakeup, residency, or workload change as separate results. Keep the full traces and battery reports local and share only the excerpts needed to support the diagnosis.

For charge holds, slow charging, or reduced performance while plugged in, use [[Trace Thermal Throttling and Charging]].
