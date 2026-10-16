# Lico — LiteGapps Controller

Lico is an Android app for managing LiteGapps and LiteGapps++: Gapps check and fixes, performance
tweaks, gaming mode, device props and more. It has a Material 3 design with dynamic color, and runs
in **root** (Magisk, KernelSU or APatch) or **non-root** mode.

This repository hosts **releases only**.

## Features

- **Play Integrity doctor** *(root)*: checks Play Integrity Fix Inject, Tricky Store OSS, Yuri Keybox
  Manager, Zygisk and whether the keybox is revoked. **Auto fix** installs and updates them and sets up
  target.txt, the security patch, the boot hash, the keybox and the fingerprint. A TEE card estimates
  Strong integrity from key attestation.
- **Gapps Doctor** *(root)*: Google Services Framework, Play services and Play Store: priv-app, Google
  signature, privapp-permissions whitelist and permissions, with GMS Doze, Disable Gapps and fixes.
- **Backup & restore** *(root)*: apps with data, external data and OBB, plus contacts, SMS and default apps.
  One `.tar.gz` for everything checked, or a folder per app, on internal storage, an SD card or USB OTG.
- **Memory Doctor** *(root)*: frees storage: app caches, trash, leftovers of uninstalled apps, large and
  old files, APKs, marked file types and unused apps.
- **Memory speed test**: RAM and storage read / write speed with scores (All test and Single test).
- **Boost** and **App Frozen** (Greenify-style), Boost hardware, Battery saver, home-screen shortcuts.
- **Modules and addons** *(root)*: Magisk / KernelSU / APatch modules (install, update, auto update, WebUI,
  online list) and LiteGapps addons.
- **Transfer File**: send files between two phones running Lico over Wi-Fi Direct.
- Device info, device props, Gapps check and more tools.

## Download

Get the latest APK from [Releases](https://github.com/litegapps/litegapps-controller/releases/latest)
(currently [Lico v1.1.0](https://github.com/litegapps/litegapps-controller/releases/tag/lico-v1.1.0)).
It requires Android 8.0 or newer. Root is optional; the features marked *(root)* need it.

## Legacy module

The old LiteGapps Controller flashable module (terminal menu) is discontinued. Its last release
is [v1.3](https://github.com/litegapps/litegapps-controller/releases/tag/stable). `update.json` and
`changelog.md` stay here so installed copies can still check for updates.

## Links

- Website: https://litegapps.github.io

## License

BSD 3-Clause, see [LICENSE](LICENSE).
