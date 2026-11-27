# Ekariva – Device Hub

See and control your Android phones, TVs and emulators from your computer. Mirror the screen, type and click, move files, read logs, run tests and share a device with a link. Everything stays on your network.

**Website:** https://ekariva.avjlabs.in · **Publisher:** [AVJLabs](https://avjlabs.in)

This repository holds the **public releases** of Ekariva (the full product name is *Ekariva – Device Hub*), plus the place to report bugs and security problems. The source code is not public yet.

## Download

Get the latest version from **[Releases](https://github.com/anaghvj/ekariva/releases/latest)**.

| Platform | Status | File |
|---|---|---|
| Windows 10 or 11 (64-bit) | Early build | `Ekariva-Device-Hub-<version>-windows-x64.msi` |
| Linux x86_64: Ubuntu 22.04+, Debian 12+, Fedora 38+, RHEL / Rocky / Alma 9, openSUSE | Early build | `Ekariva-Device-Hub-<version>-linux-amd64.deb` or `Ekariva-Device-Hub-<version>-linux-x86_64.rpm` |
| macOS 14 or later | Coming soon | — |

"Early build" means the app works but has not yet been tested widely on real machines. Please [report anything that goes wrong](https://github.com/anaghvj/ekariva/issues).

## Install

**Windows.** The installer is not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**. It installs for your user only and needs no administrator rights. If Windows Firewall asks, allow it on **Private networks** so phones and TVs on Wi-Fi work.

**Linux.** Install the `.deb` (`sudo apt install ./Ekariva-Device-Hub-*-linux-amd64.deb`) or the `.rpm` (`sudo dnf install ./Ekariva-Device-Hub-*-linux-x86_64.rpm`). The `.deb` also installs the USB rules for Android phones and asks for your password once; for the `.rpm`, the app's Setup Assistant installs them the first time (one more password prompt). The packages are not signed yet.

**Your phone.** Turn on Developer options and USB debugging, then connect it by USB or Wi-Fi. Ekariva can install **Ekariva Hub Companion**, a small app that lets you decide what each computer may do on your phone.

Full steps are on the [download page](https://ekariva.avjlabs.in/download.html).

## Check your download

Every release has `SHA256SUMS-windows.txt` and `SHA256SUMS-linux.txt`. Compare the file you downloaded:

```sh
# Linux / macOS
sha256sum -c --ignore-missing SHA256SUMS-linux.txt
# Windows (PowerShell)
Get-FileHash .\Ekariva-Device-Hub-*-windows-x64.msi -Algorithm SHA256
```

Ekariva checks for updates with a file (`appcast.json`) signed by the project's release key, and checks every update against that signature and its SHA-256 before installing. Updates are downloaded in the background on Windows and Linux and installed only after you agree; you can turn update checks off in Settings.

## Privacy

- No account and no sign-in.
- Your screens, files and logs stay on your computer and your local network.
- The only request the app makes by default is the signed update check. Usage statistics are off unless you turn them on.

Details: https://ekariva.avjlabs.in/privacy.html

## Help and bug reports

- Questions and answers: https://ekariva.avjlabs.in/support.html
- Bugs and feature requests: [open an issue](https://github.com/anaghvj/ekariva/issues). Please include your Ekariva version, operating system and device model.

## Security

Please **don't** open a public issue for a security problem. Report it privately through [GitHub's private vulnerability reporting](https://github.com/anaghvj/ekariva/security/advisories/new). See https://ekariva.avjlabs.in/security.html for what we cover and how we handle reports.

## Licence and credits

Ekariva is licensed under the [Apache License 2.0](LICENSE). Third-party notices are in [NOTICE](NOTICE) and on https://ekariva.avjlabs.in/licenses.html.

The Android screen server is derived from [scrcpy](https://github.com/Genymobile/scrcpy) by Genymobile and Romain Vimont. Thank you.

Ekariva by [AVJLabs](https://avjlabs.in).
