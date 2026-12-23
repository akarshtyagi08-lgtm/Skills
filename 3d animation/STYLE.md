# STYLE.md — LossRun Universal 9:16 Animation Spec (v2.0)
> **Identity:** Stylized Architectural Daylight-to-Dusk 3D + Bold-Outlined 2D Stickman Rigs + Tactical HUD Overlays
> **Format:** Vertical `1080×1920` (9:16), `30 fps`, H.264 `.mp4`
> **Stack:** Three.js (WebGL) + Native `1080×1920` HTML/CSS/Canvas Overlays + Playwright + FFmpeg + Edge-TTS

---

## 1. The 70-20-10 Color Rule (Zero AI-Slop Neon)
Never default to crushed black voids or oversaturated purple/blue neon. Every frame must strictly balance three color tiers:

- **70% — Dominant Base (Atmosphere & World):** Calm, airy architectural neutrals and procedural sky gradients so the scene never feels cramped or tiring:
  - Daylight Setup: `#E2E8F0` (cool concrete/walls), `#94A3B8` (slate streets/desks), sky dome `#38BDF8` → `#FDBA74`
  - Dusk / Escalation: `#1E293B` (matte slate), `#334155` (asphalt/steel), sky dome `#1E1B4B` → `#4C1D95` → `#EA580C`
- **20% — Secondary Structure (Depth & Variety):** Playful, matte props that give scenes personality without stealing focus from the hero:
  - `#0D9488` (Teal — robots, desks, vehicles, kiosks)
  - `#FACC15` (Hazard Yellow — conveyor stripes, signs, paper folders, highlights)
  - `#22C55E` (Fresh Green — foliage, "OK" badges, status indicators)
- **10% — Accent (Eye Magnet & Action):** Reserved strictly for the protagonist, critical twists, and active UI:
  - `#EA580C` (Safety Orange — hero stickman hoodie, active caption word)
  - `#DC2626` (Signal Crimson — shredder/alert states, 100% limit rings, twist callouts)

*Ink Outlines:* Solid `#0F172A` (`4px–6px` on 2D rigs; thin inverted-hull outline on key 3D props). No blurry glowing drop-shadows.

---

## 2. Dynamic Scene Switching & Pacing Rule
- **Target Rhythm:** Shift visual state roughly every **2.0–3.0 seconds** — driven by **context**, not a robotic stopwatch:
  - **Fast beats (1.5s–2.2s):** Hooks, escalation, spawning clones, lists, alarms.
  - **Story beats (2.5s–3.5s):** Explaining a mechanism (conveyor belt, reading stack) so the viewer actually absorbs it.
  - **Twists (0.8s–1.2s freeze/dropout):** Cut music to dead silence, hold tension, then slam the visual reveal.
- **Pattern Interrupt Rotation:** Never repeat the same camera angle twice in a row. Alternate between:
  1. Street/desk-level hero shot (slight dolly/push-in)
  2. 90° overhead tactical map / cutaway diagram
  3. Close-up prop / reaction shot (squash-and-stretch)
  4. High-contrast Scanner / HUD overlay (`#3B0764` violet or `#0F172A` slate + `#FDE047`/`#FB923C` data graphics)

---

## 3. Background & Environment Density
- **3 Depth Planes Always:**
  1. **Foreground (0–6m):** Hero, desk/road/prop, contact shadow blob (`MeshBasicMaterial` oval at `y=0.01` — faster and cleaner than heavy PCF shadows).
  2. **Midground (6–30m):** Modular office blocks, racks, trees, floating message cards, or repeating architecture with `InstancedMesh`. Leave **35–45% open breathing room** above the hero for sky and captions.
  3. **Background (30m+):** Stylized skyline silhouette + vivid gradient sky dome + gentle drifting clouds/particles.
- **Textures:** Subtle matte procedural `CanvasTexture` grids/asphalt/tile (`roughness: 0.85–0.95`). Zero blank raw planes, zero glossy plastic reflections.

---

