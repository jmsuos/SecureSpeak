<div align="center">

<img src="docs/readme/logo.png" alt="SecureSpeak" width="200">

# SecureSpeak

**Voice and text chat like TeamSpeak, end-to-end encrypted.**
<br>
No accounts: pick a nickname and connect. The server relays encrypted packets and can never hear, read or fake anything.

[![Latest release](https://img.shields.io/github/v/release/jmsuos/SecureSpeak?label=release&color=2f80ff&style=for-the-badge)](https://github.com/jmsuos/SecureSpeak/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/jmsuos/SecureSpeak/total?color=6aa8ff&style=for-the-badge)](https://github.com/jmsuos/SecureSpeak/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-14223b?style=for-the-badge)](LICENSE)
<br>
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0f1a2e?style=flat-square&logo=windows11&logoColor=white)
![macOS 11+](https://img.shields.io/badge/macOS-11%2B-0f1a2e?style=flat-square&logo=apple&logoColor=white)
![Ubuntu / Mint / Debian](https://img.shields.io/badge/Linux-Ubuntu%20%2F%20Mint%20%2F%20Debian-0f1a2e?style=flat-square&logo=linux&logoColor=white)
![Go 1.24+](https://img.shields.io/badge/Go-1.24%2B-0f1a2e?style=flat-square&logo=go&logoColor=white)
![E2E encrypted](https://img.shields.io/badge/E2E-AES--256--GCM%20%C2%B7%20Ed25519-0f1a2e?style=flat-square&logo=letsencrypt&logoColor=white)

### [⬇️ Download the latest version](https://github.com/jmsuos/SecureSpeak/releases/latest)

[Download](#-download) ·
[Getting started](#-getting-started) ·
[Features](#-features) ·
[What's new](#-whats-new) ·
[Building](#-building-from-source) ·
[🇳🇱 Nederlands](#-nederlands)

</div>

---

## ✨ At a glance

<table>
<tr>
<td width="33%" valign="top">

### 🔒 Encrypted end to end
Voice, text, files, avatars and screen shares are encrypted on your device and signed. The server only forwards ciphertext.

</td>
<td width="33%" valign="top">

### 🎙️ Sounds great
Opus voice with WebRTC noise suppression, push-to-talk or voice activation, whisper lists and per-user volume up to 300%.

</td>
<td width="33%" valign="top">

### 🖥️ Share your screen
Up to 4K and 60 fps, GPU-encoded H.264 or VP9, with system audio on Windows. Watch in a window, picture-in-picture or inside the app.

</td>
</tr>
<tr>
<td valign="top">

### 🛡️ Roles like TeamSpeak
An owner key instead of an admin password, roles with power levels, 24+ permissions, privilege keys, kicks and bans.

</td>
<td valign="top">

### 📺 Watch together
Watch YouTube in sync with your channel, share files by drag and drop, and see image and video previews inline.

</td>
<td valign="top">

### 🔄 Updates itself
Checks GitHub for new releases and installs them only with a valid Ed25519 signature. Reconnects by itself when the line drops.

</td>
</tr>
</table>

<p align="center">
  <img src="docs/readme/screenshot.png" alt="SecureSpeak: a channel with chat, end-to-end encrypted" width="100%">
</p>

## 📦 Download

| Component | Platform | File |
|---|---|---|
| 🪟 Client | Windows 10/11 | `SecureSpeak-Setup-<version>.exe` installer, or `SecureSpeak-<version>-portable.exe` |
| 🍎 Client | macOS 11+ (Apple silicon and Intel) | `SecureSpeak-<version>-macos.dmg` |
| 🐧 Client | Ubuntu, Linux Mint, Debian (amd64/arm64) | `securespeak_<version>_amd64.deb`, or the portable binary + `install-client.sh` |
| 🗄️ Server | Linux (amd64/arm64) | `securespeak-server` + `install-server.sh` |

All files are on the [Releases](https://github.com/jmsuos/SecureSpeak/releases) page, together with a signed `SHA256SUMS` (see [Release signing](#-release-signing)).

## 🚀 Getting started

### 🗄️ Server (Linux)

```sh
cd linux-server
sudo ./install-server.sh        # systemd service; prints the owner key + fingerprint
# or for a quick test:  ./securespeak-server -data ./data
```

On first start the server prints a **one-time owner key** like `SS-ABCD-EFGH-…`. It's also stored in `data/owner-token.txt` until used, and `securespeak-server -owner-token` shows it again. Connect with the client, click **Privilege key** in the toolbar and paste it. You're now the owner.

Open **TCP and UDP 9987**. If UDP is blocked, voice falls back to TCP automatically.

<details>
<summary><b>Server options and flags</b></summary>

<br>

`data/config.json` has these options: `name`, `welcome_message`, `max_clients`, `allow_temp_channels`, `allow_whisper`, `allow_file_transfer`, and `advertise_udp_port` for NAT. The `allow_*` switches are global: they override role permissions.

| Flag | What it does |
|---|---|
| `-data <dir>` | where the server keeps its data |
| `-fingerprint` | prints the server's certificate fingerprint |
| `-owner-token` | shows the unused owner key again |
| `-reset-owner` | if the owner lost their identity: removes the owner and prints a new owner key |
| `-set-server-password` / `-clear-server-password` | sets or removes the server password |

</details>

<details>
<summary><b>Upgrading an older server</b></summary>

<br>

**From 3.0:** 3.1 and later are compatible with 3.0 apps and servers. Screen share and changing the password from the app need the server updated as well. On first start, the server adds the new permissions to existing roles: "Share screen" for roles that can speak, and "Change the server password" for roles that can edit the server.

**From 2.x:** clients and servers must both be 3.0 or later, because the protocol now authenticates identities. The old admin password no longer exists. On first start after the upgrade, the server creates an owner key; get it with:

```sh
sudo -u securespeak securespeak-server -data /var/lib/securespeak -owner-token
```

Channels, bans, config and the certificate are kept.

</details>

### 🪟 Windows client

Download **`SecureSpeak-Setup-<version>.exe`** from the [Releases](https://github.com/jmsuos/SecureSpeak/releases) page and run it.

- **Where it installs:** in your user profile (`%LOCALAPPDATA%\Programs\SecureSpeak`), with no administrator rights needed. Choose "Install for all users" in the first dialog to use Program Files instead.
- **What it adds:** a Start menu entry and an entry in *Settings → Apps*. A desktop icon and starting SecureSpeak when you sign in are optional.
- **Updating:** SecureSpeak updates itself (*Settings → About SecureSpeak*). Running a newer setup by hand also works. Either way your settings are kept.
- **Uninstalling:** this asks whether to also delete your settings and identity key. Keep them if you want to keep your identity and server roles.
- **Portable version:** `SecureSpeak-<version>-portable.exe` runs without installing.

The app opens in its own window using Edge, which ships with Windows. Allow microphone access the first time. Settings and your identity key (encrypted with your Windows login) are stored in `%APPDATA%\SecureSpeak`. Starting it again while it's running just reopens the window.

> [!NOTE]
> Releases aren't code-signed yet, so Windows SmartScreen shows "Windows protected your PC" the first time: choose *More info → Run anyway*.

### 🍎 macOS client

Download **`SecureSpeak-<version>-macos.dmg`** from the [Releases](https://github.com/jmsuos/SecureSpeak/releases) page, open it and drag **SecureSpeak** to **Applications**.

- **Supported Macs:** macOS 11 or newer. One app runs natively on both Apple silicon and Intel.
- **The window:** uses Chrome, Edge, Brave, Vivaldi or Chromium when one is installed. Otherwise it opens as a Safari tab.
- **Where data lives:** settings and the identity key are in `~/Library/Application Support/SecureSpeak`.
- **Updating:** SecureSpeak updates itself (*Settings → About SecureSpeak*) when it's in Applications.
- **Global push-to-talk:** set a key (or a mouse side button) in *Settings → Audio & voice*. macOS asks you to allow SecureSpeak under *System Settings → Privacy & Security → Input Monitoring*. After that, push-to-talk also works while another app is in front.

> [!NOTE]
> Releases aren't signed with an Apple Developer ID yet, so macOS blocks the first start ("can't be opened" / "Apple could not verify"). Open *System Settings → Privacy & Security*, scroll down and choose **Open Anyway** next to SecureSpeak, then start it again. You only need to do this once. The app is signed ad hoc, and every download is checked against the signed `SHA256SUMS`.

### 🐧 Linux client (Ubuntu / Mint / Debian)

```sh
sudo apt install ./securespeak_<version>_amd64.deb   # adds "SecureSpeak" to the menu
# or without root:  ./install-client.sh              (installs to ~/.local)
```

The window uses Chrome, Chromium, Edge or Brave when one is installed. Snap versions work too. Otherwise it falls back to a dedicated Firefox profile. Settings and the identity key live in `~/.config/SecureSpeak`, and received files go to `~/Downloads/SecureSpeak`.

**Global push-to-talk on Linux:**
- **Linux Mint (X11):** works out of the box.
- **Ubuntu on Wayland:** Wayland doesn't let apps read keys globally. Run `sudo usermod -aG input $USER` and log out and in, after which SecureSpeak reads key state directly from the input devices. This lets programs running as your user see keyboard input, so only do it on a machine you trust.
- **Without either:** use the push-to-talk button in the window, or voice activation.

## 🧭 Features

<p align="center">
  <img src="docs/readme/banner-wide.jpg" alt="" width="100%">
</p>

<table>
<tr>
<td width="50%" valign="top">

#### 🎙️ Voice
Opus, voice activation with a live meter, push-to-talk with release delay, or always on. Mute, deafen, per-user volume (0–300%) and "mute for me". Talking indicators, a jitter buffer, a limiter, device selection, a "hear myself" test and notification sounds.

</td>
<td width="50%" valign="top">

#### 🤫 Whisper
Whisper lists made of users (remembered by fingerprint) and/or channels (by name), each with an optional global hotkey and a toolbar button. Right-click any user or channel to add it to a list. Purple rings and the status bar show who is whispering to you.

</td>
</tr>
<tr>
<td valign="top">

#### 📁 Channels
Nested, with password, topic, description, user limit and an icon (27 built in, or your own `.png`/`.ico`). Permanent channels are made by admins; temporary ones by anyone, and they disappear when empty. Default channel and drag-and-drop moving.

</td>
<td valign="top">

#### 💬 Text and files
Channel, server-wide and private chat, pokes and clickable links (they open in your normal browser). Paste screenshots with **Ctrl+V** or drop files anywhere. Images and MP4/WebM videos preview inline. Received files are never run automatically.

</td>
</tr>
<tr>
<td valign="top">

#### 🖥️ Screen share
Sharp (15 fps), Smooth (30 fps), Gaming (60 fps) or Custom up to 4K and 25 Mbit/s. H.264 on the GPU (NVENC, Quick Sync, AMF) or VP9 in software, falling back automatically for older viewers. System audio on Windows.

</td>
<td valign="top">

#### 🎨 Make it yours
10 color themes based on the logo, your own avatar, your own entrance and exit sounds, a leave message, and replacements for the app's own sounds.

</td>
</tr>
</table>

### 🛡️ Roles and permissions

*Admin → Roles & permissions* has three tabs:
- **Roles:** create, edit and delete roles. Each has a name, color, power and permission checkboxes.
- **Members:** everyone who has a role, online or offline, with role editing.
- **Privilege keys:** create and revoke one-time keys for a role.

Right-click a user and choose **Roles…** to assign roles directly. Everyone gets the editable default role "Guest"; "Server Admin" (power 100) and "Moderator" (power 50) are created for you.

| Group | Permissions |
|---|---|
| Channels | create temporary or permanent channels, edit or delete any channel, join any channel (ignoring password and limit), set channel icons |
| Voice & chat | speak, whisper, share screen, watch YouTube together, channel/server/private chat, poke, send files |
| Moderation | move, kick from channel, kick from server, server-mute, ban, view ban list and unban |
| Administration | assign roles, manage roles, create privilege keys, edit server name and welcome message, change the server password, view the server logs |

The server enforces these rules:
- You can only act on users whose power is **lower** than yours.
- You can only hand out or edit roles below your own power.
- You can never grant a permission you don't have yourself.
- The **owner** has every permission and can't be moderated by anyone.

Bans block both the IP address and the identity key. **Identity** is shown with fingerprints, "verified" marks, and a warning when a known nickname shows up with a different key.

## 🆕 What's new

### 3.11
- **macOS client:** a universal app (Apple silicon and Intel) as a `.dmg`, with global push-to-talk (keys and mouse side buttons, after allowing Input Monitoring) and automatic updates like on Windows and Linux. See [macOS client](#-macos-client) for the first start.

<details>
<summary><b>Earlier versions (3.0 – 3.10)</b></summary>

### 3.10
- **See which version others use.** A user's info panel (click their name) shows their app and platform, for example **Win64 · v3.10.0** or **Linux x64 · v3.9.0**. You also see it when you hover over a name in the channel tree.
  - **Update label:** when someone runs an older version than the latest release, the panel adds *UPDATE AVAILABLE*.
  - **Server logs:** the logs record the version of every connection.
  - **Self-reported:** the version is reported by each app itself, like in TeamSpeak. It's shown for information and isn't checked.

### 3.9
- **Screen shares open in their own window.** Clicking **LIVE** opens the stream in a separate window that you can resize or move to another monitor. It remembers its size and position, and closing it stops watching.
- **Two other options**, set in *Settings → Appearance → Screen shares*: **picture-in-picture** (a small window that stays on top of everything) and **inside the app** (the previous behavior).
- **Switching while you watch:** buttons above the stream move it between window, picture-in-picture and the app. The stream keeps playing, and nothing is downloaded or decrypted twice.

### 3.8
- **10 color themes** (*Settings → Appearance*), based on the logo: SecureSpeak Navy (the new default), Midnight Shield, Bandana Red, Pin-up Retro, Espresso, Deep Ocean, Steel, Graphite Classic (the original look), and two light themes, Silver Rim and Pin-up Daylight. Each has a live preview, applies at once and is remembered.

### 3.7
- **Server password in Edit server:** set, change or remove it in the same window as the server name and welcome message.
- **Choose the quality when you share:** clicking **Share screen** asks for Sharp, Smooth, Gaming or Custom and whether to use the GPU, then lets you pick the screen. Your last choice is remembered.
- **Server logs** (*Admin → Server logs*): the last 5000 log lines, kept across restarts, with live updates, a filter and a download button. Stored in `/var/lib/securespeak/logs/`, rotated at 5 MB. A new permission, *View the server logs*, is given automatically to roles that can edit the server.

### 3.6
- **Screen share quality:** Sharp (15 fps, for text and code), Smooth (30 fps, the new default), Gaming (60 fps at 10 Mbit/s) or Custom (5–60 fps, 720p up to 4K or your screen resolution, 1–25 Mbit/s).
- **GPU encoding:** screen shares are encoded as H.264 on the graphics card (NVIDIA NVENC, Intel Quick Sync, AMD AMF), so the processor stays free. Without a suitable GPU, or with the option off, SecureSpeak uses VP9 in software.
- **Works with older viewers:** viewers tell the sharer which formats they can decode. If someone on an older version watches, the share switches to VP9 so everyone can see it.
- **Bandwidth:** each viewer receives the chosen bitrate through the server. For example, 10 Mbit/s is about 4.5 GB per hour per viewer.

### 3.5
- **Automatic reconnect.** If the connection drops (internet trouble, or the server restarting for an update), SecureSpeak reconnects by itself and puts you back in your channel, including a password-protected channel you joined in this session.
  - It retries after 1, 2, 5, 10, 20 and 30 seconds, then every minute. The chat shows one line ("Connection lost · reconnecting automatically"), the status bar shows the countdown, and **Try now** and **Cancel** are on the start screen.
  - It doesn't reconnect after you disconnect yourself, a kick or a ban, a wrong password, or a changed server certificate. You can switch it off in *Settings → Profile & security*.
- **No more "ghost" users.** When you reconnect, the server replaces your old connection right away instead of showing you twice until it times out.

### 3.4
- **Watch YouTube together:** click **Watch together** and paste a YouTube link. Everyone in your channel gets an invite and watches in sync; the person who started the video controls play, pause and seeking, and everyone has their own volume.
  - The video plays in YouTube's official player, so YouTube's ads apply. Click **YouTube sign-in** to sign in inside the SecureSpeak window: with YouTube Premium there are no ads.
  - The sync messages are end-to-end encrypted. The video itself streams from YouTube, which sees who watches what, just like on youtube.com.
  - Who can start a video is set by the new permission *Watch YouTube together* (on for everyone by default).
- **Your own entrance and exit sounds** (*Settings → Sounds*): a `.wav` or `.mp3` of at most 512 KB and 10 seconds, sent end-to-end encrypted. Anyone can switch other people's sounds off.
- **Leave message**, like TeamSpeak: "Sanne disconnected (Goodnight!)", sent end-to-end encrypted.
- **Replace the app's own sounds** (connect, message, poke, someone joins and more) with your own files. This only changes the sounds on your computer.

### 3.3
- **Channel icons:** right-click a permanent channel and choose **Set channel icon…**, or click **Icon** in the channel info. Pick one of 27 built-in icons or upload a `.png` or `.ico` (scaled down to at most 64×64). Only roles with the new permission *Set channel icons* can set them. Uploads are checked and re-encoded by the server, so only plain image pixels are stored. Temporary channels don't get icons.

### 3.2
- **New look (3.2.1):** a new logo, and a microphone-shield app icon for the installer, the exe, the Start menu, the Linux menu and the window.
- **Automatic updates.** SecureSpeak checks GitHub for a new release when it starts and every 6 hours, and offers **Install and restart**.
  - **Checked before installing:** every download is checked against the release's `SHA256SUMS` (and the SHA-256 that GitHub reports for the file).
  - **Signed releases (3.2.2):** `SHA256SUMS` is signed with the project's release key (Ed25519), so even someone who took over the GitHub account couldn't push a fake update.
  - **How it installs:** the Windows setup runs silently, the portable exe and the `~/.local` Linux binary are swapped in place, and the `.deb` is installed with `pkexec`.
- **About SecureSpeak** (*Settings → About SecureSpeak*) shows your version, checks for updates and shows what's new. You can switch automatic checks off there.
- **Quit button.** The ⏻ button at the top right (or **Ctrl+Q**) disconnects, closes the window and stops SecureSpeak.

### 3.1
- **Screen share**, end-to-end encrypted and signed like voice. Others click the red **LIVE** badge (or *Watch screen*) to watch. The server only forwards it to the people actually watching.
- **Screen share sound (3.1.1):** stereo Opus at 128 kbit/s with a volume slider per viewer. On Windows, switch on **"Also share system audio"**; on Linux the browser engine only supports sound for browser tabs.
- **Paste and drop files:** **Ctrl+V** sends a copied screenshot or file, or drop files anywhere on the window.
- **Image and video previews:** images (up to 16 MB) and MP4/WebM videos (up to 64 MB) show inline in the chat and stay in a private cache until you click **Save**.
- **Server password from the app:** *Admin → Server password…*, with the new permission "Change the server password".

### 3.0
- **Owner key instead of an admin password.** Whoever redeems the one-time owner key becomes the permanent **server owner**, recognized by their identity key.
- **Roles and permissions** like TeamSpeak's server groups, with colors, power levels and permissions.
- **User actions from the right-click menu:** roles, move, server-mute, kick and ban, shown only when you're allowed.
- **Privilege keys** hand out any role, once.
- **Owner protection.** Nobody but the owner can kick, ban, mute, move or change the roles of the owner.

### 2.0
Opus voice, WebRTC noise suppression, whisper, E2E file transfer, avatars, signed voice packets (anti-spoofing) and the Linux client.

</details>

## 🔐 Security and privacy

| What | How |
|---|---|
| Identity | Ed25519 key per installation. On Windows it is DPAPI-encrypted; on Linux and macOS it is a 0600 file. |
| Session | A fresh X25519 key per connection, signed by the identity key |
| Login / roles | Each connection proves possession of the identity key by signing TLS exported keying material, which is unique to that connection. Copying someone's public key or replaying their login gets you nothing. Roles are stored per identity key on the server. Privilege keys are 160-bit random, stored only as SHA-256 hashes, and work once. |
| Pairwise keys | X25519 → HKDF-SHA256 → AES-256-GCM |
| Voice | Opus frames are encrypted with **AES-256-GCM** using a random per-speaker key. That key goes only to channel members and is **rotated when anyone leaves**. Whisper uses a separate key sent only to the whisper targets, and a new one whenever the target set changes. |
| Voice authenticity | Every packet is **Ed25519-signed** over the sender id and ciphertext, and checked before decryption. The whisper flag is inside the encrypted part, so the server can't flip it. |
| Text, pokes, avatars | Each message gets its own random AES-256 key, wrapped per recipient and bound to the ciphertext, sender and recipient |
| Screen share | Video frames are encrypted with the speaker's AES-256-GCM channel key and **Ed25519-signed**, so only channel members can decrypt them and nobody can inject frames. They are relayed only to subscribed viewers in the same channel. |
| Previews | Served locally only if the content sniffs as PNG, JPEG, GIF, WebP, BMP, MP4 or WebM, with a sandboxing Content-Security-Policy. HTML and SVG never render. |
| Files | A random AES-256-GCM key per transfer *and* recipient, with chunk nonces bound to the transfer id. Flow control keeps at most 1.5 MB in flight. A SHA-256 check runs at the end. Names are sanitized, so paths and reserved names are stripped. |
| Transport | TLS 1.3 with the certificate pinned on first use. UDP datagrams carry a second AES-256-GCM layer with replay protection. |
| Local UI | The UI listens only on 127.0.0.1 with a random token, a strict Content-Security-Policy, Host and Origin checks, and no remote content |

> [!IMPORTANT]
> **What the server can see:** IP addresses, nicknames, public keys, channel membership, who talks or whispers to whom and when, who shares and watches a screen, and file and frame sizes. It can't see any voice, text, picture or file content.
>
> **Verify fingerprints once** with the people you talk to, in person or by phone. That rules out a server swapping in its own keys (a man-in-the-middle attack).

Found a security problem? Please report it privately as described in [`SECURITY.md`](SECURITY.md).

### 🔏 Release signing

Updates are only installed when `SHA256SUMS` carries a valid signature by a key listed in [`internal/update/signing-keys.pem`](internal/update/signing-keys.pem). The release workflow signs it with the `UPDATE_SIGNING_KEY` Actions secret and then checks the signature with the app's own code. Publishing a release fails if the key is missing or doesn't match.

To check a download yourself (OpenSSL 3):

```sh
grep -v '^#' signing-keys.pem > key.pub     # the public key from the repository
base64 -d SHA256SUMS.sig > sig.bin
openssl pkeyutl -verify -pubin -inkey key.pub -rawin -in SHA256SUMS -sigfile sig.bin
sha256sum -c --ignore-missing SHA256SUMS
```

## 🚧 Known limitations

- The Windows client has not yet been run on real Windows hardware by the developer. The audio path is shared with the tested Linux and Chrome build, but please report problems.
- File transfers go through the server live (nothing is stored), so the sender must stay online until recipients finish downloading.
- Releases aren't code-signed for Windows or notarized for macOS yet (see the notes above).
- Not built yet: a server-side channel file browser, recording and a tray icon.

## 🔨 Building from source

Go 1.24+ only. No cgo and no third-party modules.

```sh
./build.sh            # all targets into dist/ (.deb needs dpkg-deb)
./build.sh linux      # only Linux client, server and .deb packages
go test -race ./...   # crypto, protocol and full client↔server tests
```

**Releases are built by GitHub Actions** ([`.github/workflows/build.yml`](.github/workflows/build.yml)).
- **Every push:** runs the tests and builds everything, including the Windows installer with Inno Setup on a Windows runner. The installer is smoke-tested by a silent install, launching the app, a single-instance check and an uninstall.
- **Publishing a release:** create a version tag, either on GitHub (*Releases → Draft a new release*, a new tag such as `v3.11.5` on `main`) or with git: `git tag v3.11.5 && git push origin v3.11.5`. Within a few minutes the workflow attaches the installers, portable exe, `.dmg`, `.deb` packages and Linux tarballs to the release. Bump `VERSION` for the next development builds.

```
cmd/securespeak          client (Windows, macOS, Linux)
cmd/securespeak-server   server
internal/proto           wire protocol
internal/e2e             end-to-end crypto (identities, sender keys, signatures, files)
internal/server          server (roles.go: roles, permissions, privilege keys, owner)
internal/client          client core: sessions, keys, whisper, files, avatars
internal/hotkey          global hotkeys (Windows GetAsyncKeyState; Linux evdev / X11; macOS)
internal/platform        OS integration (DPAPI, app window, folders, links)
internal/update          update checks and signature verification
internal/ui              local bridge (HTTP, SSE, WebSocket) + web UI, audio engine, worklets
installer/               Windows installer (Inno Setup) and macOS app bundle
deploy/                  server install, systemd unit, updater, AWS template
```

### 🧩 How the client is built

The Go core does networking, all cryptography, whisper and file logic, and global hotkeys. The interface and audio run in an app window. Audio capture, WebRTC processing, Opus encoding/decoding (WebCodecs) and playback (AudioWorklet) happen there, and only encoded frames pass to the core over a local WebSocket. This gives real Opus and high-quality noise suppression with no C libraries, and the same audio code on every platform.

If a browser lacks the WebCodecs Opus encoder, which is only the case for very old versions, the client falls back to 24 kHz ADPCM automatically.

### ☁️ Automatic server updates from GitHub

When a release is published, the build can update your server through **AWS Systems Manager**, without SSH, open ports or stored AWS keys.
- **Signing in:** GitHub signs in to AWS with OIDC, and only for release tags of this repository.
- **What it may do:** run one fixed command on one server, `securespeak-update VERSION`.
- **Checks on the server:** the release signature and checksums, so it never installs anything unsigned and never downgrades.

<details>
<summary><b>One-time setup</b></summary>

<br>

1. **On the server**, install the updater and record the version you're on now:
   ```sh
   curl -fsSL https://raw.githubusercontent.com/jmsuos/SecureSpeak/main/deploy/update-server.sh | sudo install -m 0755 /dev/stdin /usr/local/sbin/securespeak-update
   echo 3.10.1 | sudo tee /var/lib/securespeak/.installed-version   # the version that is running now
   ```
   New installs with `install-server.sh` include the updater already. You can also run it by hand: `sudo securespeak-update`.
2. **In AWS:** create a CloudFormation stack from [`deploy/aws/securespeak-deploy.yaml`](deploy/aws/securespeak-deploy.yaml) in the server's region, choosing your instance.
   - **What it creates:** the GitHub sign-in provider, a deploy role limited to this repository's release tags, the `SecureSpeak-Update` command and, optionally, an instance role for Systems Manager.
   - **Instance role:** if the server has no IAM role yet, attach the created `SecureSpeak-Server-SSM` profile (*EC2 → the instance → Actions → Security → Modify IAM role*). If it has one, add `AmazonSSMManagedInstanceCore` to it.
   - **Check:** the server shows as *Online* under *Systems Manager → Fleet Manager*. Ubuntu on AWS has the SSM agent preinstalled.
3. **In GitHub:** go to *Settings → Secrets and variables → Actions → Variables* and add the stack outputs `AWS_DEPLOY_ROLE_ARN`, `AWS_REGION` and `AWS_INSTANCE_ID`.

From then on, every published release ends with a **deploy** job that updates the server and shows its output. People on the server are disconnected for a moment, and their apps reconnect automatically. Without the variables, the deploy job is skipped.

</details>

## 📜 License

SecureSpeak is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License, version 3** as published by the Free Software Foundation. See [`LICENSE`](LICENSE) for the full text.

In short: you may use, study, share and change it. If you distribute it, or a modified version, you must provide the source code under the same license.

---

## 🇳🇱 Nederlands

<p align="center">
  <img src="docs/readme/banner.jpg" alt="" width="100%">
</p>

**SecureSpeak** is spraak- en tekstchat zoals TeamSpeak, end-to-end versleuteld. Geen accounts: kies een bijnaam en maak verbinding. De server stuurt alleen versleutelde pakketten door en kan niets horen, lezen of vervalsen. Met Opus-spraak en ruisonderdrukking, fluisteren, scherm delen tot 4K/60 fps, samen YouTube kijken, bestanden delen en rollen en rechten zoals in TeamSpeak.

### 📦 Downloaden
Alles staat bij [Releases](https://github.com/jmsuos/SecureSpeak/releases/latest), met een ondertekende `SHA256SUMS`:
- **Windows 10/11:** `SecureSpeak-Setup-<versie>.exe` (installeert in je gebruikersprofiel, zonder beheerdersrechten) of `SecureSpeak-<versie>-portable.exe`. Zie je *"Windows heeft uw pc beschermd"*? Kies *Meer informatie → Toch uitvoeren*.
- **macOS 11+:** `SecureSpeak-<versie>-macos.dmg`, en sleep SecureSpeak naar *Apps*. De eerste keer: *Systeeminstellingen → Privacy en beveiliging → Open toch*.
- **Ubuntu / Mint / Debian:** `sudo apt install ./securespeak_<versie>_amd64.deb`.
- **Server (Linux):** `securespeak-server` met `install-server.sh`.

### 🚀 Aan de slag
1. **Server:** draai `sudo ./install-server.sh`. Bij de eerste start toont de server een **eenmalige eigenaarssleutel** (`SS-ABCD-EFGH-…`). Zet **TCP en UDP 9987** open.
2. **Client:** start SecureSpeak, kies een bijnaam en maak verbinding met je server.
3. **Eigenaar worden:** klik in de werkbalk op **Privilege key** en plak de eigenaarssleutel.
4. **Vingerafdrukken controleren:** vergelijk ze één keer met de mensen met wie je praat, persoonlijk of telefonisch. Zo kan de server geen eigen sleutels tussenvoegen.

SecureSpeak werkt zichzelf bij en installeert alleen updates met een geldige Ed25519-handtekening. De interface is in het Engels.

### 📜 Licentie
[GPL-3.0](LICENSE). Je mag SecureSpeak gebruiken, bestuderen, delen en aanpassen. Verspreid je het (of een aangepaste versie), dan moet de broncode onder dezelfde licentie beschikbaar zijn.

<div align="center">

<br>

<img src="docs/readme/logo.png" alt="" width="64">

<sub>Copyright © 2026 J.M. Suos and SecureSpeak contributors · [GPL-3.0 license](LICENSE)</sub>

</div>
