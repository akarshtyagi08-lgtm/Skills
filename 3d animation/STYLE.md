# Antigravity 1:1 Style Guide & Production Template
**Reference Set:** 4 Videos (Painter/Speed Bump, Sheriff/Bushville, Castle Engineer/Siege, Farmer/Cow Magnet)  
**Format:** Vertical 9:16 (1080×1920), 60-second Explainer-Parable  
**Visual Archetype:** 2.5D Hybrid ("Flat 2D Billboards in a Toon-Shaded 3D World")

---

## 1. Script & Topic Architecture

### Topic Formula
- **Core Premise:** An absurd, counterintuitive action that appears foolish or unethical at first glance, backed by a real scientific, psychological, or historical principle.
  - *Video 1:* Painting a fake 3D wall on the road → Habituation / alarm fatigue (psychology).
  - *Video 2:* Hiding a speed limit sign behind a bush → Unincorporated town speed-trap loophole (law/civics).
  - *Video 3:* Defending a castle with dirt instead of stone → Kinetic energy absorption vs. brittle fracture (physics/history).
  - *Video 4:* Feeding cows magnets → Hardware disease / cow magnets (veterinary science).

### 5-Act Pacing & Beat Sheet (~58–60 Seconds Total)
| Act | Timestamp | Narrative Function | Example (Video 4 - Cow Magnet) |
| :--- | :--- | :--- | :--- |
| **1. Cold Open Hook** | `0:00–0:04` | Immediate visual absurdity + stakes statement. No intro fluff. | "He fed his cow a magnet, yet it saved her life." |
| **2. Conflict & Doubters** | `0:05–0:15` | An authority figure or rival mocks the protagonist and makes a bet/threat. | Neighbor laughs over the fence and bets his tractor. |
| **3. Escalation Montage** | `0:16–0:35` | Time-skip counters (`DAY 1/3/10/20`, `WEEK 1/2/3`, `LEVEL 1–4`) showing worsening outcomes. | Neighbor's cows collapse; vet arrives; metal detector screams. |
| **4. The Science Reveal** | `0:36–0:51` | Visual chalkboard/blueprint analogy explaining *why* the trick works. | X-ray blueprint showing nails stabbing the heart vs. magnet trapping them. |
| **5. Ironic Payoff** | `0:52–0:60` | Total reversal of fortune; doubter gets punished or forced to copy the protagonist. | Neighbor hands over tractor keys and feeds his cow a magnet. |

---

## 2. Characters (Design, Rigging & Animation)

### Dimensionality Classification
- **Type:** **Flat 2D vector billboards** placed inside a 3D environment (`Y-axis billboarded` to face the camera). They cast real-time 3D directional shadows onto the ground plane to anchor them in space.
- **Linework:** Thick, uniform **black ink outlines** (`3px–5px` equivalent at 1080p) around all heads, torsos, props, and limbs.

### Proportions & Anatomy
- **Head:** Large circular/oval white sphere (`~45%` of total character height). Zero skin tones—pure `#FFFFFF` with slight lower-edge shading gradient.
- **Torso:** Compact rounded pill/bean shape wearing simplified iconic uniforms (overalls, sheriff vest, Roman tunic, lab coat, apron).
- **Limbs:** Single-stroke black stick-figure arms and legs (`#1A1A1A`) with small round white/black dot hands and minimal flat shoes.
- **Props:** Flat 2D props attached to hand nulls (paint roller, clipboard, ticket stack, horseshoe magnet, shovel, metal detector).

### Facial Expressions & Animation
- **Swap-Sheet Expressions:** Stepped frame swaps (no smooth morphs) between high-contrast states:
  - *Smug / Confident:* Half-closed eyelids, raised brow, smirk.
  - *Shock / Panic:* Giant concentric white eyes, pinpoint pupils, wide open mouth, sweat drops (`#87CEEB`).
  - *Defeat / Cringe:* Gritted rectangle teeth, furrowed brows, X-eyes, or spinning spiral eyes with orbiting yellow smiley stars.
- **Motion Style:** Low-FPS stepped feel (`8–12 fps` pose-to-pose inside a `30/60 fps` 3D camera render) using squash-and-stretch bounces (`scale Y: 1.15 → 0.9 → 1.0`), slide-ins, and stiff-body knockdowns.

---

## 3. Environment & Visuals

### Layering & Modeling Pipeline
1. **Background Sky:** Bright daytime blue sky gradient with puffy low-poly toon clouds and subtle distance haze.
2. **Midground / Architecture:** Clean low-poly 3D models (brick schoolhouse, suburban houses, water tower, medieval stone castle, red barn) with crisp **cel-shaded / inverted-hull black outlines** on edges.
3. **Foreground / Hero Props:** Slightly higher-detail 3D vehicles (yellow sports car, blue hatchback, smart car, police cruisers, orange truck, wind-up tractor) and foliage (clustered sphere trees, potted bush, sharp low-poly grass blades).
4. **2D Graphic Overlays:** World-space diegetic signboards (`DAY 1`, `LEVEL 1`, `BUSHVILLE POPULATION 60`, `SICK COWS: 1`, `COSTUME $9.99`) and chalkboards (`STONE vs. PILLOW`, cow X-ray blueprint).

### Lighting & Color Palette
- **Lighting Rig:** Single harsh high-noon **directional sunlight** (creating crisp, dark blue-purple tinted drop shadows on the asphalt/grass) + bright ambient sky fill.
- **Saturation Strategy:** High-saturation primary colors against neutral grounds (`Asphalt Grey #6D6E71`, `Sidewalk Tan #E0C5A1`, `Dirt Brown #6E4F33`).
  - *Hero Accents:* Sports Car Yellow (`#FFD400`), Magnet Red (`#E62E2E`), Warning Cone Orange (`#FF6B00`), Uniform Blue (`#2E5BFF`), Grass Green (`#59B82C`).

