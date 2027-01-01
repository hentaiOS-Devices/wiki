---
tags:
  - aosp/kernel
  - aosp/compatibility
status: preliminary
---

# Support 16 KB Page Size

Use this page when a product target will run a 16 KB kernel or must support both 4 KB and 16 KB kernels. This is a product-wide contract across the kernel, Android build, native binaries, and device tests. Android 15 adds 16 KB ELF alignment support. A 16 KB kernel requires an arm64 target and a kernel branch that supports it. Confirm support for the selected kernel branch and hardware before changing product defaults. See Google's [16 KB page-size guide](https://source.android.com/docs/core/architecture/16kb-page-size/16kb).

## Configure Android user space

Set these in the product configuration when the target supports 16 KB:

```makefile
PRODUCT_NO_BIONIC_PAGE_SIZE_MACRO := true
PRODUCT_MAX_PAGE_SIZE_SUPPORTED := 16384
```

After selecting the product with `lunch`, check the resolved values:

```sh
get_build_var TARGET_MAX_PAGE_SIZE_SUPPORTED
get_build_var TARGET_NO_BIONIC_PAGE_SIZE_MACRO
```

Expected output is `16384` and `true`. Confirm the target boots with the selected page size and that each prebuilt binary passes the branch's ELF alignment checks.

For Android 16 branches, enable the prebuilt alignment check when the branch supports it:

```makefile
PRODUCT_CHECK_PREBUILT_MAX_PAGE_SIZE := true
```

Fix misaligned prebuilts at their source or update them. Do not suppress the check across the product. For shared libraries built outside the Android build, use `-Wl,-z,max-page-size=16384` and verify the resulting ELF.

## Configure and package the kernel

For Kleaf, use the branch's supported target with `--page_size=16k`. For direct kernel configuration, select `CONFIG_ARM64_16K_PAGES` instead of `CONFIG_ARM64_4K_PAGES`. Use the kernel branch and build target selected for the product. Package its matching modules, DTB/DTBO and firmware, and check the boot image format against the board contract. A GKI target must use a supported 16 KB GKI branch and a compatible vendor module set.

For a product that supports both kernel page sizes, build and validate each supported kernel configuration. Keep Android user-space ELF alignment at 16 KB for compatibility with both. Do not infer kernel support from the SoC model or Android release alone.

## Check native code and binaries

Search native code that uses `PAGE_SIZE`, assumes a 4096-byte page, aligns `mmap` offsets, or rounds allocation sizes. Use runtime page size (`getpagesize()` in C/C++ or `Os.sysconf(OsConstants._SC_PAGE_SIZE)` in Java). Align mapping offsets to the runtime page size and make mapping lengths and bounds explicit. Test code that maps files, shared memory, graphics buffers, or driver memory.

Check proprietary and other prebuilt ELF files as part of the product build. On Android 16, `PRODUCT_CHECK_PREBUILT_MAX_PAGE_SIZE := true` detects prebuilt alignment failures. On a booted Android 15+ device, run:

```sh
atest elf_alignment_test
```

The alignment test does not replace runtime tests of native code or device services.

Check APK ZIP alignment separately for product APKs that store native `.so` files uncompressed. Use the `zipalign` from the matching Android SDK Build Tools:

```sh
zipalign -c -P 16 -v 4 path/to/example.apk
```

This check validates the APK entry alignment. It does not validate the ELF `PT_LOAD` alignment inside each shared library. Keep both checks for uncompressed native libraries: inspect ELF alignment or use the product prebuilt check for the library, then run `zipalign` on the containing APK. See Android's [`zipalign` reference](https://developer.android.com/tools/zipalign).

For code that calls `mmap`, obtain the runtime page size, align file offsets to it, and round the requested mapping length up to that page size with overflow-safe arithmetic. Check the rounded range against the file or allocation bounds before mapping. This prevents a short mapping request from leaving part of the kernel-rounded page outside the program's explicit range. Test small and boundary-sized mappings on the 16 KB kernel.

## Validate on the target

Boot the intended kernel on the matching device, then check the active page size:

```sh
adb shell getconf PAGE_SIZE
```

Expect `16384` for a 16 KB kernel. If the product has 4 KB and 16 KB modes, repeat the boot and feature checks in each supported mode. On Android 16, inspect `ro.product.page_size` and `ro.product.cpu.pagesize.max` when present; run the branch's `Vts16KPageSizeTest` to check the declared page size against the running kernel.

After boot, exercise native services and hardware paths that use memory mappings, then run the applicable CTS, VTS and product feature checks. Include cold boot, suspend/resume, graphics, camera, audio and storage paths supported by the SKU. Check memory use under the same workload on each kernel mode because page allocation granularity changes. Use [[Hardware Bring-up Matrix]] to select subsystem checks.

On an Android 17 test build, disable 16 KB app backcompat and enable fatal handling to expose applications that rely on 4 KB ELF or APK alignment:

```sh
adb shell setprop bionic.linker.16kb.app_compat.enabled fatal
adb shell setprop pm.16kb.app_compat.disabled true
```

Launch the product's bundled apps that contain native libraries and check for linker or process failures. Run this only as a test configuration; do not add these property overrides to the release product. See Google's [16 KB backcompat guidance](https://developer.android.com/guide/practices/page-sizes#16-kb-backcompat-mode).

## Sources

- Google, [16 KB page size](https://source.android.com/docs/core/architecture/16kb-page-size/16kb)
- Google, [Get the page size](https://source.android.com/docs/core/architecture/16kb-page-size/getting-page-size)
- Google, [16 KB page-size system properties](https://source.android.com/docs/core/architecture/16kb-page-size/system-properties)
- Google, [16 KB app backcompat mode and Android 17 fatal mode](https://developer.android.com/guide/practices/page-sizes#16-kb-backcompat-mode)
- Android Developers, [`zipalign` and 16 KB alignment for uncompressed native libraries in APKs](https://developer.android.com/tools/zipalign)
