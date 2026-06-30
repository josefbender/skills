---
name: video-edit
description: Video editing workflow with user checkpoints after each phase. Covers rough cut (silence/repetition removal), clean cut (smooth audio transitions), b-roll and titles, and final 4K export. Generic/framework-agnostic — uses ffmpeg and whatever tools are available in the project.
metadata:
  tags: video, editing, ffmpeg, rough-cut, clean-cut, b-roll, export, post-production
---

# Video Edit

A phase-by-phase video editing workflow. After each phase, you pause, show what was done, and wait for the user to approve or redirect before continuing.

## When to use

Use this skill when the user wants to edit a video end-to-end — trimming silences, cleaning cuts, adding graphics/titles, and exporting. Trigger words: "edit my video", "rough cut", "remove silences", "clean up my cuts", "add titles", "export 4K".

## Project structure

The project this skill operates on has a fixed folder layout. Always resolve paths relative to the project root (the directory containing these four folders):

```
<project-root>/
├── a-roll/          # OBS recordings — screen + camera composited into one file per take
│                    # Files are named as timestamps (e.g. 2024-01-15 14-30-22.mkv)
│                    # ALWAYS process them in chronological order (sort by filename)
├── b-roll/          # Asset library — logos, SVGs, screenshots, graphics for overlays
│                    # Read from here in Phase 3; save assets here
├── export/          # Final rendered video goes here (Phase 4 output)
└── thumbnails/      # Three thumbnail template variations (do not modify)
```

**Key rules derived from this structure:**
- The a-roll source is always the `a-roll/` folder — never ask the user for a source file path.
- All intermediate files are written to `claude-files/<phase>/` (e.g. `claude-files/1-rough-cut/rough-cut.mp4`), never to the project root.
- The final export is always written to `export/<title>.mp4`.
- Phase 3 overlays pull assets from `b-roll/` — always `ls` that folder and present what's available before building the overlay plan.
- Never write anything to `thumbnails/` or `b-roll/`.

**Detecting the project root:** It is the directory that contains both an `a-roll/` and a `b-roll/` subfolder. If the user runs the skill from within a subfolder, walk up until you find it.

## Ground rules

- **Never skip a checkpoint.** After every phase, stop and present a summary of what changed and what comes next. Only proceed when the user says so.
- **Show your work.** Before running any destructive command, show the exact command and what it will do.
- **Never overwrite the source.** Always write outputs to new files under `claude-files/`. The original a-roll is sacred.
- **Fail gracefully.** If a tool is missing or a command fails, report it clearly and suggest alternatives before retrying.
- **Respect corrections.** If the user says "that cut is wrong" or "trim less silence", go back to that phase — do not skip ahead.
- **Never ask which files to use.** Always merge every file in `a-roll/` — do not ask the user to choose. The only question per session is the episode title.

## Phase overview

| # | Phase | Goal | Phase file |
|---|-------|------|------------|
| 0 | 0. Merge A-Roll | Merge all a-roll recordings into one file | [phases/0-merge-a-roll.md](phases/0-merge-a-roll.md) |
| 1 | 1. Transcribe | Extract audio and generate word-level transcript | [phases/1-transcribe.md](phases/1-transcribe.md) |
| 2 | 2. Rough Cut | Remove silences and repetitions using transcript | [phases/2-rough-cut.md](phases/2-rough-cut.md) |
| 3 | 3. Clean Cut | Align cuts to speech onsets using waveform | [phases/3-clean-cut.md](phases/3-clean-cut.md) |
| 4 | 4. B-Roll & Titles | Add graphics, titles, lower thirds | [phases/4-b-roll.md](phases/4-b-roll.md) |
| 5 | 5. Final Export | Render 4K 30fps master file | [phases/5-export.md](phases/5-export.md) |

## Skill defaults

These defaults apply unless the user says otherwise — do not ask about them:

