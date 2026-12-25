# Generation providers

Checked 25 Dec 2026. Prices are read from the linked pages. "Unverified" means I could not confirm it on an official page. Quality is untested; verdicts come from specs and price.

## Image (recurring character)

| Name | Price | API | Commercial | Open | Verdict |
|---|---|---|---|---|---|
| [Nano Banana 2.1 / 3](https://aistudio.google.com/docs/pricing) (Google) | $0.034 per 1K image, $0.050 at 2K | Yes | Yes on paid tier (terms unverified) | No | Up to 14 reference images and 9:16, per [fal](https://fal.ai/models/fal-ai/nano-banana-2/edit). |
| [FLUX 3 Image](https://bfl.ai/pricing) (BFL) | $0.048 per 1K image | Yes | Yes | No | Reference images included in the price. |
| [Seedream 5.5](https://docs.dev.runwayml.com/guides/pricing/) (via Runway) | $0.02 per image + $0.008 per reference | Yes | Unverified | No | Cheapest hosted option with references. |
| [GPT Image 2](https://developers.openai.com/api/docs/pricing) | $30 per 1M image output tokens; per-image price unverified | Yes | Yes | No | Cost hard to predict. |
| [FLUX.2 klein 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) | Free local, or [$0.014 per MP](https://bfl.ai/pricing) | Yes | Yes, Apache 2.0 | Yes | Multi-reference. About 13 GB. Mac speed unverified. |
| [Z-Image Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) | Free local, or [$0.005 per MP](https://fal.ai/pricing) | Yes | Yes, Apache 2.0 | Yes | Reference support unverified. Fits 16 GB; MPS mentioned. |

- **Pick:** Nano Banana via the Gemini API. Cheap, and one character sheet can drive every scene.
- **Fallback:** FLUX.2 klein 4B. Open, local, same reference workflow.
- **LoRA:** [fal FLUX.2 trainer](https://fal.ai/models/fal-ai/flux-2-trainer) costs $0.0064 per step ($6.40 per 1,000 steps), 9-50 images. Only train one if reference images drift.

## Video (image-to-video)

| Name | Price | API | Commercial | Open | Verdict |
|---|---|---|---|---|---|
| [Kling 3.0 Standard](https://fal.ai/models/fal-ai/kling-video/v3/standard/image-to-video) | $0.084/s, $0.126/s with audio | Yes (fal, Runway) | Tagged commercial on fal | No | Has "elements" (character references). |
| [Veo 3.1 Fast](https://fal.ai/models/fal-ai/veo3.1/fast/image-to-video) | $0.10/s, $0.15/s with audio (720p or 1080p) | Yes (fal, Runway) | Tagged commercial on fal | No | Not on Google's own price page any more. |
| [Gemini Omni 1.2 Flash](https://aistudio.google.com/docs/pricing) | About $0.07/s at 720p, $0.10/s at 1080p | Yes | Terms unverified | No | Google's current video model. 9:16 unverified. |
| [Seedance 2.0 Fast](https://fal.ai/models/bytedance/seedance-2.0/fast/image-to-video) | $0.24/s at 720p | Yes | Tagged commercial on fal | No | 9:16, 4-15 s, audio included. Expensive. |
| [MiniMax H3 Max Turbo](https://fal.ai/models/minimax/h3-max-turbo/image-to-video) | $0.025/s at 480p, $0.04/s at 768p, $0.08/s at 1080p | Yes | Tagged commercial on fal | No | Cheapest credible clip. 9:16 unverified. |
| [Wan 3.0](https://fal.ai/models/alibaba/wan-3.0/image-to-video) | $0.05/s at 480p, $0.10/s at 720p | Yes | Tagged commercial on fal | 2.2 is Apache 2.0; 3.0 unverified | Too slow on a Mac (one report: 82 min per 2 s clip, unverified). |

- **Pick:** Kling 3.0 Standard on fal. Character elements at a mid price.
- **Fallback:** MiniMax H3 Max Turbo. Half the price for filler shots.
- **Also checked:** Sora API was [shut down on 24 Sep 2026](https://developers.openai.com/api/docs/guides/video-generation). [Runway](https://docs.dev.runwayml.com/guides/pricing/) gen4_turbo is $0.05/s and gen4.5 is $0.12/s. [Luma Ray3.2](https://lumalabs.ai/api/pricing) is 100 credits per 5 s at 720p; dollar value unverified. [Grok Imagine 1.5](https://fal.ai/models/xai/grok-imagine-video/v1.5/image-to-video) is $0.14/s at 720p. Kling's direct API price is unverified.

## Voice

| Name | Price | API | Commercial | Open | Verdict |
|---|---|---|---|---|---|
| [ElevenLabs](https://elevenlabs.io/pricing/api) | $0.08 per 1k chars (v3), $0.04 (Flash) | Yes | [Starter ($6/mo) and up](https://elevenlabs.io/pricing) | No | Instant clone on Starter, professional on Creator ($22/mo). |
| [Cartesia Sonic](https://cartesia.ai/pricing) | $5/mo for 100k chars ($0.05 per 1k) | Yes | Pro ($5/mo) and up | No | Instant cloning included. |
| [Gemini 3.8 Flash TTS](https://aistudio.google.com/docs/pricing) | About $0.0023 per 10 s of audio; doubles on 1 Jan 2027 | Yes | Terms unverified | No | Cheapest hosted. Preset voices. |
| [OpenAI TTS](https://developers.openai.com/api/docs/pricing) | tts-1 $0.015 per 1k chars; gpt-4o-mini-tts $12 per 1M audio tokens | Yes | Yes | No | Preset voices, no cloning. |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | Free local | Local | Yes, Apache 2.0 | Yes | 54 voices, no cloning. Runs on a Mac ([kokoro-mlx](https://github.com/gabrimatic/kokoro-mlx)). |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) | Free local | Local | Yes, MIT | Yes | Clones voices. Retired Aug 2026; output watermarked. |

- **Pick:** Kokoro locally. Free, and one preset voice per character never drifts.
- **Fallback:** ElevenLabs for cloned or more expressive voices.
- F5-TTS and Orpheus: licence and Mac support unverified.

## Music and SFX

| Name | Price | API | Commercial | Open | Verdict |
|---|---|---|---|---|---|
| [YouTube Audio Library](https://support.google.com/youtube/answer/3376882) | Free | No | Yes, Content ID safe; some tracks need credit | No | Safest. Download a batch by hand. |
| [ElevenLabs Music / SFX](https://elevenlabs.io/pricing/api) | Music $0.15/min, SFX $0.12/min | Yes | Starter and up | No | Clear API and licence. |
| [Lyria](https://aistudio.google.com/docs/pricing) (Google) | $0.04 per 30 s clip, $0.10 per song (Lyria 4) | Yes | Terms unverified | No | Cheap. Check terms first. |
| [Suno](https://suno.com/pricing) | Pro $10/mo, 2,500 credits | No public API (unverified) | Paid plans only | No | Manual use only. Avoid third-party wrappers. |
| [Udio](https://www.udio.com/pricing) | Unverified | Unverified | Unverified; reports say personal use, no downloads | No | Skip. |
| [Stable Audio 3.0](https://stability.ai/license) | Free under $1M revenue (Community licence); API price unverified | Unverified | Yes under $1M | Yes | Local option; Mac support unverified. |

- **Pick:** YouTube Audio Library. Free, and the only source YouTube calls copyright-safe.
- **Fallback:** ElevenLabs Music and SFX through the API.

## LLM (scripts)

| Name | Price per 1M tokens (in / out) | API | Commercial | Open | Verdict |
|---|---|---|---|---|---|
| [Claude Sonnet 5.6](https://platform.claude.com/docs/en/about-claude/pricing) | $2 / $10 | Yes | Yes | No | Default writer. |
| [Claude Haiku 5.5](https://platform.claude.com/docs/en/about-claude/pricing) | $0.10 / $0.50 | Yes | Yes | No | Bulk drafts and checks. |
| [Gemini 3.8 Flash](https://aistudio.google.com/docs/pricing) | $0.75 / $3.75; doubles 1 Jan 2027 | Yes | Yes | No | Second opinion. |
| [GPT-6 luna](https://developers.openai.com/api/docs/pricing) | $0.10 / $0.50 | Yes | Yes | No | Cheap alternative. |
| [OpenRouter](https://openrouter.ai/pricing) | Model price + 5.5% on credit purchases | Yes | Yes | No | One key for every model. |
| [LiteLLM](https://github.com/BerriAI/litellm) | Free (unverified) | Library | Unverified | Yes | Same idea, self-hosted. |

- **Pick:** Claude Sonnet 5.6. A script costs about $0.02, so pay for quality.
- **Fallback:** Any model through OpenRouter.

## Avoiding lock-in

- One small interface per category: `generate_image`, `image_to_video`, `speak`, `make_music`, `write`. Each takes a plain request and returns a file path plus cost.
- Provider and model names live in config, never in pipeline code.
- Default adapter is an aggregator (fal for media, OpenRouter for text): one key, one bill.
- Go direct only where cheaper or required: Gemini API for images, ElevenLabs for voice.
- Store prompt, seed, references and model id with every asset.
- Log cost per call from day one.
