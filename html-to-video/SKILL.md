---
name: html-to-video
description: Render deterministic MP4 video from HTML/CSS using HyperFrames (headless Chrome + ffmpeg, Apache-2.0, no API keys, no GPU, no per-render fees). Use when asked to "make a video", "animate this", "render a clip", "add burned-in captions", "build a promo/explainer/social clip", or when hand-rolling ffmpeg filter chains for motion graphics. Also covers when NOT to use it: screen recordings, avatars, and text-to-speech are out of scope.
---

# HTML → Video

Motion graphics as code. You write HTML+CSS with timing attributes; the engine renders a deterministic MP4 with headless Chrome and ffmpeg.

Project: `heygen-com/hyperframes` — Apache-2.0, TypeScript. Needs Node 22+ and ffmpeg. **No API keys, no paid service, no GPU, no per-render cost.** Runs locally or distributed on AWS Lambda.

## When to reach for it

- **Pure motion graphics**: promo clips, social cuts, explainers, data visualisations, animated titles and lower thirds. Anything where you would otherwise be hand-writing an ffmpeg filter chain.
- **Burned-in captions.** It does them natively — see the libass note below, which is the usual reason captions turn painful.
- **Deterministic composition and timing.** Same input, same MP4. Beats tracking segment durations by hand and stitching with `concat`.
- **Agent-driven pipelines.** Its stated design goal is being driven by agents, so the output is reproducible rather than interactive.

## When NOT to

- **It does not record a screen.** If the content of your video is a real product being used, you still need a screen recorder (Playwright's `recordVideo`, or equivalent). HyperFrames renders the graphics around that footage, not the footage.
- **It does not do text-to-speech or avatars.** Narration stays with whatever TTS you already use.
- **It does not normalise audio.** Keep your own loudness pass — e.g. two-pass `loudnorm` targeting −14 LUFS for platform delivery.

So the honest framing: it replaces the *chrome* around a recording — slides, captions, transitions, composition — not the recording itself.

## The libass trap, and why captions are the strongest reason to try it

Check before you write any subtitle code:

```sh
ffmpeg -hide_banner -version | grep -o enable-libass || echo "NO libass"
ffmpeg -hide_banner -filters | grep -E '^\s*\S+\s+subtitles\s'
```

Many ffmpeg builds — including Homebrew's on macOS, verified on 8.1.1 — ship **without libass**. With no libass there is no `subtitles` filter, so the usual workaround is: render one PNG per caption line, then composite each with

```
overlay=x:y:enable='between(t,START,END)'
```

That works, but it is brittle: one filter chain entry per line, timings duplicated between the caption source and the filter graph, and any drift is silent. If a pipeline already carries that hack, replacing just the caption layer is the highest-value, lowest-risk slice to migrate.

## Evaluating it against an existing pipeline

Do not migrate a working video pipeline wholesale. Trial it on **one** artefact — pick the one with the most captions — and rebuild **only** the slide and caption layer, leaving the recording and audio untouched. Compare:

- total duration and per-segment sync against the original
- caption legibility and position at the target resolution
- output size and encode time
- whether any timing bookkeeping disappeared from your own code

Migrate that layer only if it ties or wins. If it does not, you have lost one experiment instead of a pipeline.

## Due diligence worth repeating

Verify project health from the API rather than the README before adopting:

```sh
gh api repos/OWNER/REPO --jq '{stars:.stargazers_count, license:.license.spdx_id, created:.created_at, pushed:.pushed_at, issues:.open_issues_count, archived:.archived}'
gh api repos/OWNER/REPO/commits --jq '.[0].commit.author.date'
```

At time of writing HyperFrames was young — a few months old — with thousands of stars, dozens of releases and daily commits. That combination means real momentum **and** a fast-moving dependency: pin a version, and expect breaking changes between releases. Weigh that against how stable the pipeline you would be replacing is.
