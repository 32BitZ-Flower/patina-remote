# Patina Remote

Patina Remote is a remote desktop app for your own computers. It connects to Mac, Windows and Linux machines over
standard VNC or over its own encrypted protocol, the Patina Remote Protocol (PRP), and runs on iPhone, iPad, Mac,
Android, Windows and Linux. You need your own computer to connect to.

Website, privacy and support: <https://patina.flower.io.vn>

## Downloads

Get the files from the [Releases page](https://github.com/32BitZ-Flower/patina-remote/releases). This repository
holds only this page and the release files.

| Platform | File |
|---|---|
| macOS 13 or newer | `PatinaRemote-<version>-<build>-macOS.zip` (signed and notarized) |
| Windows 11 (x64) | `PatinaRemote-<version>-x64.msi` |
| Linux (x86_64) | `PatinaRemote-<version>-x86_64.AppImage` or `patina-remote_<version>-1_amd64.deb` |
| Linux (arm64, such as Raspberry Pi) | `patina-remote_<version>-1_arm64.deb` |
| Linux server (x86_64, arm64) | `patina-server_<version>-1_amd64.deb`, `patina-server_<version>-1_arm64.deb` |
| Android | `patina-remote-<version>.apk` |

iPhone and iPad builds come through TestFlight, linked from the website.

## Verify a download

Every release has a `SHA256SUMS` file, signed two ways: with minisign (`SHA256SUMS.minisig`) and with GPG
(`SHA256SUMS.asc`). `release.json` is signed with minisign too. Check the signature first, then the files.

- minisign key id `17FF1235C7166437`, public key `RWQ3ZBbHNRL/Fy5SiP8Bph/4yYJhK73Gb9FQUZ5SVR+Zdnew5Et5PV9y`:

      minisign -Vm SHA256SUMS -P RWQ3ZBbHNRL/Fy5SiP8Bph/4yYJhK73Gb9FQUZ5SVR+Zdnew5Et5PV9y

- GPG fingerprint `9E33 64B0 0FFB 1831 E2A5 D64E EE36 69EB 5FBD 2F04`. The public key is `patina-release.asc`, here and in
  every release:

      gpg --import patina-release.asc
      gpg --verify SHA256SUMS.asc SHA256SUMS

- Then check the files you downloaded (put `SHA256SUMS` next to them):

      sha256sum --ignore-missing -c SHA256SUMS

  On macOS use `shasum -a 256 -c SHA256SUMS --ignore-missing`. On Windows, compare the output of `Get-FileHash <file>`
  with the matching line in `SHA256SUMS`.

The macOS app is signed and notarized by Apple and the Android APK is signed. The Windows installer is not
code-signed yet, so SmartScreen will warn when you run it.

## Supported systems

- macOS 13 or newer, Apple silicon and Intel
- Windows 11, 64-bit
- Linux x86_64 or arm64 with X11 or Wayland (Debian 12 or newer, Ubuntu 24.04 or newer for the .deb files)
- Android 8 or newer, 64-bit ARM
