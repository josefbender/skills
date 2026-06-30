---
name: 1-transcribe
description: "1. Transcribe" — Phase 1 of the video-edit skill. Extracts audio from the merged a-roll video and runs Whisper to generate a word-level SRT transcript used by subsequent phases for silence detection, repetition detection, and cut alignment.
---

# 1. Transcribe

**Goal:** Extract audio from the merged video and produce a transcript that later phases use for silence detection, repetition detection, and waveform cut alignment.

**Input:** `claude-files/0-merge/merged.mp4`
**Output:** `claude-files/1-transcribe/audio.wav` + `claude-files/1-transcribe/transcript.srt`

## 1. Create output directory

```bash
mkdir -p claude-files/1-transcribe
```

## 2. Extract audio

Extract a mono 16 kHz WAV — the format Whisper expects:

```bash
ffmpeg -i claude-files/0-merge/merged.mp4 \
  -vn -acodec pcm_s16le -ar 16000 -ac 1 \
  claude-files/1-transcribe/audio.wav
```

Report the extracted file size and duration.

## 3. Transcribe with Whisper

Detect which whisper binary is available and run accordingly:

```bash
# Preferred (faster)
whisper-ctranslate2 claude-files/1-transcribe/audio.wav \
  --model large-v2 \
  --output_format srt \
  --output_dir claude-files/1-transcribe/ \
  --word_timestamps True

# Fallback
whisper claude-files/1-transcribe/audio.wav \
  --model large \
  --output_format srt \
  --output_dir claude-files/1-transcribe/ \
  --word_timestamps True
```

Word-level timestamps (`--word_timestamps True`) are required — they are what lets Phase 3 (Clean Cut) detect speech onsets precisely.

If neither binary is available, report clearly and continue — Phase 2 (Rough Cut) will fall back to silence-only detection, and Phase 3 (Clean Cut) will use amplitude analysis alone.

## 4. Report

After transcription completes:

```
TRANSCRIPTION COMPLETE
Audio:      claude-files/1-transcribe/audio.wav       (XX:XX:XX)
Transcript: claude-files/1-transcribe/transcript.srt  (NNN subtitle blocks)
```

Show the first and last 5 lines of the SRT to confirm alignment looks correct. Then hand control back to the main skill for Phase 2.
