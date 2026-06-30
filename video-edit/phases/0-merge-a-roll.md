---
name: 0-merge-a-roll
description: "0. Merge A-Roll" — Phase 0 of the video-edit skill. Locates the project root, lists and sorts all OBS recordings in a-roll/, asks for the episode title, then merges all files into a single chronological video at claude-files/0-merge/merged.mp4.
---

# 0. Merge A-Roll

**Goal:** Produce a single merged video from all a-roll recordings so every subsequent phase operates on one file.

**Input:** All files in `a-roll/`, sorted chronologically by filename.

## 1. Locate the project root

Find the directory containing both `a-roll/` and `b-roll/` subfolders. If invoked from a subfolder, walk up until you find it. All paths below are relative to this root.

## 2. List and measure the a-roll files

```bash
ls -1 a-roll/ | sort
```

OBS names files with timestamps (e.g. `2024-01-15 14-30-22.mkv`). Alphabetical sort = chronological order.

Get each file's duration:

```bash
ffprobe -v quiet -show_entries format=duration -of csv=p=0 "a-roll/FILENAME"
```

Present the ordered sequence to the user:

```
A-ROLL SEQUENCE
1. a-roll/2024-01-15 14-30-22.mkv   (00:18:42)
2. a-roll/2024-01-15 15-01-05.mkv   (00:09:17)
3. a-roll/2024-01-15 15-12-44.mkv   (00:14:03)

Total raw: 00:42:02
```

## 3. Merge

Once the title is provided, create the output directory and write the concat list:

```bash
mkdir -p claude-files/0-merge
```

```
# claude-files/0-merge/concat.txt
file '/absolute/path/to/a-roll/2024-01-15 14-30-22.mkv'
file '/absolute/path/to/a-roll/2024-01-15 15-01-05.mkv'
file '/absolute/path/to/a-roll/2024-01-15 15-12-44.mkv'
```

Then merge:

```bash
ffmpeg -f concat -safe 0 -i claude-files/0-merge/concat.txt \
  -c copy \
  claude-files/0-merge/merged.mp4
```

## 4. Report and hand off

After completion report:
- Output path: `claude-files/0-merge/merged.mp4`
- Duration of merged file
- File size

Then hand control back to the main skill for Phase 1. All subsequent phases use `claude-files/0-merge/merged.mp4` as their input — never the individual a-roll files.