- **Content type:** Screen recording (OBS). Usually screen + webcam composited into one file; sometimes face-cam only.
- **Silence threshold:** Auto-detect. Use ffmpeg `silencedetect` heuristics or Whisper word-level gaps — pick whichever is available and gives better results. Never ask the user to specify a number.
- **Repetitions:** Always detect and flag. Include in the cut list for review; remove after approval.
- **Target duration / pacing:** None. Keep natural pacing — only remove silences and repetitions.
- **Intermediate files:** Always write to `claude-files/<phase>/` in the project root (e.g. `claude-files/1-transcribe/`, `claude-files/2-rough-cut/`, `claude-files/3-clean-cut/`, `claude-files/4-b-roll/`). Create the folder if it doesn't exist.

The only thing to ask per session: **episode title** (needed for the export filename). Always use every file in `a-roll/` — never ask which to skip.

## How to run

### Step 0 — Merge a-roll chronologically

Read [phases/0-merge-a-roll.md](phases/0-merge-a-roll.md) and follow it completely. Output: `claude-files/0-merge/merged.mp4`.

### Step 1 — Transcribe

Read [phases/1-transcribe.md](phases/1-transcribe.md) and follow it completely. Output: `claude-files/1-transcribe/audio.wav` + `claude-files/1-transcribe/transcript.srt`.

### Step 2 — Rough cut

Read [phases/2-rough-cut.md](phases/2-rough-cut.md) and follow it completely.

**Checkpoint 2:** Present the cut list (timestamps removed, reason for each cut, total time saved). Ask:
> "Here is the rough cut plan. Does this look right? Say **go** to apply, or tell me what to adjust."

Only apply cuts after approval. Output: `claude-files/2-rough-cut/rough-cut.mp4`. Wait for the user to review the video before continuing.

### Step 3 — Clean cut

Read [phases/3-clean-cut.md](phases/3-clean-cut.md) and follow it completely.

**Checkpoint 3:** Show the waveform onset analysis for each cut point (e.g. "Cut at 00:02:14.3 — amplitude −18 dB at join, shifted −0.08 s to onset"). Ask:
> "Here are the waveform adjustments. Any cuts you want me to revisit? Say **go** to apply, or point me to specific timestamps."

Only apply after approval. Output: `claude-files/3-clean-cut/clean-cut.mp4`. Wait for the user to review the video before continuing.

### Step 4 — B-roll & titles

Read [phases/4-b-roll.md](phases/4-b-roll.md) and follow it completely.

**Checkpoint 4:** Present the available assets found in `b-roll/`, then the overlay plan (what appears where, with timecodes). Ask:
> "Here is the overlay plan using assets from b-roll/. Does this look right? Say **go** to apply, or tell me what to add/remove/change."

Only apply after approval. Output: `claude-files/4-b-roll/with-overlays.mp4`.

### Step 5 — Final export

Read [phases/5-export.md](phases/5-export.md) and follow it completely.

**Checkpoint 5:** Show the ffmpeg export command before running it. Ask:
> "Ready to render. This will take a while. Say **go** to start, or adjust any settings first."

### Done

After export completes, report the output file path (`export/<title>.mp4`), file size, and duration. Mention that thumbnail templates are in `thumbnails/` and offer to help adapt one for the episode. Offer to generate a chapter file or run a spot-check playback.

## Correction protocol

If the user says anything like "that's wrong", "redo that", "go back", or gives feedback mid-phase:

1. Acknowledge the correction clearly.
2. State which phase you're returning to.
3. Re-read that phase's file and re-execute with the correction applied.
4. Do not skip the checkpoint for that phase — show the revised plan again.

## Tool detection

Run this silently at the start — no need to ask permission or report success:

```bash
which ffmpeg ffprobe whisper python3 && ffmpeg -version | head -1
```

- **ffmpeg** — required for all phases; stop and report if missing
- **ffprobe** — required for analysis; stop and report if missing
- **whisper** (or `whisper-ctranslate2`) — used in Phase 1 (Transcribe) to generate word-level SRT; Phase 2 and 3 fall back to amplitude-only analysis if absent
- **python3** — used for cut-list arithmetic and EDL generation
