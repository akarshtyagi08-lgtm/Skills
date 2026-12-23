# LossRun — Visual, Animation, Audio & Pipeline Style Guide (`STYLE.md`)

> **Target Stack:** Three.js (WebGL scene & camera) · Native 1080×1920 HTML/CSS/Canvas Overlays · Playwright (headless frame capture) · Edge-TTS (narration) · FFmpeg / MoviePy (muxing, audio mastering, chunk stitching)
> **Format:** Vertical 9:16 · `1080 × 1920 px` · `30 fps` · Target Duration: `58–72 s`

---

## 1. Visual Aesthetic & Balanced Color Palette (70-20-10 Rule)

Blend the **hand-inked editorial graphic-novel aesthetic** of the references (weathered Indian interiors, warm parchment tones, watercolor/cel washes, moody volumetric light) with the **LossRun** brand identity (**matte charcoal/slate black** + **Safety Orange `#EA580C`**).

### Strict 70-20-10 Distribution

| Layer | Share | Role | Exact Hex Palette |
| :--- | :---: | :--- | :--- |
| **Dominant Base** | **70%** | Grounded, airy environments, walls, skies, paper surfaces, floors. Never empty black void or crushed shadows. | Warm Parchment `#F4EFE6` · Weathered Plaster `#D6CEC0` · Aged Sandstone `#C8A882` · Dusty Slate Sky `#64748B` · Dusk Ochre `#D99B52` · Night Window Navy `#1E293B` |
| **Secondary Structure** | **20%** | Architecture, wood desks, industrial pipes, foliage, shutters, supporting garments. Provides depth and visual variety across scenes. | Deep Teal Wall `#2F6F6D` · Muted Sage Shutter `#5B7A67` · Terracotta Floor `#9A4A35` · Mahogany Desk `#5A3928` · Brushed Steel `#475569` · Khaki/File Stack `#BFA888` |
| **Brand Accent** | **10%** | Reserved strictly for hero focal points, ink outlines, key stamps, active caption words, and LossRun HUD callouts. | **LossRun Safety Orange `#EA580C`** (hover/glow-free bright `#F97316` only on stamp fills) · **Matte Ink Black `#0F172A`** · **Slate Charcoal `#1E293B`** · **Alert Crimson `#B91C1C`** (sparingly for archival rubber stamps) |

### Material & Mood Presets (Per Beat)
- **Day / Investigative:** `#F4EFE6` sky haze, `#2F6F6D` walls, `#D6CEC0` plaster, high legibility.
- **Golden Hour / Tension:** `#D99B52` amber backlight through windows, `#5A3928` deep wood foregrounds.
- **Night / Climax / Tragedy:** `#0F172A`–`#1E293B` ambient base lifted with `#64748B` moonlight shafts and `#EA580C` single practical lamp accent.

---

## 2. Environment & Background Density

Every frame uses **3-plane depth layering** so scenes feel lived-in without cluttering the focal subject.

### Z-Layer Architecture (Three.js / CSS Perspective)
1. **Background (`z = -12` to `-6`):**
   - Atmospheric gradient sky/clouds, distant silhouettes (smokestacks, city skyline, starry window view, courtroom clock, shelving).
   - Slight atmospheric fog/desaturation (`opacity: 0.85`, soft contrast) so foreground silhouettes pop.
   - Procedural texture: subtle **3–5% SVG/Canvas paper-grain overlay** (`mix-blend-mode: multiply`).
2. **Midground (`z = -4` to `0`):**
   - Primary narrative stage: desks, file stacks tied with ribbon, green banker's lamps, iron gates, hospital beds, newspaper printing presses, courtroom benches.
   - **Rule of Props:** Minimum `3` storytelling props per interior scene (e.g., lamp + stacked folders + tea cup; clock + bookshelf + framed blueprint). Keep center `40%` width unobstructed for the hero/document.
3. **Foreground (`z = +2` to `+4`):**
   - Framing elements partially cropped at edges (blurred steel pipe, doorframe, silhouettes of bystanders, hanging fan blades, microphones).
   - Apply subtle depth-of-field blur (`filter: blur(4px–8px)` on CSS foreground layers) for cinematic parallax during camera push-ins.

### Rendering, Materials & Fast Shadows
- **Shading:** `MeshToonMaterial` (3-band stepped gradient map) or flat canvas-textured sprites—never glossy PBR. Set `roughness: 1.0`, `metalness: 0.0` where standard materials are used.
- **Lighting:**
  - `AmbientLight` (`#F4EFE6`, intensity `0.75`) for airy base.
  - `DirectionalLight` (`#FFF4E0`, intensity `0.9`, angled `45°` top-left) for consistent editorial rim/key lighting.
  - Optional practical `PointLight` (`#EA580C` or `#F59E0B`, intensity `0.6`, distance `8`) for desk lamps/incubators.
