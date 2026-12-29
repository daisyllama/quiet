# Quiet — Animated Ambient World Plan

> Evolving `quiet` from a flat ambient-sound mixer into an interactive, ZUTOMAYO / Hanabushi-inspired animated diorama where enabling sounds transforms the room, shifts the atmosphere, and moves the character through different spaces.

---

## 1. Vision & Core Experience

- **Aesthetic:** Late-night Japanese retro-future / urban-fantasy anime (inspired by ZUTOMAYO music videos and Hanabushi / KUNG-FU-PIGGY). Bold cel-shaded ink lines, moody indigo/violet shadows, glowing CRT/neon/amber accent lighting, lived-in clutter, and expressive limited-fps animation (**8–12 fps**, "animated on twos/threes").
- **Interaction:** Sounds are no longer isolated sliders—each sound belongs to a place and drives a visible prop, lighting change, or character action.
- **Audio-First Simplicity:** Still fast, personal, and dependency-light (no heavy framework required; plain HTML/CSS/ES modules + Canvas/Web Audio).

---

## 2. World & Scene Architecture

### Scene Grouping (All 17 Current Sounds Mapped)

Grouping sounds into locations prevents jarring mixes (e.g., campfire inside a café) while making every sound feel physically grounded.

| Phase | Scene | Setting | Exclusive Sounds → Visual Effect |
|---|---|---|---|
| **v1** | **Home (Apartment)** | Cozy 2 a.m. retro-future room | `whitenoise` → CRT TV turns on with glowing static & cyan/magenta light spill<br>`rainroof` → heavy rain drumming on skylight / tin awning<br>`bowl` → singing bowl on shelf sends out subtle glowing ripples |
| **v1** | **Balcony** | Sliding glass door out to rooftops & power lines | `windchimes` → glass *fūrin* sways & glints<br>`birds` → silhouettes perched on power lines / railing<br>`crickets` → glowing foliage below at night<br>`cicadas` → warm humid late-summer dusk shimmer |
| **v1** | **Coffee Shop (*Kissaten*)** | Moody retro booth, amber lamps vs. wet neon street | `coffee` → steaming mug, gentle ambient café motion, character seated with headphones/sketchbook |
| **v2** | **Riverside / Camp** | Night clearing by water & trees | `fire` → crackling campfire glow & embers<br>`river` / `waterfall` → flowing water & mist<br>`frogs` / `rainforest` → foliage motion & fireflies |
| **v2** | **Seaside Pier** | Quiet breakwater & distant lighthouse | `waves` → rolling shoreline foam & horizon light |

### Shared Weather Layer (Proposed)
`rain`, `thunder`, and `wind` act as a **global weather layer** that persists as you walk between scenes, changing how they render per location:
- **Home:** rain streaks on window glass; `wind` slides the window open and billows the curtains; `thunder` flashes high-contrast silhouettes across the room.
- **Balcony:** rain drips from the awning; `wind` sways hanging laundry/plants; `thunder` lights up the distant skyline.
- **Coffee Shop:** rain beads on the storefront glass; `wind` moves trees/signs outside; `thunder` flashes through the front window.

*(Alternative option to decide in Inputs: lock weather per-scene instead of sharing globally.)*

### Transitions & Persistence
- **Walking Between Scenes:** Selecting a new scene triggers the character to walk to the exit (sliding door / front door / street edge) → short scene transition → character enters the new space.
- **Smart Mix Memory:** Leaving a scene smoothly crossfades out its exclusive sounds while saving their slider values per scene (`localStorage`), so walking back restores your mix.

---

## 3. Visual & Animation Engine (Layered Diorama)

Rather than drawing full-screen animation frames, each scene is a **composite stack** rendered at a stylized 8–12 fps:

1. **Base Scene Plate** — Illustrated background with depth separation (sky/exterior outside window → interior room → foreground framing elements).
2. **Reactive Prop Layers (Sprite Sheets)** — Transparent 4–8 frame loops anchored to specific coordinates, toggled and scaled by each sound's volume (0–100):
   - e.g., TV static glow, open window + billowing curtains, swaying *fūrin*, rising coffee steam, perched birds.
3. **Character State Machine** — Modular sprite loops for one protagonist:
   - `idle` (breathing, blinking, subtle sway)
   - `walk_left` / `walk_right` (moving to a prop or exiting to another scene)
   - `interact` / `pose` (tapping the TV on, opening the window, leaning on the balcony rail, sitting with a mug)
4. **Procedural Atmosphere Pass (Canvas/CSS)** — Lightweight real-time shaders/overlays on top of the art:
   - Angled rain streaks & glass droplets (density scales with slider)
   - Thunder flash + momentary dramatic silhouette/contrast punch
   - CRT scanlines, subtle bloom, floating dust motes, and optional film grain

### Proposed Asset Contract
```text
assets/
  character/
    idle.png        # horizontal sprite sheet
    walk.png
    poses.png
  scenes/
    home/
      bg.png
      window_open.png
      curtain_sheet.png
      tv_static_sheet.png
      scene.json    # layer coordinates, fps, walk waypoints, sound bindings
    balcony/
      ...
    coffeeshop/
      ...
```

---

## 4. Audio Engine Evolution

Upgrading from `<audio loop>` to the **Web Audio API** solves current limitations and enables future audio-reactive visuals:

