# Antigravity 2.5D Storytelling Style Guide & Template

This guide reverse-engineers the exact visual, narrative, audio, and directorial style of the reference videos (*The Barber*, *The Granny*, and *The Locksmith*) into a 1:1 reusable production system.

---

## 1. Script & Topic

### Narrative Formula (60-Second Parable Structure)
Every script follows a tight, philosophical fable structure (~150–170 words total, ~2.6 words/second) with a counterintuitive twist:
1. **The Hook (0:00–0:04):** An absurd or paradoxical action right out of the gate.
   * *Example:* "The ship was sinking, and the barber ran back for his razor. Not the bread, not his boots—his razor."
2. **The Setup & Contrast (0:04–0:20):** Establish the protagonist's strange ritual against others' "sensible" behavior. Others laugh or criticize.
3. **The Escalation (0:20–0:35):** Time passes (days/weeks/years). The "sensible" group fails or suffers while the protagonist's method quietly works.
4. **The Philosophical Insight (0:35–0:45):** A punchy, shareable one-liner explaining the human psychology behind the story.
   * *Example:* "People don't pay for the result; they pay for the effort they can see."
5. **The Climax & Payoff (0:45–0:55):** The protagonist achieves vindication or uses the insight to win.
6. **The Callback Ending (0:55–0:58):** A crisp closing line echoing the opening hook or motif.

### Pacing Rules
* **Zero dead air:** Sentences flow continuously with brief dramatic pauses (0.2s–0.4s) right before punchlines or transitions.
* **Rhythmic triads:** Use punchy lists ("Shave. Fish. Row. Sing." or "Hat, map, or briefcase.").

---

## 2. Characters (2.5D Hybrid Architecture)

### Technical Classification
* **Flat 2D Vector/Illustrated Sprites** rendered on **3D billboarded planes** inside a **fully 3D textured environment**.
* Characters cast real-time **3D grounded shadows** onto the 3D decks, docks, and porches, and receive **scene-matched rim lighting and color tinting** from the 3D environment.

### Design & Proportions
* **Head-to-Body Ratio:** ~1:1.2 (chibi-minimalist). Large circular/oval matte-white heads with crisp dark-brown/black ink outlines (consistent stroke weight).
* **Torsos:** Simple geometric shapes (capsules, trapezoids, rounded rectangles) representing coats, aprons, sweaters, or overalls.
* **Limbs:** Thin black rubber-hose/stick-figure lines with small rounded capsule hands/mittens and simple boots/shoes.

### Facial Expressions & Features
* **Eyes:** Simple black dots (neutral), large white circles with tiny pupils (shock/panic), curved arcs `^ ^` (laughing/happy), flat half-lids (smug/tired/stoic).
* **Details:** Pink blush ovals on cheeks; sketchy grey/black stubble lines for tired or veteran characters; expressive eyebrows that float slightly for exaggeration.
* **Mouths:** Flat line, small oval `o`, toothy grin, or wavy frown—snapped between states rather than complex lip-sync.

### Rigging & Animation Style
* **Snappy / Limited Animation:** Low-frame-rate feel (8–12 fps pose swaps) placed inside a smooth 30–60 fps 3D camera world.
* **Transform-Driven Motion:** Heavy use of squash-and-stretch, bouncing on the Y-axis when talking/walking, sliding translations, and 2D rotational tilts.
* **Secondary Props:** 2D illustrated props (razors, bells, knitting needles, toolboxes, sandwiches) attach directly to limb anchors or float near hands.

---

## 3. Environment & Visuals

### Core Visual Contrast
The signature look relies on **flat, high-contrast 2D characters** standing inside **warm, tactile, stylized 3D environments**.

### 3D World & Textures
* **Materials:** Stylized painterly PBR textures—heavy wood grain planks (ships, docks, porches), corrugated siding, brushed brass/gold (bells, locks), and stylized glossy/cel-shaded water.
* **Weather & Atmosphere:**
  * *Storm/Night:* Deep navy/indigo sky, slanted white 2D rain streaks overlay, warm glowing lantern/porch practical lights creating orange-blue color contrast.
  * *Day/Sunrise:* Pastel peach/yellow/cyan gradients, fluffy stylized 3D cloud clusters, soft volumetric haze.

### Color Palette Archetypes
| Mood | Primary Environment | Accent / Highlight | Lighting Contrast |
| :--- | :--- | :--- | :--- |
| **Storm / Tension** | Deep Navy (`#1A2E5A`), Slate Blue | Lantern Amber (`#FFA93A`), Rain White | Cool ambient vs. warm point lights |
| **Hope / Daylight** | Turquoise Sea (`#24B4C2`), Peach Sky | Brass Gold (`#E5B84B`), Signal Red (`#E03C31`) | High-key warm sunlight |
| **Cozy Interior** | Cedar Wood (`#9A5629`), Warm Cream | Soft Lamp Yellow (`#FFE17D`) | Low-contrast golden bounce |