- **Shadows (Performance-First):**
  - Disable expensive real-time `PCFSoftShadowMap`.
  - Use **fake contact shadow blobs**: flat oval `<canvas>` / `PlaneGeometry` under every character and prop (`rgba(15, 23, 42, 0.32)` radial gradient, slightly squashed on the ground plane).
- **AtmosphericFX:**
  - Floating dust motes (`20–35` slow-drifting `#F4EFE6` circles, `opacity: 0.15–0.40`).
  - Volumetric god-ray cones (angled semi-transparent CSS gradients from windows, `opacity: 0.08–0.14`).

---

## 3. Characters, Props & Animation Rules

### Rig & Visual Style
- **Construction:** **2D billboarded layered rigs** (or flat SVG/Canvas cards facing the Three.js camera) with crisp dark ink outlines:
  - Primary outline: **`#0F172A`**, `3px–4px` stroke on hero characters/props (`2px` on midground, `1px` on background).
  - Internal detail lines: `#1E293B`, `1.5px–2px` stroke (folds, collars, glasses, moustaches).
- **Proportions (Two Approved Presets):**
  - *Editorial Semi-Real:* 6.5–7 head-heights, grounded posture, expressive brows/hands (for serious investigative/historical stories).
  - *Stylized Mascot (optional lighter episodes):* Large rounded head, minimal dot/circle eyes, chunky limbs (consistent stroke weight).
- **Never** mix both presets inside the same video.

### Animation & Micro-Motion Rules
- **Pose Swaps over Complex Skeletal Animation:** Swap discrete inked pose frames (neutral, pointing, holding document, bowed head, walking 2–4 frame cycle) synced to audio beats.
- **Squash & Stretch:**
  - Rubber stamps / documents landing: scale `1.35 → 0.92 → 1.00` over `0.18 s` (`cubic-bezier(0.22, 1, 0.36, 1)`) + `±4px` screen shake for `0.12 s`.
  - Character pop-in: subtle Y-translate bounce (`+18px → -4px → 0px`, `0.25 s`).
- **Idle / Living Motion (Prevent Frozen Frames):**
  - Continuous gentle breathing: `scaleY(1.00 → 1.015)` sine loop (`3.2 s` period).
  - Blink cycle every `3.5–5.5 s` (`0.12 s` closed frame).
  - Camera micro-drift: slow Ken Burns zoom (`1.00 → 1.05`) or horizontal pan (`±2%`) on every static hold.

---

## 4. 1080×1920 Camera Direction & Pacing

### Safe Zones (`1080 × 1920 px`)
- **Top HUD Zone:** `top: 6% – 14%` (`115px – 269px`) — date pills, timeline badges, topic tags.
- **Hero Visual Safe Zone:** `top: 16% – 66%` (`307px – 1267px`), horizontal margin `8%` (`86px` left/right).
- **Caption Safe Zone:** `bottom: 24% – 28%` (`461px – 538px` from bottom edge) — avoids YouTube Shorts/Reels UI buttons & description bar.
- **Dead Zone (Keep Clear):** Bottom `0% – 18%` (`0px – 346px`) and right edge `88% – 100%` (from `bottom: 18%–55%`).

### Shot Vocabulary & Scene Rhythm
- **Average Shot Length (ASL):** `2.2 s – 3.2 s` (hard-cut or whip-pan on narrative pivots; never exceed `4.0 s` on an unchanged angle).
- **Context-Driven Shot Rotation (Avoid Repeats):**
  1. **Establishing Wide:** Full environment + tiny hero or landmark (`z = +8`).
  2. **Medium Two-Shot / Hero:** Waist-up character + key prop/document (`z = +4.5`).
  3. **Macro / Insert:** Newspaper headline, stamped order, legal book, blueprint, scale of justice (fills `70%` frame width).
  4. **Low-Angle Loom:** Looking slightly up at institutional authority (courtroom, police desk, smokestacks).
  5. **End Card / Case Notes:** Minimal parchment card (`#F4EFE6`) summarizing 3–4 crisp takeaways for `2.5–3.5 s`.

### Retention Architecture
- **0:00 – 0:03 Hook:** Open immediately on action/conflict + bold visual focal object (headline, giant prop, silhouette behind bars) **on frame 1**. Zero intro logos, zero fade-in from black.
- **Pattern Interrupts (Every `6–9 s`):** Switch lighting mood, slam a distressed rubber stamp (`NO DANGER`, `ARRESTED`, `REFUSED`), jump to a top-down document insert, or trigger a quick `1.0 → 1.18` zoom-snap.
- **Seamless Loop:** End narration on an open-echo phrase or match the final frame's dominant color/camera vector to frame `0:00` so auto-replay feels intentional.

