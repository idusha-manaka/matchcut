# MatchCut

**Free Paper Text Match Cut Video Generator & URL Parameter API**

[![Live App](https://img.shields.io/badge/Live_App-matchcut.idusha.com-EA580C?style=flat-square)](https://matchcut.idusha.com/)
[![Export](https://img.shields.io/badge/Export-MP4_%26_WebM-181615?style=flat-square)](#browser-compatibility--export-formats)
[![Sign-In](https://img.shields.io/badge/Sign--In-Not_Required-181615?style=flat-square)](#frequently-asked-questions)
[![Processing](https://img.shields.io/badge/Rendering-100%25_Client--Side-181615?style=flat-square)](#how-it-works)
[![API Schema](https://img.shields.io/badge/URL_API-JSON_Schema-181615?style=flat-square)](https://idusha.com/api/matchcut.json)

MatchCut is a free, browser-based **Paper Text Match Cut video generator** created by **Idusha Manaka** in **Colombo, Sri Lanka**. It locks any target word or phrase at the exact center of the frame while rapidly cycling through crumpled paper surfaces, editorial typography, depth-of-field blur, and frame-synced sound effects. Everything renders locally in your browser and exports directly to **MP4** (or **WebM** fallback) with no account, watermark, or server upload.

- **Launch Studio:** [https://matchcut.idusha.com/](https://matchcut.idusha.com/)
- **Alternate URL:** [https://idusha.com/matchcut](https://idusha.com/matchcut)
- **JSON Parameter Schema:** [https://idusha.com/api/matchcut.json](https://idusha.com/api/matchcut.json)
- **Creator Website:** [https://idusha.com](https://idusha.com)

> This repository hosts the official public documentation and URL Parameter API reference for MatchCut.

---

## Navigation

- [Quick Start](#quick-start)
- [Key Features](#key-features)
- [How It Works](#how-it-works)
- [URL Parameter API Reference](#url-parameter-api-reference)
- [Ready-to-Use URL Examples](#ready-to-use-url-examples)
- [Browser Compatibility & Export Formats](#browser-compatibility--export-formats)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Creator & Links](#creator--links)

---

## Quick Start

1. Open [https://matchcut.idusha.com/](https://matchcut.idusha.com/).
2. Type your **Target Keyword** (up to `24` characters) and pick an aspect ratio (`9:16`, `4:5`, `16:9`, or `1:1`).
3. Adjust framing, paper texture, blur, and sound effect if needed, then click **Export Video** to download your `.mp4` or `.webm` clip.

To share a direct link that opens straight into the video with zero editor UI, click **API Link** in the studio header (adds `player=1` automatically).

---

## Key Features

- **Center-Locked Keyword Alignment:** Keeps your target phrase fixed at exact center `(0, 0)` while surrounding editorial sentences, paragraphs, and paper textures switch on every cut.
- **Physical Crumpled Paper Shading:** Uses a 4-octave ridged noise heightmap with directional lighting (`multiply` blend) so printed ink and highlighter marker strokes follow real paper creases.
- **Two Framing Modes:**
  - `macro` (default): Tight close-up crop of a printed page where blurred text naturally overflows the frame edges.
  - `cutout`: Framed torn-paper sheet with customizable edge thickness, intensity, serration detail, cutout amplitude, and drop shadow.
- **Macro Depth-of-Field Blur & Lens Effects:** Choose between a 9-pass **vertical directional streak blur** or a **radial spotlight blur**, plus optional chromatic aberration and corner vignette.
- **Frame-Synced Sound Effects:** Synthesizes crisp mechanical **Shutter** clicks or soft **Paper** flicks synced to each visual cut and records them directly into the exported video.
- **Editable URL Parameter API:** Configure every visual, timing, audio, and export setting directly from query parameters in a shareable link.
- **No Sign-In & Zero Uploads:** All rendering and video encoding run locally inside the browser using HTML5 Canvas, Web Audio API, and `MediaRecorder`.

---

## How It Works

1. **Unified Page Flow:** Each frame builds a continuous editorial layout from **8** paper/font styles, **18** sentence templates, and **12** body paragraphs mixed with co-prime strides so longer exports (up to `60s`) avoid repetitive frames.
2. **Exact Coordinate Shift:** The wrapped text block uses a single left margin and shifts by `(-kwCenterX, -kwLineY)` so the target keyword always lands at exact `(0, 0)`. Every third frame switches to a bold headline cut with clean white space above the heading.
3. **Auto-Fit Scaling:** Wide keywords scale down automatically to stay within `66%` of the canvas width so text never clips.
4. **Depth-of-Field Composite:** The full frame is blurred onto the main canvas, then the sharp center band is composited back through a feathered gradient mask.
5. **Local Video & Audio Encoding:** `canvas.captureStream(30)` and `MediaStreamAudioDestinationNode` feed `MediaRecorder` at `6 Mbps` to produce the downloadable clip.

---

## URL Parameter API Reference

Every control in MatchCut can be configured by editing URL query parameters on either endpoint:

```text
https://matchcut.idusha.com/
https://idusha.com/matchcut
```

A machine-readable JSON copy of this specification is available at:

```text
https://idusha.com/api/matchcut.json
```

### Core & Output

| Parameter | Type | Allowed Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `keyword` | string | Up to `24` chars (URL-encoded) | `Idusha Manaka` | Target word or phrase locked at canvas center. |
| `aspect` | string | `9:16`, `4:5`, `16:9`, `1:1` | `9:16` | Output resolution (`720x1280`, `720x900`, `1280x720`, `900x900`). |
| `fps` | integer | `1` to `30` | `10` | Playback and export cut speed in frames per second. |
| `duration` | integer | `1` to `60` | `4` | Exported video length in seconds. |
| `frame` | integer | `0` to `9999` | `0` | Starting frame seed index. |
| `highlight` | string | 6-digit hex without `#` (`FDE047`, `FB923C`, `F87171`, `67E8F9`) or `none` | `FDE047` | Highlighter marker color behind the target keyword. |
| `font` | string | `auto`, `serif`, `sans`, `mono` | `auto` | Typography style (`auto` cycles editorial fonts per frame). |
| `framing` | string | `macro`, `cutout` | `macro` | `macro` = close-up crop; `cutout` = framed torn-paper sheet with shadow. |

### Paper & Shadow

| Parameter | Type | Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `paperSize` | integer | `20` to `100` | `50` | Scales the paper sheet and typography size (`cutout` shows torn edges below `100`). |
| `edgeThickness` | integer | `0` to `100` | `35` | Stroke width of the torn paper edge (`cutout` mode). |
| `edgeIntensity` | integer | `0` to `100` | `50` | Opacity of the torn paper edge highlight (`cutout` mode). |
| `edgeDetails` | integer | `0` to `100` | `50` | Frequency of serrations along the torn border (`cutout` mode). |
| `cutoutStyle` | integer | `0` to `100` | `50` | Jaggedness amplitude of the torn cutout border (`cutout` mode). |
| `textureStrength` | integer | `0` to `100` | `30` | Opacity of crumpled paper heightmap shading and grain. |
| `shadowX` | integer | `0` to `100` | `50` | Horizontal drop shadow offset (`50` = centered). |
| `shadowY` | integer | `0` to `100` | `50` | Vertical drop shadow offset (`50` = centered). |
| `shadowBlur` | integer | `0` to `100` | `20` | Drop shadow blur radius (`cutout` mode). |
| `shadowStrength` | integer | `0` to `100` | `50` | Drop shadow opacity (`cutout` mode). |

### Blur, Lens & Audio

| Parameter | Type | Allowed Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `blurType` | string | `vertical`, `radial` | `vertical` | Depth-of-field focus mask (`vertical` streak smear or `radial` spotlight). |
| `blurIntensity` | integer | `0` to `100` | `42` | Out-of-focus blur strength (`0` = sharp everywhere). |
| `chromatic` | boolean | `0` or `1` | `0` | Enables subtle RGB chromatic aberration on lens edges. |
| `vignette` | integer | `0` to `100` | `25` | Edge darkening vignette strength. |
| `jitter` | boolean | `0` or `1` | `1` | Enables slight per-frame rotation and zoom variation. |
| `jitterAmount` | integer | `0` to `100` | `50` | Intensity of per-frame rotation and zoom jitter. |
| `sound` | string | `shutter`, `paper`, `mute` | `shutter` | Sound effect synthesized on each cut. |
| `volume` | integer | `0` to `100` | `70` | Audio volume percentage. |

### Player, Theme & Export

| Parameter | Type | Allowed Values | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `theme` | string | `light`, `dark` | `dark` | Studio UI theme (`light` = Cream Neo-Brutalist, `dark` = Charcoal Neo-Brutalist). |
| `autoplay` | boolean | `0` or `1` | `1` | Starts playback automatically on load. |
| `player` | boolean | `0` or `1` | `0` | Renders directly as a standalone native `<video controls>` player with built-in Download button and zero studio UI. |
| `embed` | boolean | `0` or `1` | `0` | Alias for `player=1`. |
| `autoExport` | boolean | `0` or `1` | `0` | Automatically renders and downloads the video when the page loads. |

### Rules for Building Valid URLs

1. Always URL-encode `keyword` (for example, spaces as `%20`). Maximum length is `24` characters.
2. Pass `highlight` as a 6-digit hex code **without** `#` (for example, `FDE047`), or `none` to turn off the marker.
3. Keep numbers within their valid bounds (`paperSize`: `20..100`, `fps`: `1..30`, `duration`: `1..60`, `frame`: `0..9999`, all other sliders: `0..100`).
4. Include `player=1` whenever you want a link to open straight into the standalone video player.

---

## Ready-to-Use URL Examples

### Reels, Shorts & TikTok (`9:16`) Direct Video Player

```text
https://matchcut.idusha.com/?keyword=CodeChamp%202026&aspect=9:16&fps=10&duration=4&highlight=FDE047&blurType=vertical&blurIntensity=42&sound=shutter&volume=70&player=1
```

### YouTube Widescreen (`16:9`) with Radial Blur & Chromatic Aberration

```text
https://matchcut.idusha.com/?keyword=Design%20Systems&aspect=16:9&fps=12&duration=5&highlight=FB923C&blurType=radial&blurIntensity=65&chromatic=1&sound=shutter
```

### Torn Paper Cutout Sheet (`4:5`) with Drop Shadow

```text
https://matchcut.idusha.com/?keyword=Archive&aspect=4:5&framing=cutout&paperSize=50&cutoutStyle=75&edgeThickness=45&edgeDetails=70&shadowX=62&shadowY=65&shadowBlur=35&shadowStrength=65&player=1
```

### Auto-Download Video on Load

```text
https://matchcut.idusha.com/?keyword=Idusha%20Manaka&aspect=9:16&duration=6&autoExport=1
```

---

## Browser Compatibility & Export Formats

| Browser | Live Preview | Export Format | Synced Audio |
| :--- | :--- | :--- | :--- |
| Chrome (Desktop & Mobile) | Supported | `.mp4` | Yes |
| Brave (Desktop & Mobile) | Supported | `.mp4` | Yes |
| Edge (Desktop) | Supported | `.mp4` | Yes |
| Safari (macOS & iOS) | Supported | `.mp4` | Yes |
| Firefox | Supported | `.webm` (automatic fallback) | Yes |

---

## Frequently Asked Questions

### What is MatchCut?
MatchCut is a free, browser-based Paper Text Match Cut video generator built by Idusha Manaka in Colombo, Sri Lanka. It keeps a target keyword locked at the center of the frame while cycling crumpled paper pages, typography, depth-of-field blur, and frame-synced audio, exporting directly to MP4 or WebM.

### Is MatchCut free and does it require a login?
Yes, MatchCut is completely free to use with no sign-in, no subscription, and no watermark on exported videos.

### Which aspect ratios are supported?
MatchCut supports four standard output sizes: `9:16` (`720x1280` for Reels, TikTok, and YouTube Shorts), `4:5` (`720x900` for Instagram feed), `16:9` (`1280x720` for YouTube and widescreen video), and `1:1` (`900x900` square).

### How long can an exported video be?
You can choose any duration from `1` to `60` seconds and any speed from `1` to `30` frames per second, either from the **Core** tab sliders or via the `duration` and `fps` URL parameters.

### How do I share a link that opens only the video?
Click **API Link** in the top-right corner of MatchCut or add `player=1` to your URL. Opening that link displays a standalone native `<video controls>` player with Play/Pause, timeline scrubbing, mute, fullscreen, and the browser's built-in Download button.

### Does MatchCut upload my text or video to a server?
No. Every frame, paper texture, sound effect, and exported video file is generated locally inside your web browser.

### Why is sound silent until I interact with the page?
Modern browsers block `AudioContext` playback until the first user click, tap, or key press. Clicking **Play**, tapping the preview canvas, or clicking **Export Video** unlocks sound immediately.

### Can I use MatchCut on a mobile phone?
Yes. MatchCut runs on modern mobile browsers including Chrome, Brave, and Safari on both Android and iOS.

---

## Creator & Links

**MatchCut** is designed and built by **Idusha Manaka** (Colombo, Sri Lanka).

- **Studio:** [https://matchcut.idusha.com/](https://matchcut.idusha.com/)
- **Portfolio:** [https://idusha.com](https://idusha.com)
- **GitHub:** [https://github.com/idusha-manaka](https://github.com/idusha-manaka)
- **LinkedIn:** [https://www.linkedin.com/in/idusha-manaka/](https://www.linkedin.com/in/idusha-manaka/)
- **X (Twitter):** [https://x.com/IdushaManaka](https://x.com/IdushaManaka)

---

*Paper match cut generator, text match cut online, newspaper text animation, crumpled paper video maker, kinetic typography MP4 export, free match cut tool Sri Lanka.*
