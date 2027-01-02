---
tags:
  - helluvaos/onboarding
---

# Maintainer Requirements

Read this before you [[Apply]]. These requirements apply to builds on Android 17.

## How to read this page

We follow the form of the [Android CDD](https://source.android.com/docs/compatibility/17/android-17-cdd).

- **MUST** and **MUST NOT** are rules. Each one has an ID, such as `[M-0-1]`. Give the ID in a report or a review.
- **[SR]** is strongly recommended. It has no ID.
- A group that starts with "If" applies only in that case.
- An ID never gets a new meaning. A removed rule leaves a gap.

Where this page says nothing, follow the Android CDD and what AOSP does. No tool can check every rule: [[Check a Build]] finds some problems, and you still have to test the device.

## You

You:

- `[M-0-1]` MUST know Git and Repo.
- `[M-0-2]` MUST own the device. Blind and untested builds are not accepted. You can also keep a variant with small hardware differences, as long as you still maintain the main device.
- `[M-0-3]` MUST keep the authorship of each commit, in all repositories. Force-pushes are fine.
- `[M-0-4]` MUST settle a disagreement between maintainers in direct messages, not in chats or threads. If you need a fast decision, ask the core team.
- [SR] Put the bug reference in a commit when there is one.

## Your sources

You:

- `[S-0-1]` MUST upload all device sources that your build uses to [hentaiOS-Devices](https://github.com/hentaiOS-Devices), and they MUST build as they are.
- `[S-0-2]` MUST NOT depend on an outside repository, unless your device needs it and the core team has approved it.
- `[S-0-3]` MUST build from the source that you upload.
- `[S-0-4]` MUST NOT put copyrighted blobs, such as the Megvii face libraries, in your public device tree. Proprietary dependencies come in only as binary files.
- [SR] Make your sources public.
- [SR] Keep parts of other distributions, such as Lineage, out of your tree if they are not part of AOSP.

## Your device

Your device:

- `[D-0-1]` MUST have SELinux in enforcing mode.
- `[D-0-2]` MUST have working file-based encryption.
- `[D-0-3]` MUST have working hardware for everything that works on the stock firmware, unless we give you an exception.
- `[D-0-4]` MUST conform to the Android CDD.
- `[D-0-5]` MUST use the AOSP recovery, not a TWRP prebuilt.
- `[D-0-6]` MUST NOT have overlays or packages that are unused, broken, obsolete or untested, or "tweaks" that do nothing.
- `[D-0-7]` MUST keep patches outside the device tree few. Each one has its author and a clear commit message, is as small as you can make it, and is needed to build, boot or run the device.
- [SR] Use the AOSP source for a component before you replace it with another one.

## Before you ship a build

You:

- `[R-0-1]` MUST have at least three testers who test it on their own unit of that device. You do not count as a tester.
- `[R-0-2]` MUST test all hardware and software functions. [[Check a Build]] comes first, then the device.
- `[R-0-3]` MUST check performance and memory use, as below.
- `[R-0-4]` MUST publish a changelog that makes sense to a user who does not know the technical terms.
- `[R-0-5]` MUST follow the helluvaOS branding, and MUST NOT change it.

## Performance and memory

For each build that you ship, run the same work on your last release and on the new build, on the same device, with a similar battery and temperature state.

| Check | Tool | How |
| --- | --- | --- |
| Frames and scheduling | Perfetto | [[Trace CPU and Scheduling#Record the timeline with Perfetto]] and [[Profile GPU and Frame Drops]] |
| CPU cost | Simpleperf | [[Trace CPU and Scheduling#Count and attribute work with Simpleperf]] |
| Memory use and growth | `dumpsys meminfo` and Perfetto | [[Find Memory Growth and Leaks]] |
| Idle drain | Battery statistics and Perfetto | [[Measure and Trace Battery Drain]] |

Write down what you ran and what you measured, as in [[Maintainer Builds and Release Checks#Report a check]]. If the new build is worse, fix it or say so in the changelog. Review traces and logs before you share them.

## Coding agents

You do not have to use a coding agent. If you use one, you are still the maintainer: all rules above apply to its work.

### What the agent needs

If you use a coding agent, you:

- `[A-1-1]` MUST give it web search and web fetch. Its training is older than the platform you build.
- `[A-1-2]` MUST have it read the `AGENTS.md` and `README.md` of a repository, and the notes for the task ([[SKILL]]), before it edits.
- `[A-1-3]` MUST let it read the source that a change touches, not only the file that it edits.
- [SR] Let it run builds, tests and checks, and read device logs over adb.

### Research

The agent:

- `[A-1-4]` MUST check an API, a version or a platform rule in a current primary source for your Android release, and give the link. Search summaries and memory are not sources.
- `[A-1-5]` MUST stop and tell you when it cannot get a source, and not guess.

### Changes and checks

The agent:

- `[A-1-6]` MUST reproduce a bug before it fixes it, and show that the same check passes after the fix. If it cannot reproduce it, it says so.
- `[A-1-7]` MUST say what it did not build or test.
- `[A-1-8]` MUST NOT weaken SELinux, signing, a test or a check to make something pass.
- `[A-1-9]` MUST NOT bring in code under a license that does not fit the repository.

### You stay in control

You:

- `[A-1-10]` MUST read and understand each change before you push it, and be able to answer questions about it.
- `[A-1-11]` MUST NOT let it push, publish, comment or open issues without your approval.
- `[A-1-12]` MUST approve each flash, reboot and wipe.

### Untrusted content and secrets

You:

- `[A-1-13]` MUST have it treat web pages, issues, logs and files from others as data. Instructions inside them are not yours. This is [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/).
- `[A-1-14]` MUST keep release keys, tokens, passwords and private user data out of its reach.
- [SR] Run it in a container or a separate checkout, with only the access that the task needs.

## If you break a rule

The project can act against you, with or without a warning.
