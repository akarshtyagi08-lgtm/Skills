# STYLE.md — Stylized 3D Traffic & Physics Simulation Shorts (Antigravity Production Spec)

> **Target Stack:** Three.js (WebGL2) + HTML/CSS/Canvas Overlay + Edge-TTS + Playwright (headless Chromium frame capture) + FFmpeg (assembly & loudness normalization)  
> **Reference Corpus:** `video_1.mp4` (67.73s — Dynamic Toll Economics), `video_2.mp4` (46.40s — Brake Failure Survival), `video_3.mp4` (64.80s — Green Wave Traffic Math)  
> **Format:** Vertical `9:16` (`1080x1920`, `30 fps`, H.264 `yuv420p`)

---

## 1. Script & Narrative Structure

### Timing & Pacing Metrics
| Metric | Reference 1 (`video_1`) | Reference 2 (`video_2`) | Reference 3 (`video_3`) | Target Range |
| :--- | :--- | :--- | :--- | :--- |
| **Total Duration** | `67.73s` | `46.40s` | `64.80s` | `45s – 68s` |
| **Total Word Count** | `~190 words` | `~135 words` | `~185 words` | `130 – 200 words` |
| **Speech Rate** | `~2.80 wps` | `~2.91 wps` | `~2.85 wps` | **`2.7 – 3.0 wps` (162–180 WPM)** |
| **Hook Window** | `0.0s – 4.5s` | `0.0s – 4.0s` | `0.0s – 4.8s` | **`3.0s – 5.0s`** |
| **Avg. Visual Beat** | `4.5s` | `3.8s` | `4.2s` | **`3.5s – 5.0s`** |

### Exact 5-Beat Story Formula
1. **Beat 1 — Paradox / Immediate Crisis Hook (`0.0s – 4.5s`)**
   - **Spoken:** Drop directly into a concrete contradiction or split-second dilemma using **second-person ("you")** or hard numbers. Zero intro fluff.
     - *Example Pattern A (Paradox):* "This highway is free, but some mornings, people have paid more than $40 to drive it."
     - *Example Pattern B (Crisis):* "You have no brakes. Left, you hit a family. Straight, you hit a gas truck, right, it's a construction zone."
     - *Example Pattern C (Math Puzzle):* "If you're doing 43 and this guy's doing 27, how does he keep passing you?"
   - **Visual:** Hero car already in motion behind-the-bumper (`chase` cam) with **glowing asphalt lane ribbons** and immediate hazard/signage framing in the upper third.
2. **Beat 2 — Rule Setup / Escalation (`4.5s – 20.0s`)**
   - Present the system constraint or escalating chain reaction ("So the state says...", "So you jump... You clear the gap, but...", "You beat him to another red light...").
   - Introduce **1 primary twist** around `15s – 22s` (e.g., cameras installed at night, beam drops on interstate, blue car cruises past effortlessly).
3. **Beat 3 — Mechanism / Data Reveal (`20.0s – 40.0s`)**
   - **Visual Shift:** Cut to a **high-angle or pure top-down orthographic view** (`90°` pitch) to expose the hidden system (2.5-hour vs. 4-hour window, 144 m block spacing, 12 s offset, glowing green timing strip).
   - Overlay crisp **numeric callouts** (`144 m`, `12 s`, `2.5 HOURS`, `$39.50 → $47.25`).
4. **Beat 4 — Climax / Proof (`40.0s – 58.0s`)**
   - Return to low chase or side-tracking cam to prove the rule in real time (final crosswalk pass, sparks lighting fuel → exit → downshift to stop).
5. **Beat 5 — Punchline & Seamless Loop Ending (`Last 3s – 5s`)**
   - **Two Valid Endings:**
     - *Mid-Sentence Loop (Preferred for Shorts retention):* Stop on an open conjunction/setup that completes into `0.0s` (e.g., `"And if you just wait until 9:30,"` → loops to opening `"FREE"` frame; `"So, left, straight,"` → loops to `"You have no brakes."`).
     - *Irony Punchline:* One crisp closing aphorism (`"And all that horsepower got you was a better spot to wait."`).

