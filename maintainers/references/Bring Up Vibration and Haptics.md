---
tags:
  - aosp/haptics
  - aosp/hardware
  - aosp/testing
status: preliminary
---

# Bring Up Vibration and Haptics

Bring up haptics from the actuator and driver through the Vibrator HAL to Android's vibration APIs. Expose only capabilities that the actuator and HAL implement. Test basic vibration, each advertised effect, amplitude control, composition timing and audio-coupled haptics separately.

## Map the implementation

| Layer | Owns | Inspect |
| --- | --- | --- |
| Actuator and driver | LRA/ERM motor, driver/IC, power, enable, resonance and timing | Kernel driver, regulator/interrupt setup, device tree and driver logs |
| Vendor service | Controller communication, calibration and any vendor effects | Exact BSP service, firmware/config and device nodes |
| Vibrator HAL | Standard interface, capabilities, effects, callback timing and multi-actuator instances | Branch-matched AIDL/HIDL version, VINTF, service registration and VTS |
| Android framework | `Vibrator`, `VibrationEffect`, input feedback, ringtones, alarms and policy | Framework capability discovery, effect mapping, app and system UI behavior |
| Audio coupling | External control and haptic channel routing for audio-coupled vibration | Vibrator external-control support, audio effect and audio policy |

Choose the interface supported by the target branch. AIDL is the current upstream direction where the framework and product use the AIDL Vibrator HAL. Keep HIDL when the branch's supported hardware interface still requires it. For products with independent actuators, check the Vibrator Manager HAL and instance mapping as well as each vibrator service. See AOSP's [Vibrator interfaces](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/vibrator/) and the [AIDL HAL guidance](https://source.android.com/docs/core/architecture/aidl/aidl-hals).

## Bring up the actuator and service

1. Confirm the motor and driver identity from the board BSP. Check the kernel driver, control path, regulator, reset, device-tree properties, resonance and any required firmware before changing Android effect configuration.
2. Package the service and configuration from the supported BSP. Declare the matching VINTF interface and instance; add init and SELinux inputs for the service, config and device nodes.
3. Confirm `isSupported`/capability queries match the implemented operations. Do not advertise amplitude control, composition, braking, external control or frequency profiles unless the HAL applies them correctly.
4. Check on/off lifecycle and callbacks. Each operation must complete or cancel with the expected state, duration and result. Ensure the motor turns off after a request and after service restart.
5. For multiple actuators, map each framework instance to the correct physical motor and test concurrent as well as independent requests.

Use [[Integrate Vendor Components]] to trace the service through product inclusion, init, VINTF and SELinux. Keep proprietary controller libraries or service packages in the access-scoped BSP project when that is the vendor's supported distribution; keep board selection and install paths explicit in the device product.

## Implement effects from the actuator's measured response

The framework maps public vibration effects and composition primitives to HAL-defined effects. Start with the supported required constants for the target interface. Then test each claimed primitive and composition using repeated timing and amplitude measurements. Google's [constants and primitives guide](https://source.android.com/docs/core/interaction/haptics/haptics-constants-primitives) gives the implementation and capability-mapping process.

Measure the actuator's response with a suitable accelerometer or fixture. Check onset delay, duration, repeatability, amplitude trend, resonance, ringing and audible noise. Use identical mounting and sensor placement when comparing configurations. Tune the controller's waveform or amplitude profile from measured response; do not copy motor values from another device.

Test these framework paths:

- Touch and key feedback with the screen on and off.
- Predefined click, tick, heavy-click and double-click effects supported by the HAL.
- Composition primitives and delayed multi-effect compositions.
- Waveforms, cancellation, repeat and amplitude scaling where supported.
- Ringtone, alarm and notification vibration through the framework's normal usage policy.
- Audio-coupled haptics only when the HAL supports external control and the product enables the audio path.
- Thermal and power behavior during repeated or long vibration; see [[Trace Thermal Throttling and Charging]] and [[Measure and Trace Battery Drain]].

Follow Google's [haptics UX foundation](https://source.android.com/docs/core/interaction/haptics/haptics-ux-foundation) for effect characteristics and audio-coupled requirements. Keep vendor-specific calibration separate from framework effect meaning so users receive consistent semantics across applications.

## Validate HAL and device behavior

Run the branch-matched `VtsHalVibratorTargetTest` and, for a Vibrator Manager implementation, `VtsHalVibratorManagerTargetTest`. AOSP VTS exercises operation, callback, composition and actuator lifecycle behavior. Run relevant CTS and CTS Verifier vibration checks for the selected release. Then verify physical sensation and timing on the matching SKU; an interface test cannot establish actuator feel or acoustic quality.

| Symptom | Inspect |
| --- | --- |
| Service absent | Product package, init, VINTF instance, SELinux transition and Binder registration |
| Basic vibration works but effect is unsupported | Advertised capability, HAL effect mapping and framework effect fallback |
| Requested duration or amplitude is wrong | HAL callback/timeout, driver waveform, actuator response and framework scaling |
| Motor stays on after cancellation | HAL state machine, asynchronous callback handling, driver stop path and service restart defaults |
| Second actuator is silent or mirrored | Vibrator Manager topology and per-instance device mapping |
| Audio-coupled vibration fails | External-control capability, haptic audio channel, audio policy and service ownership |

Use `dumpsys vibrator` and branch-specific service logs to inspect framework state and requests. Capture a Perfetto trace when correlating input, framework calls, audio and actuator operation. Check kernel logs for driver faults. Do not write actuator driver controls during a measured test; that bypasses the framework and HAL path.

## Public implementation patterns

Pixel GS201's [board configuration](https://android.googlesource.com/device/google/gs201/+/2a814d7aabd20a54449648f3fd2a9683a73efb74/BoardConfig-common.mk) passes an actuator model into a haptics configuration interface, and its [framework matrix](https://android.googlesource.com/device/google/gs201/+/7b8cce39/device_framework_matrix_product.xml) declares an AIDL Vibrator Manager instance. This separates board actuator selection from the framework contract.

Xiaomi's [uke Android 15 product file](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk) includes a Qualcomm vendor vibrator service and its vendor input-device exclusion configuration. This shows that the BSP service and board configuration can remain vendor-specific while the product consumes them. Check the target branch for its actual standard HAL provider and do not assume that a vendor service package name is the Android Vibrator HAL instance.

## Sources

- Google, [Implement haptic constants and primitives](https://source.android.com/docs/core/interaction/haptics/haptics-constants-primitives)
- Google, [Haptic UX foundation](https://source.android.com/docs/core/interaction/haptics/haptics-ux-foundation)
- Google, [Haptic UX design](https://source.android.com/docs/core/interaction/haptics/haptics-ux-design)
- AOSP, [Vibrator HAL VTS targets](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/vibrator/aidl/vts/)
- Pixel, [GS201 actuator model configuration](https://android.googlesource.com/device/google/gs201/+/2a814d7aabd20a54449648f3fd2a9683a73efb74/BoardConfig-common.mk)
- Pixel, [GS201 Vibrator Manager framework matrix](https://android.googlesource.com/device/google/gs201/+/7b8cce39/device_framework_matrix_product.xml)
- Xiaomi community, [uke Android 15 vibrator packaging](https://github.com/xiaomi-uke-dev/device_xiaomi_uke/blob/15/device.mk)
