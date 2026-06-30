---
name: 3-clean-cut
description: "3. Clean Cut" — Phase 3 of the video-edit skill. Inspects every cut point from the rough cut using waveform amplitude analysis to ensure cuts land at speech onsets (audio rising from silence to signal), then produces an intermediate video the user can review.
---

# 3. Clean Cut

**Goal:** Make every cut land at a natural speech onset — the moment audio amplitude rises from near-zero to speech. Cuts that start mid-word or mid-breath are shifted back to the nearest onset. Produce an intermediate video the user can review before continuing.

**Input:** `claude-files/2-rough-cut/rough-cut.mp4`

## 1. Identify cut points

The cut points are the join boundaries in the rough cut — i.e., every point where two keep-segments meet. These are derived from the approved `claude-files/2-rough-cut/segments.txt`: each `inpoint` value (except the very first) is a cut point in the output timeline.

Convert segment in/out pairs to output-timeline cut positions by accumulating durations.

## 2. Analyze waveform at each cut point

For each cut point T, extract a 600 ms window centered on the join (300 ms before, 300 ms after):

```bash
ffmpeg -i claude-files/2-rough-cut/rough-cut.mp4 \
  -ss "$((T - 0.3))" -t 0.6 \
  -vn -ac 1 -ar 16000 \
  claude-files/3-clean-cut/cut-$N.wav
```

Then sample the amplitude envelope in 10 ms bins to find the onset:

```bash
ffmpeg -i claude-files/3-clean-cut/cut-$N.wav \
  -af "asetnsamples=160,astats=metadata=1:reset=1,ametadata=print:file=-" \
  -f null - 2>&1 | grep "RMS_level"
```

**Speech onset rule:** The cut should land at the first 10 ms bin (after the join point) where RMS level rises above −40 dB and continues rising. If the audio at the join point is already above −40 dB (mid-word), shift the cut earlier until that threshold crossing is found.

If the transcript word timestamps are available (`claude-files/1-transcribe/transcript.srt`), also verify the cut falls within a between-word gap — use this as a cross-check.

## 3. Build the adjustment report

For each cut point, produce one line:

```
Cut #  Timecode (rough)   Amplitude at join   Issue                   Adjustment
1      00:00:08.20        −62 dB              OK (onset)              none
2      00:01:34.05        −18 dB              Mid-word                shift OUT −0.08s
3      00:04:12.10        −55 dB              OK (onset)              none
4      00:07:55.30        −44 dB              Borderline (rising)     shift OUT −0.03s
...
```

Adjustments are one of:
- **none** — cut already lands at a clean onset
- **shift OUT −Xs** — trim the end of the preceding segment by X seconds to reach the onset
- **add fade-in Xms** — where onset can't be found cleanly, add a short (≤ 50 ms) audio fade-in to avoid click

## 4. Present for review (Checkpoint 3)

Show the full adjustment report and say:

> "I've analyzed all N cut points. M are already at clean onsets, K need small shifts (details above).
> Say **go** to apply and produce `claude-files/3-clean-cut/clean-cut.mp4`.
> Or point me to specific cuts to revisit (e.g. 'cut #4 — shift more', 'leave cut #2 as-is')."

Wait for approval. Do not apply any changes yet.

## 5. Apply adjustments (after approval)

Create the output directory:

```bash
mkdir -p claude-files/3-clean-cut
```

Rebuild the segments file with adjusted in/out points:

```
# claude-files/3-clean-cut/segments-clean.txt
file '/abs/path/claude-files/0-merge/merged.mp4'
inpoint 0.000
outpoint 8.200          # unchanged — onset OK
file '/abs/path/claude-files/0-merge/merged.mp4'
inpoint 9.880           # was 9.800 — shifted +0.08s to reach onset
outpoint ...
...
```

Then apply:

```bash
ffmpeg -f concat -safe 0 -i claude-files/3-clean-cut/segments-clean.txt \
  -c copy \
  claude-files/3-clean-cut/clean-cut.mp4
```

For cuts that need a fade-in, apply a short audio ramp on the affected segment using `-af afade=t=in:st=0:d=0.05`.

## 6. Report

After completion report:
- Output path: `claude-files/3-clean-cut/clean-cut.mp4`
- Actual output duration
- File size
- Reminder: **"You can review this file before continuing to b-roll and titles."**

Wait for the user to confirm they are happy with the clean cut before handing control back to the main skill for Phase 4.
