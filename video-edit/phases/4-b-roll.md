---
name: 4-b-roll
description: "4. B-Roll & Titles" — Phase 4 of the video-edit skill. Adds graphics, title cards, lower thirds, and image overlays to the clean cut. Assets are read from the b-roll/ folder. Output is claude-files/4-b-roll/with-overlays.mp4.
---

# 4. B-Roll & Titles

**Goal:** Add visual support — title cards, lower thirds, chapter markers, screenshots, logos, SVGs — on top of `claude-files/3-clean-cut/clean-cut.mp4`. All assets come from the `b-roll/` folder.

**Input:** `claude-files/3-clean-cut/clean-cut.mp4` (from Phase 3).
**Asset source:** `b-roll/` folder (read-only — never write here).

## 1. Inventory the b-roll/ folder

List and categorize everything in the asset folder:

```bash
ls -1 b-roll/
```

Group by type and present to the user:

```
AVAILABLE ASSETS (b-roll/)
  Images / logos:   logo.png, sponsor-badge.svg, lower-third-bg.png
  Screenshots:      demo-screenshot-1.png, code-snippet.png
  Graphics:         intro-card.png, outro-card.png
  Other:            background-music.mp3
```

For SVGs, note that ffmpeg cannot render them directly — they must be converted to PNG first:

```bash
# Convert SVG to PNG at 2x for crisp 4K overlays
rsvg-convert -w 400 b-roll/logo.svg -o claude-files/3-b-roll/logo.png
# fallback if rsvg-convert is unavailable:
convert -density 300 b-roll/logo.svg claude-files/3-b-roll/logo.png
```

## 2. Identify overlay opportunities

If a transcript is available, scan it for:
- **Opening** — first 10 seconds: good place for a title card or intro graphic
- **Speaker introductions** — first mention of a person: lower third
- **Topic changes** — a new section: chapter title overlay
- **Moments the user is talking about something shown on screen** — good place for a screenshot overlay
- **Calls to action** — end of video: outro card

Then show the user what assets are available and ask:

> "Here are the assets I found in b-roll/. Which ones do you want to use, and where? I've also flagged some natural spots in the transcript below."

## 2. Categorize overlays

| Type | What it is | Default style |
|------|-----------|---------------|
| Title card | Full-screen text at start/end | White text on black, centered, 3 s |
| Lower third | Speaker name + role at bottom-left | Semi-transparent bar, 4 s, fade in/out |
| Chapter marker | Section title, top-left corner | Small text, 2 s, subtle |
| Image overlay | Logo or graphic in a corner | Top-right, 10% opacity background, full duration |
| B-roll clip | Replacement or picture-in-picture video | Fills screen or PiP bottom-right |

## 3. Build the overlay plan

List every planned overlay with its asset source:

```
OVERLAY PLAN
Source: claude-files/3-clean-cut/clean-cut.mp4
Assets from: b-roll/

#   Time          Type          Asset / Content                    Duration
1   00:00:00.00   title-card    text: "Building in Public — Ep 12" 3.0s
2   00:00:04.50   lower-third   text: "Youssef / Founder"          4.0s (fade 0.3s)
3   00:00:04.50   logo          b-roll/logo.png  (top-right)        full video
4   00:08:30.00   screenshot    b-roll/demo-screenshot-1.png        8.0s
5   00:38:00.00   title-card    b-roll/outro-card.png               4.0s
```

## 4. Present for review (Checkpoint 4)

Show the asset inventory and the full overlay plan, then say:

> "Here is the overlay plan using assets from b-roll/. Say **go** to apply and produce `claude-files/4-b-roll/with-overlays.mp4`.
> Or tell me what to add, remove, or change (e.g. 'add a lower third at 14:22', 'use the sponsor badge instead', 'remove #3')."

Wait for approval. Do not apply overlays yet.

## 5. Apply overlays (after approval)

Build a single ffmpeg filter_complex command. Load each image asset as a separate `-i` input, then chain overlays:

```bash
ffmpeg -i claude-files/3-clean-cut/clean-cut.mp4 \
  -i claude-files/4-b-roll/logo.png \
  -i b-roll/demo-screenshot-1.png \
  -filter_complex "
    [0:v]drawtext=
      fontfile=/System/Library/Fonts/Helvetica.ttc:
      text='Building in Public — Ep 12':
      fontsize=72:fontcolor=white:
      x=(w-text_w)/2:y=(h-text_h)/2:
      enable='between(t,0,3)'[after_title];
    [after_title][1:v]overlay=
      x=W-w-40:y=40:
      enable='gte(t,0)'[after_logo];
    [after_logo][2:v]overlay=
      x=(W-w)/2:y=(H-h)/2:
      enable='between(t,510,518)'[vout]
  " \
  -map "[vout]" -map 0:a \
  -c:v libx264 -crf 18 -preset slow \
  -c:a copy \
  claude-files/4-b-roll/with-overlays.mp4
```

**Font fallback order:** Helvetica → Arial → DejaVu Sans → system default.

After completion:
- Report output duration
- Report file size
- Confirm `claude-files/4-b-roll/with-overlays.mp4` written to the project root

Hand control back to the main skill for Phase 5.

## Style defaults (override if user specifies)

- Title card font size: 72 px at 1080p (scale proportionally for 4K)
- Lower third font size: 36 px
- Lower third position: x=60, y=h−120
- Fade duration: 0.3 s in / 0.3 s out using `fade` filter on text alpha
- Color: white text, black semi-transparent background (`boxcolor=black@0.5`)
