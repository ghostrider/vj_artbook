# Karl Sims Genetic Images — design

## Look

A full-screen abstract picture that looks like no camera ever saw it: warped gradients, marbled noise, hard colour bands, folded ripples, now and then a spiral. Then it changes, and the next picture is clearly a child of the last one. The fold stays, the bands double, a noise field creeps in from one side. Every bar or phrase the image "breeds" into a sibling and melts into it with a smooth morph rather than a cut. Over a set the audience watches a lineage drift from icy blue folds to molten amber marble and back. This is the motion idea of *Primordial Dance*: changes come from morphing between expressions, not from a moving camera ([Sims](https://www.karlsims.com/primordial-dance.html)). The visual reference is the thumbnail grid on the [Genetic Images page](https://karlsims.com/genetic-images.html): ice, metal, fire and water textures, grids, black-and-white folds. On stage there are two modes. **Single**: one evolving image fills the wall. **Wall**: a 4×4 grid of siblings, a nod to the 16 screens of the 1993 installation, and the performer picks the survivor on a key. The mood is lab-meets-gallery: cool, mathematical, alive, with an early-90s computer-art feel but rendered clean.

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid #050407 | Normal | 100 % | Lifted black. Shows only where the colour stage returns black. |
| 2 | Genome state | 32×20 float texture: parent genome A, child genome B, meta, a 16-entry ancestor ring | (internal buffer) | — | Persistent. Never displayed. |
| 3 | Fitness probe | child genome B rendered at 16×16, reduced to one score | (internal buffer) | — | Rejects flat or noisy children before they are shown. |
| 4 | Evolved image | per-pixel expression-tree interpreter, genetic cross dissolve A→B, colour stage | Normal | 100 % | The main image. |
| 5 | Relief | luminance gradient of layer 4 as a bump map, lit by a slowly rotating light | Multiply (shade) + Add (spec) | 0–60 %, default 35 % | Sims' `bump` / `grad-dir` idea. Gives the "metal / ice" stills their depth. |
| 6 | Sibling wall (optional) | same interpreter, 4×4 tiles, each tile a different child of A | Normal (replaces 4) | 0 / 100 % | Toggled by a mode switch. A 2 px #050407 gutter between tiles. |
| 7 | Echo (optional) | feedback of 4: zoom 1.003, decay 0.85 | Add | 0–20 %, default 0 % | Only for drops. Smears the morph into trails. |
| 8 | Post | soft bloom, then grain, then output levels | see compositing | — | Keep it light. The image is the content. |

## Techniques

**1. Fixed-topology expression tree (the genotype)**
1. Sims' genotypes are Lisp trees of any shape ([1991 paper](https://www.karlsims.com/papers/SimsSiggraph91.pdf)). Live, we cannot recompile a shader every bar, so fix the shape: a complete binary tree of depth 4, with 15 function nodes (indices 0–14, root = 0, children of i are 2i+1 and 2i+2) and 16 leaves (15–30).
2. Each node is one RGBA32F texel. R = opcode seed (0..1), G, B, A = three constants c1, c2, c3 (range −2..2).
3. Opcodes are uniform across all pixels, so the GPU "switch" never diverges. The interpreter is a fixed loop over 31 nodes, cheap enough for every pixel.
4. Variable size is emulated with a **PASS** opcode, which returns its left child unchanged. A tree full of PASS nodes is short, so `complexity` sets the PASS probability (0.60 at complexity 0, 0.05 at 1). This mirrors Sims' slight bias toward shrinking ([1993 paper](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).
5. Every node outputs a vec3. After each node apply a soft limiter, `v = v / (1 + 0.25·|v|)` per channel. Values then stay inside ±4 and deep trees cannot explode into NaN or white.

**2. Function set (16 opcodes, mapped from Sims' list)**
Sims lists +, −, *, /, mod, round, min, max, abs, sin, cos, atan, if, noise, warps, blur, gradients, hsv-to-rgb, kaleidoscope and more ([1993 paper](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)). The live subset, with a = left child, b = right child:
- 0 PASS `a`; 1 ADD `a+b`; 2 SUB `a−b`; 3 MUL `a·b`; 4 DIV `a / (sign(b)·max(|b|, 0.1))`
- 5 MOD `mod(a, 0.2+|c1|)`; 6 MIN; 7 MAX; 8 ABS `|a| − |b|·c1`
- 9 SIN `sin(a·(1+2|c1|) + b)`; 10 COS same with cos; 11 ATAN `atan(a, b)/π`
- 12 IF `a.x > c1 ? b : a·c2` (hard edges); 13 NOISE `vnoise3(a·(1+3|c1|) + b)` (value or simplex noise, 3 channels); 14 BANDS `floor(a·(2+6|c1|)) / (2+6|c1|)` (Sims' `round`, gives the hard colour bands); 15 HSV `hsv2rgb(fract(a.x), 0.6+0.4·b.y, 0.5+0.5·b.z)`
- Opcode groups for the **function mask**: Arithmetic (1–8), Trig (9–11), Logic/Bands (5, 6, 7, 12, 14), Noise (13), Colour (15). The opcode is picked as `enabled[floor(seed·count)]`, so turning a group off changes the "species" without a reseed.

**3. Leaves and coordinate pre-pass (warp and kaleidoscope)**
1. Coordinates: `p = (uv·2 − 1) · vec2(aspect, 1) · zoom`, where zoom runs 0.5–3 (default 1.4).
2. Optional kaleidoscope fold before evaluation (Sims has `kaleidoscope`): `angle = mod(angle, 2π/n)`, mirrored, with n = 0 (off), 3, 4, 6 or 8.
3. Domain warp (stands in for Sims' `warp-rel` / `warped-noise`, which a bottom-up evaluator cannot do per node): `p += warp · fbm(p·1.5 + 0.1·T)`, with 3 octaves and warp 0–1.
4. Leaf types, chosen by the leaf seed: X, Y, radius `|p|`, angle `atan(p.y,p.x)/π`, constant vec3 (c1,c2,c3), noise `vnoise(p·(1+4|c1|))`, T (time leaf `sin(0.25·t·speed + c1)` so it loops), AUDIO (bass, mid, high as a vec3, the "audio-as-gene" variation). Each scalar leaf is broadcast to vec3 with a per-channel offset of `(0, c2, c3)·0.3`, so the channels differ and colour appears.

**4. Mutation and crossover (Sims' seven mutation types, as texel edits)**
These run on the CPU (UE, Godot, Wire) or in the state pass (Arena ISF). For each node i of child B = copy of A, with per-node probability `rate · (31 / activeNodes)` (scaled down for long parents, like Sims):
1. *New random subtree*, weight 0.15: new opcode seed and constants for i and all of its descendants.
2. *Nudge constant*, weight 0.35: `c += gaussian · 0.15`.
3. *Swap function*, weight 0.20: new opcode seed, keep the constants.
4. *Wrap*, weight 0.10: if the node is PASS, give it a real opcode (the old subtree becomes its left child).
5. *Unwrap*, weight 0.12: set the opcode to PASS (lifts the left child up). This weight is above wrap, so shrinking is slightly favoured.
6. *Copy node*, weight 0.08: copy a random other node at the same depth onto i (self-similar repeats).
7. *Mating* (Wall mode, two picks): B = A with the subtree under a random node of depth 1–3 swapped in from the second pick. This is Sims' crossover.

**5. Genetic cross dissolve (the morph)**
1. Sims morphs between related trees by copying matching nodes and interpolating differing ones with a `dissolve` node whose parameter is animated ([1993 paper](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).
2. Here: evaluate the tree once. At node i, if A_i equals B_i, compute it once. If they differ, compute both op_A(children) and op_B(children) and take `mix(·,·, d)`. The children are already dissolved, so the morph flows structurally up the tree.
3. `d = smoothstep(0, 1, (t − t_mutate) / morphDuration)`, with morphDuration = morphBeats · 60/BPM.
4. When d reaches 1, copy B into A. The next mutation writes a new B.
5. Cost: never more than 2× the tree. Typically only 3–6 nodes differ, so about 1.2×.

**6. Selection: performer, beat, or fitness filter**
1. Without selection the result drifts into generic noise (research note), so every child passes a **fitness probe** before it is shown.
2. Render B at 16×16 over the frame and compute luma mean μ, standard deviation σ, and neighbour-difference energy E (the mean absolute difference to the right and lower neighbours).
3. Reject if σ < 0.08 (flat), E/σ > 0.9 (white noise), μ < 0.06 or μ > 0.94 (blank). Re-roll B with a new mutation seed, at most 8 tries (one per frame). If all 8 fail, keep A and try again on the next trigger. This mirrors Sims discarding slow expressions before display.
4. Selection modes: **Auto** (every trigger breeds one child of A), **Pick** (Wall mode: keys 1–16 or 1–4 make that tile's genome the new A), **Revert** (pop the ancestor ring and morph back to the previous image).
5. Ancestor ring: 16 genomes. Each accepted A is pushed. A "favourite" slot (one extra row) is stored on a long-press and can be recalled at the end of the set.

## Shaders

Render order per frame: **P0 State → P1 Probe → P2 Score → P3 Evolve (or P3w Wall) → P4 Relief → P5 Post**.

**P0 State (genome memory)** — 32×20 RGBA32F, persistent, ping-pong (two buffers, or an ISF `PERSISTENT` + `FLOAT` pass)
- Inputs: previous state, `mutateTrigger` (float 0..1), `revert` and `pick` (events or floats), `pickIndex`, `rate`, `complexity`, `funcMask`, `seedJump`, TIME, the P2 score of the last frame.
- Rows: 0 = A (31 texels + texel 31 meta), 1 = B, 2 = meta (t_mutate, generation, ring head, previous trigger value, retry count, status), 3–18 = ancestor ring, 19 = favourite.
- Per texel: detect a rising edge (`trigger > 0.5` and the stored previous value ≤ 0.5). On an edge, row 1 = mutate(row 0) using the hash `h(generation, i, retry)`, and set status = "probing". If status is probing and the score from P2 fails, re-mutate with retry+1. If it passes, status = "morphing" and t_mutate = TIME. When d ≥ 1, push A to the ring, A = B, status = "idle".
- On CPU hosts (UE, Godot) this pass is replaced by script logic that writes the same 32×20 texture.

**P1 Probe** — 16×16 RGBA16F
- Inputs: P0 row 1 (genome B), the same leaves and warp as P3, with t frozen at t_mutate.
- Per pixel: run the interpreter for B only and write the luma.

**P2 Score** — 1×1 RGBA32F
- Inputs: P1.
- Reads all 256 texels in a loop and computes μ, σ and E. Writes `(μ, σ, E, pass ? 1 : 0)`.

**P3 Evolve** — output resolution (or 0.75× on 4K walls), RGBA16F
- Inputs: P0 rows 0 and 1, d (computed from the meta row and TIME), zoom, warp, kaleido n, speed, audio vec3, palette (5 colours), `colourLock`.
- Per pixel: 1) coordinates, fold, warp (technique 3). 2) Evaluate the 16 leaves for A and B (dissolve where they differ). 3) Loop over nodes 14 → 0 bottom-up, keeping values in a 31-entry vec3 array, applying the op, the dissolve and the limiter. 4) Root value r (vec3) → colour stage (see Color scheme). 5) Write rgb and put luma in alpha for P4.

**P3w Wall** — same as P3, but `tile = floor(uv·4)`, local uv = `fract(uv·4)`, and genome = A mutated with the seed `h(generation, tileIndex)`. The mutation runs in-shader per tile from the hash, so no extra state rows are needed. A 4×4 wall costs the same as one full-screen image.

**P4 Relief** — same resolution as P3
- Inputs: P3, `relief`, light angle `θ = 0.1·t`.
- Per pixel: `g = (L(x+1) − L(x−1), L(y+1) − L(y−1))`. Normal `n = normalize(−g·8, 1)`. Shade `s = 0.55 + 0.45·max(dot(n, l), 0)` with `l = normalize(cos θ, sin θ, 0.8)`. Specular `pow(max(dot(reflect, view), 0), 24)·0.3`. Output `mix(c, c·s + spec·#F4EEDC, relief)`.

**P5 Post** — see Blending and compositing.

## Color scheme

| role | hex | use |
|------|-----|-----|
| shadow / black level | #050407 | background, lowest ramp stop |
| base deep | #12305C | "ice" blue, lower ramp |
| base mid | #2C9C9A | teal, the water textures |
| accent | #E2A33C | amber, the fire and metal textures |
| hot accent | #D8432E | vermilion, used sparingly at the BANDS edges |
| highlight | #F4EEDC | bone white, the top ramp stop and the relief specular |

- **Free mode** (`colourLock` = 0): the root vec3 is used as Sims did. `rgb = 0.5 + 0.5·r`, then gamma 1.0. If the tree has an HSV node, its colour comes through as-is. Wild and authentic, but it may clash with the show.
- **Locked mode** (`colourLock` = 1, the default): `k = fract(0.5 + 0.5·r.x + 0.15·r.y + paletteShift)`, then a 5-stop ramp #050407 → #12305C → #2C9C9A → #E2A33C → #F4EEDC, with #D8432E mixed in where `|r.z| > 0.85` (thin hot seams). The structure evolves freely, but the colour always belongs to the set. This is the research's "colour-locked evolution" variation.
- In between: `mix(free, locked, colourLock)`.
- Over time: `paletteShift` drifts at 0.002 per beat (one full cycle in about 8 minutes at 128 BPM). On a phrase change, swap to an alternate ramp: "black-and-white folds" #000000 → #F2F2F2 with hard BANDS, for breaks.
- LED walls: black level 0.02 (no pure black, so modules do not look dead). Clip highs at 0.92 so the bone white does not burn. Contrast +10 % in post. Avoid full-saturation vermilion over large areas, because red LEDs bloom on camera.

## Blending and compositing

- Layer 4 sits Normal over the background. The evolved image is opaque by design.
- Relief (P4) is applied inside the same pass: shade in Multiply terms, specular in Add. In Arena, reproduce it with a duplicated layer: Emboss-like effect, Multiply at 35 %.
- Sibling wall replaces layer 4 (Normal, 100 %). Do not blend the two: half-visible grids look like a mistake.
- Echo (optional): feedback of the final image, zoom 1.003, decay 0.85, Add at 0–20 %. Use only on drops. Set it to 0 % before a morph to the "black-and-white" ramp.
- Use as a matte: the luma of layer 4 can drive a Luma Key or displacement on footage in another layer ("layering" note in the research). BANDS-heavy species make the best mattes.
- Post chain, in order: 1) soft bloom, threshold 0.75, intensity 0.6, radius 12 px at 1080p; 2) film grain, amount 0.03, size 1 px, so the smooth gradients do not band on 8-bit LED processors; 3) levels: in-black 0.0 → out-black 0.02, out-white 0.92. No chromatic aberration: it muddies the hard bands that carry the look.

