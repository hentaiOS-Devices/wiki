---
title: Product variables
description: What goes into the image
group: Look it up
order: 2
icon: tune
next: modem
---

They change what goes into the image. Set them in `helluva_<device>.mk`, above the line that adds our product.

## Apps

| Variable | Default | Effect |
| --- | --- | --- |
| `HELLUVA_SYSTEMUI` | `true` | `false` installs the System UI of AOSP. The depth effect goes too, and the large clock covers the halo. |
| `HELLUVA_SETTINGS` | `true` | `false` installs the Settings of AOSP. Our pages for the pen, the keyboard and charging go too. |
| `HELLUVA_SUMMARIES` | `true` | `false` leaves out the notification summaries. A device with 32-bit apps or without a 64-bit ARM processor needs that. |
| `HELLUVA_CAMERA_APP` | `Aperture` | The camera app. It must override `Camera2`, or you get two of them. |

## Look

| Variable | Default | Effect |
| --- | --- | --- |
| `HELLUVA_DEPTH_EFFECT` | `true` | `false` leaves out the Shape wallpaper and the clock behind the subject of the wallpaper. The image gets 56 MB smaller. |

## Google

| Variable | Default | Effect |
| --- | --- | --- |
| `HELLUVA_GOOGLE_MODULES` | `true` | Only `true` if `vendor/google_modules` is there. `false` builds the system modules from source, and Linux 7.3 needs that. A change on an installed device needs a wipe. |
| `HELLUVA_PIXEL_LAUNCHER` | Not set | `true` installs the Pixel Launcher from `vendor/gms`. It must match the release of System UI. |
| `HELLUVA_EUICC` | Not set | `true` adds the eSIM manager from `vendor/gms`. |
| `HELLUVA_TETHERING_CHECK` | Not set | `true` asks the network before the user shares mobile data. It needs both Google repositories. |
