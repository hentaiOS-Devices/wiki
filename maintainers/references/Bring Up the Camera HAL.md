---
tags:
  - aosp/camera
  - aosp/hal
  - aosp/testing
status: preliminary
---

# Bring Up the Camera HAL

Follow the camera from the sensor to the Camera2 client. Treat enumeration, stream setup, image output and metadata as separate checks.

## Select the HAL interface

Read the selected Android branch's camera interface and the vendor provider that the product packages. Android 13 and later support AIDL camera HALs. The framework continues to support HIDL camera HALs, but camera features introduced in Android 13 and later are available through AIDL. For those features, migrate the provider process and its service integration to the matching AIDL interface. For a legacy provider, keep its HIDL version and framework compatibility requirements aligned.

The AIDL interface definitions are under:

- `hardware/interfaces/camera/provider/aidl/`
- `hardware/interfaces/camera/device/aidl/`
- `hardware/interfaces/camera/metadata/aidl/`
- `hardware/interfaces/camera/common/aidl/`

Use the exact source branch for interface versions, service names, instance names, backends and VINTF declarations. See Google's [Camera HAL](https://source.android.com/docs/core/camera/camera3) and [[Integrate Vendor Components]].

## Trace the hardware path

Map each camera to the components that produce its frames:

1. **Sensor and board:** sensor driver, power/reset sequence, clocks, regulators, GPIOs, CSI lane mapping and kernel device-tree nodes.
2. **ISP and transport:** camera interface, ISP and image-processing drivers, firmware, DMA buffers, module dependencies and memory reservations.
3. **Vendor camera stack:** provider and device HAL, sensor-specific tuning, calibration, metadata tables and any vendor service dependencies.
4. **Android service boundary:** provider process, init service, VINTF instance, SELinux domain and the CameraService connection.
5. **Camera2 client:** enumerate, open, configure output streams, submit requests, receive result metadata and buffers, then close.

Keep the kernel, firmware, tuning and vendor HAL inputs from a compatible device baseline. If a source or binary changes, verify the provider's interface, linked libraries, expected kernel nodes and firmware path. Use [[Kernel Device Tree Source]], [[Integrate Vendor Components]] and [[Starter Vendor Tree]] for the owning layers.

### Qualcomm camera path

Qualcomm's [QIM SDK architecture guide](https://docs.qualcomm.com/doc/80-50450-50/80-50450-50_REV_AC_Qualcomm_Intelligent_Multimedia_SDK__QIM_SDK__Reference.pdf) describes its RB5 Camera HAL3 path through CamX to the sensor and ISP drivers. Use this as a Qualcomm reference-board architecture example. The handset BSP defines the actual backend and module layout.

For a Qualcomm BSP, trace the packaged provider through its camera backend, sensor-specific modules, firmware, EEPROM/calibration readers, actuator/flash support and tuning files. Check the exact file paths and consumers from the target BSP and provider logs. A provider can register while sensor discovery, stream setup or image processing still fails because a required driver, firmware, calibration or tuning input is absent or mismatched. Compare each layer with the same working stock baseline and test capture after every change.

