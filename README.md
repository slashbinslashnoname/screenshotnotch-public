<div align="center">

# Screenshot Notch

**Your Mac's notch becomes a capture studio.**

Capture, record, and beautify — all from a sleek pill that lives in the notch.

<br>

![macOS 15+](https://img.shields.io/badge/macOS-15%2B-000?style=flat-square)
![SwiftUI](https://img.shields.io/badge/SwiftUI-native-FA7343?style=flat-square)
![Sandboxed](https://img.shields.io/badge/App_Sandbox-on-4CAF50?style=flat-square)
![No telemetry](https://img.shields.io/badge/telemetry-none-blue?style=flat-square)
![No account](https://img.shields.io/badge/account-none-blue?style=flat-square)

<br>

[Download](#download) · [Features](#features) · [Privacy](PRIVACY.md) · [Support](#support)

</div>

---

## What is it

Screenshot Notch turns the black sliver at the top of your MacBook into a full-featured capture tool. Hover the notch and a pill slides out with three ways to grab the screen and three ways to record it. Click once — screen, window, or region — and a floating thumbnail drops below the notch so you can drag the file straight into Slack, Mail, Finder, or a terminal without opening a folder.

Every capture can be polished in a built-in editor with gradient backdrops, shadows, arrows, text, and more — then exported as PNG or MP4 at your display's native resolution.

## Features

### Capture anywhere

- **Full screen**, **window picker**, **region selector** for both screenshots and recordings
- **3-second countdown** before every recording, so your cursor doesn't land mid-click
- **Live mic mute** toggle alongside the stop button
- **HEVC / H.264**, 30 or 60 fps, with or without system audio and microphone
- **Multi-monitor** — the pill appears on every connected display, notched or not
- **Recent history** — your last 30 captures, one hover away, ready to drag

### Beautify in one click

- 12 gradient backdrops (sunrise, ocean, neon, and more)
- Adjustable padding, corner radius, drop shadow
- Optional faux-macOS window frame (light or dark)
- Draw arrows, rectangles, ellipses, lines, or freehand strokes
- Add text labels and drop in extra images
- Resize, recolor, and move anything you placed
- Export as PNG or MP4 at native resolution

### Your workflow, your keys

- Six global keyboard shortcuts, rebindable in Settings
- Defaults: `⌃⌥⇧3` / `⌃⌥⇧4` / `⌃⌥⇧5` for screenshots, `⌃⌥⇧6` / `⌃⌥⇧7` / `⌃⌥⇧8` for recordings
- Pick a save folder once; Screenshot Notch remembers it forever
- Lives in the menu bar, stays out of the Dock

## Screenshots

<div align="center">

| The notch widget | Beautifier editor |
| :---: | :---: |
| ![notch widget](screenshots/notch.png) | ![beautifier](screenshots/beautifier.png) |
| Hover to reveal capture and recording actions | Polish captures with gradients, shadows, and annotations |

</div>

## Requirements

- **macOS 15 Sequoia** or later
- A Mac with a **notch** — or any Mac (the pill renders on top-of-menu-bar on non-notched displays too)
- **~15 MB** disk space

## Permissions

Screenshot Notch asks for only what it needs:

| Permission | Used for |
| --- | --- |
| **Screen Recording** | Capturing pixels via ScreenCaptureKit |
| **Microphone** | Mixing your voice into video recordings (optional) |
| **A folder you pick** | Writing the captures you take |

That's it. No Full Disk Access, no Accessibility beyond Carbon's global-hotkey dispatch, no network, no camera, no contacts.

## Privacy

**Screenshot Notch never sends anything anywhere.** No servers, no analytics, no telemetry, no accounts, no cloud component. Your captures stay on your Mac, in the folder you chose, full stop.

Full details: [PRIVACY.md](PRIVACY.md).

## Download

- **Mac App Store:** *(link goes here when approved)*
- **Direct download (signed + notarized DMG):** *(link goes here with first GitHub Release)*

## Support

- Bug reports / feature requests: [open an issue](https://github.com/slashbinslashnoname/screenshotnotch-public/issues)
- Questions about privacy: also via issues, or see [PRIVACY.md](PRIVACY.md)

## Credits

Built with SwiftUI, AppKit, ScreenCaptureKit, AVFoundation, and a healthy amount of respect for the notch.

<div align="center">
<br>
<sub>Made for people who take a lot of screenshots.</sub>
</div>
