# STYLE.md — Procedural 3D Vertical Storytelling Spec (9:16)

> **Target Stack:** Pure Three.js / HTML5 Canvas + `FFmpeg` / `MoviePy`  
> **Resolution:** `1080 × 1920` (9:16 vertical, 30 fps)  
> **Compatible Skills:** `threejs-skills`, `shot-director`, `webapp-testing`  
> **Rule:** Original visual identity only. Never reproduce any reference creator's logo, watermark, font marks, or branding.

---

## 1. Visual Aesthetics & Rendering Specs

### 1.1 Visual Style & Geometry Complexity
- **Style:** Stylized low-poly / primitive-driven 3D cinematic storytelling (diorama feel, never photorealistic).
- **Geometry Budget:** Clean, readable silhouettes built from Three.js primitives (`SphereGeometry`, `CylinderGeometry`, `CapsuleGeometry`, `BoxGeometry`, `LatheGeometry`, extruded `ShapeGeometry`).
  - Characters: 12–24 segments per sphere/capsule; sharp readability at mobile distance.
  - Hero Props (trains, ships, submarines, bows, watches): low-to-mid poly beveled boxes/cylinders with 1–2 focal emissive or metallic accents.
  - Environments: modular ground planes, low-poly terrain ridges, instanced crowds/trees (`InstancedMesh`) for large scenes.
- **Composition Rule:** Single clear focal subject per shot. Use generous negative space in the **top 30%** for captions and keep the primary subject/action anchored in the **middle-to-lower 50%**.

### 1.2 Lighting, Shadows, Fog & Materials
- **Lighting Rig (3-point moody minimum):**
  - `HemisphereLight` at low intensity (`0.25–0.45`) to keep shadows rich, never crushed to pure `#000000` unless intentionally silhouetting.
  - Strong directional **Key Light** (`1.4–2.5`) angled 35°–55° off-camera for dramatic silhouette and rim contrast.
  - Colored **Accent / Practical Lights** motivated by the scene (flashlight cones via `SpotLight` + additive volumetric cone mesh, sonar green glow, warm cockpit/lamp bounce, glowing emissive weapons/beacons).
- **Shadows:** Soft PCF shadows (`PCFSoftShadowMap`, `1024×1024` or `2048×2048` map). Ground contact shadows are mandatory so characters/props never look floating.
- **Atmosphere & Fog:** `THREE.FogExp2` matched to the horizon/background color (`density: 0.015–0.045`). For underwater or tense interior scenes, add subtle drifting dust/bubble particles (`THREE.Points`) and additive volumetric light shafts.
- **Materials:**
  - Default surface: `MeshStandardMaterial` with high roughness (`0.75–0.92`) and low metalness (`0.0–0.1`) for a matte, tactile diorama look.
  - Metals/water/optics: roughness `0.2–0.45`, metalness `0.6–0.9`.
  - Water/oil surfaces: animated vertex-wave plane or normal-shifted dark reflective plane catching a crisp vertical sun/moon specular path.
  - No heavy external texture packs required—prefer procedural canvas textures (stripes, weathering, stenciled text, fabric grain, water ripples).

### 1.3 Original Channel Color Theme ("Obsidian & Ember")
A sharp, minimalist dark-and-accent brand identity that keeps contrast high without looking neon or cluttered:

| Role | Name | Hex | Usage |
|---|---|---|---|
| **Primary BG** | Matte Obsidian | `#0E1116` | Deep night skies, dark interiors, fade frames, caption card backs |
| **Secondary BG** | Slate Charcoal | `#1A2029` | Ground planes, fog horizon blends, architectural shadows |
| **Ambient Cool** | Abyssal Teal | `#1E3A4C` | Underwater scenes, moonlight bounce, cool rim fills |
| **Neutral Text** | Crisp Ivory | `#F3F4F6` | Primary captions, bold labels, key highlights |
| **Muted Text** | Ash Silver | `#9AA4B2` | Inactive caption words, lower-third subtitles |
| **Primary Accent** | Signal Amber | `#F59E0B` | Active keyword highlight, lower-third bar, warm fire/glow/UI pings |
| **Secondary Accent** | Rust Ember | `#D9532F` | Danger states, impact flashes, explosions, critical callouts |
| **Tactical Accent** | Sonar Mint | `#34D399` | Tech/radar/sonar readouts, safe/alive reveals (use sparingly) |

- **Palette Rule:** Every scene should maintain **~70% dark/neutral tones, ~20% mid-tone environmental color, and ~10% accent color** so the eye snaps instantly to the focal point.

---

## 2. Characters, Props & On-Screen Elements

### 2.1 Character Proportions & Rigging
- **Proportions:** Stylized puppet ratio (~5.5–6 heads tall). Oversized rounded **shoulder joints** (distinct spheres), cylindrical/tapered limbs, clean pill/capsule torso, rounded head (~1.2× realistic scale for facial readability on phones).
- **Faces:** Minimalist sculpted/textured geometry—no uncanny realism.
  - Expressive flat eyebrows (rotated/translated by mood).
  - Oval eyes with dark pupils + tiny white catchlight.
  - Mouth swapped via simple shape/mesh state (`neutral`, `open_o`, `shout`, `grimace`, `slight_smile`).
- **Props & Focal Objects:**
  - Always scale slightly larger (+15%–25%) than real life so they read clearly in a 1080px-wide mobile frame (e.g., flashlight, watch, life jacket, arrow, sonar dial).
  - Give hero props either a warm/cool rim light or subtle emissive trim.

