# Patina Remote

Patina Remote is a remote desktop app for your own computers. It shows and controls the screen of a Mac, Windows or
Linux computer over standard VNC or over its own encrypted protocol, the Patina Remote Protocol (PRP). It also has an
SSH terminal, a file browser and a text editor. It runs on Mac, iPhone, iPad, Android, Windows and Linux.

You need your own computer to connect to. The app does not provide any remote machine. It is free to use, with no
account.

- Website: <https://patina.flower.io.vn>
- Downloads: [Releases page](https://github.com/32BitZ-Flower/patina-remote/releases)
- Privacy: <https://patina.flower.io.vn/en/privacy/>
- Support: <https://patina.flower.io.vn/en/support/>

This repository holds only this page and the release files. The current release is **0.3.0**. Features marked
**(0.3.0)** are new in it, and **(0.2.9)** marks some from earlier releases. The Mac, Windows (MSI) and Linux apps, the
Android `.apk` and the Linux server are 0.3.0 on the Releases page, and the Windows app is 0.3.0 in the
[Microsoft Store](https://apps.microsoft.com/detail/9N7NZNQM76M6). On iPhone and iPad (TestFlight) and in Google Play
internal testing the current build is still 0.2.x; it will be updated later.

**0.3 and 0.2 do not connect to each other.** Update both the app and the server to 0.3. An app or server that meets a
0.2 peer says "Update both sides to 0.3" instead of connecting.

## Contents

- [Screenshots](#screenshots)
- [Features](#features)
- [Platforms](#platforms)
- [Install](#install)
- [Verify a download](#verify-a-download)
- [Updates](#updates)
- [Supported systems](#supported-systems)
- [Privacy, support and security](#privacy-support-and-security)

## Screenshots

The computers in these pictures are made up.

| Mac | Linux (the Windows app looks the same) |
|---|---|
| ![Computers window on a Mac](images/mac-computers.png) | ![Computers window in the Linux app](images/linux-computers.png) |

| Android: view only with stats | Android: session menu | iPhone: files | iPhone: editor |
|---|---|---|---|
| ![View-only session on Android](images/android-view-only.jpg) | ![Session menu on Android](images/android-session-sheet.jpg) | ![File browser on iPhone](images/iphone-files.jpg) | ![Text editor on iPhone](images/iphone-editor.jpg) |

| File browser with file type icons and thumbnails (0.2.9) |
|---|
| ![File browser with previews in the Linux app](images/linux-file-preview.png) |

## Features

Not every feature is on every platform. See the [platform table](#platforms).

### New in 0.3.0

- **(0.3.0)** Video is VP9 by default on every platform (libvpx, tuned for screen content: sharp text, low delay).
- **(0.3.0)** When the computer has a hardware H.264 encoder (NVIDIA NVENC, Intel or AMD VA-API, Raspberry Pi V4L2,
  Windows Media Foundation, macOS VideoToolbox) and the app decodes H.264 in hardware (iPhone, iPad, most Android
  phones), the server uses it instead. A server that is too slow for VP9 at the current size switches to its hardware
  H.264 by itself, for example a Raspberry Pi 4 at 1080p. The status line shows which codec is in use and why.
- **(0.3.0)** The Mac app decodes VP9 in hardware on Apple-silicon Macs where macOS offers it, and Android uses the
  phone's hardware VP9 decoder when it has one.
- **(0.3.0)** The bundled software H.264 codec (OpenH264) is gone. Without a hardware H.264 encoder the server sends
  VP9.
- **(0.3.0)** Breaking: 0.3 apps and servers cannot connect to 0.2 ones. Update both sides.

### View and control a screen

- Touch mode and Trackpad mode on phones and tablets, with scroll strips at the screen edges.
- A keyboard that fits the remote system: Cmd and Ctrl mapping, AltGr, Caps Lock, numpad and function keys.
- Clipboard in both directions, with rules per computer by type and size.
- A Picture setting from Speed to Quality. On PRP and VNC it changes the picture during the session, without
  reconnecting.
- View only: watch a computer, with its sound on PRP, while nothing you touch reaches it.
- A status line with frame rate, delay and codec.
- Choose the remote resolution on PRP servers, and pick the display when the computer has several.
- Saved computers, with groups, favourites and an optional thumbnail of the last screen.
- Wake-on-LAN for computers that support it.
- Nearby computers on your network are listed on iPhone, iPad and Mac.

### Standard VNC and macOS Screen Sharing

- Works with standard VNC servers, such as macOS Screen Sharing and TigerVNC.
- Encodings: Tight, ZRLE, TRLE, zlib and raw, plus cursor updates and extended clipboard.
- macOS Screen Sharing: Apple's own login with your macOS user name and password, including the 4096-bit key
  exchange of current macOS versions, and VNC password login as a fallback.
- Newer Macs refuse the RFB 3.8 handshake. The app then retries with RFB 3.3 on its own, so a Mac to Mac session
  shows a picture instead of a white screen. If a connection cannot show a picture, the app says why.
- Encrypted VNC with VeNCrypt X.509 certificates (for example TigerVNC with `-SecurityTypes X509Vnc`). Anonymous TLS
  is not used, because it does not identify the server. Plain VNC is not encrypted; use an SSH tunnel or PRP for
  that.
- VNC over an SSH tunnel, with jump hosts.

### PRP: the Patina Remote Protocol

- Runs over QUIC (UDP port 7300) with TLS 1.3.
- The password never crosses the network. Login uses OPAQUE (or SPAKE2 for older servers), so a copy of the server's
  password file is not enough to log in. The app refuses a server that falls back from OPAQUE to the older method.
- The app pins the server's key on first connect and warns if it changes. You can pair with a QR code instead of
  typing the address and key.
- VP9 video by default, with hardware H.264 when the computer and the app both have it **(0.3.0)**.
- Sound from the remote computer (Opus), with a Sound switch.
- File transfer in both directions, with resume and checksums.
- A dropped connection reconnects on its own and comes back with the same display and settings.
- PRP over SSH: the app starts the server on the remote computer for one session and stops it when you leave.
- Take over a session that is open on another device.

### SSH terminal

- Terminal tabs over SSH, with password or key login and host key checks.
- SSH key management, import from `~/.ssh/config`, and jump hosts (several hops, each with its own login).
- Lines can wrap or scroll sideways on a phone.

New in 0.2.9:

- **(0.2.9)** tmux is on by default, with one tmux session per tab. After a dropped connection the tab reconnects
  and attaches the same session. Keys typed while it reconnects are sent once it is back. Without tmux on the server,
  the tab says the session ends when the connection drops.
- **(0.2.9)** A key bar on iPhone, iPad and Android: Esc, Tab, Ctrl, Alt, arrows, Home, End, Page Up and Down and
  F1 to F12. Ctrl and Alt apply to the next key, or stay on with a long press. Drag on an arrow key to repeat it.
- **(0.2.9)** Scroll back with a finger or the mouse wheel, select text, copy and paste (5000 lines of scrollback).
- **(0.2.9)** Saved commands, for one computer or all of them, and a startup command per computer. A command history
  that stays on the device.
- **(0.2.9)** A compose line on phones, so autocorrect-free typing and input methods such as Vietnamese Telex work.
- **(0.2.9)** Find in the scrollback.
- **(0.2.9)** Open the file browser from the terminal, or upload a file and paste its remote path at the cursor.
- **(0.2.9)** Mouse support for programs that ask for it (such as vim, htop and tmux) in the Android, Windows and
  Linux apps.
- **(0.2.9)** The JetBrains Mono font, six colour schemes, cursor shape and blink, and a colour scheme and colour tag
  per computer, for example to mark production machines.
- **(0.2.9)** Bell setting: off, visual, vibrate or sound.
- **(0.2.9)** Caps Lock as Esc or Ctrl on hardware keyboards, Option as Meta per side on Mac and iPad, and an option
  to close the tab when the shell exits.

### Files

- A file browser over SFTP: upload and download files and folders, rename, move and delete. Transfers resume after a
  dropped connection, and a cancelled upload removes its partial file.
- A text editor for files on the remote computer, with find and undo. Saving never leaves a half-written file.
- File transfer over PRP, without SSH.
- **(0.2.9)** File preview in the SFTP browser: icons by file type, image thumbnails, and a quick look at images,
  text, PDF and video. On iPhone, iPad and Mac this uses Quick Look. The Android, Windows and Linux apps show images
  and text themselves and open other files in the system app. Thumbnails are off on mobile data by default, and the
  preview cache can be cleared in Settings.

### Share this computer

Make the computer in front of you reachable from your other devices, over PRP.

- In the Mac app (download from Releases), the Windows app (MSI) and the Linux app. Not on iPhone, iPad or Android.
- Off until you turn it on. A password is required. The app shows the pin and a pairing QR code.
- You see who is connected and can disconnect them. View only is an option, and the app can notify you or ask you
  when someone connects.
- On Windows and on Linux (.deb), you can also allow connections when nobody is signed in. This needs admin rights.
- Mac: the app asks for the Screen Recording and Accessibility permissions that sharing needs.

### Security

- PRP is encrypted with TLS 1.3 and checks the password with OPAQUE or SPAKE2, as described above.
- Passwords and SSH keys are kept in the system's secure store (Keychain on Apple devices, the Android Keystore, the
  Windows Credential Manager, or the Linux Secret Service such as GNOME Keyring or KWallet).
- Optional app lock: a PIN with Face ID or Touch ID on iPhone, iPad and Mac; the phone's fingerprint or screen lock
  on Android. With the lock on, Android hides the app from screenshots and the recent apps list.
- The app connects only to the computers you add. It has no account, analytics, ads or crash reporting.

### Languages

The apps are in English, Vietnamese, German, French, Spanish, Japanese, Korean and Simplified Chinese.

## Platforms

| | Mac | iPhone, iPad | Android | Windows | Linux |
|---|---|---|---|---|---|
| Get it | Releases (.zip) | TestFlight (0.2.x for now) | Releases (.apk); Play internal testing (0.2.x for now) | Microsoft Store; Releases (.msi) | Releases (.deb, AppImage) |
| VNC and macOS Screen Sharing | Yes | Yes | Yes | Yes | Yes |
| PRP | Yes | Yes | Yes | Yes | Yes |
| SSH terminal | Yes | Yes | Yes | Yes | Yes |
| SFTP files and editor | Yes | Yes | Yes | Yes | Yes |
| File preview | 0.2.9 | 0.2.9 | 0.2.9 | 0.2.9 | 0.2.9 |
| Terminal key bar | – | 0.2.9 | 0.2.9 | – | – |
| Share this computer | Yes | – | – | Yes | Yes |
| Access when nobody is signed in | – | – | – | Yes | Yes (.deb) |
| Nearby computers | Yes | Yes | – | – | – |
| App lock | Yes | Yes | Yes | – | – |
| Updates | Download by hand | TestFlight | By hand (APK) or Play | Store updates it; MSI by hand | apt / by hand |

The Mac, Windows and Linux 0.3.0 builds and the Android `.apk` are on the Releases page.

### Servers

VNC servers need nothing from us. For PRP, the computer you connect to runs the Patina Remote server:

| Computer | Server | Where to get it |
|---|---|---|
| Linux, x86_64 or arm64, X11 or Wayland (wlroots desktops; GNOME and KDE through the desktop portal, **(0.2.9)**) | `patina-server` | Releases: `.deb` or `.tar.gz` |
| Mac | Built into the Mac app | Turn on Share this computer |
| Windows 11 | Built into the Windows app | Turn on Share this computer |
| Linux desktop | Also built into the Linux app | Turn on Share this computer |

On GNOME and KDE (Wayland) the server captures the screen through xdg-desktop-portal and detects this by itself
**(0.2.9)**. The first time it starts, the computer asks once: choose Share and turn on "Allow Remote Interaction".
The choice is remembered. Someone has to be signed in: the Wayland login screen itself is not served. sway, labwc and
other wlroots desktops need no question, and Xorg sessions work as before. The server (`.deb`, `.tar.gz`) and the
AppImage's share helper need `libpipewire-0.3`; see [Linux server](#linux-server).

There is no separate server download for Mac or Windows. The server listens on UDP 7300. Keep that port on your
home network or a VPN; do not open it to the internet. Setup steps: <https://patina.flower.io.vn/en/server/>.

## Install

Get the files from the [Releases page](https://github.com/32BitZ-Flower/patina-remote/releases).
[Verify them](#verify-a-download) before you install.

| Platform | File |
|---|---|
| macOS 13 or newer (Apple silicon and Intel) | `PatinaRemote-<version>-<build>-macOS.zip` |
| Windows 11 (x64) | Microsoft Store, or `PatinaRemote-<version>-x64.msi` |
| Linux x86_64 | `patina-remote_<version>-1_amd64.deb` or `PatinaRemote-<version>-x86_64.AppImage` |
| Linux arm64 (such as Raspberry Pi) | `patina-remote_<version>-1_arm64.deb` |
| Android 8 or newer (64-bit ARM) | `patina-remote-<version>.apk` |
| Linux server | `patina-server_<version>-1_<amd64 or arm64>.deb`, or `patina-server-<version>-<x86_64 or aarch64>-linux.tar.gz` |

### Install with one command

The install script downloads the latest release from this page. It checks the
signature on `SHA256SUMS` and the SHA-256 of the file, and stops if either does
not match. Then it installs the app.

```sh
# Mac and Linux: the app
curl -fsSL https://patina.flower.io.vn/install.sh | bash

# Linux: the server
curl -fsSL https://patina.flower.io.vn/install.sh | bash -s -- --server
```

```bat
:: Windows (Command Prompt)
curl -fsSL https://patina.flower.io.vn/install.cmd -o install.cmd && install.cmd && del install.cmd
```

```powershell
# Windows (PowerShell)
irm https://patina.flower.io.vn/install.ps1 | iex
```

For the Linux server the script also checks that `libpipewire-0.3` is installed (the server will not start without
it) and tells you what to install if it is missing.

To download and check the files without installing anything, add `--dry-run`
(`bash -s -- --dry-run`). Read the script first if you like:
[install.sh](https://patina.flower.io.vn/install.sh),
[install.ps1](https://patina.flower.io.vn/install.ps1).

The signature check uses minisign, OpenSSL 3 or GnuPG, whichever the computer
has. On Windows the script checks the signature itself. On a Mac with none of
these tools, it relies on the Developer ID signature and Apple notarization.

### Mac

1. Unzip `PatinaRemote-<version>-<build>-macOS.zip`.
2. Move **Patina Remote** to Applications and open it. The app is signed and notarized by Apple, so it opens without
   a warning.
3. To share this Mac, turn on Share this computer and give the Screen Recording and Accessibility permissions when
   macOS asks.

### iPhone and iPad

iOS and iPadOS 16 or newer. The app is in beta on TestFlight, where the build is still 0.2.x and cannot connect to a 0.3 server until it is updated. The TestFlight link is on the
[website](https://patina.flower.io.vn). It is not on the App Store yet.

### Android

1. Download `patina-remote-<version>.apk` on the phone.
2. Open it and allow your browser or file manager to install apps when Android asks.

The app is also in Google Play internal testing, which is not public and still has a 0.2.x build. The APK and the Play build may not update each
other. If Android refuses to install, remove the other copy first.

### Windows

0. Easiest: get it from the [Microsoft Store](https://apps.microsoft.com/detail/9N7NZNQM76M6). The steps below are for the MSI from Releases.
1. Run `PatinaRemote-<version>-x64.msi`. It installs for all users and asks for admin rights.
2. The installer is not code-signed yet, so SmartScreen warns. Check the file against `SHA256SUMS` first. Then choose
   **More info**, then **Run anyway**.

### Linux

Install the `.deb` with apt, not dpkg:

```sh
sudo apt install ./patina-remote_<version>-1_amd64.deb     # or _arm64.deb
```

Use the `./` so apt reads the local file. apt also replaces the old `ultrarust` package if it is there; `dpkg -i`
fails on such machines.

Or use the AppImage (x86_64):

```sh
chmod +x PatinaRemote-<version>-x86_64.AppImage
./PatinaRemote-<version>-x86_64.AppImage
```

### Linux server

```sh
sudo apt install ./patina-server_<version>-1_amd64.deb     # or _arm64.deb
patina-server set-password                                  # stores only a verifier
systemctl --user enable --now urp-server                    # starts with your desktop session
patina-server status                                        # port, pin, encoder, who is connected
patina-server pair                                          # QR code for the app; no password in it
```

The `.deb` pulls in `libpipewire-0.3` for you. On GNOME or KDE with Wayland, the first start asks once at the computer
(Share, and "Allow Remote Interaction"); the server then waits until you answer and remembers the choice.

As with the app, use `apt install`, not `dpkg -i`: apt replaces the old `urp-server` package if it is there.

Run the `systemctl --user` line as your desktop user, not with sudo. The server runs inside your desktop session.

The `.tar.gz` holds the same `patina-server` program for machines where you do not want the package. It has no
service file, so write one yourself. It also needs the PipeWire library first: `sudo apt install libpipewire-0.3-0t64`
(Ubuntu 24.04 or newer, Debian 13) or `libpipewire-0.3-0` (older releases), or `sudo dnf install pipewire-libs` on
Fedora. The AppImage's share helper needs it too.


```sh
tar xzf patina-server-<version>-<x86_64 or aarch64>-linux.tar.gz
install -Dm755 patina-server ~/.local/bin/patina-server
ln -sf patina-server ~/.local/bin/urp-server
~/.local/bin/patina-server set-password
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/urp-server.service <<'EOF'
[Unit]
Description=Patina Remote Server
After=graphical-session.target
PartOf=graphical-session.target

[Service]
ExecStart=%h/.local/bin/patina-server
Restart=on-failure

[Install]
WantedBy=graphical-session.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now urp-server
```

Keep the service name `urp-server`, because `patina-server update` restarts that name. A server installed this way
can update itself (see [Updates](#updates)).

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

Download Patina Remote only from this Releases page, from TestFlight or Google Play testing, or through links on
<https://patina.flower.io.vn>. We never send program files through issues, messages or email. If any check fails,
delete the file and tell us (see [Security](#security-reports)).

## Updates

| Product | How it updates |
|---|---|
| Linux server installed from the `.tar.gz` | `patina-server update` (below) |
| Linux server or app installed from a `.deb` | Download the new `.deb` and run `sudo apt install ./<file>.deb` |
| Mac, Windows, AppImage | Download the new version from Releases |
| Android | Install the new APK, or through Play for testers |
| iPhone and iPad | TestFlight |

The apps do not check for updates by themselves today. Updating a 0.2 server to 0.3 means the 0.2 apps can no longer
connect to it, so update the apps too.

`patina-server update` works like this:

1. It downloads `release.json` and its minisign signature, and checks the signature against the release key built
   into the server. An unsigned, wrongly signed or expired manifest is refused.
2. It downloads the archive for your CPU and checks its SHA-256 against the signed manifest.
3. It waits until nobody is connected (up to an hour by default). `--now --yes` cuts the session instead.
4. It keeps the old program as a `.prev` copy, puts the new one in place and restarts the service.
5. If the new server is not healthy within 30 seconds, it puts the old one back.

Other options: `--check` only looks for a newer version, and `--rollback` returns to the `.prev` copy. Nothing goes
to the network unless you run the command.

A server installed from the `.deb` will not overwrite itself. `patina-server update` then tells you which `.deb` to
get; install it with `sudo apt install ./<file>.deb`.

If the computer has no `libpipewire-0.3`, `patina-server update` refuses the new program at its `--version` check and
keeps the old one.

Test builds made before the public 0.2.7 release cannot verify the update signature. Install a current release (0.3.0) once by hand;
later updates then work.

## Supported systems

- macOS 13 or newer, Apple silicon and Intel
- iOS and iPadOS 16 or newer (TestFlight)
- Windows 11, 64-bit
- Linux x86_64 or arm64 with X11 or Wayland, including GNOME and KDE (Debian 12 or newer, Ubuntu 24.04 or newer for the .deb files)
- Android 8 or newer, 64-bit ARM

## Privacy, support and security

### Privacy

The app sends nothing to us or to anyone else. It has no account, analytics, advertising, crash reporting or
telemetry, and it connects only to the computers you add. The full policy: <https://patina.flower.io.vn/en/privacy/>.

### Support

- Help and questions: <https://patina.flower.io.vn/en/support/>
- Bugs and download problems: [open an issue](https://github.com/32BitZ-Flower/patina-remote/issues). Include your
  device, system version and app version. Never attach program files.

### Security reports

Please do not report a security problem in a public issue. Use **Report a vulnerability** on this repository's
[Security tab](https://github.com/32BitZ-Flower/patina-remote/security). Describe the problem and how to reproduce
it; do not attach binaries.

Patina Remote is an independent app. Names of other products belong to their owners.
