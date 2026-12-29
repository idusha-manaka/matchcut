# MatchCut - Paper Text Match Cut Generator & URL API

MatchCut is a browser-based Paper Text Match Cut video generator built by Idusha Manaka. It locks a target keyword at the exact center of the frame while rapidly cycling through crumpled paper surfaces, unified editorial typography, directional depth-of-field blur, and frame-synced sound effects, then exports the result directly from the browser as `.mp4` (or `.webm` fallback).

- **Live Studio:** https://matchcut.idusha.com/ (also available at https://idusha.com/matchcut)
- **Machine-Readable API Schema (JSON):** https://idusha.com/api/matchcut.json

> This repository contains the public documentation and URL API specification for MatchCut. The application source code is not hosted in this repository.

---

## 1. How MatchCut Works (Architecture)

Everything runs client-side in the browser with zero server-side rendering cost:

1. **Unified Page-Flow & Exact Coordinate Lock:**
   - Each frame builds a continuous editorial document from **8** paper/font styles, **18** sentence templates, and **12** body paragraphs mixed with co-prime strides (`frameIndex * 3`, `* 5`, `* 7`, `* 11`) so long videos (up to `60s`) do not repeat the same layout.
   - The entire document is wrapped with a single left margin, then translated by `(-kwCenterX, -kwLineY)` so the target keyword lands at dead center `(0, 0)` while surrounding lines naturally overflow and crop at the edges.
   - Every third frame alternates to a bold headline cut with white-space breathing room above the heading and a body block below.
   - Long keywords automatically scale down to fit within `66%` of the canvas width so text never clips.
2. **Physical Crumpled Paper Heightmap & Cutout Borders:**
   - Paper textures are pre-cached using a 4-octave ridged value-noise heightmap (`1 - |2n - 1|`) and directional normal-map studio lighting (`dx + dy`), then composited **over** the printed text and highlighter marker using `multiply` so ink and marker strokes follow the paper creases.
   - Switching `framing` from `macro` to `cutout` renders a framed torn-paper sheet (`paperSize` `20..100`) with configurable edge thickness, intensity, serration details, cutout amplitude, and drop shadow (`shadowX`, `shadowY`, `shadowBlur`, `shadowStrength`).
3. **Directional Vertical Streak Blur & Lens Effects:**
   - `blurType=vertical` applies a 9-pass vertical directional smear over the full page, then composites the razor-sharp center band back through a feathered `destination-in` gradient mask.
   - `blurType=radial` uses a radial spotlight focus mask.
   - Optional `chromatic=1` adds subtle RGB edge fringing (`multiply`), and `vignette` (`0..100`) darkens the outer corners.
4. **Frame-Synced Web Audio Synthesis:**
   - Triggered immediately after each frame is painted to the canvas (and recorded directly into the exported video via `MediaStreamAudioDestinationNode`).
   - Supports **Shutter** (dual-impulse mechanical camera shutter click), **Paper** (soft high-passed paper-edge flick), or **Mute**.
5. **Browser Video Export & Direct Player Mode:**
   - Uses `canvas.captureStream(30)` + `MediaRecorder` at `6 Mbps`.
   - Prioritizes `video/mp4` (`avc1` / `h264` + `aac` / `mp4a`) and falls back automatically to `video/webm` on browsers without MP4 `MediaRecorder` support.
   - Passing `player=1` (automatically included by the **API Link** button) renders the output directly inside a standalone native `<video controls autoPlay loop playsInline>` player with zero studio UI and the browser's built-in Download button.

---

## 2. Direct URL Parameter API (Editable Link)

Anyone - users, scripts, or AI agents - can configure MatchCut directly by editing the URL query parameters on `https://matchcut.idusha.com/` or `https://idusha.com/matchcut`.

Clicking the **API Link** button in the top-right corner of the MatchCut studio copies a complete URL with your current settings and `player=1` enabled.

### Base URLs

```text
https://matchcut.idusha.com/
https://idusha.com/matchcut
```

### Complete Parameter Reference

#### Core & Output

| Parameter | Type | Allowed Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `keyword` | string | Up to `24` chars (URL-encoded) | `Idusha Manaka` | Target word or phrase locked at canvas center. |
| `aspect` | string | `9:16`, `4:5`, `16:9`, `1:1` | `9:16` | Output aspect ratio (`720x1280`, `720x900`, `1280x720`, `900x900`). |
| `fps` | integer | `1` to `30` | `10` | Playback and export cut speed in frames per second. |
| `duration` | integer | `1` to `60` | `4` | Exported video duration in seconds. |
| `frame` | integer | `0` to `9999` | `0` | Starting frame seed index. |
| `highlight` | string | 6-digit hex without `#` (e.g. `FDE047`, `FB923C`, `F87171`, `67E8F9`) or `none` | `FDE047` | Marker highlight color behind the target keyword. |
| `font` | string | `auto`, `serif`, `sans`, `mono` | `auto` | Font family mode across cuts (`auto` cycles editorial fonts per frame). |
| `framing` | string | `macro`, `cutout` | `macro` | `macro` = close-up crop where blurred text overflows frame edges; `cutout` = framed sheet with torn edges and shadow. |

#### Paper & Shadow

