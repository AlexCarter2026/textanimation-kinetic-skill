# TextAnimation Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **kinetic typography, match-cut word pacing, beat-synced motion titles, transparent overlay export, and Shorts/Reels safe-zone layout** aligned with [TextAnimation Methodology](https://textanimation.org/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Match-Cut Cadence (120 BPM)** | `0.25s–0.50s / beat (15–30 frames @ 60fps)` | Locks kinetic word swaps to musical downbeats |
| **9:16 Safe Zone (Shorts/Reels)** | `Top 14% / Bottom 22% / Right 15% clear` | Keeps titles above captions, like buttons, and handle overlays |
| **Frame Rate (Motion Text)** | `60 fps (or 30 fps w/ motion blur)` | Eliminates judder on fast kinetic slides and scale pops |
| **Contrast Ratio** | `>= 7:1 (WCAG AAA)` | Guarantees instant readability on bright/busy B-roll |
| **Words per Kinetic Beat** | `1–3 words max` | Viewer eye can read 150–200 ms match cuts without fatigue |
| **Overlay Blend / Alpha** | `Straight alpha WebM/ProRes 4444` | Clean drop-in over CapCut, Premiere, Resolve, and Remotion |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,width,height,r_frame_rate,pix_fmt,duration -of default=noprint_wrappers=1 "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (MP4 (H.264 60fps)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [TextAnimation](https://textanimation.org).
