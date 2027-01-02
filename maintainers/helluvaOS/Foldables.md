---
tags:
  - helluvaos/product
  - helluvaos/display
---

# Foldables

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

> [!warning]
> Settings shows the auto-rotate switches only if it has one description for each state that `config_perDeviceStateRotationLockDefaults` lists. The list of descriptions is empty at first, so you must fill it.

## The auto-rotate switches

Replace `config_settableAutoRotationDeviceStatesDescriptions` of Settings, in an overlay on `product`. Use the same number of entries and the same order as in `config_perDeviceStateRotationLockDefaults`, for example folded, half folded, unfolded, rear display. Write `@null` for a state that needs no switch.
