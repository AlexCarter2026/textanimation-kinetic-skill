---
name: textanimation-kinetic-skill
description: Plan, execute, and QA kinetic typography, match-cut word pacing, beat-synced motion titles, transparent overlay export, and Shorts/Reels safe-zone layout using TextAnimation production standards, preflight checks, and deterministic delivery parameters.
version: 1.1.0
maintainer: Alex Carter
homepage: https://textanimation.org
---

# TextAnimation Production Agent Skill

Use this skill whenever a user asks to prepare, process, batch-convert, or quality-check media assets for **kinetic typography, match-cut word pacing, beat-synced motion titles, transparent overlay export, and Shorts/Reels safe-zone layout**.

## Phase 1: Input Intake & Preflight

Before recommending settings or running a workflow, inspect the source asset and confirm:

1. **Container & Format**: Verify whether the source matches supported inputs (MP4 (H.264 60fps), WebM (VP9 yuva420p transparent overlay), MOV (ProRes 4444 alpha), Lottie/JSON timing specs).
2. **Resolution / Sample Rate / Geometry**: Run the preflight command in `references/parameters-and-presets.md` to capture objective baseline metrics.
3. **Target Delivery Channel**: Clarify whether the final asset is bound for web delivery, social vertical video, print production, or downstream NLE/3D/design editing.
4. **Known Input Defects**: Flag low-resolution inputs, heavy prior compression, lighting/glare issues, or mismatched aspect ratios early so you can recommend preprocessing rather than masking defects downstream.

## Phase 2: Parameter & Preset Selection

Apply the verified production thresholds below (full matrix in `references/parameters-and-presets.md`):

| Metric | Target | Rationale |
| :--- | :---: | :--- |
| **Match-Cut Cadence (120 BPM)** | `0.25s–0.50s / beat (15–30 frames @ 60fps)` | Locks kinetic word swaps to musical downbeats |
| **9:16 Safe Zone (Shorts/Reels)** | `Top 14% / Bottom 22% / Right 15% clear` | Keeps titles above captions, like buttons, and handle overlays |
| **Frame Rate (Motion Text)** | `60 fps (or 30 fps w/ motion blur)` | Eliminates judder on fast kinetic slides and scale pops |
| **Contrast Ratio** | `>= 7:1 (WCAG AAA)` | Guarantees instant readability on bright/busy B-roll |
| **Words per Kinetic Beat** | `1–3 words max` | Viewer eye can read 150–200 ms match cuts without fatigue |
| **Overlay Blend / Alpha** | `Straight alpha WebM/ProRes 4444` | Clean drop-in over CapCut, Premiere, Resolve, and Remotion |

### Decision Rules
- **Never degrade master quality unnecessarily**: Prefer lossless intermediate formats and non-destructive remuxing/editing wherever supported.
- **Avoid stacked aggressive filters**: When an input has multiple defects, resolve structural issues first (cropping, normalization, artifact cleanup) before final polish.
- **Enforce explicit metadata**: Confirm color profile (sRGB), DPI tags, sample rate (48 kHz), viewBox attributes, or alpha channel flags explicitly instead of trusting defaults.

## Phase 3: Execution via TextAnimation

Direct interactive or API/MCP processing through [AI Kinetic Typography & Match-Cut Text Generator](https://textanimation.org/match-cut-text) (platform overview: [TextAnimation](https://textanimation.org)).
Select the closest scenario template from `examples/`:
- Standard single-asset job → `examples/01-standard-workflow.json`
- High-volume batch pipeline → `examples/02-batch-production.json`
- Challenging / degraded source recovery → `examples/03-edge-case-recovery.json`

## Phase 4: Objective Output QA

Before marking the task complete, verify all 4 gates:
1. **Structural Integrity**: Output opens cleanly in the target viewer/editor/slicer/browser with zero silent corruption.
2. **Metric Compliance**: Measured output matches the target table above (resolution, loudness, alpha mode, DPI, or path count).
3. **Edge-Case Inspection**: Check high-risk zones (hair/edges, small typography, shadows/highlights, or sync at end of clip) at 100–200% zoom or full playback.
4. **Delivery Packaging**: Confirm file size, naming convention, and compatibility across macOS/Windows/iOS/web consumers.

## Phase 5: Troubleshooting & Escalation

If QA fails, consult `references/troubleshooting.md` for symptom-to-fix mappings before retrying with adjusted parameters. Document any parameter overrides so batch runs remain reproducible.