Xiaomi MiCode publishes Qualcomm camera devicetree and camera-kernel inputs as separate projects. Its [camera devicetree index](https://github.com/MiCode/vendor_qcom_proprietary_camera-devicetree) lists a branch for each device with its Android release and baseline; MiCode also publishes a separate [Qualcomm camera-kernel project](https://github.com/MiCode/vendor_qcom_opensource_camera-kernel). Treat these as kernel/build inputs, not as the Android camera provider or its tuning package. For a helluvaOS port, put each source project in the kernel build manifest that consumes it, keep the Android provider and matching proprietary camera data in the private BSP project, and verify that the kernel build uses the selected DTS inputs. A published branch describes one Android release; it does not establish compatibility with a newer Android, kernel or camera-provider baseline.

## Check provider startup and camera enumeration

Start with the final image and running service:

1. Check the provider module's installed path, ABI, dependencies, init file and VINTF fragment. Check the effective merged device manifest and the matching framework compatibility matrix.
2. Check the service process, init state, SELinux domain and Binder registration. For HIDL providers, inspect `lshal`; for AIDL, check Binder service registration and the provider instance name.
3. Inspect CameraService and camera enumeration:

   ```sh
   adb shell dumpsys media.camera
   ```

   Compare the reported camera IDs and provider status with the expected physical and logical cameras. Check provider logs and tombstones for load, registration or initialization failures.
4. If a camera is missing, inspect provider registration, VINTF, init and SELinux before changing camera metadata. If it enumerates but cannot open, check provider/device-session logs and the sensor, ISP, firmware and kernel-node path.

## Validate metadata and streams

For each camera, compare the published metadata with the hardware and supported pipeline. Check at least:

| Metadata or behavior | Check |
| --- | --- |
| Identity | Camera ID, logical/physical camera relationship, lens facing and sensor orientation match the board. |
| Capability | Hardware level, supported capabilities, request/result keys and flash presence match implemented behavior. |
| Geometry | Active array, pixel array, crop regions, lens information and output dimensions match the sensor and orientation. |
| Stream map | Advertised format/size/duration combinations can be configured and sustained by the ISP and memory path. |
| Controls | Exposure, focus, white balance, flash, zoom and stabilization behave only when advertised. Check AE/AF/AWB state transitions in capture results. |
| Lifecycle | Open, configure, capture, reconfigure, close and reopen work. Repeat with preview, still capture and video recording. |

Start with one supported preview stream and one still-capture path. Add high-resolution, RAW, reprocessing, high-speed, concurrent-camera and extension paths only when the device advertises them. Do not declare a capability to make a test or app select a path the hardware does not implement.

Keep `android.scaler.availableStreamConfigurations` as the set of stream configurations the camera can actually process. If the HAL also provides `android.scaler.availableRecommendedStreamConfigurations`, make each recommendation a supported member of that set and associate it with a valid public use case. Treat recommendations as client guidance; keep every advertised configuration CTS-valid and supported by the hardware. When a supported stream combination fails, check the sensor mode, ISP path, memory bandwidth, buffer format and HAL session setup before changing the advertised metadata. See AOSP's [stream configuration guidance](https://source.android.com/docs/core/camera/stream-config).

On failure, separate the stage: provider discovery, device open, stream configuration, request submission, shutter/result callback, buffer delivery, or close. After `configureStreams`, verify sensor exposure, ISP completion and client buffer delivery.

### Trace a capture with Perfetto

Use a short Perfetto trace when logs do not show where a request stalls or where latency accumulates. AOSP CameraService uses the `camera` ATrace category. Check category support on the target, then trace the same repeatable open/configure/capture/close sequence while recording scheduling events:

```sh
adb shell atrace --list_categories | grep -w camera
```

Add these entries to the `linux.ftrace` source in the Perfetto config:

```textproto
atrace_categories: "camera"
ftrace_events: "sched/sched_switch"
ftrace_events: "sched/sched_waking"
```

In the trace, compare CameraService request and result slices with the provider process and relevant threads. Check whether time accumulates before stream configuration, while the provider runs, in scheduler wait, or between result and buffer delivery. Add `gfx` or the platform's available camera-driver tracepoints only when the capture path requires them; check available events first. Framework ATrace can show CameraService activity, but a gap in the trace does not prove that CamX, CHI, firmware or an ISP stage was idle. Those stages need vendor instrumentation or subsystem logs from the matching BSP. Use [[Trace CPU and Scheduling]] for the complete Perfetto capture workflow and [[Profile GPU and Frame Drops]] for display-side frame presentation.

## Run camera validation

Use the CTS, VTS and Camera ITS packages for the target Android release:

| Check | What it covers |
| --- | --- |
| Camera2 CTS | Framework API, permission, camera behavior and supported stream combinations. |
| Camera-provider VTS | Provider interface and HAL contract. For an AIDL provider, run `atest VtsAidlHalCameraProvider_TargetTest` when the selected branch provides that module. Check the branch's VTS module definition for supported provider interfaces and test options. |
| Camera ITS | Functional checks of captured images for capabilities advertised to third-party apps. Run required scenes for each applicable camera and capability. |
| CTS Verifier camera tests | Manual camera checks, including the Camera ITS activity and required physical scenes or rigs. |

For a first local pass, run a single relevant ITS scene and test to isolate setup or image failures. Then run the required release suite. CTS Verifier must acquire the camera during ITS; close other camera apps first. Android 17 separates the `sensor_fusion` and `feature_combination` tests into a second Camera ITS activity. Check the matching release's [Camera ITS instructions](https://source.android.com/docs/compatibility/cts/camera-its) and [test list](https://source.android.com/docs/compatibility/cts/camera-its-tests).

Use the same DUT, build, camera ID, scene, illumination and chart alignment for a before/after comparison. Report capability-specific passes, failures and skips; a skipped test means the capability was not advertised or the test did not apply. See [[Maintainer Builds and Release Checks]] and [[Verify and Release]].

## Public tree pattern

Google's Pixel 8 family product includes a dedicated [`camera/camera.mk`](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/camera/camera.mk) from [`device-husky.mk`](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/device-husky.mk). This keeps camera-specific product inputs behind a subsystem include instead of adding them to unrelated board or product files. Use the pattern when the camera stack has a distinct package/config owner; keep sensor, tuning and calibration inputs aligned with the device BSP.

## Sources

- Google, [Camera HAL architecture and AIDL interface](https://source.android.com/docs/core/camera/camera3)
- Google, [Camera HAL tests](https://source.android.com/docs/compatibility/cts/camera-hal)
- AOSP, [AIDL camera-provider VTS module](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/camera/provider/aidl/vts/Android.bp)
- Qualcomm, [QIM SDK camera and multimedia architecture](https://docs.qualcomm.com/doc/80-50450-50/80-50450-50_REV_AC_Qualcomm_Intelligent_Multimedia_SDK__QIM_SDK__Reference.pdf)
- Xiaomi MiCode, [Qualcomm camera devicetree branch index](https://github.com/MiCode/vendor_qcom_proprietary_camera-devicetree) and [camera-kernel project](https://github.com/MiCode/vendor_qcom_opensource_camera-kernel)
- Google, [Camera ITS overview](https://source.android.com/docs/compatibility/cts/camera-its)
- Google, [Camera ITS test descriptions](https://source.android.com/docs/compatibility/cts/camera-its-tests)
- Google, [Recommended and supported camera stream configurations](https://source.android.com/docs/core/camera/stream-config)
- Google, [Camera HAL request and result sequence](https://source.android.com/docs/core/camera/camera3_requests_hal)
- AOSP, [CameraService ATrace instrumentation](https://android.googlesource.com/platform/frameworks/av/+/refs/heads/android17-release/services/camera/libcameraservice/CameraService.cpp)
- Perfetto, [ATrace event categories](https://perfetto.dev/docs/data-sources/atrace) and [trace configuration](https://perfetto.dev/docs/reference/trace-config-proto)
- Pixel, [shusky camera product fragment](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/camera/camera.mk) and [product include](https://android.googlesource.com/device/google/shusky/+/refs/tags/android-platform-15.0.0_r22/device-husky.mk)