### 2.2 Motion Style & Timing
- **Animation Curve:** Smooth eased interpolation (`easeOutCubic` / `easeInOutQuad`) for camera and character gestures—avoid robotic linear keyframes.
- **Idle Loops:** Characters are **never frozen**. Even during dialogue pauses, apply subtle micro-motion:
  - Chest breathing scale (`1.00 → 1.02`, ~3.2s cycle).
  - Slight head tilt/nod and eye blink every `3–5s`.
  - Gentle boat/ship/water bobbing (`sin(t * 1.2) * 0.08`).
- **Impact Reactions:** Use brief anticipation (`0.12s`), fast snap (`0.08s`), and damped overshoot/recoil (`0.25s`) for collisions, drops, explosions, or emotional reveals.

### 2.3 Lower-Third & Info Cards (2D Canvas Overlay)
- **Trigger:** Appear whenever introducing a new location, year, vessel, or named character.
- **Layout:** Bottom-left aligned (`x: 64px`, `y: 1620px–1740px`), dark matte translucent pill/block (`rgba(14, 17, 22, 0.78)`), subtle backdrop feel.
- **Signature Mark:** A crisp **4px vertical Signal Amber (`#F59E0B`) accent bar** on the left edge.
- **Typography:**
  - Line 1 (Title): Bold Uppercase Sans (`Inter`/`Montserrat` ExtraBold, `38px`, `#F3F4F6`).
  - Line 2 (Subtitle): Medium Uppercase Sans (`22px`, `#9AA4B2`, wide letter-spacing `+0.08em`).
- **Animation:** Slide in from left (`+24px → 0`, `0.25s easeOutCubic`), hold `2.5–3.5s`, fade out `0.2s`.

---

## 3. Camera Language & Shot Direction

### 3.1 Framing & 9:16 Safe Zones (`1080 × 1920`)
- **Top Safe Zone (`0–220px`):** Keep free of critical faces/text (platform UI margin).
- **Caption Zone (`320–560px`):** Upper-middle third. Keep sky, walls, or blurred background behind this band for maximum contrast.
- **Hero Action Zone (`560–1450px`):** Primary subjects, eye-lines, trains/ships, props, and reveals.
- **Lower UI Safe Zone (`1450–1920px`):** Reserve `1620–1760px` for lower-thirds; keep essential action above `1520px`.

### 3.2 Core Shot Types & Average Duration
- **Average Shot Duration (ASD):** `2.0 – 3.5 seconds` (faster `1.2–1.8s` during climax/action; slower `4.0–5.0s` for suspense holds).
- **Shot Rotation (never repeat the same angle back-to-back):**
  1. **Establishing Wide:** High/low angle showing scale, environment, and atmosphere (e.g., silhouette harbor, vast battlefield, night sea).
  2. **Slow Push-In (Medium → Close):** `fov` tighten or dolly forward (`z: -0.5 to -1.8 units`) during rising tension.
  3. **Extreme Close-Up (Prop/Evidence):** Life jacket name, stopped watch hands, glowing arrow tip, trembling hand.
  4. **Over-the-Shoulder / POV / Cross-Section:** Split air/water view or bridge-to-ocean tension.
  5. **Reaction Close-Up:** Face lit by practical light (sonar green, orange cabin glow, flashlight bounce).

### 3.3 Transitions & Impact Triggers
- **Primary Transition:** Clean hard cut synced to voiceover beat or SFX transient.
- **Flashback / Time-Jump:** Instant desaturation to monochrome + brief `<<` rewind icon + subtle static/whoosh (`0.5s`).
- **Underwater/Depth Reveal:** Vertical camera plunge through the water plane with fog color shift (`#0E1116` → `#0B202E`).
- **Impact Camera Shake:** On collisions, depth charges, or dramatic reveals, apply high-frequency decaying sine jitter (`amplitude: 0.08–0.18`, `duration: 0.35–0.6s`, exponential decay).

---

## 4. Viewer Engagement, Retention & Virality Breakdown

### 4.1 First 3 Seconds (The Hook)
- **Visual Hook:** Open *in media res* on the single most arresting image (no logos, no "Hey guys", no slow fade-in).
- **Verbal Hook:** State a paradox, extreme stakes, or unanswered mystery in **1 short punchy sentence** within `0.0–3.0s`.
- **Motion on Frame 1:** Camera must already be moving (dolly, pan, or drift) at `t = 0.0s`.

### 4.2 Retention Mechanics (Every 3–6 Seconds)
- **Pattern Interrupts:** Shift lighting color, camera scale, or environment every ~4–8 seconds (e.g., warm sunset → dark oil close-up → deep blue underwater → vintage sepia reveal).
- **Open Loops & Curiosity Gaps:** Withhold the answer just long enough—introduce a clue ("something was written on it"), a dilemma ("wait or fire blind"), or a silent countdown ("one second... two... three...").
- **Re-hook Midpoint (~40%–55%):** Pivot with a sharp contrast word ("But the biggest question still remains...", "Then a noise erupts inside...").

### 4.3 Payoff, Virality & Ending
- **Psychological Triggers:** High-stakes human emotion (sacrifice, survival, duty), mystery/unsolved questions, visual scale contrast (tiny human vs. massive ship/army), and satisfying visual reveals.
- **Ending Formula (Choose One):**
  - *Emotional / Tribute CTA:* Quiet, resonant closing line + share/comment prompt.
  - *Series Cliffhanger:* Tease an unexplained clue discovered the next morning + "Part X" visual cue.
  - *Seamless Visual Loop:* End on a wide silhouette or motif echoing Frame 1.

### 4.4 Visual-to-Script Sync Rule
- **Every clause = a visual event.** Never let the camera hold a static scene for more than `3.5s` without at least one of:
  - A hard cut to a new angle.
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
