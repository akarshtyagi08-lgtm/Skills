# STYLE.md — 3D Environment + 2D Stickman Vertical Shorts (`@RicksClips3000` Style)

Target format: **9:16 vertical (`1080x1920`)**, 30 fps (or 60 fps for fast motion), rendered in **Three.js** with composited audio/captions via **FFmpeg / MoviePy**.

---

## 1. 3D Background Aesthetics (Three.js Specs)

### Geometry Style & Complexity
- **Style:** Stylized mid-poly architectural/prop geometry—crisp silhouettes, clean planes, minimal micro-noise. Avoid hyper-realistic sculpts or raw untextured primitives.
- **Edges & Bevels:** Use slight chamfers/bevels (`bevelSize: 0.02–0.06`, `bevelSegments: 2`) on hard-surface props (consoles, car dashboards, consoles, helmets, bunker beams, buttons) so rim highlights catch edges cleanly.
- **Scale & Proportions:**
  - Standard human/stickman height: `~1.75–1.9 units` (1 unit ≈ 1 meter).
  - Indoor rooms (cockpit, mission control, restroom, bunker): `width 4–8`, `depth 5–10`, `ceiling 3.0–4.2` to give vertical 9:16 headroom without feeling cavernous.
  - Outdoor environments (city streets, trench battlefield): modular repeating blocks extending `60–150 units` to horizon with clear landmarks in the background.
  - Cutaways (underground bunker, hollow tree, spaceship toilet plumbing): clean sliced geometry with distinct cross-section strata/thickness (`0.15–0.3 units`).
- **Textures:** Combine flat procedural PBR materials with crisp, readable 2D `CanvasTexture` signage/displays (e.g., countdown timers, street signs, "NO GO" screens, "DAYS SINCE LAST CRASH" boards, vehicle livery).

### Lighting Setup
- **Core Rig (Three.js):**
  - **Key Light (`DirectionalLight`):** `intensity: 2.0–3.2`, cast shadows enabled (`shadow.mapSize: 2048x2048`, `PCFSoftShadowMap`, tight orthographic frustum fitted to the active shot).
  - **Fill / Hemisphere Light (`HemisphereLight`):** `intensity: 0.6–1.1` to keep shadow sides readable and colorful rather than crushed black.
  - **Rim / Accent Lights (`PointLight` / `SpotLight`):** Low-range practicals (streetlamps, hanging tungsten bulbs, console LEDs, muzzle flashes, warning strips) to separate characters and props from dark walls.
- **Color Temperatures (Hex):**
  - **Daylight Exterior:** Key `#FFF5E4` / Sky `#8CC5FF` / Ground Bounce `#6E6A63`
  - **Golden Hour / Battlefield:** Key `#FFC987` / Sky `#6A7B9E` / Ground Bounce `#5C3B28`
  - **Night Exterior:** Key (Moon) `#B7CCF5` / Fill `#1B2642` / Practical Lamps `#FFD07B`
  - **Indoor Cool / Sci-Fi:** Key `#E3EEFF` / Fill `#263459` / Console Accents `#FFB830` & `#FF3B30`
  - **Indoor Warm / Bunker:** Key `#FFD28A` / Fill `#3B2A1E`
- **Fog & Atmosphere:**
  - `THREE.FogExp2(color, density)`
  - Daylight City: `#C8DFF5`, density `0.008–0.015`
  - Battlefield Haze: `#BFA58C` (day) or `#1C253B` (night), density `0.012–0.022`
  - Space: `#040712` background with multi-layer `Points` starfield (no heavy fog).
- **Emissive & Bloom:** Subtle selective glow (`emissiveIntensity: 1.5–3.0`) strictly on practical screens, warning lights, headlights, sparks, and stars. Keep `UnrealBloomPass` restrained (`strength: 0.25–0.45`, `threshold: 0.85`, `radius: 0.35`).

### Materials & Color Palettes
Use `MeshStandardMaterial` with disciplined roughness contrast (e.g., wet mud puddles `roughness: 0.08–0.18` next to dry dirt `roughness: 0.88–0.96`; matte walls `0.75–0.9` vs glossy displays/tiles `0.15–0.3`).

