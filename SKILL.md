---
name: video-signal
description: Analyze local video files with Gemini from inside Codex or Claude Code. Use when the user provides a video path and wants a timestamped summary, scene breakdown, transcript notes, visual observations, ad teardown, SOP draft, meeting recap, demo notes, or custom video analysis prompt.
allowed-tools:
  - Bash(python *)
  - Bash(python3 *)
---

# Video Signal

Use this skill when a task needs video understanding from a local file.

## Quick Use

Run the bundled analyzer:

```bash
python scripts/analyze_video.py /path/to/video.mp4
```

With a custom request:

```bash
python scripts/analyze_video.py /path/to/video.mp4 --prompt "Extract every product claim and timestamp it."
```

Save the report:

```bash
python scripts/analyze_video.py /path/to/video.mp4 --output report.md
```

## Requirements

- `GEMINI_API_KEY` must be available in the shell environment.
- Install the SDK with `python -m pip install google-genai`.
- Supported files depend on Gemini, but common formats include `mp4`, `mov`, `webm`, `avi`, `mpeg`, `mpg`, `flv`, `wmv`, `3gp`, and `3gpp`.

## Workflow

1. Confirm the video path exists.
2. Run `scripts/analyze_video.py`.
3. Read the markdown report.
4. If the user needs a narrower output, rerun with `--prompt`.

## Reporting Standards

When presenting results to the user:

- Preserve timestamps when the model provides them.
- Separate observed visual facts from inferred intent.
- Do not invent speakers, narrators, quotes, UI text, products, or brand names.
- Say when audio is unclear, off-screen, or unavailable.
- For ads, focus on hook, offer, proof, objections, pacing, creative structure, and call to action.
- For tutorials or screen recordings, convert visible steps into an SOP only when the action is clear.

## Options

```bash
python scripts/analyze_video.py VIDEO_PATH \
  --model gemini-2.5-flash \
  --prompt "Custom analysis request" \
  --timeout 300 \
  --poll-interval 5 \
  --output report.md
```

Use `--model` when the default is unavailable in the user's region or account.
