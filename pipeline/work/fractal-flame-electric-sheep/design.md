# Fractal Flames and Electric Sheep — design

## Look

A single glowing creature of light hangs in black space. It is built from thousands of feathery filaments that curl into spirals, vortices and petals. A bright, almost white core fades through saturated violet, magenta and amber veils into a faint smoky halo, and the halo is still visible because brightness follows the logarithm of density, not density itself ([Draves and Reckase](https://flam3.com/flame_draves.pdf)). Colour changes softly along the filaments, because every point carries a colour that it blends from the functions it passes through, so neighbouring arms have different hues that mix where they cross. The form never stops. Its arms slowly rotate, twist and breathe, often in 2-, 3- or 6-fold symmetry, and every few bars it turns into a related but new creature, like an [Electric Sheep](https://electricsheep.org) morphing into the next one. On the drop it snaps to a completely different genome. The mood is dreamlike, organic and hypnotic: an X-ray of a jellyfish, a flame or a nebula. The reference is the Electric Sheep screensaver flock and Draves' *Dreams in High Fidelity* ([SIGGRAPH archive](https://history.siggraph.org/?p=9933)), played live and in time with the music.

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid #030208 | Normal | 100 % | slightly above black, so LED modules do not look dead |
| 2 | Chaos game | GPU particles run the flame genome (weighted random function choice, affine + variations, colour blend, final transform) | (internal) | — | not displayed; produces hits |
| 3 | Histogram | per-pixel accumulation of count and summed RGB, with temporal decay (ping-pong) | (internal buffer) | — | the "exposure" of the flame |
| 4 | Density estimation | adaptive blur: sparse pixels take a blurred version, dense pixels stay sharp | (internal) | — | removes speckle in the halo |
| 5 | Flame colour | log-density tone map, gamma 2.2–4, vibrancy mix | Add | 100 % | main image |
| 6 | Ghost echo | feedback of layer 5: zoom 1.003, rotate with the symmetry spin, decay 0.88 | Add | 20 % | smoky afterglow on morphs; 0 % on cuts |
| 7 | Hot core | layer 5 luma above 0.85, blurred 8 px, tinted #FFF4E0 | Add | 35 % | turns the dense centre white-hot |
| 8 | Post | bloom → grain → vignette | see compositing | — | order matters |

## Techniques

**1. The flame function system (genome)**
1. A genome has 3–5 transforms (xforms). Each xform i has: weight w_i, affine coefficients (a, b, c, d, e, f), a colour index c_i in 0..1, and variation weights v_ij for a small set of variations. Optional: a post affine P_i, and one final xform that is applied to every point outside the loop, as a "nonlinear camera" ([paper](https://flam3.com/flame_draves.pdf)).
2. One step of xform i: `(x, y) = (a·x + b·y + c, d·x + e·y + f)`, then `p = Σ_j v_ij · V_j(x, y)`, then optionally `p = P_i(p)`.
3. Variation set for live use (seven from the paper's appendix, with r = |p| and θ = atan2(x, y) as the paper defines it): linear `(x, y)`; sinusoidal `(sin x, sin y)`; spherical `(x, y) / r²`; swirl `(x·sin r² − y·cos r², x·cos r² + y·sin r²)`; horseshoe `((x − y)(x + y), 2xy) / r`; polar `(θ/π, r − 1)`; handkerchief `r · (sin(θ + r), cos(θ − r))` ([paper](https://flam3.com/flame_draves.pdf)). Seven is enough for a large range of looks and keeps the shader small. Add more (heart, disc, spiral) only if the GPU budget allows.
4. Store the genome as a flat float array, about 16 floats per xform (w, 6 affine, c_i, 7 variation weights, colour speed) plus 16 for the final xform and global camera. 5 xforms fit in 96 floats, or 24 vec4 uniforms.
5. Symmetry, as in the paper: add n − 1 rotation xforms (angle k·360°/n) for n-fold rotation, plus an x-mirror xform for dihedral symmetry. Their combined weight equals the sum of the other weights, and they leave the colour coordinate unchanged ([paper](https://flam3.com/flame_draves.pdf)). Live, generate them automatically from one "symmetry" integer (1–8).

**2. Chaos game on the GPU (persistent particles)**
1. Keep N particles (default 2,097,152 = 2048 × 1024 state texture or SSBO). State per particle: x, y, colour c, warm-up counter.
2. Each frame every particle does k steps (default 12, range 4–32). For each step: draw a uniform random u from a per-particle hash (id, frame, step), pick xform i by comparing u with the cumulative normalised weights, apply it, then update colour with `c = mix(c, c_i, colorSpeed_i)`. colorSpeed 0.5 gives the paper's `c = (c + c_i)/2`; 0 for symmetry xforms.
3. Then apply the final xform and the camera (zoom, rotation, offset) to a copy of the point, never to the state itself, and splat that copy.
4. Warm-up: a newly seeded particle runs 20 steps without splatting, matching the paper's rule of skipping the first 20 iterations ([paper](https://flam3.com/flame_draves.pdf)).
5. Respawn 0.5 % of particles per frame at a random point in [−1, 1]², plus any particle that is NaN, infinite or beyond |p| > 1e4. Spherical and horseshoe divide by r, so this guard is mandatory.
6. Because the state persists, genome changes look like a morph: the cloud flows onto the new attractor within a few steps.

**3. Histogram with colour and log-density tone map**
1. Accumulators per pixel: count H and summed colour (R, G, B), where each hit adds `palette(c)`. The paper accumulates colour and hit count this way and then scales each channel by log(α)/α ([paper](https://flam3.com/flame_draves.pdf)).
2. Temporal resolve: `A = A · decay + new`, decay 0.90 default (range 0.6–0.98). This gives an effective 10× more samples than one frame and is the "trails" control.
3. Normalise: `h = A.H · pixelCount / (N · k / (1 − decay))`, so the look does not depend on N or resolution.
4. Lightness: `L = log(1 + h·gain) / log(1 + peak·gain)`, gain 1, peak 60 (range 10–300), clamp to 0..1. Mean colour: `m = A.RGB / max(A.H, ε)`.
5. Gamma and vibrancy, as in flam3: gamma γ (default 2.6, range 1.8–4) is applied as `x^(1/γ)` ([paper](https://flam3.com/flame_draves.pdf)). `out = vib · (m · L^(1/γ)) + (1 − vib) · (m · L)^(1/γ)`, vib default 0.8. High vibrancy keeps colours saturated in the faint halo; low vibrancy washes the halo to pastel.

**4. Density estimation (cheap live version)**
1. The paper blurs each pixel with a kernel whose width is inversely proportional to local density, after log scaling ([paper](https://flam3.com/flame_draves.pdf)).
2. Live approximation: build two blurred copies of the resolved buffer (Gaussian σ = 1.5 px and σ = 4 px, separable, at half resolution for the wide one).
3. Per pixel: `w = clamp(1 − log2(1 + h) / log2(1 + deThreshold), 0, 1)` with deThreshold 8. Mix sharp → σ1.5 → σ4 as w goes 0 → 0.5 → 1.
4. Result: dense filaments stay razor sharp, single hits in the halo turn into soft smoke instead of dust. Apply before the tone map, on H and RGB together.

**5. Animation: spin, morph and genome jumps**
1. Spin: rotate the linear part (a, b, d, e) of one or two xforms by an angle φ(t). A full 360° turn of an xform returns the flame to its start, so a loop of 4 or 8 bars is seamless. This is how a flame "dances" without changing its identity.
2. Morph: interpolate between two genomes A and B over T beats with smootherstep `e = t³(t(6t − 15) + 10)`. Interpolate weights, colours and variation weights linearly. Interpolate affines by decomposing the linear part into rotation angle, scale and shear and blending those, then rebuilding. Linear blending of raw matrices passes through near-singular matrices and the flame collapses mid-morph.
3. Electric Sheep breeds genomes by crossover and mutation ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)). Live "mutate": add Gaussian noise (σ 0.05) to the affines of one random xform and swap one variation weight to another variation. Bind it to a pad. Keep a "favourite" slot to return to.
4. Pre-audit genomes: a usable genome has intermediate density, neither a few dots nor a filled blob. Viewers of Electric Sheep preferred intermediate fractal dimension ([Sprott et al.](https://sprott.physics.wisc.edu/pubs/paper303.htm)). A quick test: after 2 s, 15–50 % of screen pixels have h > 0.1.
5. Genome source: design them in an editor such as Apophysis or with flam3 ([Wikipedia](https://en.wikipedia.org/wiki/Fractal_flame)), then copy the xform values into the live preset table. Electric Sheep's own genomes have licence conditions, so check the [licence page](https://electricsheep.org/license/) before using them in a paid show.

## Shaders

Render order per frame: P1 iterate + splat → P2 resolve/decay → P3 density estimation → P4 tone map + colour → P5 echo → P6 composite + post.

**P1 — Iterate and splat (compute, or particle update + additive sprite draw)**
- Purpose: run the chaos game and count hits.
- Inputs: particle state buffer (RGBA32F: x, y, c, warm-up), genome uniform block (24 vec4), cumulative weight table, palette texture (256 × 1 RGBA8), camera (zoom, rotation, offset), frame seed, k, respawn rate.
- Per particle: respawn check → loop k times: hash → pick xform → affine → sum of active variations (skip v = 0) → post affine → colour blend → if warm-up done: apply final xform and camera to a copy, convert to pixels `px = (q · zoom · shortSide/2) + resolution/2`, and if on screen, `atomicAdd` H += 1, R += palette(c).r · 255, G and B likewise. Then write state.
- Output: four uint buffers (H, R, G, B) at output resolution; updated state. Workgroup 256; 2 M particles = 8192 groups.
- Rasteriser variant (Niagara, Godot particles): one or two steps per frame in the particle update, N up to 4 M, each particle draws a 1 px additive sprite with colour `palette(c)` into an RGBA16F target. Count is not separate here, so use luminance as count (see UE recipe).

**P2 — Resolve and decay (compute or fragment, ping-pong)**
- Inputs: H, R, G, B new hits; previous accumulation A_prev (RGBA32F: RGB sum, H); decay.
- Per pixel: `A = A_prev · decay + (R, G, B, H) / (255, 255, 255, 1)`; clear the new-hit buffers.
- Output: RGBA32F at output resolution, two buffers swapped each frame. RGBA16F works if decay ≤ 0.92.

**P3 — Density estimation (fragment, 3 small passes)**
- Inputs: A.
- Steps: horizontal + vertical Gaussian σ 1.5 px at full res; horizontal + vertical Gaussian σ 4 px at half res; then the per-pixel 3-way mix by w (technique 4).
- Output: RGBA16F (or 32F) at output resolution.

**P4 — Tone map and colour (fragment)**
- Inputs: P3, gain, peak, gamma, vibrancy, palette shift, flash, highlight colour.
- Per pixel: normalise h, compute L and mean colour m, apply gamma/vibrancy (technique 3), cap at 0.92, mix toward #FFF4E0 by `smoothstep(0.82, 1.0, L)`, multiply by `1 + flash`.
- Output: RGBA16F at output resolution.

**P5 — Echo feedback (fragment, ping-pong, half resolution)**
- Inputs: P4, previous echo, zoom 1.003, rotation = current symmetry spin per frame, decay 0.88.
- Per pixel: sample previous echo at `(uv − 0.5) · R(θ) / zoom + 0.5`, multiply by decay, add P4 · 0.12.

**P6 — Composite and post**
- Background + P4 (Add) + P5 · echo amount (Add) + hot core (threshold P4 luma 0.85, blur 8 px, tint, Add 35 %) → bloom → grain → vignette → 8-bit for Spout/NDI.

## Color scheme

| role | hex | use |
|------|-----|-----|
| base / black | #030208 | background and black level |
| shadow | #2A0B4A | palette stop 0.0, deep violet halo |
| mid | #B0207A | palette stop 0.35, magenta veils |
| accent | #FF7A1A | palette stop 0.65, flame orange |
| warm | #FFC857 | palette stop 0.85, gold |
| highlight | #FFF4E0 | dense core and kick flash, warm white |

- Mapping: palette indexed by the per-point colour coordinate c (not by density), times log-density lightness L. Each xform gets a fixed c_i spread across the palette, for example 0.05, 0.4, 0.7, 0.95, so each arm has its own hue and crossings blend.
- Alternative palettes for phrase changes. "Sheep blue": #02040C, #0B2A6F, #1E9BD7, #8FE3FF, #F2FBFF. "Ember": #050203, #3D0A05, #C1272D, #FF9F1C, #FFF1D0. "Toxic": #020604, #0B3D2E, #19C37D, #D4FF3A, #FBFFE8.
- Over time: palette shift (a global offset added to c before the lookup, wrapped) drifts 1/64 per bar, so hues travel slowly along the arms. Palette swap on 16-bar phrases with a 1-beat crossfade of the palette texture.
- Music: hi-hats step the palette shift by 1/32; kick sets flash 0.35.
- LED walls: keep black at #030208. Cap L at 0.92 before the highlight mix so the core does not clip into a flat disc. Gamma above 3 brings out fine wisps but lifts noise: on LED walls with large pixel pitch keep gamma 2.2–2.6 and peak lower (30–60) so the form reads from distance. Keep all palette colours at luminance ≥ 0.15, otherwise the darkest arms vanish on LEDs.

## Blending and compositing

- **Add** for every light layer: the flame is light on black, and overlaps must brighten.
- Over footage: flame layer in **Add** or **Screen** at 70–100 %. As a matte: send L (greyscale) and use it as a **Luma Key** / mask on a video layer so the footage shows through feathery smoke. As a modulation source: use L as the map for a displacement effect on footage (amount 2–4 % of width) to give it smoky edges (research variation 4).
- **Accumulation decay** (P2) is the main trail control: 0.90 default, 0.7 on drops, 0.97 on breaks.
- **Echo** (P5): 20 % mix, decay 0.88, zoom 1.003; set to 0 on genome jumps, so the old creature does not ghost into the new.
- **Post chain in order**: bloom (threshold 0.7, intensity 1.4, large radius) → film grain 2 % monochrome (hides residual halo noise) → vignette 0.25 → optional sharpen 0.1 on fine-pitch walls. Chromatic aberration only as a 1-beat accent on drops (3 px).

## Motion and timing

- **Spin**: xform 1 rotates 360° every 8 bars, xform 2 rotates −360° every 4 bars. Range: 1–32 bars per turn. Linear (no easing), because a full turn loops seamlessly.
- **Symmetry**: integer 1–8, changes only on bar boundaries. A change causes a jump in the image; hide it under a kick flash.
- **Morph**: every 8 bars, morph to the next genome in the set over 2 beats to 2 bars (default 1 bar), smootherstep.
- **Breathing**: bass level scales the final xform by 1.0–1.08 and drives one variation weight (swirl or spherical) ±0.15.
- **Kick**: xform 1 extra rotation +6°, releasing over 250 ms; flash 0.35 (150 ms release); decay dips to 0.7 for 100 ms for a sharper hit.
- **Build**: spin speed doubles each 4 bars, mutate amount rises, echo rises to 40 %, gamma rises 2.6 → 3.5 (more wisps appear).
- **Drop**: genome jump with morph time 0 on the downbeat, echo 0, decay 0.7, flash 1.0, symmetry change; then spin at 2 bars per turn.
- **Break**: decay 0.97 (long exposure), spin 32 bars per turn, palette "Sheep blue", bloom +0.3, density estimation threshold up to 16 for a softer, smokier image.
- **Camera**: slow global rotation 0–2° per second and zoom 0.8–1.4, applied at splat time (no resampling cost).

## Parameters

| name | range | default | what it does on stage | suggested MIDI / BPM mapping |
|------|-------|---------|----------------------|------------------------------|
| genome | preset 0–15 | 0 | picks the creature; morphs or jumps to it | BeatStep Pro pads 1–16; hold a "cut" pad for morph time 0; BSP sequencer step = next genome per bar |
| morph | 0–2 bars | 1 bar | how fluidly one creature turns into the next | KeyStep knob; 0 on drops |
| spin | 1–32 bars per turn | 8 | how fast the arms rotate and dance | knob, quantised to 1, 2, 4, 8, 16, 32 bars, BPM-locked |
| twist | −0.5 to +0.5 (variation weight offset) | 0 | blends swirl/spherical into the main xform: feathery ↔ curled ↔ inverted | KeyStep mod strip or fader; bass adds ±0.15 |
| symmetry | 1–8 | 1 | rotational order of the creature | knob in steps, applied on next bar |
| trails | 0.6–0.98 (decay) | 0.90 | crisp vs. long-exposure smoke | fader; kick dips to 0.7 |

Secondary (set once per show): gamma 2.6, peak 60, vibrancy 0.8, palette.

## Build recipes

### Resolume Arena

Two routes, which can be combined.
- **Route A, pre-rendered flock** (research variation 1): render your own genomes (or licence-checked sheep) offline with flam3 or Apophysis at the wall resolution, as seamless 8-bar loops (360° spin), and encode as DXV or HAP. Load them on one layer as a clip deck. Clip transition: crossfade, 1 bar; set clip trigger to BPM-quantised (beat snap). Use BeatStep Pro pads to trigger clips. Layer blend Add over a Solid Color #030208. Speed of clips can be BPM-synced via Arena's clip transport set to BPM Sync, so the spin locks to the tempo.
- **Route B, live flame from an engine**: Spout (or NDI) source from UE5, Godot, TouchDesigner or a Rust/wgpu app, already tone-mapped. Layer 2: Spout source, Add, 100 %. Layer 3: duplicate with Blur (8 px) and Levels (input black ≈ 85 %), Colorize tint #FFF4E0, Add 35 % for the hot core. Layer 4: a third duplicate with Arena's built-in feedback/trail effect at 20 %.
- **Composition**: Bloom (threshold ≈ 0.7, intensity ≈ 1.4), then Vignette.
- **Control**: Arena's BPM clock and audio analysis send OSC to the engine (genome, morph, spin, twist, symmetry, trails, flash). A custom ISF effect fits as a palette remap: if the engine sends greyscale L plus c in a second channel, the ISF does the palette lookup and palette shift inside Arena, so palettes can change without touching the engine.

### Resolume Wire

Wire has no vertex stage ([Resolume ISF](https://resolume.com/support/en/isf)), so a point-cloud chaos game is not practical in Wire. Two options:
- **A, recommended: Wire as control and colour patch.** `Spout Receiver` → ISF node "flame-palette" (reads L and c, palette lookup, shift, highlight, flash) → `Blend` Add with a feedback branch (feedback node → `Transform` zoom 1.003 → multiply 0.88) → bloom (blur + add) → output. Control side: `BPM` → bar `Counter` (wrap 16) → genome index; `LFO` saw with period = spin bars → spin angle; `Smooth` for morph; OSC out to the engine. Exposed: genome, morph, spin, twist, symmetry, trails, palette.
- **B, flame-like image-feedback IFS inside Wire.** Lawlor's GPU approach is a nonlinear version of the deterministic IFS algorithm, which iterates images instead of points and has much less sampling noise ([Lawlor](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/)). A fragment-only approximation: a feedback loop where the new frame is the weighted sum of the previous frame sampled through the *inverse* of each xform. Use only invertible pieces: affine (invert the 2 × 2 matrix), swirl (inverse = rotate by −r²), spherical (its own inverse), polar (inverse: θ = π·x, r = y + 1). One ISF node with 3–4 xforms: per pixel, for each xform, map uv to flame space, apply the inverse variation then the inverse affine, sample the previous frame there, tint toward palette(c_i) by 50 % (this mimics `c = (c + c_i)/2`), multiply by w_i, and sum. Add a tiny seed (a 2 px dot at the origin) every frame, multiply by gain 0.9–1.0, clamp, and log-tone-map in a second ISF node. Set the feedback texture to a float format if Wire offers it; in 8 bit, expect banding. It looks smoother and less smoky than the chaos game, but runs at 1080p on modest GPUs.

### Unreal Engine 5.7

- **Niagara system `NS_Flame`**: GPU Compute Sim, Fixed Bounds, local space. Spawn Burst Instantaneous 2,097,152 (1 M on laptops), infinite lifetime.
- **Genome storage**: a Niagara Array Float user parameter `User.Genome` (96 floats), set from Blueprint with the Niagara array function library (Set Niagara Array Float) whenever a genome or morph step changes. Morph interpolation runs in Blueprint (technique 5), so the GPU always sees one interpolated genome.
- **Particle Spawn** (Scratch Pad): random position in [−1, 1]², store in `Particles.Flame` (Vector2), `Particles.ColorIdx` (float), `Particles.Warmup` = 20.
- **Particle Update** (Scratch Pad, Custom HLSL): loop k = 2–4 steps per frame (one step if the GPU is tight): random pick by cumulative weights, affine, the 7 variations, colour blend, respawn guard. Then final xform + camera on a copy → Position (cm) on the camera plane; `Particles.Color` = palette lookup from a Curve or a 256 × 1 texture sampled in the material.
- **Sprite Renderer**: material `M_FlamePoint`, Unlit, Additive, Emissive = particle colour × 0.01, 1–1.5 px sprites, orthographic camera.
- **Tone map**: post-process material `PP_FlameTone`, Blendable Location "Replacing the Tonemapper", reads PostProcessInput0. Because additive sprites do not give a separate count, use luminance as count: `h = luma(rgb) · norm`, `m = rgb / luma(rgb)`, then L, gamma and vibrancy as in technique 3. For temporal decay and density estimation, capture into an RGBA16F render target with SceneCapture2D and ping-pong with Blueprint `Draw Material to Render Target` (`A = A·decay + new`; blur passes as extra materials).
- **Disable**: TSR/TAA (anti-aliasing None), motion blur, auto exposure (manual EV), otherwise the filaments smear and the flash is fought.
- **Post-process volume**: Bloom intensity 1.4, threshold 0.7; Film Grain 0.02; Vignette 0.25.
- **Remote Control preset** (OSC + MIDI): GenomeIndex, Morph, Spin, Twist, Symmetry, Trails (decay), Gamma, Peak, PaletteShift, Flash, CameraZoom. A Blueprint listens to an OSC bar counter for spin phase and genome changes.
- **Output**: Spout via a third-party plugin (for example Off World Live) or NDI via the NDI SDK for Unreal, at the LED processor's native resolution.

### Godot

- **Best path (Forward+ or Mobile)**: compute shaders (GLSL 450, `#[compute]`) on the main RenderingDevice, per the [Godot compute shader docs](https://docs.godotengine.org/en/stable/tutorials/shaders/compute_shaders.html). Bindings: state SSBO (vec4 per particle), four uint SSBOs (H, R, G, B, width × height), genome uniform buffer (24 vec4), palette image. Dispatches: P1 iterate + atomics, P2 resolve to an RGBA32F image with decay + clear, P3 blur passes. Display through `Texture2DRD` on a full-screen `TextureRect`. Split large dispatches to avoid Windows TDR timeouts, which the docs warn about.
- **Tone map**: `canvas_item` shader on the `TextureRect`, uniforms `gain, peak, gamma, vibrancy, palette_shift, flash, highlight_color`, `sampler2D palette` (`GradientTexture1D`, 5 stops).
- **Fallback (Compatibility)**: `GPUParticles2D`, amount 1,048,576, a `particles` shader doing one chaos-game step per frame on `CUSTOM.xy` (position) and `CUSTOM.z` (colour index), additive `CanvasItemMaterial`, rendered into a `SubViewport` with HDR 2D; a second `SubViewport` for `A·decay + new`; luminance-as-count tone map as in the UE recipe.
- **Echo and post**: third `SubViewport` for P5; `WorldEnvironment` glow intensity 1.4, HDR threshold 0.7.
- **Control**: `InputEventMIDI` for KeyStep/BeatStep, an OSC addon for Resolume's clock, Spout addon or NDI for output.

## Audio reactivity

| band | drives | smoothing | threshold |
|------|--------|-----------|-----------|
| kick, 40–100 Hz onset | xform 1 rotation +6°; flash 0.35; decay dip to 0.7 | attack 2 ms, release 250 ms (rotation), 150 ms (flash) | onset +6 dB over 1 s average |
| bass, 60–250 Hz level | twist ±0.15; final xform scale 1.0–1.08 | attack 80 ms, release 600 ms | none, continuous |
| mids, 300 Hz–2 kHz | vibrancy 0.6–0.9 (colour saturation in the halo) | attack 150 ms, release 1 s | none |
| hi-hats, 6–12 kHz | palette shift step +1/32; gamma +0.2 flicker | attack 1 ms, release 80 ms | gate at −30 dBFS |
| bar / phrase clock | spin phase; genome morph every 8 bars; palette swap every 16 bars; drop = genome jump | — | — |

Keep audio changes to affines small (under 10° and ±0.15 on weights). Flames are chaotic: large audio-driven jumps make the form flicker between unrelated shapes. Big changes always come from the genome table.

## Performance tips

- **P1 cost**: 2 M particles × 12 steps = 25 M xform evaluations per frame, each with up to 7 variations (sin, cos, sqrt, atan2) plus 4 atomics per splat. Expect about 3–6 ms on a current desktop GPU. Branch on v_ij > 0 and keep at most 3–4 active variations per xform; because each thread picks a random xform, branches diverge, so fewer active variations is the biggest speed-up.
- **Atomics**: four atomics per hit is the bottleneck in the bright core. Option: pack R, G, B into one uint at 10 bits each (count separately) to halve atomic traffic.
- **Sample budget**: flames need more samples than simple attractors because the halo is sparse. Aim for 8–16 hits per output pixel per frame before decay at 1080p (2 M × 12); at 4K use 4 M × 16 or render at 1080p and upscale. The paper's Figure 4 used 9.2 million samples on a 900 × 900 grid ([paper](https://flam3.com/flame_draves.pdf)): with decay 0.9 the live version reaches that order of magnitude per pixel area.
- **Offline vs live**: true flam3 quality (supersampling, full density estimation) is far beyond real time; Electric Sheep frames took about one CPU-hour each ([SIGGRAPH](https://history.siggraph.org/?p=9933)). For hero moments use Route A (pre-rendered HAP/DXV), and use the live engine for reactivity. cuburn shows how far GPU rendering can go for animation ([cuburn](https://github.com/stevenrobertson/cuburn)).
- **Spout/NDI**: send tone-mapped 8-bit output, never raw histograms.
- **Odd aspect ratios**: flames are roughly radial. On 32:9 strips, render two instances side by side (mirrored, or different genomes in the same palette), or zoom in so the arms crop at top and bottom. With symmetry 2 and a 90° camera rotation, many genomes stretch naturally along a strip.
- **Pitfalls**: missing NaN guard (spherical/horseshoe at r = 0 kills particles or draws a streak); linear morph of raw matrices (mid-morph collapse); TAA/auto-exposure in UE; gamma above 3.5 on coarse LED walls (noise); unaudited genomes that fill the frame as a blob.

## Further references

- [Draves and Reckase, The Fractal Flame Algorithm](https://flam3.com/flame_draves.pdf): the full algorithm, variation formulas, colour, log-density, density estimation, symmetry.
- [Orion Lawlor, Real-time GPU nonlinear IFS](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/): deterministic image-based flames in real time, with source and a WebGL port.
- [cuburn by Steven Robertson](https://github.com/stevenrobertson/cuburn): CUDA flame renderer built for animation.
- [Wikipedia: Fractal flame](https://en.wikipedia.org/wiki/Fractal_flame): overview, history, Apophysis and flam3.
