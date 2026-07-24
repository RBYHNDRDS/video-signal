<p align="center">
  <img src="assets/hero.svg" alt="Video Analysis Skills — understand the footage and map the structure" width="100%" />
</p>

# Video Analysis Skills

Portable AI skills for understanding what happens in a video—and why its structure works.

Use `$video-signal` for evidence-based video understanding. Use `$analyze-structure` to break a high-performing reference into transferable beats, then build an original script without copying its language.

**Works with Codex, Claude Code, and other agents that support `SKILL.md` skills.**

## Choose the analysis

| Skill | Give it | It returns |
|---|---|---|
| [`$video-signal`](SKILL.md) | A local video file | A timestamped report with scenes, speech, visual observations, key moments, and practical uses |
| [`$analyze-structure`](skills/analyze-structure/SKILL.md) | A timestamped transcript, video, or authorized source | A functional beat map, pacing analysis, original structure-transfer draft, report, and optional teleprompter |

The two skills work independently. When both are installed, `$video-signal` can provide source observations before `$analyze-structure` maps the narrative.

## Video Signal

`$video-signal` sends a local video to Gemini through the official `google-genai` SDK and returns a structured markdown report.

It can:

- summarize the complete video;
- break scenes down by timestamp;
- capture speech and audio notes;
- record visible UI, products, gestures, text, and setting changes;
- identify useful clips and content moments;
- create focused ad teardowns, SOP drafts, meeting recaps, and creative briefs;
- distinguish observation from inference.

Example:

```text
Use $video-signal on this product demo.
Create a timestamped report of the workflow, visible UI,
customer claims, proof, and strongest moments for short-form clips.
```

## Analyze Structure

`$analyze-structure` studies the *job* performed by each passage in a reference video.

It records:

- the opening contract and promised payoff;
- functional beats such as pattern break, problem, proof, mechanism, step, reveal, or CTA;
- the audience’s question before and after each beat;
- pacing, duration, information gain, and transitions;
- the retention pressures that keep the next line necessary;
- a new script that preserves only the abstract sequence and timing.

It deliberately does **not** imitate the creator’s wording, catchphrases, examples, facts, or persona.

Example:

```text
Use $analyze-structure on this reference video.
Show me why the opening holds attention, map every structural beat,
then transfer only the functions and pacing to my topic.
Run the originality check before showing me the new script.
```

### Before and after

The reference might use this abstract sequence:

```text
unexpected claim → specific problem → proof → mechanism → three steps → payoff → CTA
```

The new script keeps that *sequence of jobs* while replacing the subject matter and language:

```text
new pattern break → audience-specific friction → your evidence →
your explanation → your steps → your payoff → your next action
```

The included validator rejects long shared phrases and suspiciously close line rewrites.

## Install

Clone the repository:

```bash
git clone https://github.com/RBYHNDRDS/video-signal.git
cd video-signal
```

### Codex

```bash
mkdir -p "${HOME}/.codex/skills"
ln -s "${PWD}" "${HOME}/.codex/skills/video-signal"
ln -s "${PWD}/skills/analyze-structure" "${HOME}/.codex/skills/analyze-structure"
```

### Claude Code

```bash
mkdir -p "${HOME}/.claude/skills"
ln -s "${PWD}" "${HOME}/.claude/skills/video-signal"
ln -s "${PWD}/skills/analyze-structure" "${HOME}/.claude/skills/analyze-structure"
```

For another skill-compatible agent, point its skills directory at either or both skill folders.

## Requirements

### `$video-signal`

- Python 3.10 or newer
- `google-genai`
- a `GEMINI_API_KEY` supplied through the environment

Install the SDK:

```bash
python -m pip install -r requirements.txt
```

`$video-signal` uploads the selected video to Gemini for processing. Use it only when that destination is appropriate for the media.

### `$analyze-structure`

- Python 3.10 or newer
- a timestamped transcript for precise pacing
- no Python packages, API keys, or network access for its validator, report, or teleprompter tools

The host agent may use an authorized video-analysis or transcription tool to obtain the source transcript. The skill itself does not scrape or download videos.

## Optional manual commands

Analyze a local video:

```bash
python3 scripts/analyze_video.py input.mp4 \
  --output reports/input-analysis.md
```

Validate and summarize a structural analysis:

```bash
python3 skills/analyze-structure/scripts/structure_manifest.py \
  validate skills/analyze-structure/examples/manifest.example.json

python3 skills/analyze-structure/scripts/structure_manifest.py \
  summary skills/analyze-structure/examples/manifest.example.json
```

Check that the transferred script is sufficiently original:

```bash
python3 skills/analyze-structure/scripts/structure_manifest.py \
  originality skills/analyze-structure/examples/manifest.example.json
```

Generate a visual structure report:

```bash
python3 skills/analyze-structure/scripts/make_report.py \
  structure_work/manifest.json structure_work/report.html
```

Generate a standalone teleprompter:

```bash
python3 skills/analyze-structure/scripts/make_teleprompter.py \
  structure_work/manifest.json structure_work/prompter.html
```

## Privacy and safety

- `$video-signal` uploads only the video explicitly passed to its script.
- `$analyze-structure` validation and exports run locally and make no network requests.
- Neither skill contains credentials, telemetry, a downloader, or an automatic installer.
- Source files are not replaced.
- Reference URLs, transcript provenance, and timing remain visible in the manifest.
- Structure transfer preserves abstract function—not distinctive expression.
- Rewrites are checked for long shared phrases and close line-level similarity.

## Repository layout

```text
video-signal/
├── SKILL.md
├── agents/openai.yaml
├── scripts/analyze_video.py
└── skills/
    └── analyze-structure/
        ├── SKILL.md
        ├── agents/openai.yaml
        ├── examples/manifest.example.json
        ├── references/
        └── scripts/
```

## License

Original implementations by Ruby Hoenderdos, released under the [MIT License](LICENSE).
