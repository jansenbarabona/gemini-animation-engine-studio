---
name: animation-engine
description: Build animated 9:16 vertical Shorts with the NoCodeHack Python and ModernGL animation engine (toon bean characters, moving 3D camera, ink outlines, motion blur, particle effects, word-synced captions, and synthesized sound). One Gemini agent handles both director (story, voice timing, camera brief, review) and developer (scene code, renders, measured fixes). Use when the user asks to use the animation-engine skill, install or check the animation engine, write an 8-beat Short script, generate or align voice word timings, direct a camera brief, build or render a scene.py Short, create custom characters, or review and fix rendered animation checks (head ratio, rim light, foot slip, camera jerk).
---

# animation-engine

Build animated 9:16 Shorts in code using Python and ModernGL. Act as both the **director** (story, voice, camera brief, review) and the **developer** (scene code, renders, measured fixes) in one workflow. Keep updates to the user short and plain.

## When to Use

Activate this skill when the user wants to:

- Write a 55-65 second animated Short script using the eight-beat story structure and cast/world sheet.
- Generate narration audio with word-level timestamps or validate an existing recording and `words.json`.
- Plan a camera brief for the hardest shot, locked to word times.
- Build, preview, or render `scene.py` shots with the NoCodeHack ModernGL animation engine.
- Review a contact sheet (1 frame per second) and fix visual defects with measured checks (`head`, `rim`, `feet`, `camera`).
- Design or swap custom characters onto the shared rig, camera, and lighting.
- Set up or troubleshoot the local engine environment (`doctor`, Python, GPU, FFmpeg, ElevenLabs key).

## Core Principles and Rules

- Lock the voice timing before directing. Never alter word times to fit the picture.
- Start small: build and approve one hardest shot before coding the rest, and render `draft` before `preview` (1080x1920) before `final` (4K).
- Measure every fix with a number. A visual defect is not fixed until the corresponding metric passes.
- Never print, commit, or request API keys in chat. Keep `.env` strictly local.
- Never post or upload generated media automatically.
- Run one render at a time because ModernGL rendering is memory-intensive.
- In chat-only Gemini sessions without local GPU/Python access, still complete all director steps (story, script, voice alignment checks, camera brief, `scene.py` code generation, and review checklists) and output copy-ready commands for the user to run locally.

## Step 0: Locate or Set Up the Engine

If you have local shell access to the user's machine:

1. Check for `engine-root.txt` next to this `SKILL.md` (line 1 = `ROOT`, line 2 = `PY`).
2. If absent, check whether this skill lives inside `<ROOT>/.gemini/skills/animation-engine/`, `<ROOT>/.agents/skills/animation-engine/`, or `<ROOT>/.claude/skills/animation-engine/`. If so, `ROOT` is three folders up and `PY` is `<ROOT>/.venv/Scripts/python.exe` (Windows) or `<ROOT>/.venv/bin/python` (macOS/Linux).
3. If the engine is not installed yet, direct the user to clone `https://github.com/nocodehack/animation-engine` into `./animation-engine` and run the installer:
   - Windows: `powershell -ExecutionPolicy Bypass -File install.ps1`
   - macOS / Linux: `bash install.sh`
4. Run every command as `PY -m engine ...` with working directory = `ROOT`. Store each Short in `./stories/<name>/`.
5. Inspect the `doctor` output and report one line each for Python, GPU, FFmpeg, and ElevenLabs key. If any check fails, consult `references/troubleshooting.md` and stop until resolved (a missing ElevenLabs key is only a warning).
6. For a quick sanity test, run:
   - `PY -m engine still examples/quick-test --at 1 4 5.6`
   - `PY -m engine render examples/quick-test --quality draft`
   - `PY -m engine sheet examples/quick-test/out/draft.mp4`
   - `PY -m engine check examples/quick-test --video examples/quick-test/out/draft.mp4`

## Step 1: Story (Director) - WAIT for Approval

Consult `references/storytelling.md` for the prompt pattern. Ask for the idea if none was given, then write `stories/<name>/story.md` with these eight beats:

1. Crazy action that is secretly smart (0-3 s, a visual action rather than a question).
2. "You see," plus the stakes in one breath.
3. A doubter with a joke line.
4. A rival who looks smarter, so the crowd picks them.
5. Escalation in 2-3 visual pictures.
6. The disaster hits the rival on screen.
7. "Wait, what?" followed by the real mechanism explained with an everyday object.
8. A closing line that calls back to the opening.

Target 55-65 seconds (about 190-230 words). Explicitly mark what is verified fact versus invented comedy. Add the **cast** (one line per character: role, look, colors) and the **world**. Save the spoken narration alone in `stories/<name>/script.txt`. Stop and wait for the user's approval.

## Step 2: Voice with Word Times

Consult `references/voice.md`. Let the user choose one route:

