---
tags:
  - aosp/hardware
  - aosp/testing
---

# Hardware Bring-up Matrix

Pick the rows that apply to your SKU and its declared features. Identify the owner of each driver, firmware component and configuration, then follow the interface used by the framework. Define a successful operation and a related failure or recovery case. Use the release's CDD and test plans for compatibility checks.

| Subsystem | Distinguish these layers | Check on the matching device |
| --- | --- | --- |
| [Graphics and display](https://source.android.com/docs/core/graphics) | Panel and kernel display path → allocator/mapper and Composer HAL → SurfaceFlinger and mode policy. | Verify rendering, buffer paths, brightness, sleep/wake and supported mode transitions. Follow [[Bring Up Display]]. |
| [Input](https://source.android.com/docs/core/interaction/input) | Kernel event device → `.idc`/`.kl` mapping → InputReader and InputDispatcher. | Check touchscreen coordinates, rotation, key mapping and stylus behavior where supported. Follow [[Bring Up Input and Touch]]. |
| [Audio](https://source.android.com/docs/core/audio) | Driver/DSP and calibration → HAL stream → interface-specific policy routing. | Test physical playback and capture, then stop/reopen and disconnect/reconnect each supported route. Follow [[Bring Up the Audio HAL]]. |
| [Camera](https://source.android.com/docs/core/camera) | Sensor and tuning → HAL and static metadata → app-visible capture. | Enumerate declared cameras, configure and capture supported streams, close and reopen. Follow [[Bring Up the Camera HAL]] for provider, metadata and CTS/VTS/ITS checks. |
| [Wi-Fi](https://source.android.com/docs/core/connect/wifi-overview) | WLAN driver and firmware → Wi-Fi HAL, supplicant/hostapd and framework → traffic. | Scan, associate, transfer traffic and recover after suspend. Test hotspot and concurrency when advertised. Follow [[Bring Up Wi-Fi]]. |
| Bluetooth | Controller transport and firmware → HAL and host stack → declared profile. | Test discovery, pairing and each supported profile with a real accessory; repeat after toggle, reboot and suspend/resume. Follow [[Bring Up Bluetooth]]. |
| NFC and secure element | NFC controller/NCI → NFC HAL and framework; eSE/UICC secure-element path → OMAPI and off-host routing. | Test tag discovery, advertised HCE modes, supported secure-element readers and access rules on real equipment. Follow [[Bring Up NFC and Secure Element]]. |
| UWB and ranging | UWB controller and antenna/calibration → vendor driver and stable AIDL HAL → AOSP UWB Mainline UCI stack. | Check feature declaration, HAL initialization, peer ranging, session stop/restart and suspend recovery. Run UWB CTS and `VtsHalUwbTargetTest` when the HAL is present. Follow [[Bring Up UWB and Ranging]]. |
| Cellular | Modem transport and firmware → Radio HAL/RIL → telephony and IMS. | With an authorized test SIM, check SIM, registration, data, SMS and supported call paths separately. Follow [[Bring Up Cellular and GNSS]]. |
| GNSS | Receiver, antenna and firmware → GNSS HAL → location framework. | Compare repeated fixes under matched sky and assistance conditions. Test raw measurements when supported. Follow [[Bring Up Cellular and GNSS]]. |
| Sensors | Driver and calibration → sensor HAL/sub-HAL → framework events. | Check inventory, axes, values, rate, batching, wake and suspend behavior for declared sensors. Follow [[Bring Up Sensors]]. |
| Context Hub and CHRE | Low-power processor and CHRE firmware/runtime → Context Hub HAL → Android ContextHubService and trusted clients. | Check hub discovery, nanoapp list/load/message/restart, then measure AP wakeups and processor residency for supported offload work. Follow [[Bring Up Context Hub and CHRE]]. |
| Biometrics | Sensor and kernel path → secure environment → biometric HAL → framework authentication and enrollment. | Test enrollment, match/reject, lockout, cancellation, user lifecycle and auth-bound key use for each declared modality. Follow [[Bring Up Biometrics]]. |
| Hardware-backed keys and credential authentication | KeyMint/Keymaster → TEE or StrongBox; Gatekeeper/Weaver and biometric authenticators → `keystore2` auth-token path. | Test key operations, reported security level, credential throttling, auth-bound keys and user-data unlock across reboot. Follow [[Bring Up KeyMint and Secure Authentication]]. |
| Storage encryption | `userdata` filesystem and fscrypt → `vold` key lifecycle → KeyMint/TEE; metadata partition and `dm-default-key` when the device uses metadata encryption. | Check clean format, Direct Boot DE/CE behavior, credential change, OTA data retention and recovery separately. Follow [[Bring Up File-Based Encryption]]. |
| UFS/eMMC storage | Bootloader storage path → kernel host controller/PHY and optional inline crypto → block devices → first-stage modules, boot-device path and ramdisk fstab. | Check normal and recovery module sets, logical-unit discovery, first-stage mounts, repeated I/O, suspend/resume and storage errors. Follow [[Bring Up UFS and eMMC]]. |
| Vibration and haptics | Actuator/driver → Vibrator HAL → framework effects and policy. | Check claimed effect capabilities, duration, cancellation, multiple actuators and physical response. Follow [[Bring Up Vibration and Haptics]]. |
| Lights and LEDs | LED/backlight driver → Lights HAL → framework light IDs and policy. Camera torch uses the Camera HAL. | Test each reported light ID and its visible state, stop/reset behavior and suspend recovery. Follow [[Bring Up Lights and LEDs]]. |
| USB and charging | Controller/PHY → Type-C port and role control → USB Gadget HAL and functions → framework; battery reporting uses Health HAL and charging control uses its own power path. | Verify host/device modes and role recovery using [[Bring Up USB and Type-C]]. Compare battery fields with driver data using [[Bring Up Health HAL and Battery Reporting]]. Check charging current and thermal behavior using [[Trace Thermal Throttling and Charging]]. |
| Suspend and resume | Device wake sources → kernel suspend → service and peripheral recovery. | Repeat screen-off and wake. Check suspend residency where exposed and retest the affected peripheral after resume. See [[Measure and Trace Battery Drain]]. |
| Power HAL and performance policy | Framework modes/boosts/ADPF → Power HAL → SoC controls → thermal limits. | Trace one workload request to its control response, then measure latency, energy and sustained thermal behavior. Follow [[Bring Up Power HAL and Performance Hints]]. |
| [Thermal](https://source.android.com/docs/core/power/thermal-mitigation) | Sensor data → Thermal HAL → framework severity and mitigation. | Check that the sensors report data. Compare their readings with the supported baseline. Use the approved procedure to test severity or mitigation transitions. Keep thermal protections enabled during tests. |
| Storage and updates | First-stage mounts and encryption state → framework data availability → supported update and recovery transitions. | Test a clean boot and retained-data upgrade separately. For OTA paths, follow [[Build and Validate OTA Updates]]. |
| 16 KB page size | Kernel page configuration → aligned native ELF files → runtime mappings and services. | For products that support 16 KB, verify `getconf PAGE_SIZE` on the target, run `atest elf_alignment_test`, and exercise affected native and hardware paths. Follow [[Support 16 KB Page Size]]. |

## Map CDD requirements to evidence

Use the CDD for the target Android release as the product requirement set. For each applicable requirement, identify the declared device capability, the automated test that covers it, and the physical operation that proves the hardware path. The CDD states that no test suite is comprehensive; CTS cannot verify physical facts such as whether graphics actually appear on the screen. A green CTS result therefore does not replace the operation check for the target SKU. See Google's [Android compatibility overview](https://source.android.com/docs/compatibility/overview) and [CDD](https://source.android.com/docs/compatibility/cdd).

Use this table during bring-up and release review:

| Release CDD clause | Declared capability or behavior | Automated CTS/VTS/Verifier coverage | Physical operation on the target SKU | Result |
| --- | --- | --- | --- | --- |
| `<section / requirement ID>` | `<feature or behavior the product exposes>` | `<release-matched module/test, or none>` | `<user-visible action and expected result>` | `passed / failed / not run / not applicable` |

Do not write “covered by CTS” without naming the test module and checking its scope. If the test does not exercise the physical condition, add a manual operation with concrete setup and pass criteria. If the CDD is silent or ambiguous, check the release's AOSP implementation and the referenced API specification; the CDD does not define every implementation detail. Keep inapplicable requirements tied to a concrete device fact, and mark unavailable checks **not run** with the missing device, accessory, service, or test package named.

## Test sequence

1. Select CDD requirements for the platform release and the features the product declares.
2. After a change, run the focused build and test modules for the affected interfaces. CTS covers Android API behavior; VTS covers HAL and kernel behavior. See [CTS](https://source.android.com/docs/compatibility/cts) and [VTS](https://source.android.com/docs/core/tests/vts).
3. On the matching device, repeat the defined operation and recovery case. Use these local checks throughout bring-up. CTS Verifier supplements CTS with manual checks such as touchscreen, audio, camera and sensors; run it with the matching release package after the device passes CTS, and follow its equipment and setup requirements.
4. For a release candidate, run the applicable release suite coverage and supported install/update paths. Report the product, build tested, result, and any check that could not run. See Google's [CTS Verifier requirements](https://source.android.com/docs/compatibility/cts/verifier).

Keep comparison conditions stable when isolating a regression. Change one major baseline at a time where practical, repeat the same workload on the known-good and candidate build, and name any condition that changed. Read the release CDD, run applicable CTS, CTS Verifier and VTS coverage, then exercise device-specific behavior on the target SKU. See [Android compatibility](https://source.android.com/docs/compatibility/overview) and [[Verify and Release]].

For performance or power claims, repeat the scenario and report distributions or repeated runs, not a single best sample. Keep thermal state and charging state controlled. See [[Trace CPU and Scheduling]], [[Profile GPU and Frame Drops]], [[Measure and Trace Battery Drain]] and [[Trace Thermal Throttling and Charging]].

If a service fails before the client connects, see [[Integrate Vendor Components]]. If the device fails before userspace starts, see [[Boot and Kernel Contract]].

## Find the first failing boundary

Follow the request from product selection to physical response. Stop at the first missing or failing step and assign that step to its owner.

| Boundary | Check | Next owner when it fails |
| --- | --- | --- |
| Product selection | The intended product includes the module and its files in the correct partition. Inspect target-files or the image. | Product makefile, Soong module or manifest owner. |
| Startup | The executable exists, init selects the expected service, and the process remains running. | Module packaging, init configuration, dependency or SELinux owner. |
| Interface declaration | The effective VINTF manifest and compatibility matrix describe the supported interface, version and instance. | Service/VINTF owner. Check merged SKU inputs. |
| Runtime registration | AIDL appears in Binder service-manager queries; HIDL appears in `lshal` on branches that provide it. | Service registration, instance naming, process or policy owner. |
| Client request | The framework client sends the expected request and receives the expected callback or result. | Framework/HAL contract, vendor service, configuration or firmware owner. |
| Hardware response | The requested action occurs on the physical device and recovery behavior works. | Driver, firmware, calibration, board wiring or subsystem policy owner. |

A VINTF declaration describes the provider contract; the registered service and client operation show the runtime path. AOSP's [`lshal` and `assemble_vintf` guidance](https://source.android.com/docs/core/architecture/vintf/resources) describes the tools and their outputs. Use generated manifests as a starting point, then compare them with packaged providers and the effective product configuration. See [[Triage First Boot Failures]] and [[Integrate Vendor Components]].
