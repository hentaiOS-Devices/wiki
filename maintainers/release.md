---
title: Sign and release
description: Your own keys, outside the source tree.
group: From start to release
order: 6
---

The build comes out with public test keys. Every maintainer must sign releases with their own keys. You never get ours.

## Make your keys

Do this once, on your own computer. It makes the whole set, for the system apps, the modules and the updates:

```sh
vendor/helluva/tools/make_keys.sh KEYS "NAME ON THE CERTIFICATES"
```

## Sign it

Unpack the tools that you built with the release, then sign. Do both at the top of the source tree:

```sh
unzip -q ${OUT_DIR:-out}/soong/.intermediates/build/make/tools/otatools_package/otatools-package/*/gen/otatools.zip -d OTATOOLS
vendor/helluva/tools/release.py --keys KEYS --otatools OTATOOLS --out RELEASE TARGET_FILES
```

`RELEASE` then has the signed target files, the OTA package and the fastboot package. Add `--previous` with the signed target files of an older release to get a small OTA too. The tool does not change the AVB keys.

> [!WARNING]
> Keep `KEYS` outside the source tree and make a copy of it. Without these keys, nobody can update an installed device without a wipe.

## The first signed build

A device with test keys cannot update to your keys. The recovery refuses the package, and Android refuses the old data of the system apps. Install the first signed build with the fastboot package and wipe the data. Do this before you have users.

## When it stops

- **The build is not user:** Build the [release](build.md) again with the `user` variant.
- **A key is missing or public:** Make your own key for that name. The tool refuses the public test keys.

## Before you publish

[Check the release](check.md#check-a-release), install it on your own device over the last one, and see that your data is still there.