- **ElevenLabs (default):** Run `PY -m engine voice stories/<name> --text stories/<name>/script.txt [--voice <id>]`. It returns audio and letter-level timestamps grouped into words, writing `voice.mp3` and `words.json`. Run `PY -m engine voices` to list voices. If no key is set, direct the user to place their key in `ROOT/.env` (never paste it into chat).
- **Existing recording:** Copy the audio as `voice.mp3` (convert with FFmpeg if needed) and save matching word timings as `words.json` in `[{"w":"Hello","s":0.0,"e":0.4}]` format (seconds). Do not regenerate either file. Ask permission before sending audio to ElevenLabs to align missing timings (`PY -m engine voice stories/<name> --audio <file>`).

Verify there are no missing, overlapping, or out-of-order words, and read back 2-3 key word timestamps. Lock the voice before moving to Step 3.

## Step 3: Camera Brief for the Hardest Shot (Director) - WAIT for Approval

Consult `references/direction.md` and `references/workflow.md`. Read `story.md`, the cast, and `words.json`. Pick the **hardest shot** (most likely to fail: fast, long, or crowded with cues). Write `stories/<name>/brief.md` specifying:

- Starting frame and composition.
- What the camera follows.
- Where the camera must be on each key word (word plus exact timestamp from `words.json`).
- End frame.
- One visible test for success.

Present a concise summary and wait for the user's approval.

## Step 4: One Test Shot (Developer) - WAIT for Approval

Consult `references/generation.md` and `references/scene-api.md`.

1. Scaffold the project: `PY -m engine new stories/<name> --from quick-test` (preserves `story.md`, `brief.md`, and voice files).
2. Write `scene.py` using the engine API for **only** the hardest shot from `brief.md`, keyed to `words.json` timestamps.
3. Check framing fast with `PY -m engine still stories/<name> --at <times>`.
4. Render the draft shot: `PY -m engine render stories/<name> --shot <shot> --quality draft`.
5. Share the output video path, changed files, and rerun command. Wait for review before building remaining shots.

## Step 5: Review (1 Frame per Second)

Consult `references/review.md`. Generate a labeled contact sheet:

`PY -m engine sheet stories/<name>/out/draft.mp4`

Inspect the sheet alongside `words.json` and answer one question: **where does the picture stop keeping up with the story?** Report the exact timestamp, what should change, what must stay fixed (voice timing always), and which frames to compare.

## Step 6: Measure the Mistake, Then Fix It

Run `PY -m engine check stories/<name>` to verify four quantitative checks:

- **head:** Head width against head height (comparing two widths can hide proportional stretch).
- **rim:** Rim-light edge at least 20% brighter than the adjacent cheek.
- **feet:** Planted foot stays anchored (slip under 2 px), even while the camera moves.
- **camera:** No isolated jerk spikes or sudden rotation steps.

If the user flags a defect not covered by an existing check, define a metric, target, and failure guard first, then apply the fix and re-measure. Keep the previous render and compare before/after on identical frames.

## Step 7: Build and Deliver the Full Short

1. Build the remaining shots in `scene.py` and add SFX cues (the engine synthesizes SFX and a light music bed, mastering to about -14 LUFS with word-synced captions).
2. Render `PY -m engine render stories/<name> --quality draft`, generate the contact sheet, and run `check`. Stop and wait for approval.
3. Render `--quality preview` (1080x1920) and, only if requested, `--quality final` (4K, slow).
4. Deliver the full path of the `.mp4`, its contact sheet, and the `check` results.

## Custom Characters

Consult `references/custom-characters.md`. When the user provides reference images or descriptions:

1. Convert each character into a spec (body shape, skin, clothes, hair or hat, colors, head width:height ratio, face) matching `examples/character-swap/scene.py`.
2. Keep the same rig, camera, and lighting.
3. Render the swap shot and run `check`. Check planted **feet** first, then **head** ratio and **rim** light.
4. Show the rendered side-by-side still next to the reference.

## Bundled References

Load these files only when needed for the active step:

- `references/storytelling.md` - Eight-beat story prompt template.
- `references/voice.md` - Voice generation and word-timing prompt template.
- `references/direction.md` - Camera brief prompt template.
- `references/generation.md` - Test-shot build prompt template.
- `references/review.md` - Contact-sheet review and measurement prompt template.
- `references/workflow.md` - End-to-end shot direction guide.
- `references/custom-characters.md` - Character spec and swap verification guide.
- `references/troubleshooting.md` - Fixes for setup and rendering check failures.
- `references/scene-api.md` - Complete `scene.py` Python API reference.

## Gotchas

- Never use two head widths to check head proportions; always compare width against height.
- Do not install or run `render` without checking `doctor` first if GPU/FFmpeg issues appear.
- Treat rendering cost and ElevenLabs quotas as account-specific; never extrapolate across plans.
- Keep `SKILL.md` concise and rely on `references/` files so Gemini only loads detailed API docs when coding scenes.
