---
title: Get updates
description: Your data stays
group: Start
order: 4
icon: system_update
next: live-wallpaper
---

An update goes over the old build. Photos, chats, apps and accounts stay.

## On the device

**Settings > System > System update**

1. Tap Download & install. You can use the device while it works.
2. Tap Restart now when it is ready.

The device needs a battery at 50%, or at 25% on a charger.

## While you sleep

The device looks for an update once a day. On a charger and Wi-Fi, it installs the update while you don't use it, and restarts between 2:30 and 4:00 at night.

To choose the time yourself, turn this off:

**Settings > System > Developer options > Automatic system updates**

## With a terminal

Use this if the device can't get the update itself. Turn on [USB debugging](unlock.md#on-the-device) first if it is off. Download the newest build for your device, connect the device and run:

```sh
adb reboot sideload
adb sideload helluvaOS.zip
```

Then restart the device.

> [!WARNING]
> Don't lock the bootloader after an update. Your device may never start again.

## If it goes wrong

- **The update stops:** Open System update and try again. The download continues where it stopped.
- **There isn't enough space:** Delete some files or apps, then try again.
- **adb doesn't find the device:** Try another port and a cable that carries data.
- **The device says no to the build:** Check that the build is for your device, and that it isn't older than the one you have.
