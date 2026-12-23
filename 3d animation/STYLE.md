# STYLE.md — 3D Background + 2D Stickman / Stylized Character Vertical Shorts (9:16)

> **Purpose:** Machine-actionable visual, animation, camera, lighting, audio, and QA specification for generating vertical **9:16 (`1080×1920`, 30fps)** narrative Shorts in **Three.js + FFmpeg/MoviePy**.  
> **Reference DNA:** Derived from the 4 attached narrative Shorts (combining stylized low-poly 3D worlds, high-contrast cinematic lighting, flat-shaded/decal character expression, boxed karaoke captions, and high-retention documentary/mythological storytelling).

---

## 1. 3D Background Aesthetics (Three.js Specs)

### 1.1 Geometry Style & Complexity
- **Style:** Clean, stylized low-poly / geometric minimalism. Avoid hyper-detailed photogrammetry, micro-normal maps, or noisy PBR textures. Every prop must read instantly as a silhouette on a 6-inch phone screen.
- **Scale & Units:** `1 Three.js unit = 1 meter`.
  - Standard room interior: `6m × 10m × 3.5m` (narrow corridors create stronger vertical framing for 9:16).
  - Exterior terrain/ocean: `120m × 120m` plane with gentle vertex displacement (`±0.4m` for waves, `±2.5m` for hills).
- **Bevels & Edges:** Use `ExtrudeGeometry` with `bevelEnabled: true, bevelThickness: 0.02, bevelSize: 0.02, bevelSegments: 2` or `RoundedBoxGeometry` (`radius: 0.03`) for hero props (trains, ship superstructures, life jackets, phones). Distant trees/buildings/crowds use sharp `CylinderGeometry` / `ConeGeometry` / `BoxGeometry` (`8–12` radial segments).
- **Triangle Budget:** Keep total scene triangles under **45,000 tris** for smooth headless WebGL capture via Playwright / `webapp-testing`.

### 1.2 Lighting Setup
Never use flat unshaded lighting or neutral white ambient wash. Every shot uses **3-point stylized cinematic lighting** tuned to the scene mood:
- **Key Light (`THREE.DirectionalLight`):**
  - Intensity: `2.2 – 3.5`
  - Elevated at `35°–55°`, offset `30°–45°` horizontally from camera axis for crisp 3D form separation.
  - Shadows: `castShadow = true`, `THREE.PCFSoftShadowMap`, `shadow.mapSize = 2048×2048`, `shadow.bias = -0.0005`, `shadow.radius = 3.0`.
- **Fill / Hemisphere Light (`THREE.HemisphereLight`):**
  - Intensity: `0.45 – 0.85` (never overpower key light).
  - Provides sky-to-ground bounce tint so shadows stay colorful rather than muddy gray.
- **Rim / Practical Accent Light (`THREE.PointLight` or `THREE.SpotLight`):**
  - Intensity: `1.5 – 4.0`, `distance: 8–18`, `decay: 2`.
  - Used for **color-coded drama**: sonar green inside submarine rooms, red alert on naval bridges, warm flashlight beams underwater, golden aura around divine/mythic objects.
- **Atmospheric Fog (`THREE.FogExp2`):**
  - Required in every exterior/underwater/large interior scene to push foreground characters away from the background.
  - Indoor/Clinical: `density: 0.04`
  - Twilight/Desert: `density: 0.015 – 0.025`
  - Underwater/Night Ocean: `density: 0.035 – 0.06`
- **Emissive & Bloom Accents:**
  - `UnrealBloomPass` (subtle): `threshold: 0.85`, `strength: 0.35`, `radius: 0.4`.
  - Apply `emissiveIntensity: 1.8 – 3.5` to headlights, sonar rings, sun discs, golden arrows, phone screens, and flashlight cones (additive `MeshBasicMaterial` cone with `opacity: 0.14–0.22`, `depthWrite: false`).

### 1.3 Materials & Color Palettes (Exact Hex Ranges)
Use `THREE.MeshStandardMaterial` with `roughness: 0.65–0.92`, `metalness: 0.05–0.20` (matte stylized clay/vinyl look). Reserve `roughness: 0.25–0.45` and `metalness: 0.4–0.7` only for water, glass, and metallic ship/train hulls.

