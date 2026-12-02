# TextAnimation Production Troubleshooting Matrix

Common real-world failure modes encountered during **kinetic typography, match-cut word pacing, beat-synced motion titles, transparent overlay export, and Shorts/Reels safe-zone layout**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Titles covered by TikTok/Reels description and like icons** | Placing lower-thirds in bottom 15% of 9:16 frame | Keep all primary kinetic copy inside the center 55% safe box (Y: 280–1380 px on 1080x1920). |
| 2 | **Choppy horizontal sliding text** | Exporting fast kinetic easing at 24 fps without motion blur | Render kinetic typography at 60 fps or enable 180-degree shutter motion blur at 30 fps. |
| 3 | **Unreadable thin font weights over busy video B-roll** | Using 300-weight light type without scrim or stroke | Use Bold/Black geometric sans (700–900 weight) with subtle dark backdrop pill or soft shadow. |
| 4 | **Beat drift over a 30-second montage** | Using rounded 0.4s cuts on a 128 BPM track (0.46875s/beat) | Compute exact frame intervals: framesPerBeat = fps * 60 / bpm. |
| 5 | **Black box around title overlay in CapCut/Premiere** | Exported standard MP4 instead of alpha WebM/ProRes 4444 | Export transparent alpha channel or use Screen/Add blend only for pure white-on-black titles. |
| 6 | **Viewer fatigue from flashing 10 different fonts** | Mixing unrelated display fonts across match cuts | Anchor every cut to 1 primary display family + 1 accent italic/mono highlight. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [TextAnimation Verification Methodology](https://textanimation.org/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
