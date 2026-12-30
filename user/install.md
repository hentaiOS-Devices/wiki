---
title: Install helluvaOS
description: From your browser, over a USB cable. The guide tells you what to do before, and what to do if it stops halfway.
group: Start
order: 3
icon: usb
highlight: true
picture: install
button: Open the installer
next: updates
art:
  Before you start: [save, lock_open, usb]
  From the browser: [install-1, install-2, install-3, install-4, install-5]
---

You need a computer, a USB cable and a device from the [supported list](devices.md). Your browser does the rest.

## Before you start

1. **Save what you want to keep.** The install erases photos, chats, apps and accounts.
2. **Unlock the bootloader.** Each brand does this in its own way. Use the [guide](unlock.md).
3. **Use a cable that carries data.** Some cables only charge. Then the computer sees nothing.

> [!WARNING]
> Leave the bootloader unlocked after the install. If you lock it again, your device may never start again.

## From the browser

1. **Open the installer.** In Chrome or Edge. Other browsers may not reach a device over USB.
2. **Plug in the device.** Press Find device and choose it in the list.
3. **Tap Allow.** Turn on Always allow from this computer first.
4. **Hold to erase.** Choose a build first. After this, your data is gone.
5. **Wait, then unplug.** The page tells you when. The first start takes longer.

## With a terminal

This works if the recovery on your device is already ours, for example to install a build again.

```sh
adb reboot sideload
adb sideload helluvaOS.zip
```

## If it goes wrong

- **The device isn't in the list:** Plug it straight into the computer, without a hub. Then try another port.
- **The cable came out:** Plug it back in and start again. The device can't start until the install is complete.
- **adb says "error: closed":** Finish the setup on the device first. Until then, it takes no commands.
