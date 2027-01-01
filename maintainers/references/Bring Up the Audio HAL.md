---
tags:
  - aosp/audio
  - aosp/hal
  - aosp/testing
status: preliminary
---

# Bring Up the Audio HAL

Trace audio from a client request to the physical endpoint. Test playback and capture as separate paths, then test their shared routing and concurrency behavior.

## Select the interface for the target branch

Android 14 and later define new Audio HAL APIs with Stable AIDL. Earlier releases use HIDL. The framework can support either interface, so follow the interface and service instance that the selected platform branch and vendor implementation provide. Read that branch's interface definitions and VTS expectations before changing service integration.

The Audio HAL has Core, Effects and Common APIs. Core handles streams and routing. Effects provides audio effect processing. Common defines shared data types. Check Sound Trigger and concurrent capture requirements when the device supports hotword capture or voice-call capture alongside app recording.

The policy configuration owner depends on the HAL interface:

- For HIDL, the policy and effects XML files form part of the HAL interface. Follow the matching XSD schemas and VTS checks. The policy file describes mix ports, device ports, profiles and routes.
- For AIDL, the configuration is provided through the HAL's `IConfig` interface. Do not treat a legacy policy XML as authoritative for an AIDL implementation. Follow the selected branch's AIDL service and configuration implementation.

See Google's [Audio HAL overview](https://source.android.com/docs/core/audio/implement), [AIDL Audio HAL](https://source.android.com/docs/core/audio/aidl-implement), [HIDL Audio HAL](https://source.android.com/docs/core/audio/hidl-implement) and [AIDL/HIDL comparison](https://source.android.com/docs/core/audio/aidl-hidl-comp).

For Android 16 and later, the AIDL Audio HAL fully supports Configurable Audio Policy (CAP). The HAL provides CAP configuration through AIDL; a vendor can keep XML as its source format and use the AOSP helper to create the AIDL data. When migrating an existing CAP product, preserve its strategy IDs and route behavior, then update the branch-specific names and compare the configurations returned by `IConfig`. Do not package legacy HIDL policy XML as the source of truth for an AIDL HAL. See Google's [AIDL CAP migration guide](https://source.android.com/docs/core/audio/aidl-cap).