## Motion and timing

- **Continuous**: the T leaf loops at `0.25·t·speed` rad/s (speed 0–2, default 0.5). The domain warp drifts at 0.1·t. The relief light turns at 0.1 rad/s. All of this is slow breathing. The structure does not change.
- **Generations**: one mutation per bar by default (BPM-synced trigger). Options are 1 beat (frenzy), 2 bars, 4 bars (calm) or manual only.
- **Morph**: morphBeats 0.5–16, default 2. smoothstep easing (ease-in-out). A morph longer than the generation interval is clamped to 90 % of it, so a morph always ends before the next trigger.
- **Phrase (8 or 16 bars)**: increase mutation rate ×2 for one generation (a bigger jump), and shift the palette by one ramp stop.
- **Drop**: complexity +0.3, rate 0.45, morphBeats 0.5, echo 15 %, generations every beat for 4 bars. Then return to every bar.
- **Break**: freeze (no triggers), morphBeats 16, switch to the black-and-white ramp, relief 60 %. Or go to Wall mode and pick live, so the audience sees the "selection" moment.
- **Revert** at the end of a build: morph back to the favourite genome over 4 beats. A lineage that "comes home".

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|------------------------|-----------------------------|
| Mutate | trigger | — | breeds the next child, which morphs in | BPM sync 1 bar; or a BeatStep Pro pad; or the kick (see Audio) |
| Mutation rate | 0.02–0.6 | 0.18 | how different the child is: 0.05 is a subtle sibling, 0.5 a new species | KeyStep knob 1 (CC) |
| Complexity | 0–1 | 0.5 | PASS probability, so the tree goes from simple gradients to dense marble | KeyStep knob 2 |
| Morph | 0.5–16 beats | 2 | length of the genetic cross dissolve | KeyStep knob 3, quantised to 0.5/1/2/4/8/16 |
| Warp | 0–1 | 0.3 | domain warp under the whole tree, from liquid to static | bass envelope + knob 4 offset |
| Colour lock | 0–1 | 1 | from free Sims colour to the show palette | fader; 1 for most of the set |
| (buttons) Revert / Favourite / Wall / Pick 1–16 | events | — | lineage control | BeatStep Pro pads 1–4 = revert, favourite store, favourite recall, wall toggle; KeyStep keys C3–D#4 = pick tile 1–16 |

