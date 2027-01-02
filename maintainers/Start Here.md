---
aliases:
  - AOSP build and device-tree wiki
  - helluvaOS build wiki
headline: Look after a device
description: Build helluvaOS and bring it to new devices.
tags:
  - aosp
  - index
---

# helluvaOS build and device-tree wiki

This wiki follows Google's AOSP workflow for building helluvaOS and bringing up its devices. Each note answers one question. Read only the note for your current decision.

> [!important] Rules for each device
> Never tell a user to lock the bootloader again. Keep release keys outside the source tree, and never put them in a repository, a log or a message. A coding agent asks its maintainer before each unlock, flash, reboot, wipe, push and release, does not touch the release keys, and follows [[Maintainer Requirements#Coding agents]].

New maintainer? Start with [[Apply]], then [[First Maintainer Run]]. It takes you from build inputs through the first device checks.

## Work on helluvaOS

| If you need to… | Start with |
| --- | --- |
| Know what we ask of a maintainer and of each build | [[Maintainer Requirements]] |
| Tell us which device you have and get access | [[Apply]] |
| Get the manifest and sync the source | [[Get the Source]] |
| Set up a checkout and run your first build | [[First Maintainer Run]] |
| Connect your device to helluvaOS | [[Add a Device]] |
| Build for yourself, or for everyone else | [[Build helluvaOS]] |
| Find the problems before a build goes on a device | [[Check a Build]] |
| Make your own keys, sign a build and package it | [[Sign and Release]] |

## helluvaOS products

| If you need to… | Start with |
| --- | --- |
| Choose between tablet, phone and foldable | [[Product Files]] |
| Change what goes into the image | [[Product Variables]] |
| Add mobile data or calls to a tablet | [[Tablets with a Modem]] |
| Describe the hinge, the states and the displays | [[Foldables]] |
| Use a GPS receiver on a device without a GNSS chip | [[External GNSS Receivers]] |
| Give your own pen or keyboard a page in Settings | [[Pen and Keyboard Settings]] |

## Design the device

| If you need to… | Start with |
| --- | --- |
| Add a physical product or decide which tree owns a change | [[Design a Device Tree]] |
| Copy a one-board starter layout and Make templates | [[Starter Device Tree]] |
| Copy starter vendor packaging | [[Starter Vendor Tree]] |
| Copy kernel input templates | [[Starter Kernel Integration]] |
| See how Google structures Pixel device trees and which patterns to adopt for helluvaOS | [[Google Device Tree Patterns]] |
| Choose the product configuration mechanism or diagnose service startup | [[Product Configuration and Init]] |
| Add vendor binaries, integrate a HAL, or fix SELinux | [[Integrate Vendor Components]] |
| Plan the device, kernel and vendor projects of a manifest | [[Plan the First Manifest]] |

## Build and boot

| If you need to… | Start with |
| --- | --- |
| Choose the build scope or diagnose a build | [[Build AOSP]] |
| Find the output and inspect target-files before testing a device | [[Inspect Build Outputs]] |
| Check boot images, ramdisks, first-stage mounts, or GKI modules | [[Boot and Kernel Contract]] |
| Find the first failing stage in a boot attempt | [[Triage First Boot Failures]] |

## Work on the kernel

| If you need to… | Start with |
| --- | --- |
| Plan a kernel-version migration, such as 5.15 to 6.18 | [[Upgrade the Kernel Version]] |
| Change Linux DTS, DTB, DTBO or binding schemas | [[Kernel Device Tree Source]] |
| Configure and validate 16 KB page-size support | [[Support 16 KB Page Size]] |

## Bring up hardware

| If you need to… | Start with |
| --- | --- |
| Pick feature checks for a physical SKU | [[Hardware Bring-up Matrix]] |
| Bring up panel, Composer HAL, buffer path, display modes and brightness | [[Bring Up Display]] |
| Bring up touchscreen, key mapping, input configuration and stylus | [[Bring Up Input and Touch]] |
| Bring up audio service, routes, DSP paths and physical playback/capture | [[Bring Up the Audio HAL]] |
| Bring up the camera provider, validate metadata and test capture streams | [[Bring Up the Camera HAL]] |
| Bring up WLAN driver, firmware, HAL services, station and hotspot paths | [[Bring Up Wi-Fi]] |
| Bring up Bluetooth controller, firmware, profiles, audio and recovery | [[Bring Up Bluetooth]] |
| Bring up modem, SIM, registration, IMS calls and GNSS | [[Bring Up Cellular and GNSS]] |
| Bring up USB gadget functions, Type-C roles and host/device paths | [[Bring Up USB and Type-C]] |
| Bring up UFS/eMMC controller and early storage mounts | [[Bring Up UFS and eMMC]] |
| Bring up userdata, FBE, metadata encryption and Direct Boot storage | [[Bring Up File-Based Encryption]] |
| Bring up KeyMint, Gatekeeper, Weaver and hardware-backed authentication | [[Bring Up KeyMint and Secure Authentication]] |
| Bring up fingerprint or another supported biometric HAL and enrollment flow | [[Bring Up Biometrics]] |
| Bring up sensors, HAL metadata, calibration, batching and wake behavior | [[Bring Up Sensors]] |
| Bring up a low-power Context Hub and CHRE nanoapps | [[Bring Up Context Hub and CHRE]] |
| Trace Android battery reports through the Health HAL and recovery/charger services | [[Bring Up Health HAL and Battery Reporting]] |
| Integrate and tune Android power modes, boosts and ADPF sessions | [[Bring Up Power HAL and Performance Hints]] |
| Bring up vibrator hardware, framework effects and haptic timing | [[Bring Up Vibration and Haptics]] |
| Bring up logical lights and LEDs, or distinguish them from camera torch | [[Bring Up Lights and LEDs]] |
| Bring up NFC reader, HCE, off-host routing and secure-element services | [[Bring Up NFC and Secure Element]] |
| Integrate UWB hardware and ranging | [[Bring Up UWB and Ranging]] |

## Measure and trace

| If you need to… | Start with |
| --- | --- |
| Trace CPU time, wakeups, and scheduling delays | [[Trace CPU and Scheduling]] |
| Find the process, heap, driver, or buffer behind memory growth | [[Find Memory Growth and Leaks]] |
| Find which stage missed a frame deadline and profile the GPU | [[Profile GPU and Frame Drops]] |
| Measure idle or foreground drain and trace what keeps the device awake | [[Measure and Trace Battery Drain]] |
| Find what limits sustained performance or charging | [[Trace Thermal Throttling and Charging]] |
| Count or time a specific kernel event after finding the suspect path | [[Use BPF for Targeted Tracing]] |

## Stay compatible and release

| If you need to… | Start with |
| --- | --- |
| Distinguish launch API, vendor API, FCM, HAL and KMI requirements | [[Vendor Compatibility Contracts]] |
| Upgrade Android while keeping a device vendor implementation compatible | [[Upgrade the System and Vendor Boundary]] |
| Run maintainer builds and validate release and OTA checks | [[Maintainer Builds and Release Checks]] |
| Check images, debug boot, test hardware, or prepare a release | [[Verify and Release]] |
| Generate and validate full or incremental OTA packages | [[Build and Validate OTA Updates]] |

## Sources

| If you need to… | Start with |
| --- | --- |
| Find Qualcomm sources and separate shared platform code from board inputs | [[Qualcomm Platform and BSP Sources]] |
| Compare AOSP practices with community device bring-up examples | [[Community Bring-up Practices]] |
| Check Google guidance and public OEM examples | [[Research and Sources]] |
| Give the workflow to an agent | [[SKILL]] |
