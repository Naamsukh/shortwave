# Skills, plugins and MCP servers to reuse

Checked 25 Dec 2026 with `gh repo view` plus each README. Nothing installed. "Push" = last push. All licences below allow commercial use unless noted.

## Recommended

| Name | Type | What it does | Push | Stars | Licence | Cost | Install | Scope | Limitation |
|---|---|---|---|---|---|---|---|---|---|
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | skill | Build, caption and render video in React | 2026-12-21 | 10.2k | No licence file in skills repo (unverified). Remotion: free for individuals and teams up to 3 | Free | `npx skills add remotion-dev/skills` | root | Paid company licence above 3 staff |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | skill + CLI | HTML/CSS/JS to MP4, captions overlay | 2026-12-25 | 113.6k | Apache-2.0 | Free | `npx skills add heygen-com/hyperframes` | root | Same job as Remotion. Spike both, keep one |
| [fal-ai-community/skills](https://github.com/fal-ai-community/skills) + [fal MCP](https://github.com/fal-ai/fal-mcp) | plugin + hosted MCP | One account for image, video (Kling, Seedance, Veo), audio. Has character-sheet, storytelling, reels-creator skills | 2026-12-17 | 300 | MIT | Pay per generation | `claude mcp add --transport http --scope user fal https://mcp.fal.ai/mcp-relay` ; `/plugin marketplace add git@github.com:fal-ai-community/skills.git` then `/plugin install fal-ai@fal-community` | root | 36 skills, most not needed. Install doc says no published release yet |
| [elevenlabs/skills](https://github.com/elevenlabs/skills) | skill | TTS, sound effects, music, speech-to-text, dubbing | 2026-12-22 | 663 | MIT | Paid API (free tier size unverified) | `npx skills add elevenlabs/skills` | root | API usage guides, not a voice-direction skill |
| [Google genmedia MCP](https://github.com/GoogleCloudPlatform/genmedia-creative-studio/tree/main/experiments/mcp-genmedia) | MCP + skills | Veo, Gemini image, Gemini TTS, Lyria direct | 2026-12-23 | 1.3k | Apache-2.0 | Google Cloud billing | Clone, then its `install-mcp-genmedia` skill (unverified) | project | In an "experiments" folder. Only if we skip fal for Veo |
| [AgriciDaniel/claude-youtube](https://github.com/AgriciDaniel/claude-youtube) | skill | 14 commands: ideate, competitor, hook, script, shorts, SEO, metadata, analyze | 2026-12-24 | 1.2k | MIT | Free | `git clone`, then its install script (unverified) | root | Beta. Built for human creators, long-form first |
| [vyralcontent/content-skills](https://github.com/vyralcontent/content-skills) | skill | Hooks, short-form scripts, Shorts-specific rules | 2026-06-22 | 523 | MIT | Free | `npx skills add vyralcontent/content-skills --skill viral-youtube-shorts` | root | Vendor sponsored. Static advice, 6 months old |
| [kirbah/mcp-youtube](https://github.com/kirbah/mcp-youtube) | MCP | Data API research: search, trending, channel top videos, transcripts, comments, niche outliers | 2026-12-23 | 41 | MIT | Free (API quota) | `claude mcp add youtube -e YOUTUBE_API_KEY=... -- npx -y @kirbah/mcp-youtube` | root | Outlier tool needs MongoDB. Few stars |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | CLI | Pull reference videos, subtitles, metadata | 2026-12-22 | 218k | Unlicense | Free | `brew install yt-dlp` | root | Analysis only. Re-uploading others' footage breaks YouTube terms |
| [m-bain/whisperX](https://github.com/m-bain/whisperX) | CLI | Word-level timestamps for captions | 2026-12-24 | 27.1k | BSD-2 | Free, local | `pip install whisperx` | root | Skip if the TTS returns timestamps. Mac speed unverified |
| [porjo/youtubeuploader](https://github.com/porjo/youtubeuploader) | CLI | Upload, schedule, metadata JSON, synthetic-media flag | 2026-12-15 | 904 | Apache-2.0 | Free | Release binary from GitHub | root | 100 uploads/day on default quota |
| [conorbronsdon/yt-analytics-mcp](https://github.com/conorbronsdon/yt-analytics-mcp) | MCP | Read-only owner analytics: retention curve, traffic sources, watch time | 2026-12-18 | 4 | MIT | Free | `git clone` + OAuth setup | root | 4 stars. Read the code first |
| [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) | repo | Claude Code workspace: script, voice, images, render. Has ffmpeg and youtube-stats skills | 2026-12-23 | 3.2k | MIT | Free + cloud GPU | `git clone` | reference | A workspace, not a plugin. Copy skills, do not adopt whole |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | repo | Topic to Short: script, stock clips, TTS, subtitles | 2026-12-25 | 150.8k | MIT | Free + API keys | none | reference | Stock-footage look. Python web app, not agent driven. Read, do not reuse |

## Looked at and rejected

| Name | Reason |
|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | No video or YouTube skills. Only `skill-creator` is useful, and superpowers already covers it |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | No media or YouTube plugins |
| [elevenlabs/elevenlabs-mcp](https://github.com/elevenlabs/elevenlabs-mcp) | Archived. Replaced by a hosted MCP (unverified) |
| [gyoridavid/short-video-maker](https://github.com/gyoridavid/short-video-maker) | Archived |
| [RayVentura/ShortGPT](https://github.com/RayVentura/ShortGPT) | No push since Feb 2025 |
| [FujiwaraChoki/MoneyPrinterV2](https://github.com/FujiwaraChoki/MoneyPrinterV2) | AGPL-3.0 |
| [Anil-matcha/AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) | Clips long videos. We make originals |
| [AgriciDaniel/claude-shorts](https://github.com/AgriciDaniel/claude-shorts) | Same: long-to-short clipping. Caption styles worth a look |
| [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | Overlaps claude-youtube. No push since Sep. Its `hooks.json` (21 formulas) is worth reading |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | SaaS marketing. Video and social skills are generic |
| [social-media-skills/skills](https://github.com/social-media-skills/skills) | 106 broad skills. Not read in depth (unverified) |
| [ZubeidHendricks/youtube-mcp-server](https://github.com/ZubeidHendricks/youtube-mcp-server) | Data API only, quiet since Aug. kirbah is leaner |
| [pauling-ai/youtube-mcp-server](https://github.com/pauling-ai/youtube-mcp-server) | 40 tools with write access in one server. Too broad. Fallback if the two picks fail |
| [jkawamoto](https://github.com/jkawamoto/mcp-youtube-transcript) and [kimtaeyoon83](https://github.com/kimtaeyoon83/mcp-server-youtube-transcript) transcript MCPs | Fine, but kirbah and yt-dlp already do transcripts |
| [anwerj/youtube-uploader-mcp](https://github.com/anwerj/youtube-uploader-mcp) | Duplicates porjo. Installs by piping a script to bash |
| Google Trends MCPs ([andrewlwn77](https://github.com/andrewlwn77/google-trends-mcp), [mamrrez](https://github.com/mamrrez/gtrends-mcp-full), others) | All under 40 stars, scrape an unofficial endpoint |
| ffmpeg MCPs ([video-creator](https://github.com/video-creator/ffmpeg-mcp), [egoist](https://github.com/egoist/ffmpeg-mcp)) | Thin wrappers. Claude runs ffmpeg directly |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Gemini API coding help. No Veo or image skill |
| Replicate MCPs | Only tiny community repos. fal covers the same models |
| [video-db/skills](https://github.com/video-db/skills) | Tied to a hosted paid backend |
| MCP registry YouTube entries | Mostly paid API resellers |

## Gaps (write our own)

- **Orchestrator.** Nothing runs research to publish end to end for original AI Shorts.
- **Trend discovery.** No reliable Google Trends or Shorts-trend tool. Build on the Data API and yt-dlp.
- **Channel and character bible.** fal has a character-sheet skill. Nothing keeps a recurring character, voice and style consistent per channel.
- **Shorts script format.** Existing skills assume a human on camera. We need script to shot list to image/video prompts.
- **Caption style.** Remotion and HyperFrames give the parts. The Shorts look (word pop, safe zones) is ours.
- **ffmpeg assembly.** No skill worth installing. Write a short recipe skill (9:16, loudness, encode).
- **Publishing.** No blocker. The private lock on unaudited projects was removed on 2 Nov 2026 ([revision history](https://developers.google.com/youtube/v3/revision_history)). Always set `privacyStatus`; leaving it out now means public.
- **Analytics feedback loop.** Tools return numbers. Nothing turns retention data into the next script brief.
- **Cost tracking** per video across fal, ElevenLabs and Google.
