---
tags:
  - helluvaos/release
---

# Sign and Release

The build comes out with public test keys. Every maintainer must sign releases with their own keys. You never get ours.

## Make your keys

Do this once, on your own computer. It makes the whole set, for the system apps, the modules and the updates.

> [!warning]
> Put the keys outside the source tree, and make a copy of them. Without these keys, nobody can update an installed device without a wipe. Run the commands on this page yourself: a coding agent must not make, read or use the keys.

```sh
KEYS=/path/outside/the/source/tree
vendor/helluva/tools/make_keys.sh "$KEYS" "YOUR NAME OR PROJECT"
```

## Sign it

Unpack the tools that you built with the release, then sign. Do both at the top of the source tree:

```sh
unzip -q ${OUT_DIR:-out}/soong/.intermediates/build/make/tools/otatools_package/otatools-package/*/gen/otatools.zip -d OTATOOLS
vendor/helluva/tools/release.py --keys "$KEYS" --otatools OTATOOLS --out RELEASE TARGET_FILES
```

`RELEASE` then has the signed target files, the OTA package and the fastboot package. Add `--previous` with the signed target files of an older release to get a small OTA too. The tool does not change the AVB keys.

## The first signed build

A device with test keys cannot update to your keys. The recovery refuses the package, and Android refuses the old data of the system apps. Install the first signed build with the fastboot package and wipe the data. This erases the device, so save what you need and do it before you have users.

## When it stops

- **The build is not user:** Build the [[Build helluvaOS|release]] again with the `user` variant.
- **A key is missing or public:** Make your own key for that name. The tool refuses the public test keys.

## Before you publish

[[Check a Build#Check a release|Check the release]], install it on your own device over the last one, and see that your data is still there.