---

## 4. Camera & Direction

### Camera Behavior
* **Aspect Ratio:** Vertical `9:16` (1080×1920).
* **Constant Motion:** The camera is *never* static—slow push-ins during emotional beats, lateral pans tracking action, and gentle handheld drift.
* **Dynamic Transitions:**
  * **Whip Pans:** Fast directional blurs linking consecutive locations (e.g., deck → lifeboat, porch → van).
  * **Match Cuts / Object Wipes:** Zooming through a hole in a knitted scarf, a sandwich, or a brass keyhole (cutaway macro diagram of pins and springs).
  * **Scale Shifts:** Rapid pull-backs to extreme top-down overhead shots (e.g., lifeboats in vast ocean) to emphasize isolation.

### Layering Stack (Back to Front)
1. 3D Skybox & stylized cloud meshes
2. 3D Midground props (trains, ocean waves, houses, ships)
3. 2D Billboarded background characters
4. 3D Foreground surface (deck planks, platform, porch)
5. 2D Billboarded hero characters + 2D floating props
6. Post-FX: Rain/snow streaks, light bloom/glow, subtle depth-of-field blur
7. Centered Subtitles + Watermark

---

## 5. Talking Style & Captions

### Voiceover
* **Delivery:** Calm, warm, slightly theatrical male storyteller voice. Clear articulation, steady cadence, subtle ironic warmth on punchlines.
* **Audio Mix:**
  * Voiceover front and center (`-14 LUFS` normalized).
  * Subtle ambient bed matching the scene (rain, ocean waves, train chug).
  * Crisp foley SFX on every visual beat (bell *ding*, lock *click*, tool *clatter*, splash, *whoosh* on whip-pans).
  * Light whimsical/cinematic underscore that swells gently at the philosophical insight and resolves cleanly on the final frame.

### Subtitles / Captions
* **Position:** Lower-middle third (approx. 25–30% up from the bottom edge).
* **Style:** Bold, rounded sans-serif (e.g., Montserrat ExtraBold / Poppins Black / The Bold Font).
* **Color & Outline:** Pure white fill (`#FFFFFF`) with thick black outer stroke/drop shadow for 100% legibility over any background.
* **Pacing:** 2–4 words displayed at a time, popping in instantly in sync with the narrator's voice. Zero clutter or bouncing colors.

---

## 6. Reusable Production Templates

### A. Prompt / Script Generation Template
Use this template to generate new episodes in Antigravity:

```yaml
episode_title: "[Short Intriguing Title]"
topic_archetype: "[Paradox / Hidden Wisdom / Underestimated Hero]"
core_moral: "[One-sentence counterintuitive human truth]"
setting_3d: "[Location with strong day/night or storm/sun contrast]"
visual_motif: "[Recurring prop: e.g., brass bell, red scarf, gold lock]"
structure:
  hook_0_4s: "[Absurd action + immediate negation triad]"
  setup_4_20s: "[Others mock/doubt vs. protagonist's quiet ritual]"
  escalation_20_35s: "[Time jump showing divergence in outcomes]"
  insight_35_45s: "[Narrator delivers the core moral over a close-up]"
  climax_45_55s: "[Payoff/vindication]"
  callback_55_60s: "[Echo of the opening visual motif]"
```

### B. Key Frame Reference Contact Sheet
| Timestamp / Beat | Shot Type | Environment & Lighting | Character Action & Expression | Transition Out |
| :--- | :--- | :--- | :--- | :--- |
| **0:00 – Hook** | Medium close-up, Dutch angle | Stormy deck, deep blue rain, warm lantern glow | Hero clutching absurd prop; determined eyes | Whip pan right |
| **0:06 – Reaction** | Medium two-shot | Rain-slicked wood planks, cool shadows | Authority figure deadpan/exasperated; half-lid eyes | Hard cut |
| **0:12 – Scale** | Extreme top-down wide | Vast turquoise/navy ocean with tiny boats | Tiny silhouettes drifting | Crossfade to sunrise |
| **0:25 – Montage** | Lateral tracking shot | Warm daylight, bright sky, soft clouds | Repeated ritual actions (shaving, knitting, picking) | Object wipe / zoom |
| **0:38 – Insight** | Tight close-up / Macro | Shallow DoF, warm rim light or cutaway diagram | Calm knowing smile or mechanical inner-workings | Whip zoom out |
| **0:55 – Callback** | Medium wide pulling back | Golden hour / crisp clear sky | Crowd reacting in awe; hero performing motif | Clean fade/cut |
