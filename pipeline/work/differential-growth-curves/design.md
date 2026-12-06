# Differential Growth Curves — design

## Look

A single thin, bright loop sits on black. At first it is a small circle or the 1000a logo outline. Then it starts to wrinkle. Its length keeps growing inside a space that does not grow, so it buckles into ruffles. The ruffles fold again and fill the frame with a labyrinth like brain coral, a kale edge or the ruffled rim of Celosia cristata, which Nervous System's Floraform started from ([Parametric House](https://parametrichouse.com/differential-growth-2)). The line never crosses itself. Fresh growth glows warm white and coral at the growth fronts, while older folds cool to teal and fade back. On the kick the front surges forward. On the bass the folds breathe wider and tighter. On a break the whole form freezes and holds like a fossil, then a phrase later it dissolves and a new seed starts. The mood is slow, alive and microscopic: a petri dish on a 10 m wall. There are two readings from the same simulation. **Line**: a plotter or neon stroke, close to Inconvergent's outline drawings ([Inconvergent](https://inconvergent.net/2016/shepherding-random-growth)). **Fill**: the inside of the loop as a solid, leaf-like or cell-like body with a glowing rim. The reference image in words is a brain coral close-up shot from straight above, lit from the inside.

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid #000000, optional very faint radial vignette to #05070A | Normal | 100 % | true black; the LED wall must go dark between folds |
| 2 | Growth simulation | CPU or compute sim of N nodes on a closed loop (attract, repel, split), see technique 1 | — (data, not visible) | — | 60 Hz fixed step, 1–4 substeps per frame |
| 3 | Fill (optional) | inside of the loop, even-odd stencil fill or SDF < 0, gradient by distance to rim | Normal | 0–100 % (fader "fill") | the "leaf / cell" reading; default 0 % |
| 4 | Trail history | previous frames of layer 5, ping-pong feedback with decay | Add (inside the buffer: max(prev·decay, new)) | 0–80 % | plotter-like history strokes, Inconvergent's "position over time" texture |
| 5 | Growth line | the loop drawn as an anti-aliased strip, 1.5–4 px, colour by node age | Normal over 3, Add over 4 | 100 % | the main image; also exported as alpha matte |
| 6 | Front sparks | newly inserted nodes (age < 0.3 s) drawn as 3–6 px dots | Add | 0–100 % (hi-hat) | marks where the line is growing |
| 7 | Container | invisible boundary circle or mask that confines growth, radius pulses with the kick | — (force, not drawn) | — | optional thin ring at 10 % opacity to show the pressure |
| 8 | Post | Bloom → slight blur on trails only → black crush → grain | see compositing | — | keep the line crisp; bloom only the young parts |
| alt | Matte out | layer 5 (and 3) as luma/alpha via Spout | — | — | use as mask or displacement for other footage in Resolume |

## Techniques

**1. Differential line growth (the core sim)**, after Inconvergent's description ([Inconvergent](https://inconvergent.net/2016/shepherding-random-growth)).
Units: the sim canvas is 1000 units tall (aspect-correct width), origin in the centre. Each node stores `pos`, `prev` and `next` indices (or ordered array position), `age` and `growth` weight.
1. **Attraction**: for each node `i`, `a = ((p[prev] + p[next]) / 2 − p[i])`, weight `kAttract` 0.2–0.6 (default 0.4). It keeps the line tight and smooth.
2. **Rejection**: for every other node `j` within radius `R` (8–30 units, default 14): `r += (p[i] − p[j]) / |…| · (1 − d/R)`. Weight `kRepel` 0.4–1.2 (default 0.8). Immediate neighbours are skipped. This replaces collision detection: the line keeps apart only because of this field.
3. **Integrate**: `p[i] += step · (kAttract·a + kRepel·r) + noise`, with `step` 0.5–2 units per substep, and a clamp of the move to ≤ 0.5·R per substep so nothing tunnels through a neighbour. Noise is curl or value noise of amplitude 0–0.5 units, which seeds new folds.
4. **Split**: if `|p[next] − p[i]| > Lmax` (default 0.6·R ≈ 8 units), insert a node at the midpoint. Extra growth: each frame, pick `growthRate · N` random edges (growthRate 0–0.02) and split them too, with probability scaled by curvature `1 − |dot(e_prev, e_next)|` (high curvature grows faster, which is Inconvergent's curvature-weighted variant) and by the node's `growth` weight (audio sectors, technique 4).
5. **Cap**: stop splitting at `Nmax` (CPU 20k–40k, GPU 100k–250k). When the cap is reached, the form freezes. That is the cue to hand over to the reset cycle (Motion).
6. Why it folds: total length grows about exponentially, the repel radius sets a minimum spacing, the container is fixed, so the only way out is buckling. `R` controls fold width on screen; `Lmax / R` controls smooth (0.4) versus jagged (1.0).

**2. Neighbour search (to make it real-time)**
1. All-pairs rejection is O(N²) and dies at around 2k nodes. Use a uniform grid (spatial hash) with cell size = `R`.
2. Each step: compute the cell of every node, counting sort by cell index (count, prefix sum, scatter). On GPU this is three compute passes.
3. For rejection, visit the 3×3 neighbouring cells only. Cost becomes about O(N · k) with k ≈ 6–15 neighbours at equilibrium density.
4. In UE Niagara the equivalent built-in is the Neighbor Grid 3D data interface used from a simulation stage ([Unreal forum thread](https://forums.unrealengine.com/t/how-neighbor-grid3d-grid2d-collection-simulationstage-works-in-niagara/149004)). See the UE recipe for why the split step still lives outside.

**3. Ordered insertion (keeping the loop a loop)**
1. Store the loop as an ordered array. Inserting at the midpoint after node `i` shifts later entries by one. On CPU, rebuild the array once per frame from a list of pending splits (a single O(N) pass), never insert one by one.
2. GPU alternative: keep a linked list (`next` index per node), append new nodes at the end of the buffer, and relink `i → new → old next`. Before rendering, run a list-ranking pass (pointer jumping, log₂N passes) or just rebuild order on CPU every 4 frames if the line is drawn as separate segments, which do not need order.
3. Rendering as separate segments (each node draws a quad to its `next`) removes the need for order entirely. Use this for the GPU path. Order is only needed for the fill and for ribbon renderers.

**4. Growth signal (audio and spatial steering)**
1. Each node has `growth` 0–1, which scales its split probability. Floraform steers form with a spatial growth signal ([Parametric House](https://parametrichouse.com/differential-growth-2)). Here it comes from the music.
2. Sector mode: `θ = atan2(p − centroid)`, map θ to 8–16 bands of the spectrum, `growth = band level`. Only the loud sectors grow, so the form gets lopsided lobes that follow the mix.
3. Field mode: `growth = smoothstep(0.3, 0.7, fbm(p · 0.004 + t · 0.02))`. Slow, natural, lopsided growth with no audio.
4. Mask mode: `growth = luma of an input texture at p` (a logo, a dancer's silhouette over NDI). The line grows into bright areas.

**5. Container**
1. Circle radius `Rc` = 0.45 × screen height by default. For nodes outside, add a force `−(|p| − Rc) · 0.5 · p̂`.
2. Kick: `Rc` drops by 3–6 % for 1 beat and eases back (easeOutCubic). The folds compress and wrinkle more.
3. Variant: container = any alpha mask (signed distance from a jump-flood pass), e.g. the 1000a wordmark, so the coral fills the letters.

**6. Line and fill rendering**
1. Line: per segment, a quad of width `w` (1.5–4 px at output resolution, scale with wall pixel pitch), AA by `alpha = smoothstep(w/2 + 1, w/2 − 0.5, distance to segment)`.
2. Fill: draw a triangle fan from the centroid over the ordered loop into a stencil buffer with invert (even-odd). The loop never self-intersects, so even-odd equals inside. Then draw a full-screen quad where stencil ≠ 0.
3. Rim glow for fill mode: jump-flood the line into a distance field (one pass per log₂ of the resolution, about 11 passes at 1080p), then `glow = exp(−d / 6 px)`.

## Shaders

Render order per frame: S1 (sim, 1–4 substeps) → S2 (line raster) → S3 (fill, optional) → S4 (trail feedback) → S5 (composite + post). Resolutions: sim in its own units; S2–S5 at output resolution (1920×1080 default, up to 3840×2160); S4 can run at half resolution.

**S1 Sim step (compute, or CPU)**
- Purpose: one attract/repel/integrate step plus split marking.
- Inputs: node buffer (pos, next, age, growth), grid buffers (cellStart, cellCount, sortedIndex), uniforms `R, kAttract, kRepel, step, noiseAmp, Lmax, growthRate, Rc, time, seed`, audio bands array.
- Per node: 1) read neighbours `prev`, `next`; 2) attraction to their midpoint; 3) loop over 3×3 cells, sum rejection; 4) container force; 5) curl noise; 6) clamp the move, write the new pos to a second buffer (ping-pong, so all nodes read the old state); 7) if the edge to `next` > Lmax, or random < growthRate · curvature · growth, append to the split list (atomic counter).
- Then a split pass: for every entry, write the new node at index `N + k` at the midpoint, `age = 0`, relink. Raise N by the count, capped at Nmax.
- Output: node buffer B, new N.

**S2 Line raster**
- Purpose: draw the loop.
- Inputs: node buffer, N, uniforms `width, ageFade (s), palette`, `time`.
- Per segment (instanced quad, one per node to its `next`): expand to a quad of `width + 2 px` in screen space. Per pixel: distance to segment → AA alpha; colour from palette ramp at `u = clamp(age / ageFade, 0, 1)`; brightness `1.0` for young, falling to `0.45` for old.
- Output: RGBA16F line target, premultiplied alpha.

**S3 Fill (optional)**
- Purpose: the solid "cell" reading.
- Inputs: ordered node list, stencil.
- Steps: triangle fan to stencil (invert) → full-screen pass where stencil ≠ 0 → colour `fillColor · (0.25 + 0.75 · glow)`, with `glow` from the jump-flood distance to the line.
- Output: RGBA8 fill target.

**S4 Trail feedback (ping-pong A/B)**
- Purpose: history strokes.
- Inputs: previous trail texture, S2 output, uniform `decay` 0.90–0.995 per frame (frame-rate independent: `decay^(dt·60)`), `trailBlur` 0–1 px.
- Per pixel: `prev = sample(prevTrail, uv)` with optional 5-tap blur; `out = max(prev · decay, line · 0.6)`; subtract 1/255 per frame so it really reaches black (no ghost floor on LED walls).
- Output: RGBA16F, half or full resolution.

**S5 Composite and post**
- Order: background → fill (Normal) → trail (Add) → line (Normal) → sparks (Add) → bloom → black crush → grain.
- Bloom on a threshold of luminance 0.7, so only young nodes and sparks bloom. Black crush: `c = max(c − 0.015, 0) / 0.985`. Grain 1–2 %, monochrome.

## Color scheme

| role | hex | use |
|------|-----|-----|
| black | #000000 | background, everything between folds |
| shadow / old growth | #0E3B43 | oldest nodes, trail tail |
| base / mature growth | #0FB5A6 | the bulk of the line (bioluminescent teal) |
| accent / young growth | #FF5A4E | edges 0.5–3 s old, coral |
| highlight / front | #FFE3C2 | brand-new nodes and sparks, warm white |
| fill | #2A0F2E → #6B1F3A | inside of the loop, dark plum to wine, kept low (≤ 40 % luma) |

- Mapping: 4-stop gradient ramp on `age / ageFade`: 0 → #FFE3C2, 0.15 → #FF5A4E, 0.5 → #0FB5A6, 1 → #0E3B43. Alternative: curvature drives a 10 % brightness lift, so tight folds sparkle.
- Over time: the ramp holds through a phrase. On each new seed, rotate the hue of the whole ramp by +30° to +60° (teal/coral → violet/lime → amber/blue), so each growth cycle has its own species colour.
- Monochrome plotter variant: line #F2EDE4 on #000000, no age ramp, trails at 30 %. For LED walls, never use the inverted "ink on paper" version full-frame; a near-white wall is blinding and eats the dynamic range.
- LED walls: black level 0 (crush on), peak only for the front highlight. Keep average picture level under about 25 %. The teal bulk sits at roughly 60 % brightness so the coral front reads as hotter.

## Blending and compositing

- Line over fill in **Normal** so the rim stays clean. Trails and sparks in **Add** because they are light on black and must never darken.
- Inside the trail buffer use **max**, not add, so overlapping history does not burn out to white.
- Feedback mix: decay 0.97 default (about 0.5 s half-life at 60 fps). 0.99+ gives long plotter textures; below 0.92, trails are off in practice.
- As a matte for other footage: export layer 5 (optionally dilated by 2 px) as alpha. In Resolume, put footage above it with blend **Mask** (or use the clip as a **Luma Key** source), so the video shows only inside the line. Or put the fill as a matte: footage appears only inside the growing body.
- As a displacement source: feed the blurred line (Gaussian, 8 px) into a Displace effect on another layer, so the other footage ripples along the folds.
- Post chain in order: bloom (threshold 0.7, intensity 1.2, radius 0.6) → trail-only blur 0.5 px → black crush → grain 1.5 %. No chromatic aberration by default; at most 1 px on drops, otherwise the thin line gets muddy.

## Motion and timing

- Growth speed: node count roughly doubles every 2–8 s at growthRate 0.005–0.02. Tune so the canvas fills in **8 bars** at the set BPM (at 128 BPM: 15 s).
- Camera: slow zoom-in, 1.00 → 1.15 over 16 bars, ease in-out sine. It hides the late-cycle stall, because the viewer keeps diving into finer folds. Optional slow rotation of 2–4° per bar.
- Beat (kick): growthRate × 4 for 120 ms (attack 0, release 250 ms), container radius −4 % eased back over one beat, front highlight flashes.
- Bar: nothing hard. Optionally the noise field's offset jumps once per bar to start new folds in a new place.
- Phrase cycle (16 or 32 bars): grow 8 bars → hold or slow growth 4 bars → **dissolve** 2 bars (trail decay to 0.90, line alpha to 0, or decimate: remove every second node each beat and relax, so the form "ungrows") → **reseed** on the downbeat with a fresh circle, logo outline or 3–7 small loops.
- Drop: reseed exactly on the drop with 5 loops at once, growthRate at max for the first 2 bars, bloom +30 %.
- Break: **freeze** (step = 0, splits off), trails decay away so only the crisp fossil remains, slow zoom continues. On the build, unfreeze with noise rising from 0 to its default.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|----------------------|---------------------------|
| growth | 0–0.02 /frame | 0.006 | how fast the line lengthens; 0 = frozen form | KeyStep 37 fader/knob 1; kick envelope adds ×4 burst |
| fold | 8–30 units (rejection R) | 14 | fold width: small = fine brain coral, large = big lettuce ruffles | knob 2; bass band adds ±20 % (breathing) |
| wobble | 0–0.5 units | 0.15 | noise on nodes; seeds new wrinkles, 0 = smooth and clean | knob 3; hi-hat level adds up to +0.1 |
| jag | 0.4–1.0 (Lmax / R) | 0.6 | smooth curve versus jagged crystalline line | knob 4 |
| trails | 0.90–0.995 decay | 0.97 | plotter history amount | knob 5 |
| reseed | trigger | — | dissolve then a new seed (circle / logo / multi) | BeatStep Pro pad, quantised to next bar; auto every 16 bars |

Extra pads: freeze (toggle), fill (0/100 % fade over 1 beat), seed shape select (3 pads).

## Build recipes

### Resolume Arena

Resolume cannot run this sim natively (no node insertion or neighbour search in its effects), so the sim runs outside and Arena composites it.
- **Source**: a Spout input clip from the sim app (Rust/nannou, TouchDesigner, Godot or UE, see below), with two Spout senders: `DG_Line` (layer 5 + sparks, RGBA) and `DG_Fill` (layer 3, RGBA).
- Layer 1: Solid Color #000000.
- Layer 2: `DG_Fill` clip, blend Alpha, opacity on a fader (default 0).
- Layer 3: `DG_Line` clip, blend Add. Effects in this order: **Feedback** (or a trail ISF) for history, **Bloom** (threshold about 70 %, intensity about 120 %), **Levels** with output black 0 and input black about 4 % as the crush.
- Layer 4 (optional): footage with blend Mask over the `DG_Line` layer, so video shows through the line.
- Group effect: Transform scale, keyframed 100 → 115 % over 16 bars (BPM sync on, ease) for the slow dive.
- Parameter control: the sim's parameters are not in Resolume. Send them via OSC from Resolume dashboard knobs, or map the KeyStep directly to the sim app. Keep Resolume's BPM as master and send it via OSC or Ableton Link if the sim supports it.
- Fallback with no external app: a custom ISF "fake growth" effect, iso-lines of a domain-warped fbm where the octave count rises over a phrase (`line = 1 − smoothstep(0, w, |fbm(p + warp) − 0.5|)`). It looks similar on a wall but has no single continuous loop and no true growth, so call it a lookalike.

### Resolume Wire

Wire is a good place for the post stage, not for the sim.
- Nodes: **Spout Receiver** (`DG_Line`) → **ISF** node with a persistent ping-pong buffer for trails (`out = max(prev · decay, line)`; ISF supports PERSISTENT FLOAT passes) → **Bloom** or a blur + add chain → **Mix** with **Spout Receiver** (`DG_Fill`) → output.
- Second output: the line as alpha matte for an Arena mask layer.
- Exposed parameters: `trails` (decay), `bloom`, `fill`, `lineGain`, `hueRotate` (applied as a hue shift on the coloured line).
- Growth parameters (`growth`, `fold`, `wobble`, `jag`, `reseed`) are sent out from Wire as OSC to the sim app, so one dashboard drives both.

### Unreal Engine 5.7

Two workable approaches.

**A. Sim in C++ (or the external Rust app), render with Niagara ribbons.** Recommended.
- A small C++ actor component runs techniques 1–3 on the CPU at fixed 60 Hz with a uniform grid (20k–40k nodes is practical). After each step it pushes positions, ages and a ribbon link order into a Niagara system through the array data interfaces (`UNiagaraDataInterfaceArrayFunctionLibrary`, Set Niagara Array Vector / Float).
- Niagara system `NS_DiffGrowth`, GPU emitter: Spawn Burst Instantaneous = Nmax at start; Particle Update reads the array at `Particles.UniqueID` (or ExecutionIndex) for position, age and alive flag; dead slots get scale 0.
- **Ribbon Renderer**: Ribbon Link Order = index along the loop, Ribbon Width 0.15–0.5 cm at scene scale (camera-facing), Ribbon ID = loop number for multi-seed. Close the loop by duplicating the first node at the end.
- Material `M_DGLine`: Unlit, Additive, Emissive = gradient ramp (Curve Atlas, row per species) sampled by `Particles.NormalizedAge` passed via Dynamic Material Parameter × emissive strength 3–8 (so bloom catches the front).
- Sparks: a second Sprite Renderer on the same particles, visible only when age < 0.3 s.

**B. Fully GPU in Niagara (advanced).** A GPU emitter with **Neighbor Grid 3D** (one cell deep for 2D) and simulation stages for repulsion ([Unreal forum thread](https://forums.unrealengine.com/t/how-neighbor-grid3d-grid2d-collection-simulationstage-works-in-niagara/149004)). Insertion needs a linked list kept in particle attributes plus a spawn path that runs on GPU, and ribbons need order. Draw segments as sprites stretched to `next` instead of ribbons. Only worth it beyond 50k nodes.

- Post Process Volume: Bloom intensity 1.5, threshold 1.0 (emissive above 1 blooms); Exposure fixed (Min = Max EV100 0), Auto Exposure off; Vignette 0; Film Grain 0.02.
- Trails: render the camera to a Render Target and keep history with a Canvas Render Target ping-pong material (`max(prev · decay, current)`), or simply let Resolume do the trails after Spout.
- **Remote Control** preset: expose `Growth`, `FoldRadius`, `Wobble`, `Jag`, `Freeze` (bool), `Reseed` (function call), `HueShift`, `FillAmount`. Bind via the Remote Control OSC protocol (`/dg/growth` etc.) and the MIDI protocol for KeyStep 37 knobs and BeatStep Pro pads.
- Output: Spout sender (e.g. the Off World Live or Spout2 plugin) with alpha to Resolume; NDI for a collaborator on the network.

### Godot

- Sim: Godot 4 compute shader through `RenderingDevice` (storage buffers for nodes and grid, as in the Shaders section), or a GDExtension in Rust (godot-rust) for the CPU version. Plain GDScript manages only about 2–3k nodes, enough for a sketch but not for a wall.
- Rendering: a `MultiMeshInstance2D` with one quad instance per segment (instance transform = segment midpoint, rotation and length; custom data = age), with a `canvas_item` shader for AA and the age ramp. Alternatively an `ImmediateMesh` triangle strip for the ordered loop.
- Trails: a `SubViewport` (Clear Mode: Never, or two SubViewports ping-pong) holding a `ColorRect` with a shader `max(texture(prev) · decay, texture(line))`. Display it with a `TextureRect` in Add (`CanvasItemMaterial` blend mode Add).
- Fill: `Polygon2D` with the ordered node array (fine up to about 10k points), or the stencil method in a custom pass.
- Exposed uniforms / exported vars: `growth_rate`, `repel_radius`, `noise_amp`, `split_ratio`, `trail_decay`, `line_width`, `hue_shift`, `fill_amount`, plus `reseed()` and `freeze`. Drive them from `InputEventMIDI` (KeyStep CCs) or an OSC addon. Send out through a Spout GDExtension on Windows.

## Audio reactivity

| band | drives | smoothing | threshold |
|------|--------|-----------|-----------|
| kick (40–120 Hz onset) | growth burst ×4, container −4 %, front flash | attack 0 ms, release 250 ms | onset flux > 1.5 × running mean, 150 ms lockout |
| bass level (40–200 Hz RMS) | fold radius ±20 % (breathing) | attack 80 ms, release 400 ms | none; scaled 0–1 by a 4-bar auto-gain |
| mids (200 Hz–2 kHz, 8–16 bands) | per-sector growth weight (technique 4) | attack 50 ms, release 300 ms | gate below 0.1 so quiet sectors stop growing |
| hi-hats (6–12 kHz) | wobble +0.1, spark opacity | attack 10 ms, release 120 ms | gate 0.2 |
| overall loudness (8 bars) | auto-freeze when under −30 dBFS for 2 bars (break detection) | release 2 s | — |

Never map audio straight to `step` or `Lmax`: a jump in step makes nodes tunnel through each other, and the line tangles. Bass on R must also be slow (release ≥ 300 ms), or the whole form shivers.

## Performance tips

- Cost is almost all in the sim. CPU with a grid: about 1–2 µs per node per substep in Rust single-threaded, so 30k nodes × 2 substeps fits a 16 ms frame. Multithreaded (rayon) roughly ×4. GPU compute: 200k nodes under 2 ms on a mid-range card. The quad raster is cheap. Jump flood (fill glow) is about 11 full-screen passes; drop it or run it at half resolution.
- The node cap is a design tool: at 1080p, more than about 40k nodes at R = 14 already fills the frame with sub-pixel folds that alias into grey. Scale R with output resolution (R in sim units, sim canvas 1000 units = screen height), not with node count.
- Line width must respect LED pixel pitch: at most 2 px reads as a flicker on coarse walls. Use 3–4 px and slight bloom there, or render at 2× and downsample.
- Odd aspect ratios (32:9 strips, columns): make the container an ellipse or rounded rectangle matching the canvas, and seed several loops spread along the long axis. A single circle in the middle of a 32:9 wall leaves the ends black for minutes.
- Fixed timestep: the sim must not depend on frame rate. Run 60 Hz fixed with an accumulator. On frame drops, skip substeps rather than raising `step`.
- Numerics: keep positions in float32 within ±1000 units. Reseed rather than letting a form grow forever. Check for NaN after each step (a node with prev = next after a bad relink), and reseed if found.
- Spout: send RGBA with premultiplied alpha, or Resolume Add mode will show dark fringes around the line.

## Further references

- [Inconvergent, Shepherding Random Growth](https://inconvergent.net/2016/shepherding-random-growth) — the attraction / rejection / split rules, the curvature-weighted split probability and the outline-drawing approach this design follows.
- [Inconvergent, Differential Line](https://inconvergent.net/generative/differential-line) — animations of uniform and curvature-weighted growth, and the "position over time" texture used for the trail layer.
- [Entagma, Differential Line Growth](https://entagma.com/differential-line-growth/) — Houdini build with Point Relax and a noise-driven growth field, a good reference for the field mode of the growth signal.
- [Unreal forum: Neighbor Grid3D and Simulation Stages in Niagara](https://forums.unrealengine.com/t/how-neighbor-grid3d-grid2d-collection-simulationstage-works-in-niagara/149004) — how the neighbour grid and simulation stages work together, the basis of UE approach B.
