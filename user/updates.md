---
title: Get updates
description: Your data stays
group: Start
order: 4
icon: system_update
next: live-wallpaper
---

An update goes over the old build. Photos, chats, apps and accounts stay. Turn on [USB debugging](unlock.md#on-the-device) first if it is off.

## With a terminal

Download the newest build for your device, connect the device and run:

```sh
adb reboot sideload
adb sideload helluvaOS.zip
```

Then restart the device. There is no update app in the system yet, so the device doesn't tell you about a new build.

> [!WARNING]
> Don't lock the bootloader after an update. Your device may never start again.

## If it goes wrong

- **adb doesn't find the device:** Try another port and a cable that carries data.
- **The device says no to the build:** Check that the build is for your device, and that it isn't older than the one you have.