- **Gapless Looping:** `AudioBufferSourceNode` (`loop = true`) removes audible seam gaps.
- **Smooth Crossfades:** `GainNode.linearRampToValueAtTime()` fades scene tracks cleanly when walking between rooms.
- **Future — Synced Thunder Flashes:** Attach an `AnalyserNode` (or pre-analyze peak timestamps on load) to the `thunder` track so lightning flashes fire automatically on real thunderclaps, with intensity proportional to the peak amplitude.
- **Volume-Driven Visuals:** Slider level (0–100) drives both gain and animation intensity (e.g., light drizzle vs. downpour, dim CRT glow vs. bright static, gentle breeze vs. strong curtain billow).

---

## 5. Phased Roadmap

### Phase 0 — Creative Direction & Spec Lock *(Current)*
- Collect visual references, character concept, and scene/weather decisions (Section 6).
- Produce a mini **Art Style Bible** (palette swatches, lighting rules, line-weight target, resolution/aspect ratio).

### Phase 1 — Playable Prototype (Placeholder Silhouettes)
- Upgrade audio engine to Web Audio API with gapless loops & crossfades.
- Build scene manager, per-scene mix persistence, and character walk/state machine.
- Use clean color-blocked vector/canvas placeholders to verify pacing, transitions, and UI feel before investing in final art.

### Phase 2 — Vertical Slice: "Home" Scene
- Create full ZUTOMAYO/Hanabushi-styled art & sprite layers for **Apartment**:
  - Base room + window exterior
  - Character (`idle`, `walk`, TV/window interactions)
  - `whitenoise` (CRT TV), `rain` (window streaks), `wind` (open window + curtains), `thunder` (flash), `rainroof`, `bowl`
- Validate the art & layering pipeline end-to-end on one complete scene.

### Phase 3 — Expand World (Balcony + Coffee Shop)
- Add **Balcony** (`birds`, `crickets`, `cicadas`, `windchimes`) and **Coffee Shop** (`coffee`) scenes with walk-out/walk-in transitions.
- Connect shared weather effects across all three scenes.

### Phase 4 — Audio-Reactive Polish & v2 Scenes
- Implement Web Audio peak-synced thunder flashes.
- Add volume-scaled animation intensity, subtle CRT/grain post-processing, and optional time-of-day color grading.
- Add **Riverside / Camp** and **Seaside Pier** scenes for the remaining nature sounds.

---

## 6. Inputs Needed From You

Reply with your answers (or drop images/links directly in chat) to kick off **Phase 0**:

### A. Visual Inspiration & Style
1. **Reference Images / MVs (2–4 picks):** Which specific ZUTOMAYO MVs or Hanabushi illustrations feel closest to your target vibe? *(e.g., Obenkyou Shitoiteyo neon-violet/teal, Byoushin wo Kamu sketchy moody blues, Darken stark contrast, KUNG-FU-PIGGY cluttered retro-tech — uploading 2–4 screenshots is ideal.)*
2. **Rendering Fidelity:** Which visual finish do you prefer?
   - [ ] Crisp cel-shaded anime illustration (MV look)
   - [ ] Stylized retro pixel art with Hanabushi color palette
   - [ ] Loose sketchy ink lines + flat color washes
3. **Color Palette & Time of Day:**
   - [ ] Always cozy late-night (deep indigo/purple shadows + glowing cyan/amber accents)
   - [ ] Per-scene time of day *(e.g., 2 a.m. Home, golden-hour/twilight Balcony, rainy dusk Coffee Shop)*
   - [ ] Dynamic / user-selectable time of day

### B. Protagonist & World Details
4. **Who is the Character?** Describe their look & vibe (hair, outfit like oversized hoodie/jacket/headphones, proportions—lanky anime vs. slightly chibi, gender/persona).
5. **Companion / Mascot (Optional):** Want a tiny sidekick in the scenes (like ZUTOMAYO's Uniguri hedgehog, a black cat, a tiny CRT-bot, etc.) or solo character only?
6. **Character Behavior:** When you turn on a sound (like White Noise), should the character:
   - [ ] Walk over to the prop and interact with it (e.g., tap the TV on, slide window open)
   - [ ] Stay in a relaxed scene pose while the prop animates on its own

### C. Scene & Sound Rules
7. **v1 Scene Scope:**
   - [ ] Start with **3 scenes** (Home, Balcony, Coffee Shop) and add Nature/Seaside in v2
   - [ ] Place all **17 sounds** into scenes from the start (5 scenes)
   - [ ] Custom scene list (tell me which scenes you want!)
8. **Weather Behavior (`rain`, `thunder`, `wind`):**
   - [ ] **Global weather:** follows you across Home, Balcony, and Coffee Shop
   - [ ] **Scene-specific:** resets or toggles independently per scene

### D. UI Layout & Art Production
9. **Screen Layout:**
   - [ ] Full-screen animated scene with minimal translucent/collapsible mixer controls at the bottom
   - [ ] Framed retro monitor / 16:9 viewport with tactile sliders/controls beside or underneath
10. **How We'll Create the Art:**
    - [ ] Generate & iterate together using AI image generation + layered sprite assembly
    - [ ] You plan to draw/commission assets yourself and drop them into `assets/`
    - [ ] Hybrid (AI-assisted backgrounds/concepts + procedural Canvas/SVG FX + custom touch-ups)