For Android 17 and later, Audio Managed SCO moves HFP/SCO routing ownership to the audio framework. The AHAL starts and suspends the HFP audio session from stream and route state; the Bluetooth stack reports preemptive disconnection or errors to the framework. Check the target branch's HAL support and compatibility gate, then test call start, route changes, codec renegotiation, disconnect and teardown. Run the matching VTS and CTS Verifier call-routing tests. See Google's [AMSCO guide](https://source.android.com/docs/core/audio/sco-audio-mgmt) and [[Bring Up Bluetooth]].

## Trace the device path

Map the layers in order and identify the owner of each input:

1. **Physical endpoint:** speaker, microphone, headset, USB device, Bluetooth accessory, amplifier or codec.
2. **Kernel and DSP:** ALSA/ASoC card, codec and DAI links, mixer controls, driver modules, DSP firmware and calibration. On Qualcomm, include the DSP service and the board-specific calibration/configuration path used by the selected BSP.
3. **Vendor HAL:** Core and Effects services, stream implementation, dependent libraries and any DSP or vendor service connection.
4. **Android routing:** HIDL policy XML or AIDL `IConfig`, output/input profiles, device availability and route selection.
5. **Client behavior:** framework API or audio app, stream format, sample rate, channel mask, start/stop and observed physical signal.

Keep HAL, DSP firmware, calibration, kernel drivers and userspace libraries from a compatible board release. For each route, check service readiness, policy selection, kernel/DSP activity, and physical playback or capture.

For Qualcomm, keep the kernel audio module build and Android audio service integration as separate inputs with a clear product connection. Xiaomi MiCode publishes an [audio-kernel project](https://github.com/MiCode/vendor_qcom_opensource_audio-kernel). Its `audio_kernel_vendor_board.mk` conditionally includes audio module definitions and adds their list to `BOARD_VENDOR_KERNEL_MODULES`. The project owns module packaging; keep the HAL, DSP firmware, calibration and routing configuration with their BSP owners, then validate the complete route.

Qualcomm publishes AudioReach as a DSP audio framework. Its Linux overview describes a kernel ALSA path and a userspace path with AudioReach components. For Android, keep the layers explicit: AOSP Stable AIDL/HIDL contract, the BSP's Android HAL and service dependencies, Qualcomm DSP/firmware/calibration inputs, kernel audio modules, and the device's route configuration. Select the Android HAL implementation and dependencies from the matching BSP. See Qualcomm's [AudioReach overview](https://www.qualcomm.com/developer/blog/2024/10/qualcomm-open-sourcing-audio-reach-end-to-end-audio-software).

Community Android projects show useful packaging patterns. The [BayLibre generic AIDL HAL](https://github.com/BayLibre/android_hardware_baylibre_audio) separates HAL implementation, module configuration, mixer-control data and product inclusion. Older Qualcomm CAF-derived projects such as [MSM8998 audio](https://github.com/LycorisOSS/hardware_qcom-caf_msm8998_audio) group HAL, DSP-facing userspace, post-processing and configuration under one platform project. Use these as examples of ownership and packaging only. Select the HAL API, service names, module format and dependencies from the target AOSP branch and matching BSP.

For helluvaOS, keep these inputs independently reviewable in the source layout:

| Input | Typical owner and location | Product integration |
| --- | --- | --- |
| Android Audio HAL and service | Matching SoC/BSP project or AOSP implementation | Add the service package and required init/VINTF declarations for the selected interface. |
| Device route and feature configuration | Device project for board-specific routes; BSP project for SoC-wide data | Install only the configuration mechanism consumed by the selected HAL (`IConfig` for AIDL or schema-valid XML for HIDL). |
| DSP firmware and calibration | Matching BSP project; use the private scoped repository when access must be restricted | Install to the exact path and partition expected by the BSP service and kernel driver. |
| Kernel drivers and modules | Kernel or audio-kernel source project | Build against the selected kernel and add the module through that branch's supported packaging flow. |
| Effects and optional audio services | Matching framework/BSP owner | Package only features and services declared by the product and supported by the hardware. |

Keep `device.mk` focused on selecting product packages and files. Put module build rules beside their source owner. Put board-specific route configuration beside the device when that project owns it. Keep private BSP files in the private project and expose only the expected package/path contract to public integration.

## Check service startup and routing

Inspect the image and running device:

1. Confirm that the product installs the intended HAL service, libraries, init definition, VINTF declaration, firmware and configuration files. Check paths and ABI against the actual service dependencies.
2. Confirm that init starts the service, SELinux assigns the expected domain, and Binder registration uses the expected interface and instance. Compare the merged device manifest with the framework compatibility matrix.
3. Capture framework state during a repeatable playback or recording attempt:

   ```sh
   adb shell dumpsys media.audio_flinger
   adb shell dumpsys media.audio_policy
   adb logcat -b all -d | grep -iE 'audio|soundtrigger|dsp|avc:'
   ```

   Check whether the stream opened, which device was selected, whether the stream started, and whether errors coincide with the failure. Use the exact service names and logs present on the target branch.
4. If no usable device appears, check HAL registration and policy configuration. If the stream opens but is silent or captures no signal, follow the selected route through DSP/codec controls, firmware, calibration and physical wiring. If a route works once but fails after stop or disconnect, inspect teardown, device-change callbacks and reopen behavior.

Treat audio dumps as captured user audio. Keep them local, restrict access and remove them after debugging. Prefer state dumps and logs when they answer the question.

## Test the supported routes

For each advertised route, test both lifecycle and signal:

| Path | Test |
| --- | --- |
| Speaker playback | Play a known signal at a safe level; confirm the selected output and physical speaker. Stop and reopen. |
| Microphone capture | Record a known sound; confirm the selected input and non-empty captured signal. Stop and reopen. |
| Headset or USB audio | Connect and disconnect the supported device; confirm detection, routing, signal and recovery after reconnect. |
| Bluetooth audio | Pair a supported profile, verify playback/capture as applicable, disconnect and reconnect. Check profile and route state. |
| Concurrent capture | Exercise combinations required by the device, including Sound Trigger and voice-call capture where supported. |

Do not mark a path working from enumeration alone. Record the route, stream parameters, physical result, lifecycle result and any condition that makes the test fail.

## Run release-matched tests

Run the target branch's Audio HAL VTS tests and applicable CTS audio tests on the maintainer's device. Use CTS Verifier for manual tests that require physical paths or external loopback equipment. The loopback latency test measures speaker/microphone, USB and analog headset paths when supported. CTS Verifier also covers data paths and stream disconnect behavior. Use the matching release's CDD criteria and test instructions.

For latency measurements, use the required loopback equipment. A normal headset does not provide the direct output-to-input loopback required by the test. Calibrate the signal level using the CTS Verifier panel before interpreting a failed measurement.

See Google's [audio framework CTS Verifier tests](https://source.android.com/docs/compatibility/cts/audio-framework), [latency compliance tests](https://source.android.com/docs/compatibility/cts/audio-latency-compliance-tests), [audio data path tests](https://source.android.com/docs/compatibility/cts/audio-data-path-tests), [CTS Verifier audio peripherals](https://source.android.com/docs/compatibility/cts/audio-peripherals) and [VTS overview](https://source.android.com/docs/core/tests/vts).

## Sources

- Google, [Audio HAL implementation](https://source.android.com/docs/core/audio/implement)
- Google, [AIDL Audio HAL](https://source.android.com/docs/core/audio/aidl-implement)
- Google, [HIDL Audio HAL](https://source.android.com/docs/core/audio/hidl-implement)
- Google, [Audio debugging](https://source.android.com/docs/core/audio/debugging)
- Google, [Configurable Audio Policy in AIDL](https://source.android.com/docs/core/audio/aidl-cap)
- Google, [Audio Managed SCO integration](https://source.android.com/docs/core/audio/sco-audio-mgmt)
- Google, [CTS Verifier audio tests](https://source.android.com/docs/compatibility/cts/audio-tests)
- Google, [Audio loopback latency measurement](https://source.android.com/docs/core/audio/latency/measure)
- Xiaomi, [Qualcomm audio-kernel project](https://github.com/MiCode/vendor_qcom_opensource_audio-kernel)
- Qualcomm, [AudioReach Linux architecture and open-source components](https://www.qualcomm.com/developer/blog/2024/10/qualcomm-open-sourcing-audio-reach-end-to-end-audio-software)
- Community examples: [BayLibre generic AIDL Audio HAL](https://github.com/BayLibre/android_hardware_baylibre_audio) and [CAF-derived MSM8998 audio project](https://github.com/LycorisOSS/hardware_qcom-caf_msm8998_audio)