---

## 5. Custom Typography, Subtitles & HUD Overlays

Zero neon glow. Zero "AI-slop" drop-shadow halos. High-contrast print-inspired legibility.

### Font Stack (Google Fonts)
- **Captions & Headlines:** `'Archivo Black', sans-serif` (fallback: `'Space Grotesk'`, weight `800`).
- **HUD Pills & Dates:** `'Space Grotesk', sans-serif` (weight `700`, tight tracking `-0.01em`).
- **Timestamps, Stats, Data Tags:** `'JetBrains Mono', monospace` (weight `700`).

### Exact CSS Rules

```css
/* Dynamic Lower-Third Subtitles (2–3 words max per chunk) */
.caption-box {
  position: absolute;
  bottom: 25%;
  left: 50%;
  transform: translateX(-50%);
  width: 84%;
  text-align: center;
  font-family: 'Archivo Black', sans-serif;
  font-size: 62px;
  line-height: 1.1;
  letter-spacing: -0.02em;
  color: #F8FAFC;
  -webkit-text-stroke: 8px #0F172A;
  paint-order: stroke fill;
  text-shadow: 0 5px 0 #0F172A; /* hard ink drop, no blur */
  z-index: 40;
}

.caption-word--active {
  color: #EA580C; /* LossRun Safety Orange */
  transform: scale(1.06);
  display: inline-block;
}

/* Top-Zone HUD Date / Timeline Pill */
.hud-pill {
  position: absolute;
  top: 8.5%;
  left: 50%;
  transform: translateX(-50%);
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 10px 22px;
  background: #F4EFE6;
  color: #0F172A;
  border: 3px solid #0F172A;
  border-radius: 10px;
  box-shadow: 0 4px 0 #0F172A;
  font-family: 'JetBrains Mono', monospace;
  font-size: 28px;
  font-weight: 700;
  text-transform: uppercase;
  z-index: 50;
}

.hud-pill--dark {
  background: #1E293B;
  color: #F4EFE6;
  border-color: #EA580C;
}

/* Diegetic Rubber Stamp Overlay */
.stamp {
  font-family: 'Archivo Black', sans-serif;
  font-size: 56px;
  color: #B91C1C;
  border: 6px solid #B91C1C;
  padding: 8px 24px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  background: rgba(244, 239, 230, 0.78);
  transform: rotate(-7deg);
  mix-blend-mode: multiply;
}

Subtitle Chunking Rules
 * Max words on screen: 2–3 words per chunk (strictly ≤ 18 characters whenever possible).
 * Highlight: Color only the currently spoken word in #EA580C. Keep surrounding words crisp #F8FAFC.
 * Timing: Sync word boundaries directly from Edge-TTS WordBoundary events (±30 ms).
6. Audio, Voice & Retention Mechanics
Narration (Edge-TTS)
 * Pace: 175 – 195 WPM (assertive, journalistic, zero dead air between sentences; trim inter-sentence pauses to 120–180 ms).
 * Tone: Calm, factual, deadpan irony (let the facts deliver the punch).
 * Processing: High-pass filter at 80 Hz, gentle compression (3:1, -18 dB threshold), target dialogue peak -3 dB.
Music Bed & Silence Dropouts
 * Bed Level: -22 dBFS to -20 dBFS under narration (ducked automatically via sidechain or FFmpeg volume keyframe).
 * Instrumentation: Sparse, tense documentary pulse (low strings, soft ticking clock/percussion, warm ambient pad—no upbeat corporate stock music).
 * Hard Silence Dropouts: Cut music bed completely to -∞ dB for 0.6 s – 1.2 s immediately before the major twist, verdict, or tragic reveal, then slam back in with a low sub-boom (60 Hz).
Foley & SFX Trigger Map
| Visual Event | SFX | Relative Level |
|---|---|---|
| Rubber stamp slam | Heavy ink-pad thud + paper slap | -8 dB |
| Scene cut / whip-pan | Soft air whoosh | -14 dB |
| Date/HUD pill appear | Crisp mechanical tick / typewriter clack | -16 dB |
| Newspaper / folder drop | Dry paper rustle / slap | -12 dB |
| Climax / twist reveal | Low sub-bass hit + short silence tail | -6 dB |
Mastering Target
 * Final stitched mix normalized via FFmpeg loudnorm: -14 LUFS integrated, -1.0 dBTP true peak.
7. Pipeline & Automated QA Checklist
Render Architecture (Resumable Chunking)
 * Canvas Resolution: 1080 × 1920 px output.
 * WebGL Performance Scale: WEBGL_SCALE = 0.72 (render Three.js WebGL canvas at 778 × 1382, upscale cleanly behind crisp native 1080 × 1920 HTML/CSS/SVG overlays so ink outlines, HUD pills, and captions stay razor-sharp).
 * Chunking: Render in resumable 10 s (300-frame) chunks (chunk_00.mp4, chunk_01.mp4, ...). Skip any chunk file that already exists and passes frame-count check.
 * Encoding:
   * H.264 (libx264), yuv420p, 30 fps, -crf 18, -preset fast, +faststart.
   * Audio: AAC, 48 kHz, 192 kbps stereo.
Automated QA Verification Gate (Run Before Final Concat)
 * [ ] Color Balance Check: Sample 5 key frames; confirm #EA580C occupies ≤ 12% pixel area and matte black #0F172A does not crush >35% of non-night frames.
 * [ ] Safe-Zone Overlay Audit: Export debug preview with translucent red dead-zones (bottom: 0–18%, right: 88–100%) and verify zero captions or HUD pills overlap.
 * [ ] Subtitle Chunk Audit: Verify max_words_per_chunk <= 3, active word highlight matches #EA580C, and zero orphaned punctuation.
 * [ ] Frame-Count & Sync Audit: Confirm every chunk has exactly 300 frames (final chunk matches remaining audio duration ±1 frame).
 * [ ] Audio Loudness Audit: Confirm ffmpeg -af ebur128 reports -14.0 ± 0.5 LUFS and true peak <= -1.0 dBTP.
 * [ ] Preview Sheet: Generate a 3×3 contact sheet of key beats (00:00, 00:03, 25%, 50%, 75%, twist beat, end card) and visually verify ink outlines, lighting readability, and zero overlapping text before publishing.
- **Vertical Position:** `y = 24% – 34%` from top (floats cleanly above heads and below top UI). Shift to `y = 48%` only during horizontal split-screens.
- **Lower-Third Context Cards:** Uppercase geometric sans-serif (`28px` bold `#FFFFFF` title, `18px` `#CBD5E1` subtitle), left-aligned at `x = 6%, y = 80%`, with a subtle dark gradient backing.

