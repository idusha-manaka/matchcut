# MatchCut - Paper Text Match Cut Generator & URL API

MatchCut is a browser-based Paper Text Match Cut video generator built by Idusha Manaka. It locks a target keyword at the exact center of the frame while rapidly cycling through crumpled paper backgrounds, editorial typography, depth-of-field blur, and frame-synced sound effects, then exports the result directly from the browser as `.mp4` (or `.webm` fallback).

- **Live Studio:** https://matchcut.idusha.com/ (also available at https://idusha.com/matchcut)
- **Machine-Readable API Schema (JSON):** https://idusha.com/api/matchcut.json

> This repository contains the public documentation and URL API specification for MatchCut. The application source code is not hosted in this repository.

---

## 1. How MatchCut Works (Architecture)

Everything runs client-side in the browser with zero server-side rendering cost:

1. **Center-Locked Coordinate System:**
   - The canvas origin is translated to `(width / 2, height / 2)` for every frame.
   - A real sentence template containing `{kw}` is split so the target keyword stays fixed at `(0, 0)` while surrounding editorial paragraphs, running headers, and adjacent lines change around it.
   - Wide keywords automatically scale down to fit within `74%` of the canvas width so text never clips.
2. **Organic Crumpled Paper & Cutout Borders:**
   - Each paper style is pre-cached offscreen using soft radial shading clouds, blurred quadratic fold creases, and subtle photographic grain.
   - When `paperSize` is below `50` (or `cutoutStyle > 0`), a torn cutout border path is clipped around the sheet with configurable edge thickness, intensity, serration details, and drop shadow.
3. **Macro Depth-of-Field & Lens Effects:**
   - The full sharp frame is blurred onto the main canvas, and a feathered `destination-in` gradient mask (either `vertical` band or `radial` spotlight) composites the razor-sharp center over the blurred background.
   - Optional chromatic aberration adds a subtle RGB edge split, and vignette darkens the outer corners.
4. **Frame-Synced Web Audio Synthesis:**
   - Triggered immediately after each frame is painted to the canvas (and recorded into the exported video via `MediaStreamAudioDestinationNode`).
   - Supports **Shutter** (dual-impulse mechanical camera shutter click), **Paper** (soft high-passed paper-edge flick), or **Mute**.
5. **Browser Video Export:**
   - Uses `canvas.captureStream(30)` + `MediaRecorder` at `6 Mbps`.
   - Prioritizes `video/mp4` (`avc1` / `h264` + `aac` / `mp4a`) and falls back automatically to `video/webm` on browsers without MP4 `MediaRecorder` support.

---

## 2. Direct URL Parameter API (Editable Link)

Anyone - users, scripts, or AI agents - can configure MatchCut directly by editing the URL query parameters on `https://matchcut.idusha.com/` or `https://idusha.com/matchcut`.

You can also click the **API Link** button in the top-right corner of the MatchCut studio to copy a complete URL with your current settings.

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
| `paperSize` | integer | `20` to `100` | `50` | Scales the paper sheet and typography size (`<50` reveals cutout edges). |
| `edgeThickness` | integer | `0` to `100` | `35` | Stroke width of the torn paper edge border. |
| `edgeIntensity` | integer | `0` to `100` | `50` | Opacity of the paper edge highlight stroke. |
| `edgeDetails` | integer | `0` to `100` | `50` | Frequency of serrations along the torn paper border. |
| `cutoutStyle` | integer | `0` to `100` | `50` | Jaggedness amplitude of the torn paper cutout path. |
| `textureStrength` | integer | `0` to `100` | `30` | Opacity of crumpled paper shading and grain. |
| `shadowX` | integer | `0` to `100` | `50` | Horizontal drop shadow offset (`50` = centered, `<50` = left, `>50` = right). |
| `shadowY` | integer | `0` to `100` | `50` | Vertical drop shadow offset (`50` = centered, `<50` = up, `>50` = down). |
| `shadowBlur` | integer | `0` to `100` | `20` | Drop shadow blur radius. |
| `shadowStrength` | integer | `0` to `100` | `50` | Drop shadow opacity. |

#### Blur, Lens & Audio

| Parameter | Type | Allowed Values / Range | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `blurType` | string | `vertical`, `radial` | `vertical` | Depth-of-field focus mask shape. |
| `blurIntensity` | integer | `0` to `100` | `42` | Blur radius (`0` = sharp everywhere, `100` = heavy macro blur). |
| `chromatic` | boolean | `0` or `1` | `0` | Enables subtle RGB chromatic aberration on lens edges. |
| `vignette` | integer | `0` to `100` | `25` | Edge darkening vignette strength. |
| `jitter` | boolean | `0` or `1` | `1` | Enables slight per-frame rotation and zoom variation. |
| `jitterAmount` | integer | `0` to `100` | `50` | Intensity of per-frame rotation and zoom jitter. |
| `sound` | string | `shutter`, `paper`, `mute` | `shutter` | Sound effect synthesized per frame cut. |
| `volume` | integer | `0` to `100` | `70` | Audio effect volume percentage. |

#### Studio UI & Embed

| Parameter | Type | Allowed Values | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `theme` | string | `light`, `dark` | `dark` | Studio UI theme (`light` = Cream Neo-Brutalist, `dark` = Charcoal Neo-Brutalist). |
| `autoplay` | boolean | `0` or `1` | `1` | Starts playback automatically on page load. |
| `player` | boolean | `0` or `1` | `0` | Renders directly as a standalone native `<video controls>` player (with built-in browser Download button) and zero studio UI. |
| `embed` | boolean | `0` or `1` | `0` | Alias for `player=1`. |
| `autoExport` | boolean | `0` or `1` | `0` | Automatically starts exporting and downloading the video when the page loads. |

---

## 3. Ready-to-Use URL Examples

### Reels / TikTok Vertical (`9:16`) with Yellow Marker & Shutter SFX

```text
https://matchcut.idusha.com/?keyword=CodeChamp%202026&aspect=9:16&fps=10&duration=4&highlight=FDE047&blurType=vertical&blurIntensity=55&sound=shutter&volume=70
```

### YouTube Widescreen (`16:9`) with Radial Blur, Chromatic Aberration & Orange Marker

```text
https://matchcut.idusha.com/?keyword=AI%20Systems&aspect=16:9&fps=12&duration=5&highlight=FB923C&blurType=radial&blurIntensity=65&chromatic=1&sound=shutter
```

### Torn Paper Cutout Style (`paperSize=38` + Visible Drop Shadow)

```text
https://matchcut.idusha.com/?keyword=Archive&aspect=4:5&paperSize=38&cutoutStyle=75&edgeThickness=45&edgeDetails=70&shadowX=62&shadowY=65&shadowBlur=35&shadowStrength=65
```

### Direct Native Video Player (`player=1`)

```text
https://matchcut.idusha.com/?keyword=MatchCut&aspect=1:1&player=1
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
- **Video Export:**
  - **Chrome, Brave, Edge, Safari:** Exports directly as `.mp4` with synced audio.
  - **Firefox:** Falls back automatically to `.webm` with synced audio.
- **Audio Autoplay Policy:** Browsers pause `AudioContext` until the first user click, tap, or key press. Clicking **Play**, clicking the preview canvas, or clicking **Export** unlocks audio immediately.
