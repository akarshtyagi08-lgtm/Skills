Technical Editing, Motion Graphics & Visual Style Breakdown
​1. Pacing & Cuts
​Average Shot Length (ASL): ~2.8 – 3.5 seconds across the narrative body; drops to ~1.2 – 1.8 seconds during high-tension horror sequences and jump-scares.
​B-Roll / Motion Graphics Frequency:
​Intro (00:00 – 00:18): Animated host avatar overlaid on blurred horror B-roll loops; CTA button (SUBSCRIBE / Bell icon) animates in at 00:12.
​Sponsor Lower-Thirds: Clean bottom-banner overlay slides in periodically (00:29, 02:00, 02:30, 04:14, 06:15, 07:44).
​Title Reveal: Full-screen atmospheric bumper at 00:19 – 00:25.
​Transition Types:
​Cross-Dissolves (~0.5 – 0.8s): Primary transition between sequential story scenes and establishing shots.
​Hard Cuts: Used strictly for reaction shots, shock reveals, and jump-scares (e.g., 01:52, 03:05, 07:14).
​Dip to Black (~0.4 – 0.6s): Separates major time jumps or act breaks (01:17, 02:13, 03:22, 03:56, 05:41).
​Horizontal Whip/Pan Blur: Brief directional blur used between rapid perspective shifts (01:31, 03:11, 04:29).
​Hook Rhythm (First 5 Seconds):
​Static foreground host on left-third (x: ~25%), continuous slow-moving horror imagery behind (00:00 – 00:05), changing background clips roughly every 1.5 – 2.0s to maintain visual retention without cutting away from the host.
​2. Camera & Motion
​Easing Curves: Smooth ease-in-out (cubic-bezier(0.42, 0, 0.58, 1)) for pans and push-ins; snappy ease-out for UI pop-ins and jump-scare zooms.
​Push-In / Pull-Out Speeds:
​Dialogue/Atmosphere Shots: Slow, creeping scale-up (1.00 -> 1.06 to 1.00 -> 1.08 over 3 – 5s).
​Horror/Reveal Shots: Faster punch-in (1.00 -> 1.15 over 1.5s) to heighten claustrophobia.
​Handheld Drift: Subtle low-frequency sinusoidal camera shake (±2–4px) added strictly during panic/possession beats; locked-off tripod feel elsewhere.
​Parallax Depth Layers: 2.5D separation using foreground character cutouts over slightly defocused (Gaussian Blur: 4–8px) background plates, plus floating animated elements (bats, glowing jars, fog overlays) drifting at independent speeds.
​Kinetic Typography Timing: Not used for narration; UI CTAs and title logo enter with a fast opacity fade + slight upward settle (0.3s duration).
​3. Color Palette & Lighting
​Background (Night / Horror Base): Deep Desaturated Navy/Charcoal (#0B101B, #121826, #1C2434).
​Primary Text / Logo Fill: Off-White (#F4F4F4) for UI/end-screen text; Pure Black (#050505) inside white pills/buttons.
​Highlight / Accent Color:
​Supernatural Glow: Cyan/Ice Blue (#4DA8DA, #8CE0FF).
​Horror / Blood / CTA Accent: Crimson Red (#9E1B1B, #E62117 for YouTube Subscribe button).
​Warm Practical Lights: Streetlamp/Bedroom Amber (#D49A45).
​Shadows: Crushed cool-tinted blacks (#030508) with thick, clean black comic-style character lineart (#080808).
​Ambient Glow & Vignette: Heavy circular edge vignette (approx. 35–45% opacity, feather 40%), plus localized radial bloom behind the moon (00:22), lamps, and cursed objects.
​4. Typography & Captions
​Narration Captions: None. Zero burned-in subtitles are used during the story.
​Font Style / Weight:
​UI / Lower-Thirds: Clean, bold Geometric Sans-Serif (e.g., Inter, Montserrat, or Roboto Bold).
​Title / End-Screen Headers: Distressed/Grungy Horror Brush Display font.
​Placement (Safe-Zone %):
​Watermark Logo: Top-right corner (x: ~88%, y: ~8%), ~6% frame height.
​Lower-Third Banner: Full-width anchored at bottom (y: 85% – 100%), clear of the central focal subject.
​Pop/Bounce Animation: Simple slide-up or scale pop (0.95 -> 1.00) for the subscribe button and pill CTAs (WATCH NOW).
​Stroke / Shadow: Minimal soft drop-shadow on the end-screen display text; flat, vector-crisp styling on lower-third badges without heavy outlines.
​Active-Word Highlight Rules: N/A (no word-by-word captions).
​5. Audio & SFX Architecture
​Voice Pacing: Measured, deliberate storytelling cadence (~110–125 WPM), with intentional dramatic pauses (0.5 – 1.2s) right before reveals.
​Music Volume Bed: Dark ambient synth/drone bed sitting roughly -18 dB to -22 dB under the voiceover.
​Ducking & Dropouts:
​Slight dynamic ducking (-2 to -3 dB) during dense narration.
​Sudden brief silence/low-pass drop (0.5 – 1.0s) immediately prior to major shock visuals, followed by a heavy impact hit.
​SFX Types Used:
​Cuts/Transitions: Subtle low-end whooshes and atmospheric swells.
​Reveals/Scares: Metallic stingers, deep sub-bass booms/risers, glass/pot shattering, eerie whispering/laughing textures.
​UI Pops: Crisp mouse click and bell chime (00:12 – 00:15).
​6. Cleanliness Rules
​Cinematic Letterboxing: Persistent top and bottom black bars (2.39:1 scope crop inside a 16:9 frame) instantly elevate the 2D animation into a theatrical look.
​What is NOT on Screen:
​No burned-in subtitles cluttering the artwork.
​No corner progress bars, chapter HUDs, or floating emojis.
​No competing background text, neon pop-ups, or rapid TikTok-style zoom-shake spam during standard narration.
​Subject Framing: Single clear focal point per shot; faces sit cleanly inside the center or rule-of-thirds vertical lines with desaturated, blurred backgrounds providing depth without distraction.to 3D world coordinates via `vector.project(camera)`.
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
