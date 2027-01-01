---
tags:
  - aosp/hardware
  - aosp/connectivity
  - aosp/testing
status: preliminary
---

# Bring Up UWB and Ranging

Use this page for a product with a UWB radio, its required antenna path, and a vendor HAL implementation. The platform UWB stack does not replace the chip vendor's HAL, driver, firmware, calibration, or board integration.

## Ownership and integration

Android's optional UWB Mainline module provides the framework API, `UwbService`, and native UCI stack. The vendor supplies the UWB HAL, driver, and device. The HAL uses stable AIDL in `android.hardware.uwb` and carries FiRa UCI commands, responses, and notifications between the framework stack and the controller.

Keep the integration in clear owners:

| Input | Owner | Integration |
| --- | --- | --- |
| UWB module, framework API, UCI stack | AOSP platform branch | Use the module and interface shipped by the selected release. |
| HAL service, controller library, firmware | UWB vendor/BSP | Package through the vendor project and register the HAL service as required by its implementation. |
| Calibration and board configuration | Device or vendor product | Install the exact board-specific files at the vendor paths expected by the HAL. |
| Feature declaration | Product configuration | Install `android.hardware.uwb.xml` only when the SKU supports the declared UWB capability. |
| Antenna layout and RF behavior | Board design and vendor | Validate against the physical board, its calibration and a compatible peer. |

Google's Pixel `pantah` tree is a useful public packaging example: it inherits `vendor/qorvo/uwb/uwb.mk`, installs calibration files under `/vendor/etc/uwb`, and copies the UWB feature declaration. Use this as an ownership example; use the target vendor package's paths and calibration format for the product.

The UWB module depends on Bluetooth for out-of-band interactions, the secure element for secure service interactions, and framework runtime permission enforcement. Check these adjacent paths when session setup fails.

## Bring-up sequence

1. Confirm that the SKU contains a UWB controller and the required antenna configuration. Identify the vendor HAL, firmware, driver, calibration files, and the AOSP branch's UWB AIDL interface.
2. Add the vendor package and board calibration through their owning product files. Keep device calibration out of a generic shared product unless the hardware and calibration are identical.
3. Add the UWB feature XML only for UWB-capable SKUs. Check that the framework reports the expected feature and that UWB can be enabled.
4. Check HAL discovery and initialization. Inspect service registration and logs for open, core initialization, UCI version, and controller errors.
5. Start a ranging session with a known compatible peer. Check session creation, measurements, stop, restart, and recovery after UWB toggle, Bluetooth toggle where used, suspend/resume, and reboot.
6. Run the release-matched UWB CTS module and `VtsHalUwbTargetTest` when the HAL is present. The VTS target test may require UWB disabled before invocation because the framework can hold the single-client HAL open.
7. On the physical device, repeat ranging with stable peer placement and board orientation. Check advertised distance or angle outputs only where the hardware and app profile support them.

## Failure isolation

| Symptom | Inspect first |
| --- | --- |
| UWB feature is absent | Product feature XML location and SKU selection. |
| Framework reports unavailable UWB | APEX/module availability, HAL service registration, init/service logs and vendor package inclusion. |
| HAL opens but initialization fails | UCI version, controller firmware, transport, reset/power sequencing and calibration selection. |
| Session starts but no measurements arrive | UCI notification flow, peer/profile compatibility, antenna calibration and RF conditions. |
| VTS cannot open the HAL | Disable UWB in the framework before running the HAL target test, then restore normal state after testing. |
| Results vary by orientation or board revision | Confirm the selected calibration matches the physical antenna layout and SKU. |

Use AOSP's [UWB overview](https://source.android.com/docs/core/connect/uwb), [UWB Mainline module guide](https://source.android.com/docs/core/ota/modular-system/uwb), and [stable AIDL HAL specification](https://source.android.com/docs/core/connect/uwb-hal-interface) for the release contract. Run the release-matched tests from `cts/tests/uwb` and the VTS module `VtsHalUwbTargetTest`.

See [[Hardware Bring-up Matrix]], [[Integrate Vendor Components]], and [[Product Configuration and Init]].
