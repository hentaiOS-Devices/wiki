---
title: Foldables
description: Hinge, states and displays
group: Look it up
order: 4
icon: devices_fold
---

Your device tree describes the hinge and the displays. `device/google/cuttlefish/shared/foldable` has examples of the first two files.

## The files

| File | What it has |
| --- | --- |
| `device_state_configuration.xml` | The fold states, and the sensor or switch for each. It goes to `vendor/etc/devicestate`. |
| `display_layout_configuration.xml` | The displays that each state uses. It goes to `vendor/etc/displayconfig`. |
| `android.hardware.sensor.hinge_angle.xml` | For a device with a hinge angle sensor. |

## The overlay

Set these in the framework overlay of your device:

```
config_foldedDeviceStates
config_halfFoldedDeviceStates
config_openDeviceStates
config_rearDisplayDeviceStates
config_device_state_postures
config_perDeviceStateRotationLockDefaults
config_unfoldTransitionEnabled
```

> [!WARNING]
> `config_perDeviceStateRotationLockDefaults` must have four entries, in this order: folded, half folded, unfolded, rear display. With another number, Settings doesn't show the auto-rotate switches.

## Other states

A device with other states must also replace `config_settableAutoRotationDeviceStatesDescriptions` of Settings, in an overlay on `product`.