---

## 4. Camera & Direction

### Shot Composition
- **Framing:** Vertical `9:16` centered action corridor. Characters occupy the middle third (`Y: 35%–70%`); upper third holds diegetic signs/sky; lower third (`Y: 68%–75%`) is reserved strictly for captions.
- **Standard Shot Types:**
  - *Low-Angle Tracking:* Road-level shots tracking cars zooming toward the lens.
  - *Medium Two-Shot:* Protagonist vs. doubter separated by a fence, barrier, or car window.
  - *Overhead / High-Angle Reveal:* Establishing the highway traffic jam, castle moat sewage, or deep excavation pit.
  - *Macro Object Cut:* Extreme close-up of the magnet entering the cow's mouth, cannon muzzle, or car tire screeching.

### Movement & Transitions
- **Camera Motion:** Smooth 3D dolly-ins, rapid whip-pans between opposing sides of a conflict, and subtle micro-shake on impacts (crashes, cannon blasts, gavel slams).
- **Transitions:** Hard cuts synced to voiceover nouns; occasional 2D white radial flash for "explainer board" cutaways (e.g., Eye → Brake → Brain diagram in Video 1).

---

## 5. Talking Style, Sound & Captions

### Voiceover & Delivery
- **Tone:** Brisk, witty, conversational storyteller with dry comedic timing (~170–190 WPM). Uses short punchy sentences and rhetorical questions ("What sign?", "Exactly.").
- **Voice Processing:** Crisp, compressed broadcast-style narration sitting well above the mix (`-1 dB` to `-3 dB` true peak).

### Sound Effects (SFX) & Music
- **Music Bed:** Light, bouncy, pizzicato/plucked comedy-explainer loop at low volume (`-18 dB` to `-22 dB`), ducked during punchlines.
- **Mandatory Cartoon/Foley SFX:**
  - *Impacts:* Tire screech, car horn double-honk, metallic *CLANK*, wooden gavel *THUD*, cannon boom.
  - *UI/Comedy:* Paper/ticket flutter, pop-in *BLOOP* for signs, alarm siren blip, escalating beep for metal detector, spring *BOING*, cricket/snore buzz.

### Caption Styling (1:1 Spec)
- **Placement:** Centered horizontally, lower third (`~70%` from top of frame).
- **Format:** **1–2 words max per pop-in** (rapid kinetic sync to exact spoken syllable).
- **Typography:** Heavy sans-serif rounded/geometric font (e.g., *Montserrat Black*, *Poppins ExtraBold*, or *The Bold Font*).
- **Color Coding:** Pure White (`#FFFFFF`) default words; **Key Emphasis Yellow (`#FFD400`)** on numbers, punchlines, or critical nouns; thick solid **Black Stroke (`6–8px`)** + tight dark drop shadow.

---

## 6. Reusable Production Templates & Contact Sheet

### A. Reusable 60-Second Prompt Template for Antigravity
```text
[TITLE]: {Catchy Paradox Title}
[CORE CONCEPT]: {Real science/history/law concept}
[SETTING]: {3D low-poly toon-shaded world with black ink edge outlines & harsh sunlight}

[ACT 1 - HOOK (0:00–0:04)]
Visual: 2D stick-limb billboard protagonist ({clothing}) performing {absurd action}.
VO: "{Paradoxical statement}, yet it {surprising outcome}."

[ACT 2 - DOUBTER (0:05–0:15)]
Visual: 2D billboard rival ({clothing}) laughing/pointing across {barrier/fence}.
VO: "{Rival mocks protagonist or makes a bet}."

[ACT 3 - ESCALATION MONTAGE (0:16–0:35)]
Visual: Diegetic counter badge ({DAY 1 -> DAY 20 / LEVEL 1 -> LEVEL 4}). Show escalating 3D chaos.
VO: "Day 1... Day 3... By Day 20, {peak problem}."

[ACT 4 - SCIENCE EXPLAINER (0:36–0:51)]
Visual: 2D chalkboard / X-ray / split-screen diagram comparing {BAD METHOD} vs {SMART METHOD}.
VO: "You see, {simple 2-sentence scientific/logical analogy}."

[ACT 5 - PAYOFF (0:52–0:60)]
Visual: Rival defeated (spiral eyes / gritted teeth) forced to adopt protagonist's solution.
VO: "{Final ironic punchline}."
```

### B. Key Frame Contact Sheet Reference
| Video | Timestamp | Key Reference Element to Match |
| :--- | :--- | :--- |
| **V1 (Painter)** | `0:00` | Hero 2D billboard painter kneeling with 3D road shadow & painted illusion block. |
| **V1 (Painter)** | `0:37` | Flat 2D infographic cutaway (`EYE [FAST] → BRAKE!`, `BRAIN [SLOW]`). |
| **V1 (Painter)** | `0:55` | Character knockout state: spiral eyes, tongue out, orbiting yellow smiley stars. |
| **V2 (Sheriff)** | `0:08` | Diegetic counter sign (`BUSHVILLE / POPULATION 60 / TICKETS TODAY: 217`). |
| **V2 (Sheriff)** | `0:39` | Comic ticket avalanche gag onto judge's desk with overlapping red/white ticket sprites. |
| **V3 (Castle)** | `0:48` | World-space comparison chalkboard (`STONE [CRACK!]` vs. `PILLOW [absorb]`). |
| **V4 (Cow)** | `0:46` | Animated blue-screen X-ray board showing cow anatomy + magnet trapping nails. |
| **V4 (Cow)** | `0:58` | Final punchline close-up: gritted rectangle teeth + giant red horseshoe magnet prop. |.
