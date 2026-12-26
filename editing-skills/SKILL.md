---
name: ai-video-editor
description: End-to-end AI video editing workflow using FFmpeg, Whisper, and Remotion/Hyperframes.
---
1. Inspect `references/` (sample frames + pacing) and `STYLE.md` first.
2. Transcribe all raw clips in `footage/` using Whisper with word-level timestamps.
3. Build an `edit-plan.md` removing silences/retakes, placing B-roll/screen recordings, zoom cuts, SFX, and highlighted captions.
4. Render a 6-frame preview contact sheet before the full render.
5. Output the final mastered MP4 (`-14 LUFS`, 30 fps CFR) to `output/`.
