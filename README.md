# TextAnimation Agent Skill (`textanimation-kinetic-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **kinetic typography, match-cut word pacing, beat-synced motion titles, transparent overlay export, and Shorts/Reels safe-zone layout** powered by [TextAnimation](https://textanimation.org).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. TextAnimation Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Kinetic Typography & Match-Cut Text Generator](https://textanimation.org/match-cut-text) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/textanimation-kinetic-skill.git ~/.claude/skills/textanimation-kinetic-skill
```

Then invoke the skill whenever your task involves kinetic typography, match-cut word pacing, beat-synced motion titles, transparent overlay export, and Shorts/Reels safe-zone layout. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Match-Cut Cadence (120 BPM)** | `0.25s–0.50s / beat (15–30 frames @ 60fps)` | Locks kinetic word swaps to musical downbeats |
| **9:16 Safe Zone (Shorts/Reels)** | `Top 14% / Bottom 22% / Right 15% clear` | Keeps titles above captions, like buttons, and handle overlays |
| **Frame Rate (Motion Text)** | `60 fps (or 30 fps w/ motion blur)` | Eliminates judder on fast kinetic slides and scale pops |
| **Contrast Ratio** | `>= 7:1 (WCAG AAA)` | Guarantees instant readability on bright/busy B-roll |
| **Words per Kinetic Beat** | `1–3 words max` | Viewer eye can read 150–200 ms match cuts without fatigue |
| **Overlay Blend / Alpha** | `Straight alpha WebM/ProRes 4444` | Clean drop-in over CapCut, Premiere, Resolve, and Remotion |

## Supported Formats

- **Primary Formats**: MP4 (H.264 60fps), WebM (VP9 yuva420p transparent overlay), MOV (ProRes 4444 alpha), Lottie/JSON timing specs
- **Verification Standard**: Aligned with [TextAnimation Verification Methodology](https://textanimation.org/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (15-Second SaaS Launch Hook (120 BPM Match-Cut Text)) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Vertical Shorts Title Pack (10 Transparent 9:16 Overlays)) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Fixing High-Contrast White Text Over Bright Snow/Sky Footage) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [TextAnimation](https://textanimation.org)
- **Primary Workflow Tool**: [AI Kinetic Typography & Match-Cut Text Generator](https://textanimation.org/match-cut-text)
- **Quality & Testing Methodology**: [TextAnimation Methodology](https://textanimation.org/methodology)
- **Maintainer**: [Alex Carter](https://textanimation.org/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/et9noLWg404)

## License

MIT — see [`LICENSE`](./LICENSE).