### 4.3 Audio Vibe
- **Voiceover:** Crisp, measured, slightly urgent storytelling cadence (`145–165 WPM`). Pause `0.35s` before major reveals or twists.
- **Background Music:** Low-mix (`-18dB to -22dB`) atmospheric pulse—tense drone/strings for tragedy/war, deep sub-bass pulse for underwater/mystery, sparse cinematic pads for myth/drama. Duck further during whispered lines.
- **Key SFX Cues:** Sonar ping (`1200 Hz` decaying sine), distant train/explosion rumble, phone hang-up click + dead tone, water splash, subtle whoosh on hard cuts/zooms.

---

## 5. Visual Identity & Viewer Engagement Breakdown

- **Scroll-Stopping First Glance:** High figure-ground contrast (warm orange/white/blue characters against moody slate, twilight purple, or abyssal teal backgrounds), instant iconic silhouettes (train headlight, lighthouse, submarine, glowing arrow), and zero visual clutter.
- **Retention Engines (Pattern Interrupts every 1.8–3.2s):**
  - Constant visual variety: alternate wide environment → close-up face → top-down/split-screen → graphic stat card.
  - Curiosity loops: withhold the key answer ("who sank it?", "whose hand moved?", "why did he give his head?") until the final 25%.
  - Audio-visual sync: hit light shifts, sonar rings, tears, or zoom snaps on the exact stressed syllable of the voiceover.
- **Subtle Polish Details:** Leading lines (corridor sheets, train tracks, ocean wake) pulling the eye straight to the character; volumetric fog/light cones creating immediate depth on frame 1; simple emotional facial cues legible even on mute.

---

## 6. Self-Check / QA Criteria (Automated Visual-Testing Agent)

Before exporting final video via FFmpeg/MoviePy, capture test frames at `t = 0.0s`, every shot midpoint, and climax beat, then verify:

