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

Every release has a `SHA256SUMS` file. Put it next to the files you downloaded and run:

    sha256sum -c SHA256SUMS --ignore-missing

On macOS use `shasum -a 256 -c SHA256SUMS --ignore-missing`. On Windows, compare the output of
`Get-FileHash <file>` with the matching line in `SHA256SUMS`.

## Supported systems

- macOS 13 or newer, Apple silicon and Intel
- Windows 11, 64-bit
- Linux x86_64 or arm64 with X11 or Wayland (Debian 12 or newer, Ubuntu 24.04 or newer for the .deb files)
- Android 8 or newer, 64-bit ARM
