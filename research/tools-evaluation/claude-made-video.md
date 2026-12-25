# Can Claude make the videos itself?

Researched 25 Dec 2026. Repo stats from `gh repo view`. Nothing was installed or rendered for this note.

## Verdict

- Yes. Claude writes HTML or React, a headless browser renders it frame by frame, ffmpeg encodes the MP4.
- Ceiling: clean motion graphics (type, diagrams, charts, UI mock-ups, simple flat characters). Not footage, not realistic scenes.
- Quality depends on the design system and a stills review loop, not on the framework.

## Routes

| Route | What it is | Licence | Maintained? | Claude writes it | Best for | Limitation |
|---|---|---|---|---|---|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML + data attributes to MP4, headless Chrome + ffmpeg. Runs GSAP, CSS, Lottie, three.js, anime.js | Apache-2.0 | Yes, pushed today, 113k stars | Very well, plain HTML. Official Claude Code plugin | Shorts from HTML, agent-first | Young. Needs Node 22.19+. Not tested here |
| [Remotion](https://github.com/remotion-dev/remotion) + [official skills](https://github.com/remotion-dev/skills) | React components to MP4 | Custom. [Free for individuals and companies up to 3 people](https://www.remotion.dev/docs/license/pricing). Above that: $25/seat/month or $0.01/render with $100/month minimum | Yes, pushed today, 81k stars | Very well, with the skills (captions, audio, render) | Templated series, data-driven batches | React build step. Licence changes if the team grows past 3 |
| Own HTML + [GSAP](https://github.com/greensock/GSAP) + Playwright + ffmpeg | A paused timeline, `seek(t)`, screenshot each frame | GSAP: [free standard licence](https://gsap.com/community/standard-license/), commercial use covered | GSAP yes | Very well | Full control, about 60 lines of renderer | You build audio, captions and scene tooling yourself |
| [anime.js](https://github.com/juliangarnier/anime) | Timeline library, same use as GSAP | MIT | Yes | Well | Where MIT is required | Fewer text and SVG plugins than GSAP |
| [Manim Community](https://github.com/ManimCommunity/manim) | Python math animation | MIT | Yes | Well, but layout bugs are common | Math, geometry, graphs | Text and layout are weak. Slow to iterate |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | TypeScript generators on canvas | MIT | Slow, last push Jul 2026 | Fair | Hand-tuned explainers | Editor-first, not headless-first |
| [Revideo](https://github.com/redotvideo/revideo) | Motion Canvas fork with headless render | MIT | Slow, last push Jul 2026 | Fair | API rendering | Small community |
| [Theatre.js](https://github.com/theatre-js/theatre) | Visual keyframe editor | Apache-2.0 | No, last push Aug 2024 | Poor fit | Hand animation | Skip |
| [three.js](https://github.com/mrdoob/three.js) | WebGL 3D scenes | MIT | Yes | Well for simple scenes | 3D objects, particles, as a layer inside HTML | Must be driven by the frame clock, not real time |
| SVG + [Lottie](https://github.com/airbnb/lottie-web) | Vector animation, JSON playback | MIT | lottie-web slow, last push Sep 2025 | SVG: well. Lottie JSON by hand: badly | Icons, line drawing, imported assets | Claude cannot author good Lottie files |
| [Rive](https://github.com/rive-app/rive-wasm) | Character rigs made in the Rive editor | MIT runtime | Yes | Cannot author, the editor is a GUI | Playing a pre-made rig | Needs a human animator. Frame capture unverified |

## Pick and fallback

- **Pick:** HyperFrames with GSAP timelines, rendered locally. It is the owner's existing method, packaged and maintained.
- **Fallback:** Remotion with its official skills (free while Shortwave is one person). Manim only for a math series.

## Reuse from the two existing kits

| Kit | Reusable | Not reusable |
|---|---|---|
| `~/.claude/skills/motion-ad` | The method: one HTML page, paused GSAP timeline, `window.seek / DURATION / ready`, stills contact sheet before the full render. 9:16 is already supported (`--size 1080x1920`) | The template is a product ad, not a Short. No audio, no captions. **Licence is CC BY-NC 4.0** (from danny.md), so do not copy its files into a monetised pipeline. Rewrite the small renderer or use HyperFrames |
| `explainer-videos` | `NarratedScene.narrate()` (one block per spoken line, writes `.srt`), the palette, `render.sh`. The TTS work: Kokoro-82M via mlx-audio, Apache-2.0, 14.5x realtime, repeatable durations | It is 16:9 at 1080p60 and has one video. Needs a 1080x1920 config and larger type. Manim suits only math topics |

The TTS pick (Kokoro) carries over to every route.

## Genres

**Suitable**
- Kinetic typography: quotes, facts, word-by-word hooks
- Diagram explainers: how X works, flows, comparisons
- Data stories: bar races, counters, maps, timelines
- Math and logic puzzles (Manim or SVG)
- Code and tech explainers, fake UI and chat screens
- Quizzes, rankings, countdowns
- Simple flat 2D characters built from SVG shapes, limited poses

**Unsuitable**
- Anything needing real footage, faces or photoreal scenes
- Story or drama with expressive character acting
- Food, travel, ASMR, satisfying-video loops
- Fluid hand-drawn animation and lip sync

## Published examples

- Many tutorials show Claude Code + Remotion Shorts pipelines, for example [this one](https://learnwithhasan.com/guide/how-to-make-faceless-youtube-shorts-with-claude-code/). Output is motion graphics with captions.
- No verified Shorts channel built only this way with public results was found. Treat growth claims as unverified.
