---
tags:
  - aosp/health
  - aosp/battery
  - aosp/testing
status: preliminary
---

# Bring Up Health HAL and Battery Reporting

The Health HAL reports battery and device health information to Android. Trace kernel power-supply data through the selected Health service to BatteryService, charger mode and recovery. Keep Health HAL reporting separate from the Thermal HAL, Power HAL, vendor charging controls and the Power Stats HAL.

## Select the branch interface

Use the release-matched Health interface and VINTF contract. Android 13 launch devices and devices that upgrade their vendor image to target FCM 7 must use the Health AIDL HAL; the AOSP guide recommends AIDL for other targets that update their vendor image as well. Health 2.1 HIDL is deprecated. Preserve older HIDL only when the product's supported vendor/framework contract requires it. See Google's [Android system health guide](https://source.android.com/docs/core/perf/health) and the branch's [Health AIDL implementation notes](https://android.googlesource.com/platform/hardware/interfaces/+/android16-qpr2-release/health/aidl/README.md).

Identify which implementation path applies:

| Path | Check |
| --- | --- |
| AOSP default service | Confirm default kernel power-supply nodes and charger behavior match the board |
| Vendor-customized service | Identify custom battery field mapping, sysfs nodes, config, init, VINTF and SELinux |
| Recovery and off-mode charging | Check the recovery client and `class charger` service configuration as well as the normal framework service |
| Battery data source | Identify each battery, charger, current, voltage, temperature, capacity and cycle-count source that the implementation reports |

The AOSP Health AIDL default service is sufficient only when its documented requirements match the device. A custom Health 2.1 implementation, charger-specific init behavior or configured off-mode charging behavior can require a custom AIDL service. Read the target branch's implementation README before selecting the binary.

## Trace one reported field

For each field consumed by Android, trace its source and units:

1. Locate the kernel power-supply attribute or vendor interface used by the provider. Paths and semantics vary by battery driver and board.
2. Check how the Health implementation reads, converts and exposes the value. Confirm units, sign conventions, valid ranges, unavailable values and multi-battery behavior from the driver/provider implementation.
3. Confirm the installed service, init file and VINTF instance match the product. Check runtime service registration and access to its source nodes under enforcing SELinux.
4. Compare the Health callback or `getHealthInfo` output with read-only kernel readings and `dumpsys battery` on the same build and device state.
5. Repeat while unplugged, connected to a supported charger, charging, full, discharging and in the supported off-mode charger path. Allow for report polling and smoothing intervals when comparing readings.

Do not infer physical charge current or battery health from the framework status label alone. Compare values over time and inspect the actual sensor or power-supply source. Use [[Trace Thermal Throttling and Charging]] for charge current, limits, thermal state and taper analysis. Use [[Measure and Trace Battery Drain]] for controlled workload energy comparisons.

## Check normal, recovery and charger modes

The normal Health HAL serves framework battery reporting. Recovery needs battery information for supported recovery operations. Off-mode charging uses the charger service path and display policy. Validate each mode separately:

- Normal boot: service registers, callback updates arrive and BatteryService reports coherent battery fields.
- Reboot and suspend/resume: the service restarts or resumes cleanly and reports updated values after a state change.
- Recovery: the health implementation can read the required battery information without relying on services unavailable in recovery.
- Off-mode charging: the charger service starts with its expected class, reports charging state and uses the intended screen behavior.
- Multiple battery packs or charging sources: verify aggregation and charging status against the board's actual topology.

Follow [[Boot and Kernel Contract]] for ramdisk/recovery placement and [[Integrate Vendor Components]] for service, VINTF, init and SELinux packaging.

## Validation

Run the branch-matched `VtsHalHealthTargetTest` and applicable CTS battery/framework checks. VTS checks the Health service's interface behavior, callbacks and consistency rules. Compare device-specific power-supply attributes with physical measurements on matching hardware under stable charger, battery and thermal conditions.

Useful read-only observations include:

```sh
adb shell dumpsys battery
adb shell dumpsys -l | grep -i health
adb shell ls /sys/class/power_supply
```

The exact `dumpsys` service names and sysfs files depend on the release and kernel. Inspect only the available sources, and compare Health values with the corresponding driver fields. Do not inject battery properties using shell commands during a measurement; framework overrides can hide a broken provider.

| Symptom | Inspect |
| --- | --- |
| Battery information is absent | Product service package, init, VINTF and service-manager registration |
| Charge status is wrong | Kernel status/source precedence, charger online state, provider mapping and update callbacks |
| Capacity is stuck or jumps | Driver capacity source, smoothing, polling/callback behavior and units |
| Normal boot works, recovery does not | Recovery service inclusion, static dependencies, recovery SELinux and ramdisk files |
| Charger mode does not start or screen behavior is wrong | `class charger` service, init trigger, implementation options and charger configuration |
| CTS passes but charging readings are inaccurate | Compare raw source values with measured charger/battery behavior; VTS does not certify calibration |

## Public product patterns

Google Pixel GS201 selects separate [normal and recovery Health service modules](https://android.googlesource.com/device/google/gs201/+/76de5fed8dbf841c9c04abed461dce17c985568e/device.mk). Its [init configuration](https://android.googlesource.com/device/google/gs201/+/4305bf7c/health/android.hardware.health-service.gs201.rc) defines the regular HAL service and a separate charger-class invocation. This makes the normal and off-mode charger paths explicit.

Xiaomi's [uke Android 15 product file](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) selects `android.hardware.health-service.qti` and a separate recovery variant. Use the exact BSP service and config for the target branch; keep charging-control interfaces separate from Health reporting.

## Sources

- Google, [Android system health](https://source.android.com/docs/core/perf/health)
- Google, [Implement Health 2.1 and transition notes](https://source.android.com/docs/core/perf/health/implementation-2-1)
- AOSP, [Health AIDL implementation README](https://android.googlesource.com/platform/hardware/interfaces/+/android16-qpr2-release/health/aidl/README.md)
- AOSP, [Health AIDL VTS](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp)
- Pixel, [GS201 Health product modules](https://android.googlesource.com/device/google/gs201/+/76de5fed8dbf841c9c04abed461dce17c985568e/device.mk)
- Pixel, [GS201 charger and Health init services](https://android.googlesource.com/device/google/gs201/+/4305bf7c/health/android.hardware.health-service.gs201.rc)
- Xiaomi community, [uke Android 15 Health services](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
