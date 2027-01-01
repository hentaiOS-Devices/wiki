---
tags:
  - aosp/sensors
  - aosp/hal
  - aosp/testing
status: preliminary
---

# Bring Up Sensors

Bring up sensors from the physical orientation and calibration through the HAL to Android clients. Validate sensor identity, values, timing, batching, wake behavior and power use as separate properties.

## Select the HAL and service composition

Sensors AIDL HAL is available from Android 13 for new and upgraded devices. It is based on Sensors HAL 2.1 and uses Event and Wake Lock Fast Message Queues (FMQs). Check the selected branch's `hardware/interfaces/sensors/aidl` definitions and the actual provider included in the product. Legacy HIDL and multi-HAL integrations remain present on device branches; do not replace them based only on the platform release number.

Use one HAL service when one implementation owns the complete sensor set. Use Sensors Multi-HAL when separate sub-HALs own distinct sensor groups, such as SoC sensors, a vendor sensor hub and a device-specific input sensor. Keep sub-HAL discovery, product inclusion, VINTF, init and labels aligned. Check the AOSP [Sensors Multi-HAL](https://source.android.com/docs/core/interaction/sensors/sensors-multihal) guide for the version in the target branch.

Google Pixel's [gs201 product](https://android.googlesource.com/device/google/gs201/+/a7b2be93/device.mk) packages `android.hardware.sensors@2.1-service.multihal` and a high-fidelity sensor feature declaration. Community Xiaomi trees show other valid compositions: the [uke Android 15 product](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) packages a Xiaomi multi-HAL, Xiaomi sensor implementation, dynamic-sensor HAL and sensor-service interfaces. These examples show product ownership and composition patterns. Derive the HAL generation and modules from the target branch and the board's actual sensor stack.

## Map sensors to the board

For each exposed sensor, identify the physical or virtual source and its owner:

1. **Board and driver:** sensor model, I2C/SPI or hub connection, driver, kernel device-tree node, interrupt, power and reset sequence.
2. **Sensor hub and firmware:** hub firmware, registry/calibration values, batching FIFO, wake routing and vendor service dependencies.
3. **HAL/sub-HAL:** sensor list, handles, type, vendor/name, units, range, resolution, minimum delay, FIFO counts, wake-up flag and reporting mode.
4. **Framework and client:** feature declarations, default sensor selection, coordinate frame and application-visible events.

Keep calibration tied to the matching board and sensor revision. Check gravity, magnetic field, light, proximity, hinge angle and other device-specific sensors against the product's physical axes and expected operating range. Android mobile sensor axes follow the device's natural screen orientation; screen rotation does not redefine the sensor frame. See Google's [sensor types and coordinate system](https://source.android.com/docs/core/interaction/sensors/sensor-types).

Declare only sensors the product exposes and can operate. Check the matching CDD and framework permission/feature requirements for those declarations. Compare `SensorInfo` metadata with measured behavior on the target hardware; treat feature XML as the framework declaration and validate operation through sensor events.

## Validate event and timing contracts

For each sensor, test activation, deactivation, reconfiguration, flush and timestamp behavior. For continuous sensors, compare requested and observed sampling rates. For on-change sensors, verify that events reflect actual changes and avoid an excessive event stream. Check monotonic timestamps against the event time, not delivery time.

Batching is a power contract. Check `fifoMaxEventCount` and `fifoReservedEventCount` against the actual hardware FIFO or sensor-hub buffer. Request a nonzero maximum reporting latency, confirm events arrive in order within the allowed delay, then flush and confirm a flush-complete event. During suspend, non-wakeup events should remain buffered; wake-up events should wake the AP as specified. Inspect wake locks and suspend residency when validating power behavior.

The AIDL HAL has explicit additional contracts:

- Call `initialize()` before other HAL methods and retain the callback for dynamic sensor connection changes.
- Keep static sensor handles stable when the HAL process restarts.
- Configure a sensor through `batch()` before `activate()`.
- Stop writing events after deactivation and send the required flush-complete event after `flush()`.
- For `WAKE_UP` events, hold the HAL wake lock until the framework reports that it handled all outstanding wake-up events through the Wake Lock FMQ.
- For dynamic sensors, call the connection and disconnection callbacks when their availability changes.

Direct channels write events into client-provided shared memory and bypass the normal event FMQ. Treat direct reporting as a separate capability from ordinary batching. For each sensor that advertises direct-report rates, validate the supported memory type and rate levels, registration and initial buffer state, event type and report token, monotonic timestamps, steady rate, stop behavior and channel removal. Check failure handling for unsupported memory or sensor/rate combinations. If the implementation does not support direct reporting, return the defined unsupported result and do not advertise direct rates. AOSP CTS skips unsupported sensor/rate combinations and checks memory reset, event count against the selected rate range, event metadata and explicit stop/teardown.

Use the [Sensors AIDL HAL guide](https://source.android.com/docs/core/interaction/sensors/sensors-aidl-hal) and the branch's `ISensors.aidl` comments as the contract. Avoid hand-editing behavior into the framework to compensate for incorrect HAL metadata or event semantics.

## Diagnose the first failing stage

Start by checking the service and framework's sensor inventory:

```sh
adb shell dumpsys sensorservice
adb logcat -b all -d | grep -iE 'sensor|sensors-hal|avc:'
adb bugreport sensors-bugreport.zip
```

Then use the result to select the next owner:

| Symptom | Inspect |
| --- | --- |
| Sensor missing | Product package, VINTF/service registration, sub-HAL config, sensor list and init/SELinux logs. |
| Sensor listed with wrong type or metadata | HAL `SensorInfo`, feature declarations and source configuration. |
| Constant, noisy or incorrectly oriented values | Driver units, board orientation, calibration/registry values, vendor algorithm and physical movement response. |
| Events stop after reconfiguration | `batch()`, `activate()`, FMQ signaling, sub-HAL lifecycle and driver interrupt path. |
| Events fail during suspend or drain battery | FIFO capacity, maximum reporting latency, wake-up classification, wake-lock release and hub/AP wake path. |
| Dynamic sensor missing or stale | Sub-HAL attach/detach detection and AIDL callback delivery. |

Use SensorService's dump and the HAL's sub-HAL debug output to correlate the requested configuration with observed events. Treat sensor values as time series: record the requested period and latency, measured event intervals, timestamp behavior, device orientation and suspend state.

## Run CTS, VTS and physical checks

Run the release-matched sensor CTS and Sensors HAL VTS suites. CTS covers standard activation, batching and event-rate behavior. CTS Verifier includes manual tests for sensor accuracy and physical response. Run those tests for every declared sensor and use the target release's CDD requirements.

The AOSP CTS module is `CtsSensorTestCases`. The AIDL VTS module is `VtsAidlHalSensorsTargetTest`; HIDL branches use modules such as `VtsHalSensorsV2_1TargetTest` or `VtsHalSensorsV2_0TargetTest`. Check the selected branch before running a module:

```sh
atest CtsSensorTestCases
atest VtsAidlHalSensorsTargetTest
```

For a HIDL provider, replace the AIDL VTS target with the module matching the declared HAL version. A VTS pass checks the HAL interface contract; keep the CTS and physical sensor checks because units, axes, calibration and suspend behavior need separate evidence.

For device-local checks, test at least:

- Static list and default sensor selection after service start and service restart.
- Correct sign and axis response for accelerometer and gyroscope in known orientations.
- Proximity near/far transitions and light sensor response across repeatable conditions.
- Batching and flush with a known reporting latency.
- Wake-up event delivery and non-wakeup batching across screen-off suspend.
- Dynamic sensor connection and removal if the product supports them.
- Direct-channel registration, event delivery, rate stability, stop and channel teardown for each advertised sensor/rate/memory combination.

See Google's [Sensors AIDL HAL validation](https://source.android.com/docs/core/interaction/sensors/sensors-aidl-hal), [CTS Verifier](https://source.android.com/docs/compatibility/cts/verifier), and [[Measure and Trace Battery Drain]], [[Trace Thermal Throttling and Charging]] and [[Hardware Bring-up Matrix]].

## Sources

- Google, [Sensors AIDL HAL](https://source.android.com/docs/core/interaction/sensors/sensors-aidl-hal)
- Google, [Sensors Multi-HAL](https://source.android.com/docs/core/interaction/sensors/sensors-multihal)
- Google, [Sensor batching](https://source.android.com/docs/core/interaction/sensors/batching)
- Google, [Sensor types and axes](https://source.android.com/docs/core/interaction/sensors/sensor-types)
- Google Pixel, [gs201 product configuration](https://android.googlesource.com/device/google/gs201/+/a7b2be93/device.mk)
- Community example, [Xiaomi uke Android 15 product](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
- AOSP, [Sensor CTS module](https://android.googlesource.com/platform/cts/+/master/tests/sensor/Android.bp), [direct-channel CTS implementation](https://android.googlesource.com/platform/cts/+/master/tests/sensor/jni/SensorTestCases.cpp) and [AIDL Sensors VTS](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/sensors/aidl/vts/)
