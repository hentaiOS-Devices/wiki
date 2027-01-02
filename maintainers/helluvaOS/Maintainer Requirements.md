---
tags:
  - helluvaos/onboarding
---

# Maintainer Requirements

Read this before you [[Apply]]. "Must" is a rule. "Should" is what we strongly recommend.

## You

- You must know Git and Repo.
- You must own the device. We do not accept blind or untested builds. You can also keep a variant with small hardware differences, as long as you still maintain the main device.
- You must keep the authorship of each commit, in all repositories. Force-pushes are fine.
- You should put the bug reference in a commit when there is one.
- If maintainers disagree, settle it in direct messages, not in chats or threads. If you need a fast decision, ask the core team.

## Your sources

- You must upload all device sources that your build uses to [hentaiOS-Devices](https://github.com/hentaiOS-Devices), and they must build as they are. Do not depend on outside repositories. Sony Open Devices repositories are the one exception.
- The source that you upload must be the source that you build from.
- You must keep copyrighted blobs, such as the Megvii face libraries, out of your public device tree. Proprietary dependencies come in only as binary files.
- Your sources should be public.
- Your tree should have no parts of other distributions, such as Lineage, that are not part of AOSP. It should have nothing that breaks the Android CDD.

## Your device

- SELinux must be enforcing.
- File-based encryption must work.
- All hardware that works on the stock firmware must work on your build, unless we give you an exception.
- The build must conform to the Android CDD.
- You must use the AOSP recovery. Do not ship a TWRP prebuilt.
- You must not ship overlays or packages that are unused, broken, obsolete or untested, or "tweaks" that do nothing.
- You must not add features in your device packages, such as KCAL or a forced Camera2 API. A feature that the stock firmware has is fine, for example an alert slider, screen-off gestures or stock audio processing. Do not ship Dolby products.
- Patches outside your device tree must be few. Each one needs its author and a clear commit message, must be as small as you can make it, and must be needed to build, boot or run the device.

## Before you ship a build

- At least three testers must test it on their own unit of that device. You do not count as a tester, and members of the core team do not count.
- You must test all hardware and software functions. [[Check a Build]] comes first, then the device.
- You must check performance and memory use, as below.
- You must publish a changelog for each build. It should make sense to a user who does not know the technical terms.
- You must follow the helluvaOS branding, and you must not change it.

## Performance and memory

Do this for each build that you ship. Run the same work on your last release and on the new build, on the same device, with a similar battery and temperature state.

| Check | Tool | How |
| --- | --- | --- |
| Frames and scheduling | Perfetto | [[Trace CPU and Scheduling#Record the timeline with Perfetto]] and [[Profile GPU and Frame Drops]] |
| CPU cost | Simpleperf | [[Trace CPU and Scheduling#Count and attribute work with Simpleperf]] |
| Memory use and growth | `dumpsys meminfo` and Perfetto | [[Find Memory Growth and Leaks]] |
| Idle drain | Battery statistics and Perfetto | [[Measure and Trace Battery Drain]] |

Write down what you ran and what you measured, as in [[Maintainer Builds and Release Checks#Report a check]]. If the new build is worse, fix it or say so in the changelog. Review traces and logs before you share them.

## If you break a rule

The project can act against you, with or without a warning.
