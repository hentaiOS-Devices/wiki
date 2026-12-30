---
title: Build
description: A userdebug build for you, a user build for everyone else.
group: From start to release
order: 4
next: check
---

It builds like any other Android product. Only the number needs your attention.

## For you

```sh
source build/envsetup.sh
lunch helluva_<device>-cp4a-userdebug
m
```

## For everyone else

A release needs the `user` variant and a new build number.

```sh
lunch helluva_<device>-cp4a-user
export BUILD_NUMBER=$(date -u +%Y%m%d%H)
m installclean
m target-files-package otatools-package dexdump
```

> [!WARNING]
> Without a new `BUILD_NUMBER`, Android doesn't see that the build changed and keeps old package data.
