---
title: Unlock the bootloader
description: Once, before the first install
group: Start
order: 2
icon: lock_open
next: install
---

A locked bootloader starts only the system of the brand. You unlock it once, and it erases everything on the device.

> [!WARNING]
> This erases photos, chats, apps and accounts. Save them first, and check that your device is on the [supported list](devices.md).

## On the device

1. **Turn on Developer options.** Open Settings, then About, and tap Build number seven times.
2. **Turn on OEM unlocking.** It is in Settings > System > Developer options. If you can't turn it on, the brand may need you to connect to the internet or wait first.
3. **Turn on USB debugging.** It is on the same page.

## Connect to the computer

Use a USB cable that carries data. Tap **Allow** on the device, then restart it into the bootloader:

```sh
adb reboot bootloader
fastboot flashing unlock
```

The device shows a warning. Confirm it with the buttons of the device. Leave the cable in until the device has restarted.

## If your brand does it differently

Some brands want an account, a waiting time or a code, and some use their own tool instead of `fastboot flashing unlock`. Get it only from the brand itself. If someone sells you an unlock, keep your money.