## 4. Characters & 2D Billboarded Rigs
- Crisp 2D minimalist/stickman rigs on camera-facing planes with bold `#0F172A` outlines.
- **Protagonist:** Always `#EA580C` hoodie so the eye locks on in every wide or overhead shot.
- **Animation:** Snappy 2-frame pose swaps (`idle`, `wave`, `shocked`, `read_fast`, `thumbs_up`, `poof`) with quick squash-and-stretch (`scaleY: 0.88 → 1.12 → 1.0`).

---

## 5. Custom Typography & Subtitles (Native 1080×1920 Overlay)
- **Primary Subtitle Font:** `Archivo Black` (fallback: `Space Grotesk` 800 ExtraBold).
- **HUD / Counters Font:** `JetBrains Mono` 700 Bold.
- **Chunking:** 2–3 words max per beat.
- **Safe Zone:** Centered horizontally at `bottom: 24%–28%` (clears Shorts UI). Top status pills at `top: 10%–16%`.
- **Styling:** Crisp `#FFFFFF` text, active spoken word in `#FB923C` or `#FACC15` with `scale(1.08)` pop, solid `-webkit-text-stroke: 6px #0F172A; paint-order: stroke fill;`, hard shadow `4px 4px 0px #0F172A`. Zero neon glow, zero emojis.

---

## 6. Audio & Sound Design
- **Narration:** Edge-TTS at `~155–165 WPM` (curious, brisk, punchy).
- **Music Bed:** Upbeat playful-tense loop at `-18 dB` to `-22 dB`.
- **Hard Silence Dropout:** Cut music completely for `1.0s–1.2s` right before the twist, then slam back in with a crisp bass hit/relay click.
- **Foley:** Subtle whooshes on camera whips, pops on UI pills, mechanical clicks on paper shredders/timers.

---

## 7. Pipeline & QA
- Render in resumable `10s` (`300-frame`) chunks at `WEBGL_SCALE = 0.72` upscaled smoothly behind native `1080×1920` overlays.
- Verify: `1080×1920`, `30 fps`, `-14 LUFS` (±1 dB), exact audio/video sync, zero black/empty frames, and clean safe-zone placement across 6+ extracted preview frames.
 music ducked to **`-22 dB to -26 dB`** under speech; swell to **`-14 dB to -16 dB`** during pauses/reveals.
- **Key SFX Cues (sync tightly to frames):**
  - Low sub-boom / thud on scene transitions and timestamp cards.
  - Sonar ping / water rumble / ticking watch / metallic creak / crowd murmur motivated by the exact prop on screen.
  - Reverse whoosh on flashback/rewind transitions.
  - Sharp hit/shatter + brief silence drop on explosions or major plot twists.

### 5.3 Caption Styling (Kinetic Word-by-Word)
- **Position:** Horizontally centered, vertically anchored in the **Upper-Middle Safe Zone (`y: ~380px–470px`)**.
- **Chunking:** **2–5 words** on screen at a time (never a full paragraph wall).
- **Font:** Clean geometric sans-serif (`Inter` / `DM Sans` / `Montserrat`), `52–60px` on `1080×1920`.
- **Color Theme Mapping:**
  - Inactive words: Ash Silver `#9AA4B2` or semi-transparent Ivory `rgba(243,244,246,0.68)` (`Weight: 500`).
  - Active/spoken keyword: Crisp Ivory `#F3F4F6` (`Weight: 800`) inside a sleek **Signal Amber (`#F59E0B`) highlight box** OR framed by a sharp `2px` Amber accent outline/pill with dark Obsidian `#0E1116` fill for unmistakable pop.
- **Readability Backup:** Soft drop shadow (`0px 4px 12px rgba(0, 0, 0, 0.75)`) so captions stay razor-sharp even over bright sunsets or explosions.
- **Timing:** Pop-in scale `0.94 → 1.00` over `0.08s` (`easeOutQuad`), synced within `±40ms` of the spoken word timestamp.

---

## 6. Self-Check / QA Criteria (`webapp-testing`)

