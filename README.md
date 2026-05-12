# Video Signal

Video Signal is a lightweight AI video-analysis skill for Codex and Claude Code.

Give it a local video file and it returns a structured markdown report with a summary, timeline, speech notes, visual observations, key moments, and practical next steps. It is useful for screen recordings, Looms, UGC ads, tutorials, demos, sales calls, onboarding videos, and meeting clips.

The skill uses Gemini's video understanding through the official `google-genai` Python SDK, then brings the result back into your agent workflow.

## What It Does

- Summarizes what happens in a video
- Breaks scenes down with timestamps when available
- Extracts speech and audio notes
- Captures visual details such as UI changes, text overlays, gestures, products, and setting changes
- Flags key moments worth clipping or turning into content
- Supports custom prompts for ad teardowns, SOPs, meeting recaps, and creative briefs
- Uses explicit uncertainty rules so the model does not invent speakers, quotes, or claims

## Install

Clone the repo:

```bash
git clone https://github.com/RBYHNDRDS/video-signal.git
```

Install the Python dependency:

```bash
python -m pip install google-genai
```

Set your Gemini API key:

```bash
export GEMINI_API_KEY="your_key_here"
```

For regular use inside Codex or Claude Code, place this folder in your skills directory and keep the folder name `video-signal`.

## Usage

Analyze a video:

```bash
python scripts/analyze_video.py ~/Downloads/demo.mp4
```

Save a report:

```bash
python scripts/analyze_video.py ~/Downloads/demo.mp4 --output demo-report.md
```

Ask for a specific output:

```bash
python scripts/analyze_video.py ~/Downloads/ad.mp4 \
  --prompt "Create a direct-response ad teardown. Focus on hook, offer, proof, objections, pacing, and CTA."
```

Use a different Gemini model:

```bash
python scripts/analyze_video.py ~/Downloads/demo.mp4 --model gemini-2.5-flash
```

## Example Prompts

```text
Turn this screen recording into a step-by-step SOP.
```

```text
Extract all customer objections, product claims, and proof points from this UGC ad.
```

```text
Summarize this product demo for a sales follow-up email.
```

```text
Find the strongest clips for a short-form content edit.
```

## Supported Formats

Common video formats include `mp4`, `mov`, `webm`, `avi`, `mpeg`, `mpg`, `flv`, `wmv`, `3gp`, and `3gpp`.

## Troubleshooting

If `GEMINI_API_KEY` is missing, add it to your shell profile or export it before running the script.

If `google-genai` is missing, install it with:

```bash
python -m pip install google-genai
```

If Gemini reports that the model is unavailable, pass another model with `--model`.

If long videos time out during processing, increase the timeout:

```bash
python scripts/analyze_video.py long-video.mp4 --timeout 600
```

## License

MIT
