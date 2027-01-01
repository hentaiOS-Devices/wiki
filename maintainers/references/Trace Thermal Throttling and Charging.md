---
tags:
  - aosp/thermal
  - aosp/charging
  - aosp/performance
---

# Trace Thermal Throttling and Charging

Trace four separate observations: **sensor or power constraint → policy decision → enforced limit → measured result**. Match them on the same timeline. A low CPU frequency can reflect idle demand or a governor decision. A slow charge can reflect taper, system load, the source or cable, a user charge limit, or a thermal mitigation.

## Establish the baseline

Record the device and build fingerprint, ambient conditions, starting state of charge and battery temperature, screen mode, workload, and whether the device is plugged in. For charging, use the same supported charger, cable, port, and charge range. Compare a short matched idle run with the real workload. Record warm-up, onset, sustained operation, and recovery after the workload stops. Keep thermal and battery protections enabled.

On the selected device, use [`dumpsys`](https://developer.android.com/tools/dumpsys) for read-only framework snapshots. Take them at the same checkpoints in each run. Save permission errors or unsupported fields as gaps in the record.

```bash
adb shell dumpsys thermalservice
adb shell dumpsys battery
adb shell ls /sys/class/thermal /sys/class/power_supply /sys/class/typec
```

## Attribute throttling

| Step | Compare |
| --- | --- |
| Framework reports a change | Match Thermal HAL sensor name/type and severity to the affected time interval. Identify whether the input represents skin, battery, CPU, GPU, or a power constraint. Severity is the policy signal; compare sensor values only when you know what the sensor represents. |
| A cooling action starts | Match the kernel cooling device or vendor controller's reported limit and timestamp. Read the named thermal zone's `type` and `temp` and the cooling device's `type` and `cur_state` when exposed. A cooling state is an index; identify the action behind it before converting it to a frequency or current. |
| Throughput falls | Check runnable work, CPU/GPU frequency, frame deadlines, and thermal events in the same window. Sustained runnable work plus a falling limit supports a throttle diagnosis. If frequency falls after work stops, check demand and idle state first. |
| Load ends | Check when the limit relaxes and when throughput or charging recovers. Record policy hysteresis or a remaining cap if the device exposes it. Compare against a matched baseline run. |

Android's [thermal mitigation guidance](https://source.android.com/docs/core/power/thermal-mitigation) documents the Thermal HAL and severity reporting; Android 14 introduced its AIDL interface. Linux documents the [thermal zones and cooling devices](https://docs.kernel.org/driver-api/thermal/sysfs-api.html). Use [[Trace CPU and Scheduling]] for CPU frequency and runnable work, and [[Profile GPU and Frame Drops]] for presentation timing. For applications, [ADPF thermal status and headroom](https://developer.android.com/games/optimize/adpf/thermal) guide workload adjustments; the device's existing protections remain in control.

If the running kernel exposes `thermal/thermal_temperature` and `thermal/cdev_update`, add those events to Perfetto's ftrace config. Compare them with a frequency or frame trace. Linux defines these events in [`thermal_trace.h`](https://github.com/torvalds/linux/blob/v6.12/drivers/thermal/thermal_trace.h); a firmware-only limit still needs evidence from its reporting interface or logs.

## Attribute a charging limit

| Layer | What to check |
| --- | --- |
| Source and port | Identify the actual charger, cable, negotiated mode or driver-reported source, and whether the device stays online. Check [USB Type-C class](https://docs.kernel.org/driver-api/usb/typec.html) fields if this board exposes them. |
| Adapter input | Read input voltage/current where the driver measures them and separately record configured input voltage/current/power limits. A configured limit is a ceiling; compare with measured input to see what the device drew. |
| Battery side | Record battery current and voltage, temperature, percent, and charge-counter trend. Net battery current reflects power left for the battery after the system load and conversion losses. Compare it with the input-side figures at matching timestamps. |
| Policy | Compare user charge limit or hold state, current limit, thermal severity, and any driver or firmware vote exposed by the target. Identify the owner of the effective limit before changing configuration. |
| Framework reporting | Use `dumpsys battery` and the branch's [Health HAL](https://source.android.com/docs/core/perf/health) interface to check what Android reports. Verify a hold or taper against current and charge trend over time as well as the status label. |

Follow the Linux [power-supply class](https://docs.kernel.org/power/power_supply_class.html) for standard fields and units. Current and voltage use µA and µV in the standard interface; vendor attributes need their own documentation. Charge thresholds expressed in percent and current limits expressed in µA represent different controls. If you measure input power, multiply voltage in volts by current in amperes from the input side at the same instant. Use [[Measure and Trace Battery Drain]] for energy and charge comparisons.

Compare requests with the firmware decision and a battery-side trend. Use firmware and HAL logs from the build under test.

## Report the result

Record the first limiting component, how its limit changed, what happened to the workload or charge rate, and what happened after recovery. If one part of the chain is missing, name that part and the next read-only check. Before a device-specific policy change, trace the owner and use the approved test procedure for that product.
