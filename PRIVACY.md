# Privacy Policy

**Last updated:** 2026-04-20
**Applies to:** Screenshot Notch for macOS (all versions, Mac App Store and direct distribution).

Screenshot Notch is designed to do everything on your Mac. Nothing you capture, record, or type into the app ever leaves your machine through us.

## TL;DR

- We do **not** collect, store, or transmit any personal data, usage data, screenshots, recordings, audio, or diagnostics.
- Screenshot Notch has **no servers, no analytics, no telemetry, no accounts, no ads, no third-party SDKs**.
- Everything the app touches stays on your device, in folders and permissions you choose.

If that's all you needed to know, you're done. The sections below describe exactly what happens on your Mac, in case you want the full picture.

## Data the app handles locally

### 1. Screenshots and screen recordings

When you trigger a capture, Screenshot Notch uses Apple's [ScreenCaptureKit](https://developer.apple.com/documentation/screencapturekit) framework to request a single frame (for screenshots) or a stream of frames (for recordings). The resulting file is written **only** to the folder you chose during onboarding — nowhere else.

You can change that folder at any time in *Settings → General → Save folder*. The app uses a macOS security-scoped bookmark so it can write to the folder you picked without gaining access to the rest of your disk.

### 2. Microphone audio (recordings only)

If you enable microphone capture in *Settings → Capture → Audio*, Screenshot Notch uses ScreenCaptureKit's built-in microphone support (macOS 15+) to mix your voice into the recording file. The audio is stored in the same file as the video, in the same folder, and is never transmitted.

macOS will prompt you for microphone permission the first time you record with the mic enabled. You can revoke it any time in *System Settings → Privacy & Security → Microphone*.

### 3. System audio (recordings only)

If you enable system-audio capture, Screenshot Notch records the audio currently coming out of your Mac alongside the video. Same file, same folder, never transmitted.

### 4. Recent captures history

Screenshot Notch keeps a local list of your most recent 30 captures so it can show them in the history strip under the notch. The list contains **only the file paths and timestamps** of captures you made yourself; it is stored in macOS `UserDefaults` under the key `screenshotnotch.recentCaptures.v1`.

If a capture file is deleted or moved, its entry drops out of the list next time the app launches. You can clear the list immediately by quitting the app and running `defaults delete com.screenshotnotch screenshotnotch.recentCaptures.v1` in Terminal.

### 5. Preferences

Your settings (default capture scope, codec, gradient preset, keyboard shortcuts, etc.) are stored in the same local `UserDefaults` database under the key `screenshotnotch.settings.v1`. No preference is ever sent off-device.

### 6. Save-folder security-scoped bookmark

macOS requires sandboxed apps like Screenshot Notch to store a cryptographic "bookmark" describing which folder you granted access to. The bookmark is stored locally under `screenshotnotch.saveFolderBookmark.v1` and only works on this Mac — it is not portable or shareable.

## Permissions the app requests, and why

Screenshot Notch asks macOS for only what it needs to do its job:

| Permission | When it's asked | Why |
| --- | --- | --- |
| Screen Recording | First capture | To let ScreenCaptureKit deliver the pixels you asked for |
| Microphone | First recording with mic enabled | To mix your voice into the video file |
| User-selected folder | Onboarding | To write capture files to the folder you pick |

The app does **not** request or use: Contacts, Calendar, Reminders, Photos, Location, Bluetooth, Accessibility (beyond what Carbon global hotkeys need for your bound shortcut keys), Camera, Full Disk Access, or the user's network.

## What we do NOT do

- We do not operate any servers. There is no cloud component, anywhere.
- We do not include any analytics, telemetry, crash-reporting, or attribution SDKs.
- We do not read, scan, or upload the contents of your captures.
- We do not share, sell, rent, or trade any data with anyone — because we don't have any.
- We do not set cookies, advertising identifiers, or persistent device identifiers.
- We do not require an account, login, or email address.

## Children's privacy

Screenshot Notch is a general-purpose macOS utility and does not knowingly collect any information from children under 13. Since we do not collect any information from anyone, children included, there is nothing to delete.

## Third-party services

Screenshot Notch does not integrate with any third-party services, SDKs, APIs, or analytics providers. The only "third party" involved in a typical session is Apple itself (macOS, ScreenCaptureKit, AVFoundation) — and Apple's own privacy policy governs that relationship.

## Distribution-channel notes

- **Mac App Store:** Apple may collect anonymous aggregate install / crash statistics under its standard App Store telemetry. That data flows from your Mac to Apple, not to us, and is governed by Apple's privacy policy.
- **Direct distribution (signed DMG):** No third party is involved at all. Gatekeeper checks the developer signature on first launch, after which the app runs fully offline.

## Changes to this policy

If the app ever starts collecting or transmitting any information, we will update this document, bump the *Last updated* date at the top, and describe the change in the release notes for that version. The Git history of this file in this repository is the authoritative change log.

## Contact

Questions about this policy can be opened as an issue on this repository:
<https://github.com/slashbinslashnoname/screenshotnotch-public>
