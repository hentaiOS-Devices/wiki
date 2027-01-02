---
tags:
  - helluvaos/onboarding
  - helluvaos/source
---

# Get the Source

The manifest is Android with our changes on top. Some of our repositories are open only to maintainers, so [[Apply|apply]] first.

## Accounts

- **GitHub:** Has our changes and our apps. Some of the apps are private, so Git needs your login before you sync, for example with `gh auth setup-git`.
- **Our GitLab:** Has the Google parts, `vendor/gms` and `vendor/google_modules`. This is our own server, not gitlab.com. You get the account from us. Add your SSH key there, because `repo` uses SSH for them.

## Sync the tree

Your computer needs the [AOSP host requirements](https://source.android.com/docs/setup/start/requirements) and the `repo` tool.

```sh
repo init -u https://github.com/helluvaOS/platform_manifest -b Crimson
repo sync -c -j4
```

`Crimson` is the branch for new work in each of our repositories.

## Your own repositories

Put your device tree, kernel and vendor files in `.repo/local_manifests/<device>.xml`. They don't go into our manifest.