## Build recipes

### Resolume Arena

- **Core: one custom ISF source**, "GeneticImages.fs", with passes P0 (`PERSISTENT`, `FLOAT`, 32×20), P1 (16×16), P2 (1×1), P3 (full res, `FLOAT`). ISF supports multi-pass with persistent float buffers ([ISF spec](https://docs.isf.video/ref_json.html)). Inputs: `mutateTrigger` (float), `rate`, `complexity`, `morphBeats`, `bpm` (float, set to the composition BPM via the dashboard), `warp`, `zoom`, `colourLock`, `paletteShift`, `relief`, `kaleido` (long: 0/3/4/6/8), `wall` (bool), `pickIndex` (long 0–16, 0 = none), `revert` (event), `audioBass` / `audioMid` / `audioHigh` (floats), `funcMask` (five bools: Arith, Trig, Logic, Noise, Colour).
- Triggers as **floats** with rising-edge detection in P0. Arena can then drive them from BPM-synced parameter animation (Pulse, 1 bar), audio analysis, or MIDI, which is more flexible than event buttons.
- Layer 1: Solid Color #050407. Layer 2: GeneticImages source. On it: Bloom (threshold ~0.75, low intensity), then a grain effect, then Levels / Brightness-Contrast for the 0.02/0.92 output range.
- Audio: on `audioBass`, use Arena's parameter audio analysis (FFT, low band), attack fast, release ~250 ms. Map `warp` the same way with a small range (0.25–0.55).
- Layer 3 (optional echo): a duplicate of layer 2 via a Layer Router source or the same clip, with a Feedback-type effect, Add at 0 %. Raise it on drops through a dashboard fader.
- Matte use: put footage above and use Arena's Luma Key effect, or set the layer to a mask mode, fed by layer 2.
- Wall mode: map the composition through Advanced Output. With a real 16-screen setup, the 4×4 tiles can be sliced one per screen (the "Sims wall" variation).

### Resolume Wire

Wire is the better home for the genome logic, because it has state and CPU-side math, and the shader then only interprets.
- **Clock**: BPM/transport → bar trigger → a selector (1 beat / 1 bar / 2 bars / 4 bars) → Mutate event.
- **Genome store**: a 31×4 float array for A and one for B, plus a 16-slot ancestor list (Wire array / list nodes). Mutation: for each node, Random → compare with rate → choose a mutation type by weighted random (technique 4) → write.
- **Upload**: pack A and B into a 32×20 float texture (texture-from-array, or one row of 31 vec4 per genome passed as shader inputs) → the shader node running the P3 interpreter, imported from the same ISF file.
- **Fitness**: render P1 at 16×16 → read back luma (texture-to-array or average nodes) → μ, σ, E → if it fails, loop to re-mutate (cap 8 per frame chain).
- **Morph**: on accept, store t_mutate → `d = smoothstep(0,1,(t − t_mutate)/(morphBeats·60/BPM))` → shader input. When d = 1, A ← B, push to the ring.
- **Audio**: audio input → FFT → three band averages → smoothing (attack 10 ms, release 250 ms) → `audioBass/Mid/High`. Kick: a low-band threshold with a 1-beat holdoff → Mutate, when "kick mode" is on.
- **Exposed parameters** (patch inputs → Arena dashboard): Mutate, Rate, Complexity, Morph, Warp, Colour lock, Revert, Favourite store/recall, Wall, Pick (int), Func mask.
- Node names differ between Wire versions; search the node browser by keyword (BPM, Random, Array, FFT, Smooth, Shader).

### Unreal Engine 5.7

- **Genome logic in Blueprint (or C++)**: an actor `BP_GeneticImages` holds A, B, the ancestor ring and the favourite as arrays of `FLinearColor` (31 each), and has functions `Mutate()`, `Revert()`, `Pick(int)`, `StoreFavourite()`, `RecallFavourite()`. Each frame it writes A and B into a 32×20 RGBA32f render target or texture. It sends d, time and the parameters through a **Material Parameter Collection** (MPC_Genetic).
- **Material M_GeneticImages** (Unlit, used in `Draw Material to Render Target` into RT_Image at output res, or on a full-screen plane, or as a Post Process Material): `TexCoord` → aspect / zoom → kaleido fold (math nodes) → warp (Noise node or a 3-octave fbm via Material Function) → **Custom** node containing the interpreter loop (reads the genome RT with Texture Object input + `Load`/point sampling, 31 iterations, opcode switch). → Root vec3 → palette ramp (a 5-stop Curve Atlas, `CurveAtlasRowParameter`, or a 1D gradient texture with `Lerp` from Free colour by `ColourLock`).
- **Relief**: a second material in `Draw Material to Render Target`, sampling RT_Image with ±1 texel offsets (or use DDX/DDY on luma in the same pass for a cheaper but blockier result).
- **Fitness**: draw the B-only variant into RT_Probe 16×16, then `Read Render Target Raw` in Blueprint (only on a trigger, at most 8 times, so the readback stall stays negligible). Compute μ, σ, E in Blueprint.
- **Post**: Post Process Volume (unbound): Bloom method Standard, Intensity 0.4, Threshold 0.8; Film Grain intensity 0.03; Exposure fixed (Manual, so auto-exposure does not pump on BANDS-heavy children).
- **Remote Control**: a preset `RC_Genetic` exposing Rate, Complexity, MorphBeats, Warp, ColourLock, PaletteShift, Relief, WallMode, and the functions Mutate, Revert, Pick (int 1–16), StoreFavourite and RecallFavourite. Bind MIDI (KeyStep CCs, BeatStep pads, KeyStep notes for Pick) and OSC from Resolume or Wire (so Arena's BPM clock triggers Mutate).
- **Audio**: Audio Synesthesia (ConstantQ or Loudness, real-time) or Audio Capture → band values → MPC `AudioBass/Mid/High`. Alternatively receive bands from Resolume via OSC.
- **Output**: send RT_Image (or the final viewport) to Resolume through a Spout sender plugin, or to the network via the NDI SDK plugin for Unreal. Render at the LED-wall raster, not the editor viewport size.
- Niagara is not needed here. An optional extra: spawn a sprite grid sampling RT_Image to make the evolved picture into a particle field.

### Godot

- **Display**: a `ColorRect` (full rect) with a `ShaderMaterial` (canvas_item shader) running the P3 interpreter. Uniforms: `sampler2D genome` (filter_nearest, the 32×20 genome texture), `float dissolve`, `float zoom`, `float warp`, `int kaleido`, `float colour_lock`, `float palette_shift`, `float relief`, `vec3 audio`, `sampler2D palette` (a 256×1 gradient, `GradientTexture1D`), `bool wall`, `float time_speed`.
- **Genome**: a GDScript node keeps A, B, the ring and the favourite as `PackedFloat32Array`. On mutate it rebuilds an `Image` (FORMAT_RGBAF, 32×20) and calls `ImageTexture.update()`.
- **Fitness**: a `SubViewport` (16×16, `UPDATE_ONCE` on each trigger) with the same shader on B only. Then `get_texture().get_image()` → compute μ, σ, E in GDScript. Retry up to 8 times.
- **Relief and echo**: render the main shader into a `SubViewport` at output res. A second `ColorRect` samples its `ViewportTexture` for relief and post. For echo, a ping-pong pair of SubViewports (`CLEAR_MODE_NEVER`).
- **Bloom**: `WorldEnvironment` glow (canvas glow, HDR 2D on), intensity 0.6, bloom threshold 0.75.
- **Control**: map MIDI via `InputEventMIDI` (Godot supports MIDI input on desktop) and OSC through a GDScript UDP listener. Audio via `AudioEffectSpectrumAnalyzer` on the input bus.

## Audio reactivity

| band | Hz | drives | smoothing | threshold / notes |
|------|----|--------|-----------|------------------|
| Kick | 40–120 | Mutate trigger (kick mode) | none (onset) | onset > 1.4× running mean, then 1-beat holdoff (2 beats if morph ≥ 2) so the image is never always halfway through a morph |
| Bass envelope | 40–200 | `warp` +0..0.25; AUDIO leaf `.x` | attack 10 ms, release 250 ms | gives "breathing" without changing the structure |
| Mids | 300–2000 | T-leaf speed ×(1 + 0.5·mid); AUDIO leaf `.y` | attack 40 ms, release 400 ms | slow drift with the harmonic density |
| Highs | 4–12 kHz | `paletteShift` jitter ±0.02; AUDIO leaf `.z`; relief specular +0.2 | attack 5 ms, release 120 ms | hats sparkle on the relief seams |
| RMS (long) | full | complexity +0..0.2 | attack 2 s, release 6 s | busier sections grow more complex trees |

- AUDIO leaves only appear if the genome picked them. That is the "audio-as-gene" idea: some species dance to the music, others ignore it, and selection decides.
- Gate all audio drive below −45 dBFS, so silence leaves the last image still and clean.

## Performance tips

- Cost of P3 at 1080p: 31 nodes, about 1.2× with dissolve, a few NOISE nodes (each 3 value-noise lookups). Roughly the cost of a 6-octave fbm shader. Fine on any discrete GPU. NOISE-heavy trees are the worst case: cap NOISE at 6 nodes when mutating (re-roll if there are more).
- P0–P2 are negligible (under 700 texels in total). P3w Wall costs the same as P3.
- On 4K or very wide LED walls, render P3 at 0.75× and upscale bilinear. BANDS and IF edges then soften slightly, which looks better on LED than aliased steps anyway. Do not go below 0.5×: the hard bands turn to mush.
- Aspect: always multiply x by the aspect ratio before evaluation, or every species stretches. For ultra-wide (e.g. 6:1) walls, consider zoom 0.8 so the centre of interest (|p| ≈ 0) does not become a tiny band in the middle. Or tile Wall mode as 8×2 instead of 4×4.
- Precision: use 32-bit float textures for the genome. With 8-bit, the constants quantise and nudge mutations do nothing. Use a sine-free hash for opcode picking, because `fract(sin(x)·43758)` differs between GPU vendors and the same seed would grow a different species on the show machine.
- Flicker risk: IF and BANDS nodes driven by audio can flip whole regions per frame. Keep audio on smoothed bands, never raw FFT bins, in those constants.
- Keep a "safe genome" bank (the favourite plus 3 pre-bred lineages saved as small text/JSON files) to load at show start. Evolution from random takes 10–40 generations to get good ([1991 paper](https://www.karlsims.com/papers/SimsSiggraph91.pdf)), which is too slow to do cold on stage.

## Further references

- [Karl Sims: Artificial Evolution for Computer Graphics (SIGGRAPH '91)](https://www.karlsims.com/papers/SimsSiggraph91.pdf): expression-tree genotypes, mutation, mating, population sizes and generation counts.
- [Karl Sims: Interactive Evolution of Equations for Procedural Models](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf): the full function list, the seven mutation types, the genetic cross dissolve, and appendix expressions for reproducing the figures.
- [Huizinga, Stanley, Clune: The Emergence of Canalization and Evolvability in an Open-Ended, Interactive Evolutionary System (Picbreeder)](https://arxiv.org/abs/1704.05143): a later, web-based descendant of interactive image evolution, with lineages bred by many users.
- [OleksiyAlsaadi/Evolving_Math_Artwork](https://github.com/OleksiyAlsaadi/Evolving_Math_Artwork): a small open-source random expression-tree image generator inspired by Sims, useful for checking what raw random trees look like before filtering.