| Setting | Primary Walls / Terrain | Secondary / Accents | Hazard / Focal Highlights |
| :--- | :--- | :--- | :--- |
| **Sci-Fi / Spacecraft** | `#2B3340`, `#1A2342` (navy walls), `#D8DCE3` (bulkhead) | `#111318` / `#F2F4F8` (checker floor), `#8B5A2B` (wood trim) | `#F28C1B` (hazard stripe), `#E8C52E` (trusses), `#FF3B30` (alert), `#FFB830` (LED) |
| **Daylight City** | `#3C3F46` (asphalt), `#C2C5CC` (sidewalk), `#A94B3A` (brick) | `#0E8A7D` (teal building), `#6FA8DC`–`#C8E0F4` (sky) | `#FFD11A` (taxis), `#E63946` (stop signs/red cars), `#2ECC71` (status boards) |
| **Night City** | `#131A2C` (sky), `#232938` (wet asphalt), `#1E222A` (interiors) | `#3B445C` (building facades) | `#FFD27D` (streetlamps), `#5AC8FA` (dashboards/phones), `#FF453A` (tail lights) |
| **WWI Trench / Field** | `#7A4E32`, `#4F3524` (mud), `#C9B38A` (sandbags) | `#8C6239` (planking), `#4E5E7A` (clouds), `#F5C57A` (horizon) | `#FF7A18` (muzzle flash), `#D9A441` (brass shells), `#B8D4E8` (puddle sky reflect) |

---

## 2. 2D Stickman Character System

### Geometry, Proportions & 3D Integration
- **Proportions:**
  - Total height: `1.75–1.9 units`.
  - **Head-to-body ratio:** Slightly chibi/oversized head (`radius ≈ 0.24–0.28`, height `~0.50`) over a rounded-pill capsule torso (`width ≈ 0.34–0.42`, `height ≈ 0.55–0.65`) and stick limbs (`leg length ≈ 0.55–0.65`, `arm length ≈ 0.45–0.55`).
- **Stroke & Colors:**
  - Face/Head fill: Pure white `#FFFFFF` (with subtle lower-edge cel shadow `#DCE2EB` only when strongly backlit).
  - Outline color: Solid dark charcoal/black `#111111`.
  - Stroke width: Consistent screen-weighted thickness (`~0.025–0.035` world units on head/torso; limbs rendered as thick round-capped strokes `~0.045–0.055` world units in `#1A1A1A`).
  - Torso outfits: Flat solid fills per role (e.g., yellow jumpsuit `#F5C72E`, red uniform `#C9322F`, navy `#2A3B5C`, hi-vis vest `#D6F022`, khaki tunic `#B8A35C`, grey coat `#6E7885`) with minimal crisp line details (belt, badge, collar, name tag).
- **3D Plane / Billboard Setup:**
  - Render characters onto high-res dynamic `CanvasTexture` (`512x768` or `1024x1536`, transparent background) applied to a `PlaneGeometry` (`alphaTest: 0.5`, `transparent: true`, `side: THREE.DoubleSide`).
  - **Orientation:** Y-axis cylindrical billboarding (locked upright, rotating only around Y to face the active camera) so characters stay vertical and grounded during low/high-angle shots.
  - **Real Shadows (Mandatory):** Enable `castShadow = true` and assign `customDepthMaterial` using the same `map` and `alphaTest: 0.5` so the 3D directional light casts **crisp stickman silhouettes** onto floors, mud, and walls.
  - Ground feet precisely at `y = 0` relative to the supporting surface (floor/seat/crate).