| Mood / Biome | Sky / Fog Top | Horizon / Mid | Ground / Water | Primary Accent | Key Light Hex | Rim / Practical Hex |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Indoor Clinical / Tragedy** | `#3A434A` | `#5C676E` | `#474E52` (sheets `#E2E6E8`) | `#1E2624` (chalkboard) | `#D6E2E8` | `#FFD6A5` (phone/flash) |
| **Sunset / Twilight Rail & Harbor** | `#2D1B3D` | `#6D435A` → `#D96B27` | `#2B1F1E` (ocean `#1F1820`) | `#FFE4A1` (sun disc) | `#FF9E5E` | `#8E5FA8` (cool sky rim) |
| **Deep Underwater / Wreck** | `#061B26` | `#1A404D` | `#0C242E` | `#D95B26` (life jacket) | `#7CC6D6` | `#AEE8F0` (torch cone) |
| **Night Naval / Sonar Tension** | `#040B1A` | `#0B1A36` | `#0A1633` | `#FF3B30` (alert/lever) | `#A8C0FF` | `#2EE59D` (sonar) / `#E63946` (bridge alert) |
| **Mythological Desert / Epic** | `#5B4B3A` | `#B58F4B` | `#9E7835` → `#C49A45` | `#FFD166` (divine arrows) | `#FFE29A` | `#3B7EB8` (divine blue) / `#B82925` (crimson) |

---

## 2. 2D Stickman Character System

> **Implementation Strategy:** Whether rendering pure **2D canvas-drawn stickmen on billboarded `THREE.PlaneGeometry`** OR **ultra-minimalist capsule limbs + flat 2D facial decal**, obey these exact proportions and readability rules.

### 2.1 Proportions & 3D Billboard Setup
- **Head-to-Body Ratio:** `1 : 3.2` total height (slightly stylized/chibi-dramatic so faces read clearly in medium/wide 9:16 shots).
  - Total character height: `1.75m` (head radius `~0.26m` / diameter `~0.52m`).
  - Limbs: crisp rounded strokes (`strokeWidth: 14px–20px` on a `512×1024` offscreen `HTMLCanvasElement` texture).
  - Outline Color: `#111317` (near-black, never harsh `#000000` on dark scenes; add a `2px` faint rim glow `#FFFFFF` at `0.18` opacity when standing against dark backgrounds).
- **Billboard Setup in Three.js:**
  - Mount each 2D character on a `THREE.PlaneGeometry(1.1, 2.0)` with origin pivoted at the **feet (`y = 0`)**.
  - Set `mesh.material = new THREE.MeshBasicMaterial({ map: canvasTex, transparent: true, alphaTest: 0.5, side: THREE.DoubleSide })`.
  - **Y-Axis Cylindrical Billboarding only:** Update `mesh.rotation.y = Math.atan2(camera.position.x - mesh.position.x, camera.position.z - mesh.position.z)` every frame. Never use full spherical billboarding (causes characters to tilt awkwardly on high/low angle shots).
  - Grounding Shadow: Always place a soft radial-gradient blob shadow plane (`THREE.CircleGeometry(0.42, 16)`) at `y = 0.01`, `opacity: 0.42`, color `#000000`, so characters never appear floating.

