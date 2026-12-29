# MatchCut - Paper Text Match Cut Video Generator & URL API

**MatchCut** is a free, browser-based **Paper Text Match Cut video generator** created by **Idusha Manaka** (Colombo, Sri Lanka). It locks any target keyword at the exact center of the frame while rapidly switching through crumpled paper pages, editorial typography, directional depth-of-field blur, and frame-synced sound effects, exporting directly from your browser to **MP4** (or **WebM**).

- **Web App:** https://matchcut.idusha.com/
- **Alternate URL:** https://idusha.com/matchcut
- **Parameter Schema (JSON):** https://idusha.com/api/matchcut.json
- **Creator:** [Idusha Manaka](https://idusha.com)

> This repository hosts the official documentation and URL Parameter API reference for MatchCut.

---

## Key Features

- **Center-Locked Keyword Alignment:** Keeps your target word or phrase fixed at the exact center `(0, 0)` of the canvas while surrounding lines, paragraphs, and paper styles change around it.
- **Physical Crumpled Paper Shading:** Uses a 4-octave ridged heightmap and directional lighting (`multiply` blend) so printed ink and highlighter strokes follow realistic paper creases.
- **Macro Crop & Torn Cutout Framing:** Switch between **Macro Crop** (close-up page crop where blurred text naturally overflows the edges) and **Cutout Sheet** (framed torn-paper sheet with customizable edge thickness, serrations, and drop shadow).
- **Vertical Streak & Radial Blur:** Simulates macro camera depth-of-field with a 9-pass vertical directional blur or radial spotlight focus mask, plus optional chromatic aberration and vignette.
- **Frame-Synced Audio & Direct Export:** Synthesizes crisp mechanical **Shutter** or **Paper** sound effects in sync with each cut and records them directly into `.mp4` (Chrome, Brave, Edge, Safari) or `.webm` (Firefox).
- **Zero Sign-In & Client-Side Rendering:** Runs 100% inside the browser using HTML5 Canvas, Web Audio API, and `MediaRecorder` with no account or server processing required.

---

## How MatchCut Works

1. **Unified Page Flow:** Each frame builds a continuous editorial block from 8 paper/font styles, 18 sentence templates, and 12 body paragraphs mixed with co-prime strides so long videos (up to `60s`) avoid repetition.
2. **Exact Coordinate Shift:** The wrapped text block is shifted by `(-kwCenterX, -kwLineY)` so the target keyword always lands at the exact center of the frame.
3. **Depth-of-Field Compositing:** The full frame is blurred onto the main canvas, and a feathered gradient mask composites the sharp center band cleanly on top.
4. **Video & Audio Encoding:** `canvas.captureStream(30)` and a `MediaStreamAudioDestinationNode` feed `MediaRecorder` at `6 Mbps` to produce a ready-to-share video file.

---

## Direct URL Parameter API

You can configure, share, embed, or auto-export any MatchCut video directly by editing URL query parameters on `https://matchcut.idusha.com/` or `https://idusha.com/matchcut`.

Clicking the **API Link** button in the studio header copies a ready-to-share URL with your active settings and `player=1` enabled.

### Base Endpoints

```text
https://matchcut.idusha.com/
https://idusha.com/matchcut
```

### Core & Output Parameters

| Parameter | Type | Allowed Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `keyword` | string | Up to `24` chars (URL-encoded) | `Idusha Manaka` | Target word or phrase locked at canvas center. |
| `aspect` | string | `9:16`, `4:5`, `16:9`, `1:1` | `9:16` | Output dimensions (`720x1280`, `720x900`, `1280x720`, `900x900`). |
| `fps` | integer | `1` to `30` | `10` | Playback and export cut speed in frames per second. |
| `duration` | integer | `1` to `60` | `4` | Exported video duration in seconds. |
| `frame` | integer | `0` to `9999` | `0` | Starting frame seed index. |
| `highlight` | string | 6-digit hex without `#` (`FDE047`, `FB923C`, `F87171`, `67E8F9`) or `none` | `FDE047` | Highlighter marker color behind the target keyword. |
| `font` | string | `auto`, `serif`, `sans`, `mono` | `auto` | Typography mode (`auto` cycles editorial fonts per frame). |
| `framing` | string | `macro`, `cutout` | `macro` | `macro` = close-up crop; `cutout` = framed torn-paper sheet with shadow. |

### Paper & Shadow Parameters

| Parameter | Type | Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `paperSize` | integer | `20` to `100` | `50` | Scales paper sheet and typography size. |
| `edgeThickness` | integer | `0` to `100` | `35` | Stroke width of the torn paper edge (`cutout` mode). |
| `edgeIntensity` | integer | `0` to `100` | `50` | Opacity of the torn paper edge highlight (`cutout` mode). |
| `edgeDetails` | integer | `0` to `100` | `50` | Serration detail frequency along the torn border (`cutout` mode). |
| `cutoutStyle` | integer | `0` to `100` | `50` | Jaggedness amplitude of the torn cutout border (`cutout` mode). |
| `textureStrength` | integer | `0` to `100` | `30` | Opacity of crumpled paper heightmap shading and grain. |
| `shadowX` | integer | `0` to `100` | `50` | Horizontal drop shadow offset (`50` = centered). |
| `shadowY` | integer | `0` to `100` | `50` | Vertical drop shadow offset (`50` = centered). |
| `shadowBlur` | integer | `0` to `100` | `20` | Drop shadow blur radius (`cutout` mode). |
| `shadowStrength` | integer | `0` to `100` | `50` | Drop shadow opacity (`cutout` mode). |

### Blur, Lens & Audio Parameters

| Parameter | Type | Allowed Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `blurType` | string | `vertical`, `radial` | `vertical` | Depth-of-field focus mask (`vertical` streak smear or `radial` spotlight). |
| `blurIntensity` | integer | `0` to `100` | `42` | Out-of-focus blur strength (`0` = sharp everywhere). |
| `chromatic` | boolean | `0` or `1` | `0` | Enables subtle RGB chromatic aberration on lens edges. |
| `vignette` | integer | `0` to `100` | `25` | Edge darkening vignette strength. |
| `jitter` | boolean | `0` or `1` | `1` | Enables micro rotation and zoom variation per cut. |
| `jitterAmount` | integer | `0` or `100` | `50` | Intensity of per-frame rotation and zoom jitter. |
| `sound` | string | `shutter`, `paper`, `mute` | `shutter` | Sound effect synthesized on each frame cut. |
| `volume` | integer | `0` to `100` | `70` | Audio volume percentage. |

### Player, Theme & Export Parameters

| Parameter | Type | Allowed Values | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `theme` | string | `light`, `dark` | `dark` | Studio UI theme (`light` = Cream Neo-Brutalist, `dark` = Charcoal Neo-Brutalist). |
| `autoplay` | boolean | `0` or `1` | `1` | Starts playback automatically on page load. |
| `player` | boolean | `0` or `1` | `0` | Opens directly as a standalone native `<video controls>` player with built-in Download button and zero studio UI. |
| `embed` | boolean | `0` or `1` | `0` | Alias for `player=1`. |
| `autoExport` | boolean | `0` or `1` | `0` | Automatically renders and downloads the video on page load. |

---

## URL Examples

**1. Direct Video Player (`player=1`) for Reels / TikTok (`9:16`):**

```text
https://matchcut.idusha.com/?keyword=CodeChamp%202026&aspect=9:16&fps=10&duration=4&highlight=FDE047&blurType=vertical&blurIntensity=42&sound=shutter&volume=70&player=1
```

**2. Widescreen (`16:9`) Studio View with Radial Blur & Chromatic Aberration:**

```text
https://matchcut.idusha.com/?keyword=Design%20Systems&aspect=16:9&fps=12&duration=5&highlight=FB923C&blurType=radial&blurIntensity=65&chromatic=1&sound=shutter
```

**3. Torn Paper Cutout Sheet (`framing=cutout`) with Drop Shadow:**

```text
https://matchcut.idusha.com/?keyword=Archive&aspect=4:5&framing=cutout&paperSize=50&cutoutStyle=75&edgeThickness=45&edgeDetails=70&shadowX=62&shadowY=65&shadowBlur=35&shadowStrength=65&player=1
```

**4. Auto-Download Video on Load (`autoExport=1`):**

```text
https://matchcut.idusha.com/?keyword=Idusha%20Manaka&aspect=9:16&duration=6&autoExport=1
```

---

## Frequently Asked Questions (FAQ)

### What is MatchCut?
MatchCut is a free web-based Paper Text Match Cut video generator built by Idusha Manaka. It keeps a chosen keyword locked in the center of the screen while cycling through crumpled newspaper and book layouts, depth-of-field blur, and cut sound effects.

### Do I need to install software or sign in?
No. MatchCut works directly in modern desktop and mobile browsers (Chrome, Brave, Edge, Safari, and Firefox) with no account, watermark, or backend upload.

### What video format does MatchCut export?
On Chrome, Brave, Edge, and Safari, MatchCut exports `.mp4` video with synced audio. On browsers that do not support MP4 in `MediaRecorder` (such as Firefox), it automatically exports `.webm` with synced audio.

### How do I share a link that plays only the video?
Click **API Link** in the studio header or add `player=1` to the URL. Opening that link renders a clean full-viewport native `<video controls>` player with Play/Pause, timeline scrubbing, mute, fullscreen, and the browser's built-in Download option.

### Why is audio muted until I click?
Web browsers pause `AudioContext` until the first user click, tap, or key press. Clicking **Play**, clicking the preview canvas, or exporting unlocks synced sound playback immediately.
