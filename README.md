<div align="center">

<img src="./assets/banner.svg" alt="MatchCut - Paper Text Match Cut Video Generator" width="100%" />

<br />

<p>
  <strong>Free browser-based Paper Text Match Cut video generator &amp; URL Parameter API.</strong><br />
  Built by <a href="https://idusha.com">Idusha Manaka</a> in Sri Lanka.
</p>

<p>
  <a href="https://matchcut.idusha.com/"><img src="https://img.shields.io/badge/Launch_Studio-matchcut.idusha.com-EA580C?style=for-the-badge" alt="Launch MatchCut Studio" /></a>
  <a href="https://matchcut.idusha.com/api/matchcut.json"><img src="https://img.shields.io/badge/Schema-JSON_API-181615?style=for-the-badge" alt="JSON Parameter Schema" /></a>
  <img src="https://img.shields.io/badge/Export-MP4_%26_WebM-181615?style=for-the-badge" alt="Export MP4 and WebM" />
  <img src="https://img.shields.io/badge/Sign--In-None-181615?style=for-the-badge" alt="No Sign-In Required" />
</p>

<p>
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#features">Features</a> &bull;
  <a href="#how-it-works">How It Works</a> &bull;
  <a href="#url-parameter-api">URL Parameter API</a> &bull;
  <a href="#examples">Examples</a> &bull;
  <a href="#faq">FAQ</a>
</p>

</div>

---