---

## 2. Characters & Animation Rig

### Technical Asset Style
- **Architecture:** Low-to-mid-poly **3D vehicles & props** rendered in Three.js (`MeshPhysicalMaterial` / `MeshStandardMaterial`) with crisp panel-line bevels, tinted glossy glass, and subtle emissive taillights/headlights. **No 2D cutout sprites** except floating world-space typography/UI badges.
- **License Plate Easter Egg / Identifier:** Consistent rear plate frame texture (reference videos use `xWWHx` white plate; replace with `@LossRun` or custom episode ID for branding).

### Proportions & Visual Signatures
- **Hero Vehicles:**
  - Sleek low-slung proportions (`width: 1.9–2.1m`, `length: 4.3–4.6m`, `height: 1.2–1.35m`), oversized rear tires, pronounced rear diffuser or convertible soft-top silhouette for instant rear-angle readability.
  - Saturated hero paint (Bright Orange `#EA580C`, Crimson Red `#E11D48`, Cobalt Blue `#2563EB`) contrasting sharply against neutral grey/silver/black NPC traffic.
- **NPC Traffic & Secondary Props:**
  - Boxy sedans, white cargo vans, tanker trucks, yellow cranes with articulated booms, orange-and-white safety barrels, overhead steel truss gantries, red Metro trains, docked marina yachts, Ferris wheel.

### Animation Cadence & Motion Rules
- **Framerate:** Fluid **`30 fps`** continuous WebGL render (`dt = 1/30` fixed timestep for deterministic Playwright capture).
- **Vehicle Motion:**
  - Smooth acceleration/deceleration using `easeInOutCubic` for lane changes and `easeOutQuad` for braking stops.
  - **Suspension Physics:** Subtle chassis pitch on hard braking (`-2.5°` nose dive), roll on lane shifts (`±3.0°`), and wheel rotation matched strictly to linear velocity (`ω = v / r`).
- **Procedural Idle & Secondary Motion:**
  - Traffic light pulsing glow, animated LED dot-matrix gantry transitions, scrolling **asphalt chevron ribbons** (UV offset animation at `1.2–2.0 u/sec`), particle emitters for sparks (`#FDE047` → `#EA580C`), fuel fire trail, and dust plumes on heavy impacts.

---

## 3. Environment, Lighting & Color Palette

### 3D World Materials & Atmosphere
- **Road Surface (Signature Look):** Dark wet-look asphalt with **high specular reflectivity** (`roughness: 0.18–0.32`, `metalness: 0.15`, subtle procedural bump noise) reflecting sky, taillights, overhead gantries, and neon lane overlays.
- **World Density:** Structured urban corridors framed by vertical sidewalls to fill `9:16` edges:
  - *Highway Preset:* Parallel Metro rail track (left), acoustic concrete sound barrier wall (right), mid/high-rise city skyline horizon, lush green trees along shoulders.
  - *Coastal Preset:* Glass high-rise condos + palm trees (left), wooden boardwalk + striped orange/white umbrellas + blue marina with yachts + Ferris wheel (right).
- **Skybox & Weather:** Partly cloudy crisp daylight skybox with large volumetric-style cumulus clouds (`#FFFFFF` / `#D1D5DB`) and subtle blue horizon haze (`THREE.FogExp2`, density `0.0025`). Support a single **dramatic night/dusk transition** (`#0F172A` sky + warm sodium streetlights) strictly for construction/reveal beats.

