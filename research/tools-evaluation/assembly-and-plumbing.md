# Assembly and plumbing

Researched 25 Dec 2026. Repo stats from `gh repo view`. "Unverified" means not confirmed in an official source.

## 1. Video assembly

| Tool | Good at | Weak at | Status |
|---|---|---|---|
| ffmpeg | Concat, audio mix, loudness, burn subtitles, encode. Free, fast | Complex filter graphs are hard to read | Standard |
| [MoviePy](https://github.com/Zulko/moviepy) | Python timeline code | Slow. Last push Aug 2026 | MIT |
| Remotion / HyperFrames | Overlays, captions and motion in the frame | Slower than ffmpeg for plain joins | Active |
| [editly](https://github.com/mifi/editly) | JSON to video | Last push May 2025 | Stale |
| Shotstack, Creatomate, JSON2Video | Hosted render from JSON | Paid per render, assets leave the Mac. Prices unverified | SaaS |

- **Pick:** ffmpeg, called from small scripts.
- **Fallback:** HyperFrames or Remotion when a video needs animated overlays.

## 2. Captions

| Option | What it gives | Note |
|---|---|---|
| mlx-whisper ([mlx-examples](https://github.com/ml-explore/mlx-examples)) | Word timestamps, fast on Apple Silicon | Repo last pushed Apr 2026 |
| [whisper.cpp](https://github.com/ggerganov/whisper.cpp) | Word timestamps, no Python | Active |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Word timestamps | CPU only on Mac |
| [WhisperX](https://github.com/m-bain/whisperX) | Whisper plus forced alignment, tighter word times | CPU only on Mac, fine for 60 s |
| [ctc-forced-aligner](https://github.com/MahmoudAshraf97/ctc-forced-aligner) | Aligns a known script to audio, no transcription errors | Small project, 594 stars |
| TTS timestamps | [ElevenLabs returns character-level times](https://elevenlabs.io/docs/api-reference/text-to-speech/convert-with-timestamps), group into words. Kokoro word times: unverified | Only if that TTS is used |
| Burn with ASS (ffmpeg + libass) | Karaoke-style word highlight, one command | Limited animation |
| Render in the frame (HTML/React) | Any style, bounce, emoji, colour per word | Only for code-rendered videos |

- **Pick:** mlx-whisper for word times, then replace its words with the known script. Burn with ASS for footage channels, render in the frame for the Claude-made channel.
- **Fallback:** WhisperX forced alignment if timing drifts.

## 3. Orchestration (16 stages, approval gates)

| Option | Resumable | Approval gates | Cost tracking | Overhead |
|---|---|---|---|---|
| Claude Code skills + `state.json` per video | Yes, read the file | Yes, stage stops at `awaiting_approval` | Write cost per stage into the file | None |
| [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) | Yes, with the same file | Yes, in your code | Reports cost per run | A script to maintain |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Yes, checkpoints | Yes, interrupts | Manual | New framework |
| [Temporal](https://github.com/temporalio/temporal) | Yes | Yes, signals | Manual | Needs a server. Too much |
| [Prefect](https://github.com/PrefectHQ/prefect) | Yes | Yes, pause | Manual | Needs a server |
| [Inngest](https://github.com/inngest/inngest) | Yes | Yes, wait for event | Manual | Dev server, not MIT |
| [n8n](https://github.com/n8n-io/n8n) | Partly | Yes, wait node | Manual | GUI flows, hard to keep in Git |

- **Pick:** Claude Code skills, one per stage, plus `state.json` per video (stage, status, cost, approvals).
- **Fallback:** Claude Agent SDK script to run the same stages unattended in batches.

## 4. Storage

| Option | Use | Note |
|---|---|---|
| Folder per video + `manifest.json` | Script, audio, clips, final MP4, state | Easy to inspect and resume |
| SQLite | Index across videos: status, costs, YouTube IDs, analytics | One file, rebuildable from manifests |
| Git LFS | Versioning media | Costs money, slow, no benefit here |
| R2 / S3 | Off-site backup of finals | R2 has no egress fee (unverified today) |

- **Pick:** Local folders + manifest, SQLite index. Git holds code and text only, media is gitignored.
- **Fallback:** Add R2 backup of final MP4s when the library grows.

## 5. YouTube integration

| Need | How |
|---|---|
| Upload | `videos.insert`, resumable upload |
| Schedule | `status.privacyStatus=private` + `status.publishAt` |
| Thumbnail | `thumbnails.set`, Shorts supported since Nov 2026 |
| Several channels | One Cloud project, one OAuth client, one stored refresh token per channel |
| Metrics | YouTube Analytics API per video, daily pull into SQLite |

- **Pick:** Own small uploader script on the Data API v3, one token file per channel.
- **Fallback:** Manual upload in Studio, API only for analytics.

## YouTube API facts

**Quota** ([quota costs](https://developers.google.com/youtube/v3/determine_quota_cost), [audits](https://developers.google.com/youtube/v3/guides/quota_and_compliance_audits))
- `videos.insert` has its own bucket since 1 Jun 2026: 100 uploads per day per project, 1 unit each.
- `search.list` has its own bucket: 100 calls per day.
- Everything else shares 10,000 units per day. `videos.update` 50, `thumbnails.set` 50, most `list` calls 1.
- Quota resets at midnight Pacific. More quota needs a compliance audit.
- The old figure of 1,600 units per upload is out of date.

**Private lock** ([revision history](https://developers.google.com/youtube/v3/revision_history))
- Removed on 2 Nov 2026. Uploads from unverified projects are no longer forced to private.
- No audit is needed for public uploads within default quota.
- If `privacyStatus` is omitted the video is public. Always set it.

**Scheduling and flags** ([videos resource](https://developers.google.com/youtube/v3/docs/videos))
- `publishAt` works only if the video is private and was never published.
- Set `selfDeclaredMadeForKids`. Set `containsSyntheticMedia` when content is realistic and synthetic.

**OAuth** ([Google OAuth](https://developers.google.com/identity/protocols/oauth2))
- Consent screen in "Testing" status: refresh tokens expire after 7 days. Move the app to production.
- Whether an unverified production app keeps working for personal use: unverified.
- Refresh tokens also die after six months unused.

**Analytics exposed by the API** ([metrics](https://developers.google.com/youtube/analytics/metrics), [channel reports](https://developers.google.com/youtube/analytics/channel_reports))
- `views` (for Shorts: every play or replay, no minimum watch time)
- `engagedViews` (the older, stricter count, used for earnings)
- `averageViewDuration`, `averageViewPercentage`, `estimatedMinutesWatched`
- Retention curve: `audienceWatchRatio`, `relativeRetentionPerformance`. One video per query.
- `subscribersGained`, `subscribersLost`, `likes`, `comments`, `shares`
- `estimatedRevenue`: needs the `yt-analytics-monetary.readonly` scope and a channel in the Partner Programme.
- `creatorContentType` dimension splits Shorts from long videos (values not rechecked).
- Thumbnail impressions and CTR: only in the bulk [Reporting API](https://developers.google.com/youtube/reporting/v1/reports/channel_reports) (`channel_reach_basic_a1`), not in live queries.

**Not in the API (Studio only)**
- "Viewed vs swiped away" / "stayed to watch".
- Shorts feed "shown in feed" count. Not found in either API.

Workaround: read swipe rate by hand in Studio, or use `engagedViews / views` as a proxy.