| Parameter | Type | Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `paperSize` | integer | `20` to `100` | `50` | Scales the paper sheet and typography size (`cutout` mode shows torn borders below `100`). |
| `edgeThickness` | integer | `0` to `100` | `35` | Stroke width of the torn paper edge border (`cutout` mode). |
| `edgeIntensity` | integer | `0` to `100` | `50` | Opacity of the paper edge highlight stroke (`cutout` mode). |
| `edgeDetails` | integer | `0` to `100` | `50` | Frequency of serrations along the torn paper border (`cutout` mode). |
| `cutoutStyle` | integer | `0` to `100` | `50` | Jaggedness amplitude of the torn paper cutout path (`cutout` mode). |
| `textureStrength` | integer | `0` to `100` | `30` | Opacity of crumpled paper heightmap shading and grain. |
| `shadowX` | integer | `0` to `100` | `50` | Horizontal drop shadow offset (`50` = centered, `<50` = left, `>50` = right). |
| `shadowY` | integer | `0` to `100` | `50` | Vertical drop shadow offset (`50` = centered, `<50` = up, `>50` = down). |
| `shadowBlur` | integer | `0` to `100` | `20` | Drop shadow blur radius (`cutout` mode). |
| `shadowStrength` | integer | `0` to `100` | `50` | Drop shadow opacity (`cutout` mode). |

#### Blur, Lens & Audio

| Parameter | Type | Allowed Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `blurType` | string | `vertical`, `radial` | `vertical` | Depth-of-field focus mask shape (`vertical` streak smear or `radial` spotlight). |
| `blurIntensity` | integer | `0` to `100` | `42` | Blur strength (`0` = sharp everywhere, `100` = heavy blur). |
| `chromatic` | boolean | `0` or `1` | `0` | Enables subtle RGB chromatic aberration on lens edges. |
| `vignette` | integer | `0` to `100` | `25` | Edge darkening vignette strength. |
| `jitter` | boolean | `0` or `1` | `1` | Enables slight per-frame rotation and zoom variation. |
| `jitterAmount` | integer | `0` to `100` | `50` | Intensity of per-frame rotation and zoom jitter. |
| `sound` | string | `shutter`, `paper`, `mute` | `shutter` | Sound effect synthesized per frame cut. |
| `volume` | integer | `0` to `100` | `70` | Audio effect volume percentage. |

#### Studio UI, Player & Export

| Parameter | Type | Allowed Values | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `theme` | string | `light`, `dark` | `dark` | Studio UI theme (`light` = Cream Neo-Brutalist, `dark` = Charcoal Neo-Brutalist). |
| `autoplay` | boolean | `0` or `1` | `1` | Starts playback automatically on page load. |
| `player` | boolean | `0` or `1` | `0` | Renders directly as a standalone native `<video controls>` player (with built-in browser Download button) and zero studio UI. |
| `embed` | boolean | `0` or `1` | `0` | Alias for `player=1`. |
| `autoExport` | boolean | `0` or `1` | `0` | Automatically starts exporting and downloading the video when the page loads. |

---

## 3. Ready-to-Use URL Examples

### Direct Native Video Player (`player=1`) for Reels / TikTok (`9:16`)

```text
https://matchcut.idusha.com/?keyword=CodeChamp%202026&aspect=9:16&fps=10&duration=4&highlight=FDE047&blurType=vertical&blurIntensity=42&sound=shutter&volume=70&player=1
```

### YouTube Widescreen (`16:9`) Studio View with Radial Blur & Chromatic Aberration

```text
https://matchcut.idusha.com/?keyword=AI%20Systems&aspect=16:9&fps=12&duration=5&highlight=FB923C&blurType=radial&blurIntensity=65&chromatic=1&sound=shutter
```

### Torn Paper Cutout Sheet (`framing=cutout` + Drop Shadow)

```text
https://matchcut.idusha.com/?keyword=Archive&aspect=4:5&framing=cutout&paperSize=50&cutoutStyle=75&edgeThickness=45&edgeDetails=70&shadowX=62&shadowY=65&shadowBlur=35&shadowStrength=65&player=1
```

### Auto-Download on Load (`autoExport=1`)

```text
https://matchcut.idusha.com/?keyword=Idusha%20Manaka&aspect=9:16&duration=6&autoExport=1
```

---

## 4. Machine-Readable Integration for AI Agents

AI agents building links or integrations for users can fetch the canonical JSON parameter schema directly from:

```text
GET https://idusha.com/api/matchcut.json
```

### Rules for Constructing Valid URLs

1. Always URL-encode `keyword` (e.g. spaces as `%20`). Keep it at `24` characters or fewer.
2. Pass `highlight` as a 6-character uppercase hex string **without** `#` (e.g. `FDE047`), or `none` to disable the marker.
3. Clamp all numeric sliders to their documented `min`/`max` bounds (`paperSize` is `20..100`; `fps` is `1..30`; `duration` is `1..60`; `frame` is `0..9999`; all other sliders are `0..100`).
4. Use `player=1` (automatically included by the **API Link** button) when you want the URL to open straight into a pure `<video controls>` player with zero studio UI and native browser download controls.

---

## 5. Browser Compatibility

- **Preview & Controls:** Works on all modern desktop and mobile browsers (Chrome, Brave, Edge, Safari, Firefox).
- **Video Export & Player Mode:**
  - **Chrome, Brave, Edge, Safari:** Exports and plays directly as `.mp4` with synced audio.
  - **Firefox:** Falls back automatically to `.webm` with synced audio.
- **Audio Autoplay Policy:** Browsers pause `AudioContext` until the first user click, tap, or key press. Clicking **Play**, clicking the preview canvas, or clicking **Export** unlocks audio immediately.