### Exact Hex Color Palette
| Role | Hex Code | Usage |
| :--- | :--- | :--- |
| **Primary Hero Orange** | `#EA580C` | Hero car paint (Safety Orange), brand accents, active arrows |
| **Primary Danger Red** | `#EF4444` | Danger lane ribbons, red car aura, brake/hazard indicators, LED toll surge (`$47.25`) |
| **Primary Safe/Green** | `#10B981` | Carpool/optimal speed lane ribbons, "green strip" timing wave, `FREE` gantry text |
| **Secondary Blue** | `#2563EB` | Rival/comparison hero car, blue speed ribbon |
| **Caption Active Highlight** | `#FACC15` | Active spoken word in subtitles + floating world-space yellow callouts (`2.5 HOURS`, `JUMP`) |
| **Wet Asphalt Base** | `#1F2937` | Road plane albedo |
| **Lane Marking White** | `#F8FAFC` | Crisp dashed/solid lines & zebra crosswalks |
| **Sky Horizon Blue** | `#93C5FD` | Daylight sky gradient & ambient fill |
| **Night Reveal Sky** | `#0F172A` | Flashback / construction beat sky override |
| **HUD Badge Dark BG** | `#111827` | Semi-transparent pill badges (`144 m`, `12 s`) & LED gantry backing |

### Lighting & Shadows
- **Three-Point Outdoor Setup:** Warm directional sun (`#FFF7ED`, intensity `2.2`) at `35°–45°` elevation creating crisp angled shadows across asphalt; cool sky hemisphere light (`#93C5FD` / `#334155`, intensity `0.9`); subtle rim highlight from specular reflections off the wet road.
- **Grounded Contact Shadows:** `PCFSoftShadowMap` (`2048x2048`) strictly aligned around the hero vehicle and nearby props.

---

## 4. Camera, Framing & Direction

### Output Specifications
- **Aspect Ratio:** `9:16` Vertical
- **Resolution:** `1080 × 1920 px`
- **Frame Rate:** `30 fps` (fixed-step Playwright capture)

### Camera Movement Grammar
1. **Low Chase Cam (Default — 55% of runtime):** Positioned `5.5–7.0m` behind and `2.0–2.6m` above hero bumper, FOV `42°–48°`, slight handheld/road vibration drift (`±0.03m` sin noise).
2. **High-Angle Crane Reveal (20% of runtime):** Smoothly elevates to `18–35m` height pitching down `40°–60°` to display traffic density, lane splits, or approaching intersections.
3. **Pure Top-Down Orthographic/Map View (15% of runtime):** Pitch `-88°` to `-90°` looking straight down. Used exclusively for **data/math/time-window explanations** (`144 m`, `12 s`, `2.5 HOURS`, green-strip visualization).
4. **Dramatic Side/3-Quarter Tracking (10% of runtime):** Low angle tracking beside the hero car to showcase sparks, fire trails, overtaking moments, or wheel physics.
- **Cut Cadence:** Hard cut or fast eased push-in every **`3.5s – 5.0s`** synced precisely to narration clause boundaries.

### Back-to-Front Layering Stack
1. **Layer 0 (Skybox & Horizon):** Procedural sky dome + cumulus cloud billboards + distant city silhouette + `FogExp2`.
2. **Layer 1 (Static 3D World):** Roadway geometry, crosswalks, guardrails, sound walls, trees, buildings, marina/rails.
3. **Layer 2 (Projected Asphalt Overlays):** Emissive semi-transparent ribbon meshes (`y = roadY + 0.03m`, `depthWrite: false`, `AdditiveBlending` or `NormalBlending` at `0.45–0.65` opacity) with animated UV chevrons (`red`, `green`, `blue`, `amber`).
4. **Layer 3 (Dynamic 3D Entities):** Hero vehicle(s), NPC cars, trains, cranes, falling beams, orange cones.
5. **Layer 4 (VFX Particles):** Additive spark streaks, volumetric smoke/dust sprites, fuel fire ribbon.
6. **Layer 5 (World-Space / Screen-Projected UI):** Crisp dark pill badges (`144 m`, `12 s`) and bold yellow floating callout labels (`JUMP`, `SHOULDER`, `2.5 HOURS`) anchored to 3D world coordinates via `vector.project(camera)`.
7. **Layer 6 (Screen-Space Captions & Brand Watermark):** HTML/CSS overlay rendered crisp above WebGL canvas.

