---
tags:
  - aosp/display
  - aosp/graphics
  - aosp/hal
  - aosp/testing
status: preliminary
---

# Bring Up Display

Bring up the panel path before tuning composition. Then validate buffer allocation, composition, display modes, brightness and color as distinct contracts.

## Map the pipeline and owners

The Android display path runs from app buffers through Gralloc and SurfaceFlinger to the Hardware Composer (HWC), display controller and physical panel. SurfaceFlinger is the system service that composes visible layers. HWC selects hardware composition or returns work to SurfaceFlinger for GPU composition. The allocator and mapper define how buffers are allocated, described and imported across producers and consumers.

For an internal Qualcomm mobile display, map:

1. **Panel and board:** panel model, DSI lanes and timing, regulators, reset/enable GPIOs, backlight or OLED brightness path, touch coordination and kernel device-tree node.
2. **Kernel display driver:** DSI host, display processing unit, bridge/panel driver, backlight device, DRM/KMS or branch-specific Qualcomm display interfaces, interrupts and clocks.
3. **Graphics memory:** allocator/gralloc, mapper, buffer formats, modifiers, usage flags, stride, compression and DMA-BUF sharing.
4. **Composer and GPU:** HWC/Composer service, GPU driver, fences, overlay planes, composition capabilities and protected-content path.
5. **Framework policy:** SurfaceFlinger, DisplayManager, color/display services, refresh-rate policy and product overlays.

Keep the kernel, display firmware, HWC, allocator/mapper, GPU libraries and panel configuration from a compatible BSP baseline. A screen that lights at boot can still have broken buffer import, composition, mode switching or suspend behavior.

## Select and package the Composer interface

Android 13 introduced the AIDL Composer HAL, `android.hardware.graphics.composer3`. HIDL Composer versions 2.1 through 2.4 remain relevant to existing implementations and are deprecated in AOSP. AIDL provides typed parcelable commands in place of HIDL's serialized FMQ command stream. Follow the interface and vendor implementation supported by the exact product branch. Inspect the service name, VINTF declaration, mapper/allocator modules and module dependencies together.

Google Pixel's [GS201 product](https://android.googlesource.com/device/google/gs201/+/b4cd7bf61985a8fa4d2ba16cf434df10caece9a7/device.mk) selects `android.hardware.composer.hwc3-service.pixel` and its display-color service. A Xiaomi Qualcomm example, [peridot on LineageOS 22.2](https://github.com/farmei/android_device_xiaomi_peridot/blob/lineage-22.2/device.mk), selects Qualcomm Composer3 and display-config interfaces plus boot-time display configuration. Older Qualcomm product trees select HIDL Composer, Qualcomm allocator/mapper and legacy display libraries. Treat these as examples of interface-family-specific packaging; match the target BSP and branch.

