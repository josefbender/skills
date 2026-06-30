---
name: 5-export
description: "5. Final Export" — Phase 5 of the video-edit skill. Renders the final 4K 30fps master file from claude-files/4-b-roll/with-overlays.mp4 into the export/ folder, with audio normalization and H.264/H.265 encoding.
---

# 5. Final Export

**Goal:** Render a broadcast-ready 4K 30fps master file into `export/<title>.mp4`.

**Input:** `claude-files/4-b-roll/with-overlays.mp4` (from Phase 4).
**Output:** `export/<title>.mp4` (where `<title>` was confirmed in Step 0).

## 1. Inspect source

Before building the export command, probe the source:

```bash
ffprobe -v quiet -print_format json -show_streams claude-files/4-b-roll/with-overlays.mp4
```

Note:
- Current resolution and fps
- Audio channels and sample rate
- Duration
- Codec (to decide whether to scale up or re-encode)

## 2. Build export settings

**Target:** 4K (3840×2160) at 30 fps, H.264, AAC audio, loudnorm audio normalization.

Determine the scale strategy:
- Source is already 4K → no upscale needed, just re-encode
- Source is 1080p → upscale with `scale=3840:2160:flags=lanczos`
- Source is other → scale to fit within 3840×2160, letterbox/pillarbox as needed

Audio normalization (EBU R128, broadcast standard):

```bash
# Two-pass loudnorm — first pass measures, second applies
ffmpeg -i claude-files/4-b-roll/with-overlays.mp4 -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null - 2>&1
# Parse measured_I, measured_TP, measured_LRA, measured_thresh from output
# Use those values in the second pass
```

## 3. Show the export command (Checkpoint 5)

Present the full ffmpeg export command to the user before running it. Example (replace `<title>` with the episode title from Step 0):

```bash
ffmpeg -i claude-files/4-b-roll/with-overlays.mp4 \
  -vf "scale=3840:2160:flags=lanczos,fps=30" \
  -c:v libx264 -crf 16 -preset slow -profile:v high -level 5.1 \
  -pix_fmt yuv420p \
  -af "loudnorm=I=-16:TP=-1.5:LRA=11:measured_I=-18.2:measured_TP=-2.1:measured_LRA=9.4:measured_thresh=-28.4:linear=true" \
  -c:a aac -b:a 320k -ar 48000 \
  -movflags +faststart \
  "export/<title>.mp4"
```

Then say:

> "Ready to render `export/<title>.mp4` (4K 30fps, H.264, loudnorm audio).
> Estimated time: ~Xm (based on duration and your CPU).
> Say **go** to start, or adjust settings first (e.g. 'use H.265 instead', 'keep original resolution', 'target -14 LUFS')."

Wait for approval before running.

## 4. Run the export (after approval)

Run the two-pass loudnorm export command. Stream progress to the terminal so the user can see it.

If the source is already 4K and the user's hardware supports it, offer H.265 (HEVC) as an alternative for ~40% smaller file size:

```bash
-c:v libx265 -crf 20 -preset slow -tag:v hvc1
```

## 5. Verify output

After export completes:

```bash
ffprobe -v quiet -print_format json -show_streams "export/<title>.mp4" | \
  python3 -c "import sys,json; s=json.load(sys.stdin)['streams']; \
  [print(f\"{x['codec_type']}: {x.get('codec_name','')} {x.get('width','')+'x'+x.get('height','') if 'width' in x else ''} {x.get('r_frame_rate','')}\") for x in s]"
```

Confirm and report:
- Resolution: 3840×2160 ✓
- Frame rate: 30 fps ✓
- Video codec: h264 ✓
- Audio codec: aac ✓
- File size: X.X GB
- Duration: matches `claude-files/4-b-roll/with-overlays.mp4` duration ✓

## 6. Done

Report:

> "Export complete: `export/<title>.mp4` — 4K 30fps, X.X GB, Xm Xs.
> Intermediate files preserved in `claude-files/`: `2-rough-cut/rough-cut.mp4`, `3-clean-cut/clean-cut.mp4`, `4-b-roll/with-overlays.mp4`.
> Thumbnail templates are in `thumbnails/` — would you like me to help adapt one for this episode?
> Anything else: chapter file, spot-check playback, or upload prep?"

## Common alternative settings

| Goal | Change |
|------|--------|
| Smaller file | `-c:v libx265 -crf 24` (H.265 HEVC) |
| Keep original resolution | Remove `-vf scale=...` |
| ProRes for editing | `-c:v prores_ks -profile:v 3` |
| Louder mix | Change `-af loudnorm=I=-14` |
| 60 fps | Change `fps=60` in vf + `-r 60` |
| Keep stereo only | `-ac 2` |