### Facial Expressions & Dialogue Beats
Keep expressions hyper-readable at mobile size using thick `#111111` vector strokes:
- **Eyes:** Dot eyes (neutral), curved `^ ^` arcs (happy/smug), wide white circles with tiny offset pupils (shock/panic), slanted half-lids (bored/unimpressed), `X` or tight squints (pain/strain).
- **Eyebrows:** Single thick slanted strokes that carry 60% of the emotion (steep V = angry, raised outer = worried, asymmetric = skeptical).
- **Mouths:** Small flat line (deadpan), curved grin (smug/happy), open vertical `O` (gasp/shouting), rounded rectangle with vertical teeth grid (grit/panic/yelling).
- **Comic VFX Overlays:** Single cyan sweat drop `#8EE4FF` with `#111111` outline near temple (nervous/guilty); small white spark/motion puffs on impacts or eye-rolls.
- **Change Timing:** Swap expression texture immediately on dialogue beats, reaction cuts, or punchline words—never drift slowly between expressions.

### Animation & Movement Rules
- **Idle:** Gentle sinusoidal vertical bob (`amplitude: 0.02–0.04`, `freq: 2.2–3.0 Hz`) + subtle torso lean (`±1.5°`).
- **Walk / Run Cycles:** Snappy 2–4 keyframe stepped or tightly eased stick-leg swings (`8–12 fps` feel for legs/arms) paired with slight body bounce so it feels punchy like 2D animation inside 3D.
- **Arm Gestures:** Expressive silhouette poses (hands on hips, pointing, waving arms in panic, holding props directly in 2D plane: clipboard, juice box, axe, paintbrush, binoculars, steering wheel).
- **Squash & Stretch:** Quick 2–4 frame vertical squash (`scaleY: 0.88, scaleX: 1.12`) on landings, jumps, sudden stops, or comedic shock pops.
- **Head Turns / Flipping:** Flip `scaleX` horizontally (`-1` / `+1`) or snap head offset slightly to track the speaker/prop on cuts.

---

## 3. Camera Language & Shot Direction

### 9:16 Vertical Framing & Safe Zones
- **Resolution:** `1080x1920`, default vertical FOV `50°–62°` (use `38°–45°` for dramatic reaction close-ups).
- **Safe Zones:**
  - **Top 12% (`0–230px`):** Avoid critical faces/text (Shorts header/notch area).
  - **Middle 55% (`230–1280px`):** Primary subject zone—keep character eyes near the upper-middle third (`35%–45%` from top).
  - **Lower Caption Zone (`70%–80%`, `1340–1536px`):** Reserved for subtitles.
  - **Bottom 18% (`1575–1920px`) & Right 14% (`930–1080px`):** Keep free of essential storytelling props (YouTube Shorts UI buttons/description).

### Shot Types & Average Duration
- **Average Shot Duration (ASL):** **`1.8–3.2 seconds`**. Fast cuts maintain momentum; hold longer (`3.5–4.5s`) only for continuous reveals or animated cross-sections.
- **Core Shot Library:**
  1. **Wide Establishing (`2.0–3.5s`):** Exterior ship in orbit, overhead city highway, full trench no-man's-land.
  2. **Medium Two/Three-Shot (`2.0–3.0s`):** Characters standing side-by-side interacting with environment prop (toilet, desk, sandbag line).
  3. **Close-Up Reaction (`1.0–2.0s`):** Tight frame on head/upper torso + sweat drop or smug grin on punchlines.
  4. **Over-the-Shoulder / POV (`1.5–2.5s`):** Inside car facing steering wheel spike, looking through binoculars/periscope, watching console alert.
  5. **Cutaway / X-Ray Reveal (`2.5–4.0s`):** Camera glides through dirt/walls to expose underground bunker or plumbing mechanism.

### Transitions, Camera Moves & Screen Shake
- **Primary Transitions:** Instant **hard cuts** aligned to narration phrase starts or SFX hits. Avoid slow cross-dissolves.
- **Eased Pans / Dolly Moves:** Subtle continuous push-in (`+4%–10%` distance closer over shot length) or smooth cubic ease-out whip-pans on reveals (`0.25–0.4s`).
- **Screen-Shake Triggers:** Short damped high-frequency jitter (`duration: 0.15–0.35s`, `amplitude: 0.06–0.18`) triggered strictly on physical impacts: explosions/artillery, gunshots, car crashes, hydraulic vent kicks, hard door slams.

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
