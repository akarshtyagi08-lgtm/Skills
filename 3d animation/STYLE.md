# LossRun — Low-Poly 3D Tactical Storytelling Style Guide (`STYLE.md`)

> **Target Platform:** Vertical `9:16` (`1080×1920`), constant `30 fps` (CFR), **30–45 seconds** total.
> **Visual DNA:** Faceted **low-poly 3D survival/diorama world** (inspired by stylized low-poly post-apocalyptic dialogue scenes—ignoring all HUD, guns, and gameplay) fused with **LossRun's matte charcoal + Safety Orange 70-20-10 brand identity**.
> **Core Rule:** **The first 5 seconds carry the entire Short.** Motion, hook, contrast, and audio impact must lock the viewer in before `0:05.0`.

---

## 0. FIRST 5 SECONDS PRIORITY PROTOCOL (`0:00–0:05`)

Every automated build **must** pass these non-negotiable gates before rendering the rest of the timeline:

1. **Frame 0 Visual Hook (`0:00.0`):**
   * Never open on a static wide establishing shot or fade from black.
   * Start mid-motion on a **tight over-the-shoulder or medium close-up** with strong foreground-to-background depth (e.g., protagonist's low-poly silhouette in the left/center foreground, broken prop or looming object in the foggy midground).
   * Ensure immediate **high-contrast orange focal pop** inside Frame 0 (e.g., protagonist's Safety Orange `#EA580C` chest logo, glowing alert prop, or rising ember/signal) against desaturated slate fog.
2. **Spoken Scroll-Stopper (`0:00.0–0:03.2`):**
   * One punchy, contrarian, everyday-relatable sentence (~9–12 words). No throat-clearing, no intros, no jargon.
   * Deliver with **higher initial energy** (`+7%` to `+10%` pace) and crisp emphasis on the contradiction words.
   * Sync a subtle **sub-bass whoosh + crisp tactile click/glitch chime** on word 1.
3. **First Camera Shift + Reaction Beat (`0:02.2–0:05.0`):**
   * Execute **one smooth, eased camera cut or whip-push** by `0:02.8–0:03.5` (e.g., over-the-shoulder → front-facing reaction close-up with brow furrow / head tilt).
   * Introduce the **central tension prop or visual paradox** on screen before `0:05.0` so viewers immediately grasp *why* they should keep watching.

---

## 1. Script & Narrative Architecture (30–45 Seconds)

Keep scripts tight (~85–120 words, ~2.7 words/second). Aim for **31–42s** for maximum completion and rewatch loops.

1. **The Paradox Hook (`0:00–0:05`):** A relatable tech/psychology/system misconception flipped on its head immediately.
2. **The Setup & Friction (`0:05–0:14`):** Place the protagonist inside a tangible low-poly scenario (a stalled car on a foggy road, a glowing server shack, a dead phone on a bench) facing the "obvious" wrong assumption.
3. **The Mechanism / Reveal (`0:14–0:27`):** Break down what is *actually* happening behind the scenes using concrete visual analogies, simple physical props, or crisp floating 3D diagrams.
4. **The Twist / Human Insight (`0:27–0:36`):** One sharp, quotable LossRun takeaway explaining why humans keep falling for it.
5. **The Callback Close (`0:36–0:42`):** Return to the opening prop/location with the truth exposed. Hard, clean ending (optional seamless audio loop back to `0:00`).

**Pacing Rules:**
* **Zero dead air:** Trim silence gaps strictly to `0.15s–0.35s` dramatic beats.
* **Rhythmic triads:** Use punchy 3-beat cuts (*"Not lag. Not magic. Just physics."*).

---

## 2. Characters (Full Low-Poly Faceted 3D Architecture)

No flat 2D stickmen or billboarded paper sprites. All characters are **true low-poly, flat-shaded 3D meshes** inside the same lighting space.

### Geometry & Proportions
* **Faceted Silhouette:** Stylized angular heads with flat-plane cheeks, blocky square jawlines, wedge noses, and chunked low-poly hair volumes.
* **Flat Shading (`flatShading: true`):** Crisp hard-edged polygon facets catching directional light and cool ambient fog cleanly—no glossy plastic specular shine (`roughness: 0.85–0.95`, `metalness: 0.0–0.05`).
* **Proportions:** Realistic-stylized ~1:5.5 head-to-body ratio (grounded, rugged, slightly heroic—not chibi).
* **Torsos & Clothing:** Low-poly layered jackets, hoodies, backpacks, diagonal leather straps, and simple angular boots.

### Facial Expressions & Features
* **Eyes:** Simple recessed dark matte squares/rectangles or minimal flat pupils—readable at a glance on mobile screens.
* **Brows:** Thick, floating/articulated **low-poly rectangular eyebrow bars** (primary emotional driver: tilted inward for skepticism/focus, raised high for shock, flat for deadpan).
* **Mouths:** Flat horizontal slit, blocky open rectangle/trapezoid for speaking, subtle downward slant for disbelief.
* **Details:** Minimal painted texture decals—subtle scuffs, faint cheekbone dirt, or worn fabric creases (never noisy photorealistic skin).

### Motion & Animation (True Fluid `30 fps`)
* **Constant `30 fps` CFR:** Every shot rendered at locked `30 fps` (`-r 30 -vsync cfr`), zero dropped/duplicated frames.
* **Ease-In / Ease-Out Everything:** No linear robotic snaps. Use **cubic-bezier / smoothstep easing** on all head turns, shoulder shrugs, arm raises, and prop reveals.
* **Living Idle Micro-Motion:** Subtle chest breathing rise/fall, micro head-tilts locked to vocal stress, blinking every `2.5–3.8s`, and slight weight-shifting so no character ever looks frozen.

---

## 3. Environment & Visuals (LossRun × Low-Poly Atmospheric World)

### Core Aesthetic
Grounded **low-poly 3D exterior/interior dioramas** steeped in **moody atmospheric distance fog**. Zero glowing neon blobs, zero purple/blue synthwave shadows, zero floating abstract voids.

### World Building & Props
* **Terrain & Architecture:** Faceted asphalt roads with matte white lane dashes and small grass tufts breaking through cracks; angular low-poly pine/cedar trees; chiseled boulders; blocky flat cloud slabs drifting slowly overhead; rugged everyday props (stalled sedans with popped hoods, rising low-poly steam puffs, wooden crates, utility poles, cables).
* **Atmospheric Depth Fog:** Exponential/linear **distance fog** (`FogExp2` or calibrated linear fog) blending midground props cleanly into hazy horizon mountain silhouettes.
* **Grounded Lighting:** Soft directional sunlight or overcast skylight paired with cool slate ambient fill, crisp soft-edged grounded shadows, and **one localized warm/orange practical light** (car hazard blink, indicator LED, lantern, or screen glow) guiding the viewer's eye.

### Color Palette (LossRun 70-20-10 Rule)
| Share | Role | Hex Codes | Usage |
| :--- | :--- | :--- | :--- |
| **70%** | Matte Slate / Charcoal / Fog | `#0F172A`, `#1E293B`, `#334155`, `#64748B` | Asphalt, shadows, overcast sky haze, distant mountains, secondary outfits, UI backing |
| **20%** | Cool Neutrals / Earth Mutes | `#CBD5E1`, `#475569`, `#4A5D4E`, `#5C4A3D` | Pine foliage, concrete, worn wood, road markings, inactive subtitle text |
| **10%** | **LossRun Safety Orange** | `#EA580C` (primary), `#FF5500` (active highlight) | **Main character chest logo**, active subtitle word, key paradox prop, signal alerts |

---

## 4. LossRun Channel Fingerprints (Brand Consistency)

Every video must carry these **4 unmistakable LossRun signatures** so viewers recognize the channel in under 1 second:

1. **Protagonist Uniform (Main Character ONLY):**
   * Leave every secondary/background character in varied muted low-poly outfits.
   * **Main character ONLY** wears a **matte black/charcoal T-shirt (`#0F172A` / `#141414`)** (optionally under an open dark utility jacket/strap) featuring the **exact orange upward-angled arrow logo** centered cleanly on the chest (no circular black border/box) with crisp bold white **`@LossRun`** text directly underneath.
2. **Signature Orange Highlight Subtitles:**
   * Only the **currently spoken word** snaps to **Safety Orange (`#EA580C` / `#FF5500`)**; all other words stay crisp white (`#F8FAFC`).
3. **Minimalist Diegetic Callouts (No Cluttered HUD):**
   * When explaining tech/math/paradoxes, spawn clean **flat-matte slate (`#1E293B`) + Safety Orange (`#EA580C`)** 3D indicator strips or simple minimalist vector plates directly in the scene (never noisy health bars, ammo counters, or busy video-game UI).
4. **Signature Micro-Stamp / Outro Beat:**
   * Clean hard cut on the final line—zero bloated "Like & Subscribe" screens. Just the quiet world, the orange arrow logo subtly visible in frame, and a crisp low-end audio resolve.

---

## 5. Camera & Direction

* **Aspect Ratio:** Vertical `9:16` (`1080×1920`).
* **Never Static:** Every single shot carries subtle, continuous **handheld drift**, slow **push-in (`1.00 → 1.06`)**, or smooth lateral tracking so the `30 fps` cadence feels tactile and cinematic.
* **Framing Hierarchy:**
  * *Hook (`0:00–0:05`):* Tight over-the-shoulder or medium close-up with clear depth layering (foreground character → foggy midground prop → hazy horizon).
  * *Dialogue / Reaction:* Slightly off-center rule-of-thirds medium close-ups leaving clean negative space in the lower-middle third for subtitles.
  * *Reveal / Paradox:* Macro cutaway or smooth crane pull-back exposing the full system at once.
* **Transitions:** Prefer **crisp 6–10 frame eased whip-pans**, **foreground wipe passes** (passing behind a tree trunk/pole/car hood), or **motivated match cuts** over flat hard cuts.

### Layering Stack (Back to Front)
1. Desaturated hazy gradient sky + drifting low-poly cloud slabs
2. Silhouette mountain ridges heavily softened by atmospheric fog
3. Low-poly midground environment (trees, boulders, road, stalled vehicle, smoke puffs)
4. Secondary low-poly 3D characters + grounded shadows
5. Protagonist low-poly 3D character (`@LossRun` matte black tee + orange arrow)
6. Subtle post-FX: gentle vignette, fine film grain (`2–3%`), light bloom on orange accents only
7. Clean centered subtitles (lower-middle third) — **no unrelated watermarks**

---

## 6. Voiceover, Audio Identity & Captions

### Original LossRun Voiceover (Distinct & Own)
* **Persona:** Calm, grounded, slightly wry **"Field Observer"**—sounds like a sharp friend casually unpacking a hidden glitch in everyday life while standing right next to you. **Not** a theatrical fairytale narrator, **not** a hyper-fast clickbait voice, and **not** a flat robotic TTS read.
* **TTS Engine & Voice Profile:**
  * Primary: **`en-US-AndrewMultilingualNeural`** (warm, natural mid-low register) or **`en-US-BrianMultilingualNeural`** (dry, grounded, slightly crisp).
  * Rate: Dynamic per-sentence (`+6%` to `+10%` on the opening 5s hook; `+3%` to `+6%` on explanation beats; slight slowdown to `+0%` on the twist line).
  * Pauses: Crisp `180–300ms` beats on lists and `350ms` silence right before the main payoff line.
* **Studio Warmth Mastering (FFmpeg):**
  * High-pass filter at `80 Hz`, gentle warm low-mid presence boost at `160–200 Hz`, mild de-esser/high-shelf attenuation above `6.5 kHz` (eliminates metallic TTS sheen), soft compression (`3:1` ratio), final loudness **`-14 LUFS`**.

### Sound Design & SFX
* **Ambient Bed:** Quiet, realistic low-poly world atmosphere (distant wind hiss, faint gravel/engine tick, soft room tone) tucked around `-28 dB`.
* **Underscore:** Minimalist, moody matte-electronic or sparse plucked-synth pulse (no cheesy happy corporate music), ducked cleanly at **`-22 dB`** under speech.
* **LossRun Audio Fingerprints:**
  * *0:00 Hook:* Soft sub-bass thump + crisp tactile switch/glitch click.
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
