<div align="center">

# 🎵 Advanced Tuna Widgets

**Advanced OBS Browser Source widgets for [Tuna](https://github.com/univrsal/tuna)** — a persistent now-playing overlay and an auto-hiding toast, with cover-art retry logic and gap-free progress tracking.

![Version](https://img.shields.io/badge/VERSION-v1.0.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/LICENSE-MIT-a4e400?style=for-the-badge)
![OBS Studio](https://img.shields.io/badge/OBS-STUDIO-303030?style=for-the-badge)
![Requires Tuna](https://img.shields.io/badge/REQUIRES-TUNA%20PLUGIN-1DB954?style=for-the-badge)
![Built with Claude](https://img.shields.io/badge/BUILT%20WITH-CLAUDE-D97757?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRS-WELCOME-brightgreen?style=for-the-badge)

<!--
  Once this repo has some history, you can also add live badges (same
  for-the-badge style) like:
  ![Stars](https://img.shields.io/github/stars/Jayconius/advanced-tuna-widgets?style=for-the-badge)
  ![Issues](https://img.shields.io/github/issues/Jayconius/advanced-tuna-widgets?style=for-the-badge)
  ![Last Commit](https://img.shields.io/github/last-commit/Jayconius/advanced-tuna-widgets?style=for-the-badge)
-->

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Requirements](#-requirements)
- [Download](#-download)
- [Setup](#-setup)
- [Advanced: OBS reload settings](#-advanced-shutdown-source-when-not-visible--refresh-browser-when-scene-becomes-active)
- [Features](#-features)
- [Known Limitations](#-known-limitations)
- [License](#-license)
- [Disclaimer](#-disclaimer)

---

## 📖 Overview

Two lightweight OBS Browser Source overlays that show your currently playing
track via the [Tuna](https://github.com/univrsal/tuna) OBS plugin — no
Twitch/Spotify API keys, no extra software, just Tuna's local HTTP endpoint.

| File | What it does |
|---|---|
| `widget-onscreen.html` | A **persistent** overlay — cover art, title, artist, and a live progress bar, always on screen. Good for a permanent corner overlay. |
| `widget-timer.html` | A **toast-style** overlay — pops in when a track starts, stays for a few seconds, then automatically fades out until the next track change. Good for a "Now Playing" notification instead of a permanent fixture. |

Both pull from the same Tuna data and share the same underlying logic
(cover-art loading, progress tracking, etc.) — the only real difference is
whether the widget stays visible or auto-hides.

---

## ✅ Requirements

- [OBS Studio](https://obsproject.com/)
- The [Tuna plugin](https://github.com/univrsal/tuna) installed and
  configured with a media source (YouTube Music Desktop, Spotify, MPD, VLC,
  etc.)
- Tuna's local HTTP server enabled (default: `http://localhost:1608`) — this
  is what the widgets poll for track info. If you've changed Tuna's port,
  update `FETCH_URL` near the top of the `<script>` block in each file to
  match.

---

## ⬇️ Download

**Option A — Latest release (recommended):**

Go to the [Releases page](https://github.com/Jayconius/advanced-tuna-widgets/releases/latest)
and download `widget-onscreen.html` and `widget-timer.html` from the
**Assets** section. This gives you a stable, versioned copy that won't
change out from under you — the safest option for most people.

**Option B — Direct file download (always the latest `main` branch):**

Right-click a link below → *Save Link As…* → save it somewhere you'll
remember (e.g. alongside your other OBS overlay files). Note this always
points at the newest code on `main`, which may be ahead of the latest
tagged release:

- [⬇ widget-onscreen.html](https://raw.githubusercontent.com/Jayconius/advanced-tuna-widgets/main/widget-onscreen.html)
- [⬇ widget-timer.html](https://raw.githubusercontent.com/Jayconius/advanced-tuna-widgets/main/widget-timer.html)

**Option C — Download the whole repo as a ZIP:**

Click the green **`<> Code`** button at the top of this repo → **Download ZIP**
→ extract it anywhere.

**Option D — Clone with Git:**

```bash
git clone https://github.com/Jayconius/advanced-tuna-widgets.git
```

---

## 🛠️ Setup

1. In OBS, add a new **Browser Source** to your scene.
2. Check **Local File**, then browse to wherever you saved
   `widget-onscreen.html` or `widget-timer.html`.
3. Set **Width** and **Height** (800×600 is a reasonable starting point —
   resize/scale the source afterward to fit your layout).
4. Click OK.

---

## ⚙️ Advanced: "Shutdown source when not visible" / "Refresh browser when scene becomes active"

<details>
<summary><strong>Click to expand</strong> — read this if your progress bar resets or jumps when switching OBS scenes</summary>

<br>

These are two checkboxes in OBS under **Sources → (right-click your widget
source) → Properties**, below the Width/Height fields:

- **Shutdown source when not visible** — when checked, OBS completely
  closes the browser process behind this source whenever its scene isn't
  the active one, and starts a brand new one when you switch back. This
  saves CPU/memory while the source is off-screen, but it means nothing
  is running at all in the meantime — no polling, no tracking, nothing —
  until it restarts.
- **Refresh browser when scene becomes active** — when checked, OBS
  forces the page to reload every time you switch to that scene, even if
  the browser process was still running in the background the whole time.

Either one on its own causes a full page reload on scene switch, which
resets the widget's progress tracking back to nothing. The widget does
try to catch up immediately (it asks Tuna for the current position right
away, rather than waiting), but **how reliable that catch-up is depends
on your media source** — this is a limitation of what Tuna itself reports,
not something the widget can fully work around:

- **Spotify** tends to report position reliably and consistently, so the
  catch-up is generally quick and accurate.
- **Other sources (e.g. YouTube Music Desktop)** can be slower or
  inconsistent about reporting the real position right after a reload, so
  you may see a more noticeable jump or delay before it catches up.

So, in Properties:

- **Leave both unchecked** for a completely gap-free progress bar across
  scene switches, at the cost of a small amount of background CPU usage
  (the widget keeps polling Tuna even while its scene isn't active). This
  is the only way to guarantee accuracy regardless of which media source
  you're using.
- **Leave them checked** if background CPU usage matters more to you —
  just be aware the catch-up on scene switch may be brief and accurate
  (Spotify) or more noticeably off for a moment (other sources), depending
  on how reliably your source reports position to Tuna.

There's no way to get a fully gap-free bar *and* keep these settings on —
a fully shut-down browser process has no code running in it to check
anything until it restarts.

</details>

---

## ✨ Features

| Feature | What it does |
|---|---|
| 🖼️ **Cover art retries** | If Tuna's local cover file is still being written when a track changes, the widgets retry loading it a few times, a few seconds apart, rather than showing a broken image. |
| 🔁 **Self-healing** | If every retry attempt fails, the widget doesn't give up permanently — it tries again automatically on the next poll instead of getting stuck. |
| 📈 **Progress smoothing** | Between Tuna updates, progress is interpolated client-side for a smooth-looking bar rather than visibly stepping. |
| 🛡️ **Glitch tolerance** | A single reading that looks like an unexpected backward jump in progress (for the same track) is ignored once rather than immediately trusted, guarding against a stray bad reading resetting the display. |
| ⏱️ **Auto-hide failsafe** *(`widget-timer.html` only)* | A JS-driven failsafe forces the toast hidden shortly after its animation should have finished, in case the CSS animation itself gets interrupted (e.g. OBS throttling a backgrounded source, or rapid pause/resume). |

---

## ⚠️ Known Limitations

- If "Shutdown source when not visible" or "Refresh browser when scene
  becomes active" is enabled, expect a brief catch-up to the correct
  position each time you switch to the scene — see the
  [Advanced section](#-advanced-shutdown-source-when-not-visible--refresh-browser-when-scene-becomes-active)
  above for details.
- Cover-art color extraction relies on being able to read pixel data from
  the cover image; if your cover source blocks cross-origin reads, the
  progress bar will fall back to its default color instead of an
  extracted accent color.

---

## 📄 License

MIT — do whatever you like with this, attribution appreciated but not
required.

---

## 🤖 Disclaimer

The retry/failsafe logic, progress-tracking improvements, and this README
were written with the assistance of **Claude**, an AI assistant made by
[Anthropic](https://www.anthropic.com). The code has been tested by the
repo owner in their own OBS setup, but you should review it yourself
before relying on it, and please open an issue if you run into bugs.
