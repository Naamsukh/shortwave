# Research report

Date: 25 Dec 2026. Status: waiting for approval. Nothing is installed or built.

## The short version

1. **Shorts are the funnel, not the income.** From 1 Feb 2027 a new channel needs 1,000 subscribers plus 20M Shorts views in 90 days (or 8,000 long-form watch hours) to join the Partner Programme, then 10M Shorts views per 90 days to earn from Shorts. Shorts pay roughly $0.07-$0.20 per 1,000 views. Each channel needs a path to long-form, fan funding or sponsors. [Policy notes](../research/market-research/youtube-policy.md)
2. **Mass-produced content cannot monetise.** The rule is judged across the whole channel. Every episode needs its own story. [Policy notes](../research/market-research/youtube-policy.md)
3. **Two genres:** animated educational storytelling, and serialised fictional mini stories. Runner-up: science and tech explainers. Most scores are judgement, not data. [Genres](../research/genre-analysis/genres.md)
4. **Four channel concepts**, one of them rendered entirely by Claude through code. [Concepts](channel-concepts.md)
5. **Cost per Short:** about $0.41 (low), $2.98 (mid), $10.61 (high). The retry allowance in those numbers is assumed. [Costs](../research/tools-evaluation/cost-per-short.md)
6. **Claude can make videos itself**, up to clean motion graphics: type, diagrams, data, flat characters. Not cinematic footage. [Claude-made video](../research/tools-evaluation/claude-made-video.md)
7. **Publishing is not blocked.** 100 API uploads a day, public uploads allowed without an audit (both confirmed on Google's pages).
8. **One metric is missing from the API:** "viewed vs swiped away" is Studio-only and must be entered by hand.

## Picks

| Area | Pick | Fallback |
|---|---|---|
| Scripts | Claude Sonnet 5.6 | Any model through OpenRouter |
| Images | Nano Banana (Gemini API) | FLUX.2 klein, local |
| Video | Kling 3.0 Standard on fal.ai | MiniMax on fal.ai |
| Voice | Kokoro, local | ElevenLabs |
| Music | YouTube Audio Library | ElevenLabs Music |
| Code-rendered video | HyperFrames + GSAP | Remotion |
| Assembly | ffmpeg | HyperFrames or Remotion for overlays |
| Captions | mlx-whisper word timings snapped to the script | WhisperX |
| Orchestration | One Claude Code skill per stage + `state.json` per video | Claude Agent SDK for batches |
| Storage | Local folders + manifest + SQLite index | R2 backup |
| Upload | porjo/youtubeuploader | Direct Data API call |

Picks rest on prices and specs. Output quality is untested until the first spike.
Details: [providers](../research/tools-evaluation/generation-providers.md), [assembly and plumbing](../research/tools-evaluation/assembly-and-plumbing.md).

## Skills to install

Nothing is installed yet. Full table with licences, install commands and rejects: [skills and MCP](../research/tools-evaluation/skills-and-mcp.md).

| Scope | Skill or tool | For |
|---|---|---|
| Root | kirbah/mcp-youtube, yt-dlp | Trend and competitor research |
| Root | AgriciDaniel/claude-youtube | Hooks, Shorts scripts, SEO |
| Root | fal-ai-community/skills + fal MCP | Images and video through one account |
| Root | porjo/youtubeuploader | Upload and schedule |
| Root | conorbronsdon/yt-analytics-mcp | Analytics (4 stars: read the code first) |
| Root | HyperFrames or Remotion skills | Code-rendered video and overlays (spike both, keep one) |
| Project | elevenlabs/skills | Only channels that need premium or cloned voices |
| Project | LoRA training on fal | Only channels with a generated recurring character |

**We write ourselves** (nothing good exists): orchestrator, trend discovery, character bible, script-to-shot-list format, caption style, ffmpeg assembly recipe, analytics-to-next-brief loop, cost tracking.

Official sources (`anthropics/skills`, `claude-plugins-official`) have no video or YouTube skills.

## Other documents

- [Channel concepts](channel-concepts.md)
- [Architecture and pipeline](architecture.md)
- [Evaluation](evaluation.md)
- [Roadmap and risks](roadmap.md)
