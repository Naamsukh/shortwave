# Cost per Short

Checked 25 Dec 2026. Assumes 45 seconds, 8 scenes, 110 words of narration (about 650 characters), captions, a music bed. Captions and editing are local (ffmpeg) and cost nothing.

## Waste multiplier

Not measured yet. These are starting assumptions, to be replaced with logged numbers after the first 20 Shorts.

| Asset | Multiplier | Reasoning |
|---|---|---|
| Images | 1.5x | About 1 in 3 redone for character drift or bad hands. |
| Video clips | 2x | Motion models often warp or ignore the prompt; plan two takes per clip. |
| Voice | 1.2x | Occasional mispronunciation. |
| Generated music | 2x | Pick the better of two. |
| Script | 1x | Already counts several passes. |

## (a) Low: stills with pan and zoom

| Item | Calculation | Cost |
|---|---|---|
| Script | [Claude Haiku 5.5](https://platform.claude.com/docs/en/about-claude/pricing), a few passes | $0.01 |
| Images | 8 x $0.034, [Nano Banana 1K](https://aistudio.google.com/docs/pricing) | $0.27 |
| Motion | ffmpeg pan and zoom | $0 |
| Voice | [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), local | $0 |
| Music | [YouTube Audio Library](https://support.google.com/youtube/answer/3376882) | $0 |
| **Base** | | **$0.28** |
| **With waste** | images x1.5 | **$0.41** |

Fully local images (FLUX.2 klein 4B) would bring this near $0.

## (b) Mid: 3 clips plus 5 stills

| Item | Calculation | Cost |
|---|---|---|
| Script | [Claude Sonnet 5.6](https://platform.claude.com/docs/en/about-claude/pricing) | $0.03 |
| Images | 8 x $0.034 | $0.27 |
| Video | 3 clips x 5 s x $0.084, [Kling 3.0 Standard](https://fal.ai/models/fal-ai/kling-video/v3/standard/image-to-video) | $1.26 |
| Voice | 650 chars x $0.04 per 1k, [ElevenLabs Flash](https://elevenlabs.io/pricing/api) | $0.03 |
| Music | YouTube Audio Library | $0 |
| **Base** | | **$1.59** |
| **With waste** | images x1.5, video x2, voice x1.2 | **$2.98** |

Swapping to [MiniMax H3 Max Turbo](https://fal.ai/models/minimax/h3-max-turbo/image-to-video) at $0.04/s cuts the total to about $1.66.

## (c) High: every scene is a clip

| Item | Calculation | Cost |
|---|---|---|
| Script | Claude Sonnet 5.6, several passes | $0.05 |
| Images | 8 x $0.050, Nano Banana 2K | $0.40 |
| Video | 8 clips x 6 s x $0.10, [Veo 3.1 Fast](https://fal.ai/models/fal-ai/veo3.1/fast/image-to-video), no audio | $4.80 |
| Voice | 650 chars x $0.08 per 1k, [ElevenLabs v3](https://elevenlabs.io/pricing/api) | $0.05 |
| Music | 0.75 min x $0.15, [ElevenLabs Music](https://elevenlabs.io/pricing/api) | $0.11 |
| SFX | 20 s x $0.12 per min | $0.04 |
| **Base** | | **$5.45** |
| **With waste** | images x1.5, video x2, voice x1.2, music and SFX x2 | **$10.61** |

## Notes

- Video is 85-90% of the cost in (b) and (c). Clip count is the only lever that matters.
- Fixed cost not included: [ElevenLabs Starter](https://elevenlabs.io/pricing), $6 a month, needed for the commercial licence.
- Gemini TTS and Gemini 3.8 Flash prices double on 1 Jan 2027.