> **Official Documentation Repository:** This repository contains the public documentation and URL Parameter API reference for MatchCut. Try the live tool at **[https://matchcut.idusha.com/](https://matchcut.idusha.com/)**.

## Quick Start

1. Open **[matchcut.idusha.com](https://matchcut.idusha.com/)**.
2. Enter your **Target Keyword** (up to `60` characters) and pick its anchor position on the 3x3 grid plus an aspect ratio (`9:16`, `4:5`, `16:9`, or `1:1`).
3. Customize framing, paper texture, blur, and sound effects (or upload your own music / try the built-in sample MP3), then click **Export Video** to download `.mp4` (or `.webm` fallback).

Want a direct link that opens straight into the video with zero editor UI? Click **API Link** in the header (it adds `player=1` automatically).

---

## Features

| Category | What MatchCut Supports |
| :--- | :--- |
| **Keyword Lock** | Shifts the entire unified text block so your keyword (up to `80` chars) stays fixed at any of the 9 anchor positions (`top-left` through `bottom-right`), with **Keep Phrase** or **Word by Word** stepping mode. |
| **11 Page Themes** | `Broadsheet`, `Night Edition`, `Hardcover`, `Reference`, `Timeline`, `Editorial`, `Console`, `Field Notes`, `Web Index`, `Briefing`, `Thread Card`, or `Auto Cycle`. |
| **34 Fonts** | Theme default plus 33 serif, sans, display, monospace, and handwriting typefaces loaded on demand. |
| **Highlight Styles** | `Highlighter`, `Solid Block`, `Stroke Line`, `Border Frame`, and `Plain`, with 9 swatches plus a custom color picker. |
| **Page Source** | Switch between **Generated Pages** or **My Images** (upload your own page screenshots to jump between them per cut). |
| **Pacing & Modes** | `Match Cuts` or **Highlight Sweep** (`clipMode=cuts\|sweep`), 4 pacing curves (`Constant`, `Accelerate`, `Ease Off`, `Wave`), BPM **Beat Sync** (`40-220 BPM`), **End Card** with deep impact hit (`0.6s`, `120->32Hz`), and `0-5s` final frame hold. |
| **Visual Effects** | **Camera Push** zoom drift (`0-100%`), deterministic **Cut Tilt** (`±0.045 rad`), **Film Grain** (`4` cached `192x192` tiles), and ghost-free transparent blur (`destination-out` + `lighter`). |
| **Export Formats** | **MP4 Video**, **WebM Video** (keeps transparency), **PNG Sequence (.ZIP)**, **Chroma Key MP4** (`#00FF00`), and **Animated GIF**, at `24`/`30 fps` and `720p`/`1080p`/`2K`/`4K`. |
| **Paper Physics** | 4-octave ridged heightmap and directional lighting (`multiply` blend) so printed ink and marker highlights follow real creases. |
| **Framing Modes** | **`macro`** (default close-up crop with natural edge overflow) and **`cutout`** (framed torn-paper sheet with custom edges and shadow). |
| **Blur & Lens** | 9-pass **vertical directional streak blur** or **radial spotlight blur** that tracks your chosen keyword position, plus chromatic aberration and corner vignette. |
| **Synced Audio** | 11 frame-synced modes (`Snap`, `Flick`, `Reel`, `Eject`, `Pop`, `Keys`, `Tick`, `Sweep`, `Impact`, **Custom Sound Builder**, and `Mute`) boosted 1.8x through a soft dynamics limiter, plus custom audio/music upload with `0.4s` linear auto fade-out and a built-in **Try Sample MP3** that auto-mutes SFX and syncs video duration. |
| **Presets & UI** | 4 ready-made 1-click presets (`vintage`, `tiktok`, `soft`, `minimal`) with collapsible **Advanced Controls**. |
| **URL API** | Configure presets, position, aspect ratio, duration (`1-60s`), speed (`1-30 FPS`), custom sound synth, sample audio, player mode, and auto-export straight from the URL. |
| **Zero Uploads** | Runs 100% locally in your browser using HTML5 Canvas, Web Audio API, and `MediaRecorder`. No account or watermark. |

---

## How It Works

```mermaid
flowchart LR
  A["URL Params / Studio UI"] --> B["Unified Text Flow (8 styles, 18 templates, 12 paragraphs)"]
  B --> C["Exact Shift (-kwCenterX, -kwLineY)"]
  C --> D["Crumpled Heightmap (multiply) + Torn Cutout"]
  D --> E["DOF Blur (vertical / radial) + Vignette"]
  E --> F["Web Audio SFX + MediaRecorder (6 Mbps)"]
  F --> G["MP4 / WebM Download or Native Player"]
```

- Long exports (up to `60s`) mix templates using co-prime strides so frames do not look repetitive.
- Every third frame switches to a bold headline cut with clean breathing space above the heading.
- Multi-word keywords stay on one line and auto-scale so text stays inside the canvas for every position.

---

## URL Parameter API

Edit query parameters directly on the live endpoint to configure, share, embed, or auto-export any clip:

```text
https://matchcut.idusha.com/
```

Machine-readable JSON schema:

```text
https://matchcut.idusha.com/api/matchcut.json
```

### Core & Output

| Parameter | Type | Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `preset` | string | `vintage`, `tiktok`, `soft`, `minimal` | `vintage` | Applies a ready-made 1-click preset before any individual overrides. |
| `keyword` | string | Max `80` chars (URL-encoded) | `Idusha Manaka` | Target word, phrase, or sentence locked at the selected position. |
| `textMode` | string | `all`, `word` | `all` | Keep full phrase every cut or step word-by-word across the sentence. |
| `textZoom` | integer | `40` to `200` | `100` | Scales how big the text appears inside the frame. |
| `pageTheme` | string | `classic`, `auto`, `broadsheet`, `night`, `hardcover`, `reference`, `timeline`, `editorial`, `console`, `notes`, `index`, `briefing`, `thread` | `classic` | Original light crumpled-paper default (`classic`), `auto` to cycle all 11 themes, or pick any specific theme. |
| `background` | string | `page`, `transparent` | `page` | Opaque page or transparent alpha background. |
| `clipMode` | string | `cuts`, `sweep` | `cuts` | Multi-page Match Cuts or single-frame left-to-right Highlight Sweep. |
| `sweepSec` | number | `0.4` to `4` | `1.2` | Animation duration when `clipMode=sweep`. |
| `buildup` | string | `steady`, `speedup`, `slowdown`, `wave` | `steady` | Pacing curve across cuts (Constant, Accelerate, Ease Off, Wave). |
| `beatSync` | boolean | `0` or `1` | `0` | Aligns cuts to nearest beat division (`[0.5, 1, 2, 4, 8]`). |
| `bpm` | integer | `40` to `220` | `120` | Tempo used when `beatSync=1`. |
| `endCard` | boolean | `0` or `1` | `0` | Appends a clean closing card with a deep impact hit (`0.6s`, `120->32Hz`). |
| `hold` | number | `0` to `5` | `0` | Extra seconds held on the final cut (or end card). |
| `format` | string | `mp4`, `webm`, `png-zip`, `greenscreen`, `gif` | `mp4` | Output export format. |
| `size` | string | `720p`, `1080p`, `2k`, `4k` | `1080p` | Output resolution preset. |
| `exportFps` | integer | `24`, `30` | `30` | Video container frame rate. |
| `position` | string | `top-left`, `top-center`, `top-right`, `middle-left`, `center`, `middle-right`, `bottom-left`, `bottom-center`, `bottom-right` | `center` | 3x3 anchor position for the keyword and focus mask (`pos` alias supported). |
| `aspect` | string | `9:16`, `4:5`, `16:9`, `1:1` | `9:16` | Output resolution (`720x1280`, `720x900`, `1280x720`, `900x900`). |
| `fps` | integer | `1` to `30` | `10` | Playback and export cut speed. |
| `duration` | number | `1` to `60` | `4` | Exported video length in seconds (supports `0.1s` precision). |
| `frame` | integer | `0` to `9999` | `0` | Starting frame seed index. |
| `highlight` | string | 6-digit hex (no `#`) or `none` | `FDE047` | Highlighter marker color behind the keyword. |
| `highlightStyle` | string | `marker`, `box`, `underline`, `outline`, `none` | `marker` | Highlighter, Solid Block, Stroke Line, Border Frame, or Plain. |
| `font` | string | 34 typeface IDs (`auto`, `serif`, `playfair`, `inter`, `poppins`, `bebas`, `jetbrains`, `caveat`, etc.) | `auto` | Typography across cuts (Theme Default + 33 curated fonts). |
| `framing` | string | `macro`, `cutout` | `macro` | Close-up crop or framed torn-paper sheet. |

<details>
<summary><strong>Paper &amp; Shadow Parameters (10 parameters)</strong></summary>
<br />

| Parameter | Type | Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `paperSize` | integer | `20` to `100` | `50` | Scales paper sheet and typography size. |
| `edgeThickness` | integer | `0` to `100` | `35` | Torn paper edge stroke width (`cutout` mode). |
| `edgeIntensity` | integer | `0` to `100` | `50` | Torn paper edge highlight opacity (`cutout` mode). |
| `edgeDetails` | integer | `0` to `100` | `50` | Serration frequency along torn border (`cutout` mode). |
| `cutoutStyle` | integer | `0` to `100` | `50` | Jaggedness amplitude of torn border (`cutout` mode). |
| `textureStrength` | integer | `0` to `100` | `30` | Crumpled heightmap shading and grain opacity. |
| `shadowX` | integer | `0` to `100` | `50` | Horizontal drop shadow offset (`50` = centered). |
| `shadowY` | integer | `0` to `100` | `50` | Vertical drop shadow offset (`50` = centered). |
| `shadowBlur` | integer | `0` to `100` | `20` | Drop shadow blur radius (`cutout` mode). |
| `shadowStrength` | integer | `0` to `100` | `50` | Drop shadow opacity (`cutout` mode). |

</details>

<details>
<summary><strong>Blur, Lens &amp; Audio Parameters (13 parameters)</strong></summary>
<br />

| Parameter | Type | Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `blurType` | string | `vertical`, `radial` | `vertical` | Vertical streak smear or radial spotlight mask. |
| `blurIntensity` | integer | `0` to `100` | `42` | Out-of-focus blur strength (`0` = sharp everywhere). |
| `chromatic` | boolean | `0` or `1` | `0` | Subtle RGB chromatic aberration on lens edges. |
| `vignette` | integer | `0` to `100` | `25` | Edge darkening vignette strength. |
| `jitter` | boolean | `0` or `1` | `1` | Enables micro rotation and zoom jitter per cut. |
| `jitterAmount` | integer | `0` to `100` | `50` | Intensity of per-frame jitter. |
| `cutTilt` | boolean | `0` or `1` | `0` | Adds a deterministic small random tilt (`±0.045 rad`) per cut. |
| `cameraPush` | integer | `0` to `100` | `0` | Subtle zoom-in drift inside each cut. |
| `filmGrain` | integer | `0` to `100` | `0` | Overlays 4 cached `192x192` monochrome film grain tiles per frame. |
| `sound` | string | `shutter`, `paper`, `reel`, `eject`, `pop`, `keys`, `chime`, `sweep`, `impact`, `custom`, `mute` | `shutter` | Sound effect mode per frame cut (auto-mutes when sample/uploaded audio loads). |
| `sfxWave` | string | `noise`, `triangle`, `square`, `sine` | `noise` | Waveform used when `sound=custom`. |
| `sfxFreq` | integer | `400` to `4000` | `1900` | Center pitch/frequency in Hz for `sound=custom`. |
| `sfxDecay` | integer | `5` to `120` | `18` | Envelope decay length in ms for `sound=custom`. |
| `sfxQ` | number | `0.5` to `10` | `2.0` | Filter sharpness / resonance Q for `sound=custom`. |
| `volume` | integer | `0` to `100` | `70` | Audio volume percentage. |
| `sampleAudio` | boolean | `0` or `1` | `0` | Loads `/audio/matchcut-sample.mp3` and auto-syncs video duration when `duration` is omitted. |

</details>

<details>
<summary><strong>Player, Theme &amp; Export Parameters (5 parameters)</strong></summary>
<br />

| Parameter | Type | Values | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `theme` | string | `light`, `dark` | `dark` | Studio UI theme (`light` = Cream, `dark` = Charcoal). |
| `autoplay` | boolean | `0` or `1` | `1` | Starts playback automatically on load. |
| `player` | boolean | `0` or `1` | `0` | Standalone native `<video controls>` player with Download button. |
| `embed` | boolean | `0` or `1` | `0` | Alias for `player=1`. |
| `autoExport` | boolean | `0` or `1` | `0` | Automatically renders and downloads video on page load. |

</details>

---

## Examples

**Fast TikTok preset with custom synthesized sound (`preset=tiktok&sound=custom`):**

```text
https://matchcut.idusha.com/?preset=tiktok&keyword=Hello%20World&position=center&sound=custom&sfxWave=noise&sfxFreq=2400&sfxDecay=16&sfxQ=2.5&player=1
```

**Reels / TikTok (`9:16`) direct native video player with sample MP3 (`player=1&sampleAudio=1`):**

```text
https://matchcut.idusha.com/?keyword=Hello%20World&position=center&aspect=9:16&fps=10&highlight=FDE047&blurType=vertical&blurIntensity=42&sound=shutter&volume=70&sampleAudio=1&player=1
```

**Top-left anchor placement (`position=top-left`) with longer phrase:**

```text
https://matchcut.idusha.com/?keyword=Paper%20Match%20Cut%20Studio&position=top-left&aspect=9:16&fps=10&duration=4&highlight=FDE047&blurType=radial&sound=paper
```

**YouTube widescreen (`16:9`) with radial blur & chromatic aberration:**

```text
https://matchcut.idusha.com/?keyword=Design%20Systems&aspect=16:9&fps=12&duration=5&highlight=FB923C&blurType=radial&blurIntensity=65&chromatic=1&sound=shutter
```

**Torn paper cutout sheet (`4:5`) with drop shadow:**

```text
https://matchcut.idusha.com/?keyword=Archive&aspect=4:5&framing=cutout&paperSize=50&cutoutStyle=75&edgeThickness=45&edgeDetails=70&shadowX=62&shadowY=65&shadowBlur=35&shadowStrength=65&player=1
```

**Auto-download video on page load (`autoExport=1`):**

```text
https://matchcut.idusha.com/?keyword=Idusha%20Manaka&aspect=9:16&duration=6&autoExport=1
```

---

## Browser Compatibility

| Browser | Live Preview | Export Format | Synced Audio |
| :--- | :---: | :---: | :---: |
| Chrome (Desktop &amp; Mobile) | Yes | `.mp4` | Yes |
| Brave (Desktop &amp; Mobile) | Yes | `.mp4` | Yes |
| Edge (Desktop) | Yes | `.mp4` | Yes |
| Safari (macOS &amp; iOS) | Yes | `.mp4` | Yes |
| Firefox | Yes | `.webm` (fallback) | Yes |

---

## FAQ

<details>
<summary><strong>What is MatchCut?</strong></summary>
<p>MatchCut is a free, browser-based Paper Text Match Cut video generator created by Idusha Manaka in Sri Lanka. It locks a target keyword at the center of crumpled paper layouts with depth-of-field blur and frame-synced audio, exporting directly to MP4 or WebM.</p>
</details>

<details>
<summary><strong>Is MatchCut free? Do I need an account?</strong></summary>
<p>Yes, it is free with no sign-in, no subscription, and no watermark.</p>
</details>

<details>
<summary><strong>Which aspect ratios and durations are supported?</strong></summary>
<p>Supports <code>9:16</code>, <code>4:5</code>, <code>16:9</code>, and <code>1:1</code>, with duration from <code>1</code> to <code>60</code> seconds and speed from <code>1</code> to <code>30</code> FPS.</p>
</details>

<details>
<summary><strong>How do I share a link that plays only the video?</strong></summary>
<p>Click <strong>API Link</strong> in the studio header or append <code>player=1</code> to the URL. That opens a clean full-viewport native <code>&lt;video controls&gt;</code> player with built-in Play/Pause, timeline, mute, fullscreen, and Download controls.</p>
</details>

<details>
<summary><strong>Does MatchCut upload my text or video to a server?</strong></summary>
<p>No. Every frame, paper texture, sound effect, and exported video is generated locally inside your browser.</p>
</details>

<details>
<summary><strong>Can I upload my own music or test with a sample audio track?</strong></summary>
<p>Yes. Click <strong>Upload Audio</strong> to load any local <code>.mp3</code>, <code>.wav</code>, <code>.m4a</code>, or <code>.ogg</code> file, or click <strong>Try Sample MP3</strong> (or pass <code>sampleAudio=1</code> in the URL) to load <code>/audio/matchcut-sample.mp3</code>. MatchCut automatically syncs the clip duration (to <code>0.1s</code> precision) to the audio length and mixes it directly into the exported video.</p>
</details>

<details>
<summary><strong>Why is audio muted until I click?</strong></summary>
<p>Modern browsers pause <code>AudioContext</code> until your first click, tap, or key press. Clicking <strong>Play</strong>, tapping the preview canvas, or exporting unlocks audio immediately.</p>
</details>

<details>
<summary><strong>Can I use MatchCut on mobile phones?</strong></summary>
<p>Yes. MatchCut runs on modern mobile browsers including Chrome, Brave, and Safari on Android and iOS.</p>
</details>

---

<div align="center">

**MatchCut** is designed and built by **Idusha Manaka** (Sri Lanka)

[Studio](https://matchcut.idusha.com/) &bull;
[Portfolio](https://idusha.com) &bull;
[GitHub](https://github.com/idusha-manaka) &bull;
[LinkedIn](https://www.linkedin.com/in/idusha-manaka/) &bull;
[X](https://x.com/IdushaManaka)

<br />

<sub>newspaper text highlight video generator &middot; paper match cut effect online &middot; highlighter text animation maker &middot; paper text transition free no watermark &middot; make match cut text without after effects &middot; vox style text highlight generator &middot; tiktok paper text animation generator &middot; reels text highlight cut maker &middot; newspaper highlight effect online free &middot; paper video maker</sub>

</div>