Xiaomi MiCode separates Qualcomm display kernel modules and display device-tree inputs into the [`vendor_opensource_display-drivers`](https://github.com/MiCode/vendor_opensource_display-drivers) and [`vendor_qcom_proprietary_display-devicetree`](https://github.com/MiCode/vendor_qcom_proprietary_display-devicetree) projects. Both have a branch for each device and associate it with a BSP family. This is a useful source-owner map: keep display driver/module build inputs with the kernel project, panel and display DTS with the matching board/BSP tree, and Android Composer/mapper modules with their userspace provider. Add only the projects consumed by the selected product manifest and use the exact panel/SKU configuration.

Keep the Adreno GPU kernel driver separate from the display controller and Composer. Qualcomm's KGSL driver handles Adreno command submission, memory and power management; a Qualcomm Linux KGSL repository documents the same role for that Linux build. The Android product still needs the matching BSP kernel module and userspace driver libraries. Use the kernel and module project selected by the Android BSP; a Linux/Yocto KGSL build recipe does not define Android packaging or module compatibility. See the Qualcomm [KGSL project](https://github.com/qualcomm-linux/kgsl) and the [AOSP Qualcomm KGSL Kconfig](https://android.googlesource.com/kernel/msm-modules/graphics/+/refs/heads/android-msm-eos-5.15-android14-wear/Kconfig).

For AIDL Composer implementations, AOSP names `VtsHalGraphicsComposer3_TargetTest` as the target VTS. Run the matching VTS suite for the interface the product declares. See Google's [AIDL Composer HAL](https://source.android.com/docs/core/graphics/aidl-hwc) and [Composer implementation](https://source.android.com/docs/core/graphics/implement-hwc).

## Bring up in dependency order

1. **Panel on and stable:** verify the correct panel driver binds and the display controller completes initialization. Check bootloader handoff, kernel logs, panel timing and reset/power sequence. Confirm the backlight responds to the framework brightness control.
2. **Render a basic client buffer:** confirm Android shows a stable image and touch coordinates align with the visible panel orientation. Compare display dimensions and density with the physical product.
3. **Validate buffer exchange:** confirm formats and usage flags match between producer, mapper, allocator and composer. Check fences and buffer lifetime during repeated app launches and video playback.
4. **Validate HWC composition:** inspect layer composition types and GPU fallback. Exercise translucent UI, wallpaper, video, split screen and protected video when supported. Check that fences signal and frames reach presentation.
5. **Validate modes:** test every advertised resolution, refresh rate, color mode and seamless transition. Check settings policy, app frame-rate requests, battery saver, idle mode, screen off/on and resume.
6. **Validate brightness and color:** test minimum-to-maximum brightness, automatic brightness if present, doze/AOD if supported, color modes and calibration under repeatable conditions. Advertise wide-gamut or HDR capability only when the full panel, calibration, composer and buffer pipeline support it.

Display mode selection is shared between DisplayManager policy and SurfaceFlinger. The HWC reports supported configurations; framework policy selects an allowed range and SurfaceFlinger chooses a config for active layers. Keep panel modes, HWC configurations and overlay defaults consistent. Do not force a system property to advertise a mode the panel or display pipeline cannot sustain.

For AIDL Composer3, inspect `DisplayConfiguration.configGroup` as well as each config's resolution and `vsyncPeriod`. Configurations in the same group are similar in all attributes except the vsync period, so the HWC can change refresh rate without changing the rest of the mode. Use `setActiveConfigWithConstraints` to apply `desiredTimeNanos` and the `seamlessRequired` constraint. If a required seamless change cannot occur, return `SEAMLESS_NOT_POSSIBLE` and use `onSeamlessPossible` when the HWC can later perform it. Do not put modes with different resolution, timing-dependent panel state or other non-refresh attributes into one group. See AOSP's [Composer3 `DisplayConfiguration`](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/graphics/composer/aidl/android/hardware/graphics/composer3/DisplayConfiguration.aidl), [Composer3 client methods](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/graphics/composer/aidl/android/hardware/graphics/composer3/IComposerClient.aidl) and Google's [multiple refresh rate guidance](https://source.android.com/docs/core/graphics/multiple-refresh-rate).

Test both sides of the mode contract: request a seamless transition inside a valid config group, then request a non-seamless transition across groups. Check when the new vsync period takes effect, whether a refresh is required, `onVsyncPeriodTimingChanged`/`onRefresh` timing, present fences, and whether queued frames miss the transition. Run the branch's `VtsHalGraphicsComposer3_TargetTest` for the interface contract; compare the physical panel result and FrameTimeline on each advertised mode because VTS does not prove the board's panel timing or visual behavior.

Assign each display value to its owning layer before changing it. The kernel panel node and driver own panel power sequencing, DSI mode/timing, link parameters and supported panel-side refresh transitions. The allocator/mapper and Composer own buffer formats, plane allocation, composition and hardware mode switching. Product or vendor display configuration owns framework-visible density, brightness mapping and policy inputs. Keep the advertised Composer configurations, panel timings, display configuration XML and framework policy in agreement. Xiaomi Qualcomm device trees often keep panel DTS fragments separate from product configuration; public bring-up trees also show that a working screen can still have incorrect density mapping or HDR/brightness behavior. Treat such repositories as evidence of common split ownership, not as a source of values for another panel.

For each advertised mode, record the expected resolution, refresh period, panel timing and brightness range in the bring-up checklist. Verify cold boot, screen off/on, doze, brightness sweep, rotation, video playback, sustained animation and mode switching. Capture `dumpsys display`, `dumpsys SurfaceFlinger`, Composer logs and a Perfetto FrameTimeline trace for failures. Compare the reported mode and cadence with the panel driver's active state and visible output. Do not fix a panel timing defect by changing framework refresh policy, or hide a Composer failure with an overlay.

For Composer3, validate display-idle behavior as well as active refresh rates. If the HWC advertises `DISPLAY_IDLE_TIMER`, verify the idle transition and the `onVsyncIdle` notification when the vsync cadence changes. Check the return to active cadence on new content and test the full panel-to-Composer transition on hardware. See the AOSP [Composer3 capability and idle-timer contract](https://source.android.com/docs/core/graphics/aidl-hwc).

## Inspect runtime state and isolate failures

Capture state while reproducing one display operation:

```sh
adb shell dumpsys SurfaceFlinger
adb shell dumpsys display
adb logcat -b all -d | grep -iE 'surfaceflinger|composer|display|drm|dpu|panel|avc:'
```

Use `dumpsys SurfaceFlinger` to inspect layers and composition state. For display identity on a multi-display implementation, AOSP documents `adb shell dumpsys SurfaceFlinger --display-id`. Use the branch's HWC and kernel logs for mode, fence and panel failures.

| Symptom | First owners to inspect |
| --- | --- |
| Backlight on with blank or corrupt image | Panel reset/timing, DSI link, display controller, kernel mode and boot handoff. |
| Image appears, then freezes or flickers | Buffer import, format/modifier mismatch, fence handling, HWC validation and present path. |
| App works but video fails | YUV layout, overlay plane, protected path, color conversion and decoder-to-composer buffer usage. |
| Resolution or refresh option is missing | HWC-reported configurations, panel mode table and DisplayManager policy/overlay. |
| Mode switch blanks or resets the device | Seamless-switch support, mode timing, client framebuffer handling and HWC callbacks. |
| Brightness is stuck or has coarse steps | Backlight node/driver, brightness mapping, service permission and panel-specific control path. |
| Idle or AOD power is high | Refresh idle policy, display low-power mode, panel self-refresh and wake/refresh activity. |

For a frame that reaches SurfaceFlinger but misses presentation, follow [[Profile GPU and Frame Drops]]. For an increase in display or GPU energy, compare brightness, refresh transitions, GPU work and power rails using [[Measure and Trace Battery Drain]]. Keep thermal conditions stable because display and GPU throttling can change frame results.

## Run compatibility and hardware validation

Run the branch-matched Graphics Composer VTS and applicable graphics/display CTS tests. Test the physical panel for boot, touch alignment, brightness, supported modes, sleep/wake and sustained composition. For external displays, test hotplug and identification only when the product supports them; use [[Bring Up USB and Type-C#Validate DisplayPort Alt Mode when the product supports wired video]] for a USB-C DP path. For HDR, protected video and wide-gamut behavior, verify each advertised path with content and tooling that exercise the complete pipeline.

Use the release CDD and test packages for the product's declared capabilities. After boot, test buffer formats, video overlays, mode transitions and display power behavior through the supported clients. See AOSP [Graphics](https://source.android.com/docs/core/graphics), [multiple refresh rates](https://source.android.com/docs/core/graphics/multiple-refresh-rate) and [color management](https://source.android.com/docs/core/display/color-mgmt).

## Sources

- Google, [Graphics architecture](https://source.android.com/docs/core/graphics)
- Google, [AIDL Hardware Composer HAL](https://source.android.com/docs/core/graphics/aidl-hwc)
- Google, [Composer implementation and composition flow](https://source.android.com/docs/core/graphics/implement-hwc)
- Google, [Multiple refresh rates](https://source.android.com/docs/core/graphics/multiple-refresh-rate)
- AOSP, [Composer3 display configuration](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/graphics/composer/aidl/android/hardware/graphics/composer3/DisplayConfiguration.aidl), [client configuration methods](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/graphics/composer/aidl/android/hardware/graphics/composer3/IComposerClient.aidl), and [Composer3 VTS](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/graphics/composer/aidl/vts/VtsHalGraphicsComposer3_TargetTest.cpp)
- AOSP, [Composer3 callbacks](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/graphics/composer/aidl/android/hardware/graphics/composer3/IComposerCallback.aidl) and [multiple refresh rate guidance](https://source.android.com/docs/core/graphics/multiple-refresh-rate)
- Community practice examples: [Xiaomi Qualcomm panel DTS fragments](https://github.com/SakuraSource/devicetree_xiaomi/blob/main/xiaomi-sde-display.dtsi) and [public Xiaomi display bring-up notes](https://github.com/rep1ace/lineage-docs/blob/main/subsystems/display.md). Use these to study ownership boundaries and failure modes; do not copy panel values or branch-specific fixes.
- Google, [Display color management](https://source.android.com/docs/core/display/color-mgmt)
- Google Pixel, [GS201 product configuration](https://android.googlesource.com/device/google/gs201/+/b4cd7bf61985a8fa4d2ba16cf434df10caece9a7/device.mk)
- Community example, [Xiaomi peridot display product configuration](https://github.com/farmei/android_device_xiaomi_peridot/blob/lineage-22.2/device.mk)
- Xiaomi MiCode, [Qualcomm display kernel drivers](https://github.com/MiCode/vendor_opensource_display-drivers) and [display device tree](https://github.com/MiCode/vendor_qcom_proprietary_display-devicetree)
- Qualcomm, [KGSL driver project](https://github.com/qualcomm-linux/kgsl)