---

## 5. Voiceover, Audio & Captions

### Voiceover (Edge-TTS Specification)
- **Persona:** Calm, authoritative, slightly wry American male explainer voice (fast-paced, matter-of-fact, zero hype-screaming).
- **Recommended Edge-TTS Voices:** `en-US-ChristopherNeural` or `en-US-GuyNeural` (test `rate="+10%"` to `"+15%"` to hit `~2.85 wps`).
- **Pause Timing:** Tight micro-pauses (`0.12s – 0.25s`) between sentences; **zero dead air** at `0.0s`.

### Sound Design & Mix
- **Music Bed:** Subtle rhythmic minimalist synth pulse or light driving tension bed mixed low (`-24 dBFS` to `-20 dBFS` under voice).
- **Foley / SFX Hits (Keyframe-Synced):**
  - Low engine purr / highway road hum ambient bed.
  - Whoosh / UI blip on camera cut or top-down reveal.
  - Digital tick/chime when LED toll price or data badge updates.
  - Tire screech, metallic scrape, heavy beam thud, and spark crackle during action beats.
- **Loudness Target:** Normalize master audio via FFmpeg `loudnorm` to **`-14 LUFS`** integrated, **`-1.0 dBTP`** true peak.

### Subtitle / Caption System (HTML/CSS Overlay)
- **Font:** Extra-bold condensed sans-serif (`Montserrat ExtraBold`, `Inter Black`, or `Impact`), `font-weight: 900`, `text-transform: uppercase`.
- **Size & Position:** `68px – 76px` at `1080x1920`, centered horizontally, anchored at **`bottom: 22%–26%` (`y ≈ 74%`)** inside TikTok/Shorts safe zone.
- **Chunking:** **`2 – 4 words` per pop**, zero fade-in (instant snappy swap synced to word-level timestamps).
- **Styling:**
  - Inactive words: Pure White `#FFFFFF`
  - **Active spoken word:** Bright Yellow **`#FACC15`** (or Safety Orange `#EA580C` for LossRun branded variants)
  - Outline / Shadow: `6px` solid black stroke (`-webkit-text-stroke: 6px #000000; paint-order: stroke fill;`) + crisp drop shadow (`0 6px 14px rgba(0,0,0,0.85)`).

---

## 6. Channel Fingerprints & Branding

### Instant Visual Recognition (< 1 Second)
- **Glossy Wet-Asphalt Reflections** even in bright daylight.
- **Diegetic Glowing Lane Ribbons** with animated chevrons turning the street itself into a live diagram.
- **Oversized Overhead LED Gantry / Street Sign** anchoring the visual paradox immediately in the top third.
- **High-Contrast Top-Down Math/Rule Reveal** snapping from low chase cam to clean overhead diagram with dark pill badges.

### Custom Branding Slot-In (**LossRun**)
- **Primary Brand Accent:** Swap default highlight/orange hero accents to **Safety Orange `#EA580C`** (hero car paint, active word highlight, or arrow chevrons).
- **Character / Driver / Asset Slot:** Where driver figures, crew silhouettes, or roadside billboards appear, dress characters in a **matte charcoal tee (`#1F2937`) with Safety Orange `#EA580C` arrow logo**.
- **Diegetic Brand Watermark (Subtle & Native):** Place **`@LossRun`** cleanly on:
  - The hero vehicle's rear license plate (replacing `xWWHx`), AND/OR
  - A subtle top-corner badge (`opacity: 0.75`, crisp white/orange) or highway billboard.
- **Clean Output Rule:** Strictly remove all unrelated source watermarks or `xWWHx` plates.

---

## 7. Reusable Production Template + Contact Sheet

