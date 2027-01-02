---
tags:
  - helluvaos/testing
---

# Check a Build

Do this each time, before the build goes on a device. Run the tool at the top of the source tree.

## Check the build

Make the target files and the tool that the check needs, if your build did not make them. Then run the check:

```sh
m target-files-package dexdump
vendor/helluva/tools/check_build.py TARGET_FILES
```

It prints one table with PASS, FAIL or SKIP for each check. The exit code is 1 if a check fails. `TARGET_FILES` is the zip in `obj/PACKAGING/target_files_intermediates` of your product.

## Check a release

Give it the signed files and the OTA package:

```sh
vendor/helluva/tools/check_build.py --release --ota RELEASE/<name>-ota.zip RELEASE/<name>-target_files.zip
```

## Then the device

A clean table is not a test. Start the device, make it sleep, wake it, charge it, and use what your users use.