### 2.2 Facial Expressions (Dynamic Canvas Redraw on Dialogue Beats)
Keep faces minimal, flat, and instantly legible:
- **Eyes:** Large rounded ovals with solid black pupils. Allow pupil offset `(±dx, ±dy)` to track the speaker or target prop. Add a tiny `#FFFFFF` specular dot for life.
- **Eyebrows:** Single thick slanted bars (`strokeWidth: 8px–10px`) — the #1 carrier of emotion:
  - *Neutral/Listen:* Flat horizontal
  - *Shock/Fear:* Raised high, slight outward curve, eyes shrunk `20%`
  - *Grief/Sadness:* Inner corners tilted UP (`/ \`), mouth inverted arc
  - *Determination/Anger:* Inner corners tilted DOWN (`\ /`), tight flat mouth
  - *Calm/Smug/Divine:* Half-closed eyelids (horizontal top cut), subtle curved smirk
- **Mouths:** Swap cleanly between 5 shapes synced to voiceover amplitude/beats: `closed_neutral`, `open_talk_small`, `open_shout_oval`, `wavy_nervous`, `smirk`.
- **Emotion Icons (2D pop-in sprites):**
  - *Sweat/Tear drop:* `#A8E1FF` teardrop under eye or beside temple during panic/grief.
  - *Exclamation / Alert:* `#FF3B30` sharp icon above head (`0.35s` bounce scale).
  - *Radio/Phone waves:* Concentric `#FFFFFF` arcs pulsing beside ear.

### 2.3 Animation & Movement Rules
- **Idle Breathing / Bob:** Continuous subtle vertical scale/bob: `sin(t * 2.8) * 0.018` on torso/head so no shot ever looks frozen.
- **Walk / Run Cycle:** Smooth sinusoidal leg/arm swing (`walk: 6 rad/s`, `run: 11 rad/s`) + vertical hip bounce `|sin(phase)| * 0.06`.
- **Gesture Beats:** On key nouns/verbs in the script, snap arms into a silhouette-breaking pose (hand to ear for phone call, pointing arm, raised fists, reaching down) using **cubic ease-out (`0.18s`)**.
- **Squash & Stretch:** On sudden stops, jumps, or emotional pops: `scaleX = 1.08, scaleY = 0.92` → rebound to `1.0` over `0.22s`.
- **Head Turns / Facing:** Flip horizontal texture UV (`scale.x = -1`) or shift facial features `±12%` laterally when a character turns left/right toward another character.

---

## 3. Camera Language & Shot Direction

### 3.1 9:16 Vertical Framing & Safe Zones (`1080×1920`)
- **Top Dead Zone (`0% – 14%`):** Keep free of critical faces/props (YouTube/Reels header UI).
- **Caption Band (`20% – 36%` from top):** Primary floating subtitle zone on wide/establishing shots; keep sky/wall clean here.
- **Hero Subject Zone (`36% – 72%` from top):** Character heads, eyes, and focal action always sit cleanly in this middle window.
- **Bottom Dead Zone (`78% – 100%`):** Reserved for platform UI and optional lower-third callout cards (`x: 6%`, `y: 80%–88%`).
- **FOV:** Use `42° – 50°` for intimate/medium character shots (avoids fisheye distortion); `55° – 62°` for wide establishing disaster/ocean/battlefield shots.

### 3.2 Shot Types & Average Duration
| Shot Type | Framing / Composition | Avg. Duration | Use Case |
| :--- | :--- | :--- | :--- |
| **Wide Establishing** | Full environment + tiny character(s) for scale; strong leading lines (train tracks, corridor, ocean wake). | `2.0 – 3.0s` | Hook opener, new location, army/wreck scale reveal. |
| **Medium Narrative** | Waist-up or full-body centered character holding hero prop (torch, lever, phone). | `1.8 – 2.6s` | Action beats, walking/searching, exposition. |
| **Close-Up Reaction** | Head & shoulders filling `55–70%` of width; shallow-looking fog behind. | `1.2 – 2.0s` | Shock, grief, whisper, decision climax. |
| **Split-Screen (50/50 Horizontal)** | Top frame character A, bottom frame character B separated by a `6px` solid `#111317` divider. | `2.5 – 4.0s` | Phone calls, opposing perspectives, simultaneous tension. |
| **Graphic Stat / Callout Shot** | Orthographic or high-angle 3D crowd/array + giant centered bold white numeral (`e.g., 93`). | `1.8 – 2.5s` | Shocking statistic, casualty count, countdown. |

### 3.3 Camera Moves, Transitions & Screen Shake
- **Always Moving:** Even static dialogue shots apply a slow **push-in dolly** (`z -= 0.08 m/s` or `fov -= 0.4°/s`) or gentle lateral drift (`x += sin(t * 0.5) * 0.05`).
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