- [ ] **No Clipping / Floating:** Every character's feet touch the floor (`y = 0 ± 0.03m`) with a visible blob shadow underneath; no limbs or props clip through walls/trains/furniture.
- [ ] **Silhouette & Lighting Separation:** Characters are visibly brighter/higher-contrast than the background immediately behind them (rim light or fog separation active). No crushed pure-black hero faces.
- [ ] **Dynamic Stickmen (Zero Freeze):** Consecutive frames (`Δt = 0.5s`) show measurable bobbing, pupil/expression shift, arm pose change, or camera dolly motion.
- [ ] **Caption Legibility & Safe Zones:** Captions sit within `x: 10%–90%`, `y: 18%–72%`, never overlap platform UI margins, max 5 words per beat, and active-word highlight box renders cleanly without clipping descenders.
- [ ] **Frame-1 Hook Readiness:** Frame `0.0s` is already lit, composed, and moving (no black fade-in, no empty establishing sky without a subject).
- [ ] **Audio-Visual Sync:** Screen shakes, expression swaps, and lower-third cards align within `±80ms` of their corresponding narration cues.
s.

---

## 4. Storytelling, Pacing & Captions

### Hook & Narrative Rhythm
- **0–3s Hook:** Open mid-action with an absurd, high-stakes, or counterintuitive premise spoken immediately on frame 1 (no logo intro, no silence). Pair the hook sentence with an unmistakable visual gag or danger prop immediately visible.
- **Escalation Rhythm:** Problem/Rule → Defiance or Absurd Fix → Consequences/Mystery → Twist/Technical Reveal (cross-section or diagram shot).
- **Cut Synchronization:** Every clause or noun pivot gets a visual change (new angle, prop close-up, expression swap, or animated graphic).

### Caption Styling
- **Position:** Centered horizontally, anchored at **`72%–77%` vertical height** (well above Shorts bottom UI, below character faces).
- **Chunking:** **`1–3 words` per pop-in**, tightly synced to spoken word timestamps (`~0.15–0.45s` per word).
- **Typography:** Heavy bold geometric/grotesque sans-serif (e.g., `Montserrat ExtraBold`, `Poppins Black`, or `Impact`/`Arial Black` fallback).
- **Colors & Outline:**
  - Fill: Pure white `#FFFFFF` (optional occasional accent `#FFD11A` or `#FF453A` on single impact words).
  - Stroke: Thick crisp black outline (`#000000`, `6–10px` at `1080p` width).
  - Shadow: Soft short drop shadow (`rgba(0,0,0,0.65)`, offset `0, 4px`, blur `6px`) for instant readability over bright asphalt, snow, or white checkerboard tiles.
- **Motion:** Minimal crisp pop-in (optional `scale: 0.92 -> 1.0` over 2 frames). No distracting bouncing across the screen.

### Audio Vibe
- **Voiceover:** Energetic, deadpan-engaging male narrator (`~170–190 WPM`), minimal pauses (trim dead air `<120ms`).
- **Music:** Subtle rhythmic underscore bed matched to theme (light quirky tension/mystery pulse, ticking synth, or muted cinematic percussion) ducked under VO (`-18 to -24 dB`).
- **Key SFX Cues:** Diegetic sounds synced to visuals—whoosh/pop on cuts, metal clang/bolt click, tire screech, artillery boom, rifle crack, rushing water/hiss, mechanical flip-counter ticks, button beep.

---

## 5. Self-Check / QA Criteria (For Automated Visual Testing)

Use this checklist per rendered shot before exporting final MP4:

- [ ] **No Ground/Prop Clipping:** Stickman feet sit cleanly on the floor/seat (`y` delta `< 0.03`), and 2D planes do not slice awkwardly through desks, walls, or car dashboards.
- [ ] **Billboard & Shadow Integrity:** Characters face the active camera upright (no skewed tilting), and directional **alpha-masked stickman shadows** are visible on lit surfaces.
- [ ] **Readable Character Contrast:** Head (`#FFFFFF`) and dark outlines (`#111111`) separate cleanly from the 3D background; character is not lost in blown-out bloom or crushed shadows.
- [ ] **Lively Motion:** No shot has a completely frozen stickman—idle bob, arm pose change, or expression swap occurs within `1.0s` of entering the frame.
- [ ] **Lighting Consistency:** Key/fill/rim temperatures match the scene mood (daylight, golden hour, night, sci-fi, bunker) with no accidental untextured grey fallback materials.
- [ ] **9:16 Framing & Safe Zones:** Eyes/primary action stay inside the middle `55%` vertical band; no important text or face enters the bottom `18%` or right `14%` UI danger zones.
- [ ] **Caption Legibility:** Captions show `1–3` bold white words with thick `#000000` stroke inside `72%–77%` vertical height, never overlapping character eyes or disappearing against light floors.
- [ ] **Pacing Check:** Average shot duration lands around `1.8–3.2s`, hook frame 1 establishes premise immediately, and audio/SFX cues align within `±2 frames` of visual impacts.
