# Architecture and pipeline

A proposal. Nothing here is built.

## Principles

- One Claude Code skill per pipeline stage. Skills are generic and live at the root.
- Each channel is a folder of settings and creative direction. No channel logic in root code.
- One interface per provider category (image, video, voice, music, LLM). Swapping a provider is a config change.
- Each video is a folder with a `state.json`. Every stage reads it, does its work, writes it back. Any stage can be re-run.
- Every paid call is logged with its cost.

## Repository

```
shortwave/
├── skills/            one skill per stage, reusable by every channel
├── core/
│   ├── providers/     image, video, voice, music, llm: one interface each
│   ├── pipeline/      state machine, approval gates, cost log
│   ├── assembly/      ffmpeg recipes, captions
│   └── youtube/       upload, analytics
├── channels/
│   └── <channel>/     channel.yaml, character bible, prompts, style guide
├── shared/            templates, fonts, licensed music
├── research/          genre, tool and market research
├── docs/              decisions, architecture, roadmap
├── data/              SQLite index of videos, costs, metrics (not in Git)
├── output/            video folders with state.json and media (not in Git)
└── config/            .env.example, provider defaults
```

Changes from the original sketch: `projects/` is `channels/`, `shared/characters` moves into each channel so identities stay separate, and `core/agents` is replaced by root skills.

## Pipeline

**Gate** means the pipeline stops until you approve.

| # | Stage | Input | Output | If it fails |
|---|---|---|---|---|
| 1 | Trend discovery | Channel brief | Ranked topic list | Use the backlog |
| 2 | Topic selection | Topic list | One topic. **Gate 1** | Pick again |
| 3 | Idea generation | Topic | 3 angles with hooks | Regenerate |
| 4 | Script | Chosen angle | Script with timings | Regenerate |
| 5 | Script check | Script | Score on hook, pacing, originality, facts. **Gate 2** | Back to 4, twice at most |
| 6 | Scene planning | Script, character bible | Shot list | Regenerate |
| 7 | Storyboard | Shot list | One still per scene, cost estimate. **Gate 3** | Redo single scenes |
| 8 | Image and video | Approved stills | Scene clips | Retry, then fall back to a still with motion |
| 9 | Voiceover | Script | Audio and word timings | Retry, then fallback voice |
| 10 | Music and effects | Mood tag | Music bed, effects | Use the library track |
| 11 | Assembly | Clips, audio | Rough cut | Stop and report |
| 12 | Subtitles | Word timings | Styled captions | Fall back to Whisper timings |
| 13 | Quality check | Rough cut | Checks: length, 9:16, loudness, caption sync, black frames | Back to the failing stage |
| 14 | Final render | Checked cut | MP4, title, description. **Gate 4** | Re-render |
| 15 | Publish | Approved MP4 | Scheduled upload, privacy always set | Retry, keep the file |
| 16 | Analytics | Video ID | Metrics at 1, 7 and 28 days | Retry next day |

Gate 3 is the money gate: everything before it costs cents, everything after it costs dollars.
Stage 16 feeds stage 1: what worked changes the next brief.

The Claude-made channel skips stages 7-8's generated media. Its "storyboard" is a rendered preview.
