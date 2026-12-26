# LossRun Editing Style & Rules

## 1. Core Pipeline
- **Engine:** Remotion + Hyperframes (HTML/CSS/Canvas) + FFmpeg + Whisper (`faster-whisper`).
- **Inputs:** Read `references/` for visual pacing, `footage/` for raw clips, and `assets/` for logo/SFX/music.
- **Output:** Constant `30 fps` CFR (`1920x1080` for YouTube/pitch, `1080x1920` for Shorts), `-14 LUFS` audio.

## 2. Cuts & Pacing (Anti-Boredom Rules)
- Remove dead air, pauses `>0.3s`, filler words ("um", "uh"), and bad takes automatically via Whisper word timestamps.
- Change visual framing, zoom (`1.00 -> 1.08`), or cut to B-roll/screen capture every `2.5–4s`.
- **First 5 seconds:** Start mid-action on Frame 0 (no fade from black, no static intro).

## 3. Captions & Branding
- **Only text on screen:** Lower-middle third (`25–30%` from bottom), bold rounded sans-serif (`Archivo Black` / `Montserrat ExtraBold`), `2–4` words per pop.
- White inactive words (`#FFFFFF`) with dark stroke/shadow; active spoken word highlighted in **LossRun Safety Orange (`#EA580C`)**.
- **No top-screen pill badges, fake floating clocks, or cluttered HUD overlays.**

## 4. Audio & SFX
- Master narration/voice to `-14 LUFS` (high-pass `80 Hz`, gentle warm boost `160–200 Hz`, soft compression `3:1`, de-ess `>6.5 kHz`).
- Layer subtle ambient music (`-24 dB` to `-28 dB`, ducked under speech, optional `~1.0s` dropout before key reveals) and crisp synced SFX from `assets/sfx/`.

## 5. QA Before Full Render
- Always generate a **6–8 frame contact sheet** (`output/preview_sheet.jpg`) to verify framing, caption legibility, logo clarity, and zero clipping before rendering the final MP4.
