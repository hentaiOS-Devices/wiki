---
title: Check a build
description: One tool lists the problems before you put it on a device.
group: From start to release
order: 5
next: release
---

Do this each time, before the build goes on a device. Run the tool at the top of the source tree.

## Check the build

```sh
vendor/helluva/tools/check_build.py TARGET_FILES
```

It prints one table, and it fails if the build has a problem. `TARGET_FILES` is the zip in `obj/PACKAGING/target_files_intermediates` of your product.

## Check a release

Give it the signed files and the OTA package:

```sh
vendor/helluva/tools/check_build.py --release --ota RELEASE/<name>-ota.zip RELEASE/<name>-target_files.zip
```

## Then the device

A clean table is not a test. Start the device, make it sleep, wake it, charge it, and use what your users use.
