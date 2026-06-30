---
name: 2-rough-cut
description: "2. Rough Cut" — Phase 2 of the video-edit skill. Uses the Whisper transcript to detect silences and repeated content, builds a cut list for user review, then applies approved cuts to produce an intermediate video the user can review.
---

# 2. Rough Cut

**Goal:** Remove long silences and repeated content. Use the transcript for precise detection, produce a reviewed cut list, and output an intermediate video for the user to review before continuing.

**Input:** `claude-files/0-merge/merged.mp4` + `claude-files/1-transcribe/transcript.srt`

## 1. Detect silences from the transcript

Parse `claude-files/1-transcribe/transcript.srt` to find gaps between subtitle blocks (= speaker pauses):

- A gap is the time between the end timestamp of one subtitle and the start of the next.
- Track these gaps across the full file.

If the transcript is not available (Whisper was absent), fall back to ffmpeg silencedetect:

```bash
ffmpeg -i claude-files/0-merge/merged.mp4 \
  -af "silencedetect=noise=-30dB:d=1.0" \
  -f null - 2>&1 | grep "silence_"
```

**Gap classification:**
- < 0.5 s — keep (natural speech rhythm)
- 0.5 – 1.0 s — keep, flag for user
- > 1.0 s — remove by default
- > 3.0 s — "definitely remove"

## 2. Detect repetitions from the transcript

Scan the transcript text for:
- Repeated sentences or near-identical phrases within 60 seconds of each other
- Restarts: "Actually let me redo that", "Wait, let me start over", "Let me say that again"
- False starts: a sentence begins, breaks off mid-thought, then the same thought restarts

Add each repetition to the cut list with reason `REPEAT`, marking the earlier (false) take for removal.

## 3. Build the cut list

```
CUT LIST — rough-cut
Input: claude-files/0-merge/merged.mp4  (total: 00:42:02)
Silence detection: transcript gaps
Repetition detection: transcript text

#   Start         End           Duration   Reason
1   00:00:08.20   00:00:09.80   1.60s      SILENCE
2   00:22:10.05   00:22:12.90   2.85s      SILENCE
3   00:31:04.10   00:31:11.30   7.20s      SILENCE + REPEAT ("let me start over")
...

Total cuts: 26
Total time removed: 5m 08s
Estimated output duration: 36m 54s
```

## 4. Present for review (Checkpoint 2)

Show the full cut list, then say:

> "Here is the rough cut plan — 26 cuts removing 5m 08s, estimated output 36m 54s.
> Say **go** to apply and produce `claude-files/2-rough-cut/rough-cut.mp4`.
> Or adjust (e.g. 'keep cut #4', 'raise threshold to 2s', 'also cut 12:00–14:30')."

Wait for the user's response. Do not apply any cuts yet.

## 5. Apply cuts (after approval)

Create the output directory:

```bash
mkdir -p claude-files/2-rough-cut
```

Build a segments file expressing the keep-ranges (inverse of the cut list):

```
# claude-files/2-rough-cut/segments.txt  (ffmpeg concat demuxer format)
file '/abs/path/claude-files/0-merge/merged.mp4'
inpoint 0.000
outpoint 8.200
file '/abs/path/claude-files/0-merge/merged.mp4'
inpoint 9.800
outpoint 1330.050
...
```

Then apply:

```bash
ffmpeg -f concat -safe 0 -i claude-files/2-rough-cut/segments.txt \
  -c copy \
  claude-files/2-rough-cut/rough-cut.mp4
```

Use `-c copy` to avoid re-encoding. If cuts on non-keyframes produce glitches, re-encode with `-c:v libx264 -crf 18 -preset fast`.

## 6. Report

After completion report:
- Output path: `claude-files/2-rough-cut/rough-cut.mp4`
- Actual output duration
- File size
- Reminder: **"You can review this file before continuing to the clean cut."**

Wait for the user to confirm they are happy with the rough cut before handing control back to the main skill for Phase 3.
