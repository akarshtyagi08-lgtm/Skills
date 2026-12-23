# STYLE.md — LossRun Universal 9:16 Animation Spec
> **Signature Identity:** Architectural Daylight-to-Dusk Cel-Shaded 3D + Snappy 2D Billboard Stickman/Minimalist Rigs + Tactical HUD Overlays  
> **Target Format:** Vertical `1080×1920` (9:16), `30 fps`, H.264 `.mp4`  
> **Engine Stack:** Three.js (WebGL) + HTML/CSS/Canvas 2D Overlays + Playwright Frame Capture + FFmpeg + Edge-TTS

---

## 1. Core Creative Direction (The "LossRun" Signature)
This style blends the best strengths of top Shorts animators while staying fast to render in pure code and unmistakably unique:
- **Environments (Inspired by Kira / Stylized Diorama):** Colorful, open-air, lived-in low-poly/cel-shaded 3D worlds with crisp architecture, warm skies, and strong depth—never empty void, never claustrophobic tight boxes.
- **Characters (Tactical Minimalist / Stickman):** Bold-outlined 2D billboarded rigs (`CanvasTexture` or SVG-to-Plane) with snappy, exaggerated poses. Zero stiff 3D hands or uncanny faces.
- **Pacing & Twists (Tactical Visual Resets):** Sudden camera scale shifts (street-level POV → God's-eye tactical map → thermal/HUD overlay) and crisp freeze-frame accents on key reveals.

---

## 2. Color Theme & Atmosphere (Colorful, Playful, High-Contrast)
Never default to boring pitch-black voids, generic glowing navy, or purple-neon AI slop. The world should feel **bright, tactile, playful, and readable on a phone screen in sunlight**.

### Master Palette (`LossRun Daylight & Dusk`)
| Role | Hex | Usage |
| :--- | :--- | :--- |
| **Hero Primary (Accent)** | `#EA580C` | Main character hoodie/jacket, key highlights, active caption word |
| **Hero Secondary (Alert)** | `#DC2626` | Danger zones, target circles, timers, warning badges, twists |
| **Sky / Horizon (Day/Dusk)** | `#FDBA74` → `#A855F7` → `#38BDF8` | Smooth multi-stop procedural sky dome gradient (warm golden hour / playful twilight) |
| **Environment Neutral Light** | `#E5E7EB` | Sidewalks, concrete roofs, bright walls, clean card backgrounds |
| **Environment Neutral Mid** | `#64748B` | City streets, metal props, distant towers, muted shadows |
| **Environment Neutral Dark** | `#1E293B` | Ink outlines (`#0F172A` preferred), deep asphalt, night sky shift |
| **Playful Pop Props** | `#0D9488` (Teal), `#FACC15` (Taxi/Hazard Yellow), `#22C55E` (Foliage/Go) | Secondary vehicles, trees, signs, buses, umbrellas, UI pills |

### Dynamic Mood Shifting (Context-Aware)
- **Playful / Setup / Action (Default):** Warm golden-hour or crisp bright-daylight sky dome (`HemisphereLight` + warm directional sun). Clean, cheerful colors with zero heavy fog.
- **Tense / Twist / Night:** Shift sky dome to deep dusk indigo (`#1E1B4B` → `#4C1D95` → `#F97316`), keep props clearly rim-lit so nothing ever turns muddy black.
- **Data / Scanner / Reveal:** Snap instantaneously to a **Thermal / Blueprint / Tactical HUD mode** (e.g., deep violet `#3B0764` background with bright yellow `#FDE047` heat silhouettes and crisp white corner brackets) for `1.5s–3.0s`.

---

## 3. Environment & Background Density Rules
Inspired by the spatial balance of *Kira* (`2j2RRADDipE`): **Not empty, not cramped.**

- **Layering Rule (Always 3 Depth Planes):**
  1. **Foreground (0m–6m):** Hero character, immediate interactive prop (car, desk, barrier, bus seat, crate), crisp ground markings (crosswalk stripes, road dashes, floor tiles).
  2. **Midground (6m–30m):** Repeating modular buildings/trees/racks with lit/colored window grids, crowds/silhouettes, street lamps, and signage. Leave at least **35–45% open breathing room** above the character so captions and sky read cleanly.
  3. **Background (30m+):** Stylized skyline silhouette + vivid gradient sky dome + subtle drifting clouds or flying birds/particles for passive life.
- **Never use raw blank planes:** Floors always get subtle procedural grid/asphalt/grass/tile CanvasTextures (`roughness: 0.85–0.95`, flat/matte—zero plastic glare).
- **Zero Expensive Shadows:** Use crisp contact shadow blobs (`MeshBasicMaterial` dark oval at `y = 0.01`) under every character/car instead of heavy PCF shadow maps. Renders **3×–4× faster** and looks cleaner.

---

## 4. Characters & Props
- **2D Billboarded Characters (Fast & Expressive):**
  - Clean rounded stickman / minimalist torso silhouette with **bold `#0F172A` ink outline (`4px–6px`)**.
  - Signature **Safety Orange (`#EA580C`)** hoodie/vest for the protagonist so the eye tracks them in every wide/aerial shot immediately.
  - Background NPCs/crowds use muted variations (teal, slate, yellow, navy) with zero glow.
  - Swap poses on narration beats (`idle`, `run`, `point`, `shocked`, `crouch`, `celebrate`, `driving`) using snappy 2-frame pop-ins + squash-and-stretch (`scaleY` `0.9 → 1.1 → 1.0`).
- **Stylized 3D Props:**
  - Low-poly, chunky, beveled silhouettes with flat shading or `MeshToonMaterial` (3-band gradient map) + optional inverted-hull black ink outline (`side: THREE.BackSide`).
  - Use **InstancedMesh** for trees, crowds, traffic cars, umbrellas, and debris so the world feels big and alive without slowing down WebGL.

---

## 5. Custom Typography & Subtitles (CSS/Canvas Overlay)
Always render typography in native **`1080×1920`** HTML/CSS over the WebGL canvas so text stays razor-sharp even if WebGL runs at `0.72` scale.

### Font Stack (Load via Google Fonts / Local `.woff2`)
- **Primary Display / Subtitles:** **`Archivo Black`** or **`Space Grotesk` (800 ExtraBold)** — bold, geometric, playful, ultra-legible on mobile.
- **HUD / Timers / Tactical Labels:** **`JetBrains Mono` (700 Bold)** — crisp monospaced numbers, coordinates, and status tags.

### Subtitle Rules
- **Chunking:** **2–3 words max** per beat (never long sentences).
- **Placement:** Centered horizontally, lower-third safe zone (`bottom: 24%`–`28%` from bottom edge, clearing Shorts UI buttons/description).
- **Styling (Zero AI Glow):**
  - Text color: Crisp Off-White (`#FFFFFF`).
  - Active spoken word: **Safety Orange (`#FB923C`)** or **Hazard Yellow (`#FACC15`)** with subtle `scale(1.08)` pop on word start.
  - Readability outline: Solid **`#0F172A` stroke (`-webkit-text-stroke: 6px #0F172A; paint-order: stroke fill;`)** + crisp hard drop shadow (`4px 4px 0px #0F172A`). Zero blurry neon glow.
- **No Emojis** in production captions or UI cards.

### Tactical UI / HUD Overlays
- **Top Safe Zone (`top: 10%`–`16%`):** Short context pills or live counters (e.g., `24:00:00`, `10 MILES`, `MILE 2 / 10`, `$100,000,000`).
- **Map / Diagram Cuts:** At least once per 15–20 seconds, pull straight overhead (90° top-down) and draw a clean animated SVG/Canvas ring, arrow, or progress path over the 3D world.

---

## 6. Camera, Pacing & Retention Rules
- **The 0:00–0:03 Hook (Zero Slow Starts):**
  - Frame 1 starts **mid-action** (fast camera push-in, moving background, hero already visible at `top-half/center`).
  - Within `1.5s`, cut to a **dramatic scale jump** (e.g., street close-up → soaring aerial pullback showing the whole problem at once).
- **Cut Rhythm:** Average shot duration **`1.8s–3.2s`**. Never hold a static camera for more than `3.0s`.
- **Pattern Interrupts Every 3–5 Seconds:** Rotate between:
  1. Dynamic hero tracking shot (low angle or slight dolly)
  2. Overhead tactical map / diagram shot
  3. POV / inside-vehicle / close-up prop shot
  4. Thermal / scanner / freeze-frame HUD overlay
- **Audio & Sound Design:**
  - **Narration:** Edge-TTS at **`~150–165 WPM`** (energetic, curious, punchy—never sleepy documentary pace).
  - **Music Bed:** Upbeat, playful-tense rhythmic track at `-18 dB` to `-22 dB`.
  - **Hard Silence Dropouts:** Cut music completely for **`0.8s–1.2s`** right before the main twist or clever solution, then slam back in with a crisp bass hit or relay click.
  - **Foley SFX:** Subtle whooshes on camera whips, soft pops on UI pills, mechanical ticks on timers.

---

## 7. Universal Pipeline & Automated QA Checklist
Before finalizing any render, the agent must verify:
1. **Resolution & Frame Rate:** `1080×1920`, `30 fps`, exact audio/video duration match, loudness `-14 LUFS` (±1 dB).
2. **Color & Lighting Check:** Extract 6–8 preview frames across Day, Dusk, and HUD beats—confirm bright readability, crisp outlines, zero crushed-black frames, and clear `#EA580C` hero pop.
3. **Safe-Zone Audit:** Confirm subtitles (`bottom: 24%–28%`), top badges (`top: 10%–16%`), and HUD tables never collide with Shorts icons (right rail) or video title (bottom edge).
4. **Resumable Chunk Rendering:** Render in `10s` (`300-frame`) chunks (`c00`, `c01`, …) at `WEBGL_SCALE = 0.72` (upscaled smoothly behind native `1080×1920` overlays) so any single-scene tweak re-renders only that chunk.
 hard cut to a new angle.
  - A character pose/expression shift.
  - A prop reveal, highlight glow, or particle burst.
  - A camera push/pull or environmental lighting shift.

---

## 5. Talking Style, Audio & Captions

### 5.1 Talking Style (Voiceover Direction)
- **Tone:** Grounded, intimate, cinematic storyteller—calm authority with controlled emotional weight. Never over-hyped or "YouTuber shouty."
- **Pacing:** ~`135–155 WPM` average. Slow down to `~110 WPM` on reveals, numbers, and punchlines; tighten slightly during action beats.
- **Sentence Structure:** Short, punchy, visual phrases (5–12 words per sentence). Heavy use of present tense for immediacy.
- **Pause Discipline:** Insert deliberate **`0.4s–0.8s` micro-pauses** right *before* the twist, name reveal, or timestamp ("...a watch, stopped at [0.5s] 12:15.").
- **Hook vs. Punchline:** Deliver hooks flat-and-tense (intrigue); deliver punchlines slower, lower-register, and let the SFX/music swell underneath.

### 5.2 Audio Vibe & Mix
- **Music Mood:** Minimalist cinematic underscore—low ambient drones, subtle pulsing bass for tension, sparse piano/strings for emotional beats. No cluttered lyrics.
- **Mixing & Ducking:**
  - Voiceover normalized to **`-14 LUFS`** (crisp, centered, slight warm low-mid boost).
  - Background music ducked to **`-22 dB to -26 dB`** under speech; swell to **`-14 dB to -16 dB`** during pauses/reveals.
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