Run this automated visual verification pass on sampled frames (`t = 0.5s, 2.5s, 5s`, and every `3s` after) before final `FFmpeg` / `MoviePy` export:

- [ ] **Aspect Ratio & Resolution:** Canvas exports cleanly at exactly `1080 × 1920` (no stretching, black sidebars, or clipped corners).
- [ ] **Safe Zone Compliance:** Primary character heads/focal props remain inside `y: 520px–1520px`; captions sit cleanly inside `y: 320px–560px`; no overlapping lower-thirds.
- [ ] **Contrast & Readability:** Caption text maintains ≥ `4.5:1` luminance contrast against its background frame (shadow/pill visible over bright skies/glows).
- [ ] **Color-Theme Consistency:** Frame palette aligns with the Obsidian (`#0E1116`) & Signal Amber (`#F59E0B`) aesthetic; no unmotivated neon clutter or pure-black crushed voids without silhouette intent.
- [ ] **Motion Liveliness:** Consecutive frames `1.0s` apart show measurable pixel/camera/rig delta (no frozen dead frames unless an intentional `≤0.8s` suspense beat).
- [ ] **Shot Pacing:** No single static camera setup exceeds `4.0s` without a cut, push-in, pose change, or lighting/prop event.
- [ ] **Audio-Visual Sync:** Lower-thirds, SFX booms, camera shakes, and caption word highlights trigger within `±100ms` of the voiceover cue.
- [ ] **Zero Reference Branding:** Confirm no external watermarks, logos, or copied channel marks appear anywhere in the scene or overlay.
** (`z -= 0.08 m/s` or `fov -= 0.4°/s`) or gentle lateral drift (`x += sin(t * 0.5) * 0.05`).
- **Dramatic Zoom:** Fast ease-in-out dolly toward eyes (`0.4s`) on major plot twists or cliffhangers.
- **Transitions:** Primarily **hard cuts on audio beats** (`90%` of edits). Use a `0.15s` dip-to-black only on major time jumps or location leaps.
- **Screen Shake Triggers:** Explosions, train collision, depth charge impact, thunder/divine reveal.
  - Formula: `camera.position += random(-1, 1) * intensity * exp(-elapsed * 8.0)` (`intensity: 0.12–0.28`, duration `0.35–0.6s`).

---

## 4. Storytelling, Pacing & Captions

### 4.1 Hook Structure & Narrative Arc
- **0.0s – 3.0s (The Visual + Verbal Hook):** Drop directly into peak tension or paradox on **Frame 1**. Never start with a slow fade-in or logo.
  - *Pattern:* `[Stark visual paradox/stakes]` → `"Wait until you hear what happened..."`
  - *Examples from refs:* Body-lined school hallway with torch; pitch-black ocean with sonar ping; warrior who could end the war in 1 second refusing to shoot.
- **Cut Rhythm:** Average **1.8 – 2.8 seconds per shot** during narration; accelerate to **1.0 – 1.6s** at the climax.
- **Ending (Final 3–5s):** Deliver a crisp emotional/philosophical punchline followed by a short 1-line CTA (`"Send this to your dad"`, `"Part 3"`, `"Comment..."`).

### 4.2 Caption Styling (Exact Spec for FFmpeg/MoviePy Overlay)
- **Font:** Clean geometric sans-serif (`Inter` / `Montserrat` / `Roboto`), **Medium (`500`)** for inactive words, **ExtraBold (`800`)** for the active word.
- **Size:** `58px – 68px` on a `1080×1920` canvas.
- **Colors & Highlight:**
  - Inactive words: `#E5E7EB` (`80%` opacity) with subtle drop shadow (`0px 2px 6px rgba(0,0,0,0.85)`).
  - **Active (currently spoken) word:** Pure `#FFFFFF` (`100%` opacity) inside a thin crisp highlight box (`border: 2px solid rgba(255,255,255,0.85)`, `background: rgba(17,19,23,0.45)`, `padding: 4px 8px`).
- **Layout:** Centered horizontally, **max 3–5 words visible at once** (1 single line preferred, 2 short lines max).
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