### YAML Episode Blueprint (`episode.yaml`)
```yaml
episode:
  id: "lossrun_ep001"
  title: "Why Speeding Doesn't Beat the Light"
  aspect_ratio: "9:16"
  resolution: [1080, 1920]
  fps: 30
  duration_target_sec: 60.0
  branding:
    handle: "@LossRun"
    plate_text: "LOSSRUN"
    primary_accent: "#EA580C"
    charcoal_tee: "#1F2937"
    caption_active_hex: "#FACC15" # or "#EA580C"

audio:
  tts_engine: "edge-tts"
  voice: "en-US-ChristopherNeural"
  rate: "+12%"
  target_wps: 2.85
  loudness_lufs: -14.0
  music_bed: "minimal_pulse_low.wav"
  music_db: -22

environment:
  preset: "highway_corridor" # options: highway_corridor | coastal_avenue | urban_exit
  weather: "daylight_wet_asphalt"
  road_roughness: 0.24
  fog_color: "#93C5FD"
  fog_density: 0.0025

hero_actors:
  - id: "hero_car"
    model: "convertible_coupe"
    color: "#EA580C"
    plate: "LOSSRUN"
    lane_ribbon_color: "#10B981"
  - id: "rival_car"
    model: "sedan_sport"
    color: "#2563EB"
    lane_ribbon_color: "#2563EB"

beats:
  - id: "hook"
    time_range: [0.0, 4.5]
    narration: "This highway is free, but some mornings, people pay $40 to drive it."
    camera: { mode: "low_chase", fov: 46, distance: 6.2, height: 2.3 }
    overlay: { gantry_text: "$40.00", ribbon: "green_chevron" }
    sfx: "whoosh_in"
  - id: "setup"
    time_range: [4.5, 18.0]
    narration: "..."
    camera: { mode: "crane_reveal", fov: 45, height: 22.0, pitch: -48 }
    overlay: { floating_labels: [{ text: "CARPOOLS ONLY", color: "#FACC15" }] }
    sfx: "ui_tick"
  - id: "reveal_topdown"
    time_range: [18.0, 35.0]
    narration: "..."
    camera: { mode: "top_down", fov: 38, height: 55.0, pitch: -89 }
    overlay: { badges: ["144 m", "12 s"], ribbon: "green_strip_wave" }
    sfx: "data_chime"
  - id: "climax_loop"
    time_range: [35.0, 60.0]
    narration: "...And if you just wait until 9:30,"
    camera: { mode: "low_chase", fov: 46, distance: 6.0, height: 2.2 }
    overlay: { gantry_text: "FREE", ribbon: "green_chevron" }
    loop_seamless_to_beat: "hook"
```

### Key Frame QA Contact Sheet (Reference Benchmark)
| Timestamp / Beat | Shot & Camera | Lighting & Environment | Character & Action | Transition Out |
| :--- | :--- | :--- | :--- | :--- |
| **`00:00` — Hook** | Low chase cam behind hero bumper (`fov: 46°`, `9:16` centered) | Daylight wet asphalt reflections, cumulus clouds, city skyline horizon, LED gantry overhead (`$40.00` / `PIER 4`) | Orange/Red/Blue hero vehicle already rolling; glowing lane ribbon + animated chevrons | Hard cut to wide crane angle at clause end |
| **`00:05–00:10` — Setup** | Elevated crane reveal (`18–25m` height, `-45°` pitch) | Same crisp daylight; Metro rail/buildings frame left, sound wall/barrels frame right | Dense traffic jam vs. clear express lane; floating yellow label (`CONSTRUCTION` / `CARPOOLS ONLY`) | Dramatic lighting shift or hard cut to obstacle |
| **`00:15` — Twist / Event** | Elevated 3/4 view or tight chase cam | Night override (`#0F172A` sky + sodium lamps) for construction, OR bright daylight impact plume | Yellow crane installing cameras / red steel beam dropping with dust burst / blue car cruising past | Snap back to daylight chase cam |
| **`00:25–00:35` — Data Reveal** | Pure **top-down (`-89°`)** orthographic-style map view | High-contrast daylight over clean corridor; muted ambient edges | Glowing green strip/wave moving up lane; crisp dark pill badges (`144 m`, `12 s`, `2.5 HOURS`) | Fast zoom/cut back down to street level |
| **`00:40–00:55` — Climax Proof** | Low 3/4 side tracking or close rear chase cam | Reflective wet highway / sunlit downtown downhill exit | Sparks lighting fuel trail, wheel lock/brake dive, or rival effortlessly clearing crosswalk | Match-cut into final wide/chase beat |
| **`Last 3s` — Loop / Punchline** | Identical framing to `00:00` low chase cam | Identical daylight wet asphalt & gantry alignment (`FREE`) | Hero car entering clear lane; narration cuts cleanly mid-clause or lands punchline | Seamless frame loop back to `00:00` |
glitch click.
  * *Transitions:* Airy low-passed whooshes synced strictly to whip-pans.
  * *Callouts / Reveals:* Subtle mechanical ticks, metallic pings, or dry wooden knocks on key visual pops.
  * *Twist Silence Drop:* Drop music bed for `0.6–1.0s` right before the final punchline, then land on a crisp low-end thud.

### Subtitles / Captions
* **Position:** Lower-middle third (`~26–30%` above bottom edge, safely above Shorts UI buttons).
* **Typography:** Heavy geometric sans-serif (**Montserrat ExtraBold / Inter Black / Poppins ExtraBold**).
* **Styling:** `2–4` words visible at a time. Inactive words in crisp off-white (`#F8FAFC`) with thick dark matte stroke/drop shadow (`#0F172A`); **active spoken word highlighted strictly in Safety Orange (`#EA580C` / `#FF5500`)**.

---

## 7. Reusable Antigravity Template & Contact Sheet

### A. Episode Blueprint (`YAML`)
```yaml
episode_title: "[Short Curiosity Title — 5 to 8 words]"
core_paradox: "[One-sentence everyday misconception flipped]"
setting_lowpoly: "[Grounded foggy low-poly location + 1 central broken/odd prop]"
orange_focal_prop: "[The single object/glow/callout carrying #EA580C]"
duration_target: "32s-42s"
beats:
  first_5s_hook: "[Frame 0 depth shot + 1 punchy contrarian line + reaction cut at ~3s]"
  setup_5_14s: "[Concrete scenario showing the common wrong assumption]"
  mechanism_14_27s: "[Physical analogy or clean slate/orange diegetic diagram]"
  twist_27_36s: "[Music drop + sharp human/system truth]"
  callback_36_42s: "[Return to opening prop with truth revealed; clean cut]"
```

### B. Key Frame QA Contact Sheet
| Time / Beat | Shot & Camera | Lighting & Fog | Character & Brand Check | Transition Out |
|---|---|---|---|---|
| 0:00 – Frame 0 | Tight over-the-shoulder, subtle push-in | Overcast slate fog, orange focal pop | Protagonist foreground (@LossRun black tee visible) | Eased reaction cut (~3.0s) |
| 0:03 – Reaction | Medium close-up, gentle drift | Cool directional light, soft shadow | Eyebrow bars tilt; blink + breathing idle active | Foreground wipe / whip pan |
| 0:10 – Setup | Medium two-shot / wide road | Deep horizon mountain haze | Secondary char in muted outfit; hero in @LossRun tee | Smooth lateral track |
| 0:20 – Mechanism | Macro / angle reveal | High contrast matte #1E293B + #EA580C | Crisp minimal diegetic visual (zero clutter) | Eased pull-back |
| 0:32 – Twist | Tight close-up, slow push | Music drop 0.8s; orange rim highlight | Subtle knowing brow settle; orange active subtitle | Match cut / clean resolve |
| 0:38 – Close | Opening location re-framed | Calm atmospheric fog, warm amber blink | @LossRun chest logo clean, zero distortion | Hard clean cut |
