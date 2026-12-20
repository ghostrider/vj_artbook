# Flow Field Curves — design

## Look

Thousands of thin, parallel strands cover the wall. They bend around each other like combed hair, wind in a field of grass, or contour lines on a map, and they never cross. This is the look of Tyler Hobbs's flow-field essay and of the bands in his Fidenza series ([Hobbs, Flow Fields](https://tylerxhobbs.com/words/flow-fields); [Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)). The default "Ink" look puts cream and a few accent colours (vermilion, ochre, cobalt) on near-black. The colours sit in separate regions, so the whole image reads like a woven textile seen from close by. The field drifts slowly, so the swirls breathe and travel across the wall over many bars. Short strands look furry; long ones look like liquid. On the kick, the angles snap for a moment into a rigid 45° grid, so the image goes from organic to architectural and back. On the 4-bar downbeat the noise is re-seeded with a one-beat crossfade, and the swirls rearrange themselves. On the drop, the strands become thick Fidenza-like ribbons with a new palette. On a break, the image empties to sparse dots that slowly draw their lines across the dark. The mood is calm, precise and handmade, closer to a plotter drawing than to a light show.

## Layer stack

Fragment-only design. Everything below runs as one multipass ISF (in Resolume Wire) or as the equivalent material and render-target chain in UE or Godot. Particle variants (Niagara, GPUParticles2D) replace P2 and are described under Build recipes.

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid palette `bg` (Ink: #0B0B0F) or optional footage | Normal | 100 % | "Paper" palette background capped at about 70 % luminance on LED |
| 2 | Field (P0, not visible) | angle field from fBm noise, rotation, angle snapping and obstacle bending, stored as unit vector (cos θ, sin θ) | — | — | 1/4 resolution, RG16F, persistent for the re-seed crossfade |
| 3 | Strands (P1) | line integral convolution (LIC) of a sparse seed texture along the field, with strand-ID colouring | Normal over bg (alpha = strand mask) | 100 % | main image; full resolution |
| 4 | Draw trails (P2) | persistent buffer, semi-Lagrangian advection of injected dots along the field, decays each frame | Add over layer 3 | 0–100 % (`draw` mix) | the "lines grow" mode for breaks and intros |
| 5 | Obstacle / logo mask (optional) | white logo on black, as SDF-ish blurred mask | feeds P0 (bends field) and P3 (cut-out) | — | Hobbs lists objects that distort the grid as a technique ([essay](https://tylerxhobbs.com/words/flow-fields)) |
| 6 | Composite (P3) | palette mapping, band edge shading, paper grain | output | 100 % | — |
| 7 | Post | Bloom (small), optional Hue Rotate on palette change | effects on the layer | — | bloom threshold 0.8, keep it subtle; this is a line look |

## Techniques

**1. The angle field (Hobbs's grid, done per texel)**
1. Work in aspect-correct units: `p = (uv − 0.5) · vec2(aspect, 1)`, so field cells are square on any wall shape.
2. Hobbs fills a grid of angles with Perlin noise mapped from 0..1 to 0..2π, with spacing about 0.5 % of image width ([essay](https://tylerxhobbs.com/words/flow-fields)). Here each P0 texel is one grid cell (P0 at 1/4 res of 1920 px gives 480 cells, about 0.2 %; bilinear sampling smooths between them).
3. `n = fbm(p · scale + seedOffset + vec2(0, t · drift))`, 3 octaves, lacunarity 2.0, gain 0.5, normalised to 0..1.
4. `θ = n · 2π · turbulence + rotation`. Turbulence 0.3 gives gentle parallel waves, 1.0 the classic swirls, 2.0+ tight eddies and spirals.
5. Snap: `θq = round(θ / (2π / N)) · (2π / N)`, with N = 8 (π/4 steps) or N = 20 (π/10 steps), both from the essay. Final `θ' = mix(θ, θq, snap)`. Interpolating the angle directly is fine here, because both values are close.
6. Store `(cos θ', sin θ')`, not θ. Bilinear filtering of a raw angle breaks at the 0/2π wrap and creates hard seams; vectors filter cleanly.

**2. Re-seed crossfade**
1. Keep two seed offsets, A (current) and B (next). On the re-seed trigger, pick B = A + random vec2 in [10, 100].
2. Compute both fields in P0 and mix the vectors: `v = normalize(mix(vA, vB, k))`, with k eased 0 → 1 over 1 beat (smoothstep).
3. When k reaches 1, copy B into A and set k = 0. Without the crossfade a re-seed is a hard cut, which looks like a glitch rather than a rearrangement.

**3. Strands by line integral convolution (gather, no particles)**
LIC images a vector field by averaging a texture along each pixel's streamline ([Cabral and Leedom, SIGGRAPH 1993](https://history.siggraph.org/?p=118617); [Wikipedia: LIC](https://en.wikipedia.org/wiki/Line_integral_convolution)). Because all pixels on one streamline see the same samples, the strands are parallel and never cross, the same property Hobbs relies on.
1. Seed texture S: a sparse dot pattern, not white noise. Divide the screen into cells of `spacing` px (default 6 px), put one dot per cell at a hashed position, keep it only if `hash(cell) < density`. Dots give separated strands with dark gaps; white noise gives a grey, fuzzy LIC.
2. Per pixel, trace forward and backward K steps (K = `length`, 8–48 each way), step h = 1.5 px (about 0.08 % of 1920, inside Hobbs's range of 0.1–0.5 % at 4K and just below it at HD). Each step: `x += h · field(x)`, second-order midpoint (RK2) so curves do not drift off in tight spirals.
3. Accumulate `sum += S(x) · w(i)`, with a Hann window `w(i) = 0.5 + 0.5 · cos(π · i / K)` so strand ends taper softly instead of cutting.
4. Strand mask: `m = smoothstep(lo, hi, sum / Σw)`, with `lo = 0.02`, `hi = 0.08` (tune per density). This turns the soft LIC into crisp lines 1.5–3 px wide.
5. Strand ID for colour: remember the position `xb` at the backward end of the trace. `id = hash(floor(xb / band))`, with `band` in px. Small band (8 px) gives short, furry multi-colour segments; large band (120 px) gives long regions of one colour that follow the flow, the "few colours, separated regions" look.

**4. Fidenza-like bands (the drop mode)**
1. Raise `spacing` to 24–40 px and `density` to 1.0, so strands lie close and regular.
2. Widen the mask: `hi` down to 0.03, and add a small blur (Gaussian 2 px) on S, so each strand becomes a 10–20 px ribbon.
3. Darken the ribbon edge: `edge = 1 − smoothstep(0.6, 1.0, m_raw / max)` multiplies colour by 0.75 at the border, which reads as separate bands touching, not a blur.
4. Split-colour ends (Fidenza has them, [Fidenza](https://tylerxhobbs.com/fidenza)): if `hash(id + 7) < 0.25`, switch to a second palette colour where the trace index of the strongest sample is in the forward half. This is an approximation, not Hobbs's algorithm; he draws discrete curves with collision checks, which a gather shader cannot do exactly.

**5. Draw mode: advection trails**
1. P2 is a persistent float buffer. Each frame: `T(x) = T_prev(x − h_d · field(x)) · decay`, with `h_d = speed · dt` (60–400 px/s) and decay 0.985 per frame at 60 fps (half-life about 0.75 s).
2. Inject: where `hash(floor(x / spacing), floor(t · injectRate)) > 1 − dots`, add a 2 px disc of value 1. New dots appear and are carried along the field, drawing curves as they go.
3. Store the strand ID colour index in G, so trails pick up the same palette regions as P1.
4. This is the semi-Lagrangian step used in GPU fluid advection: a gather, so it runs in a fragment shader. It is the fragment-only stand-in for Hobbs's "step a short distance and repeat".

**6. Obstacles that bend the field (variation)**
1. Blur the logo mask (Gaussian 20–40 px) to get a smooth height `L`, take its gradient `g` by central differences.
2. Tangent `tng = vec2(−g.y, g.x)`. `v = normalize(mix(v, normalize(tng), clamp(|g| · bend, 0, 1)))`. Strands now flow around the logo outline.
3. Optionally cut strands inside the logo (`m *= 1 − L_sharp`) so the logo reads as an empty shape the field avoids.

## Shaders

Render order per frame: P0 → P1 → P2 → P3. Only P0 (seed state) and P2 (trails) need to keep state.

**P0 Field**
- Purpose: angle field as unit vectors.
- Inputs: `TIME`, `TIMEDELTA`, uniforms `scale` (0.5–8), `turbulence` (0–3), `rotation` (rad), `drift`, `snap` (0–1), `snapSteps` (8 or 20), `seedA`, `seedB`, `seedMix`, optional `logo` image, `bend`.
- Per pixel: aspect-correct p; two fBm lookups (A and B); angle, rotation, snap; vectors mixed and normalised; obstacle bend.
- Output: `field`, $WIDTH/4 × $HEIGHT/4, FLOAT. Stored in a target so P1 and P2 read the same field ([ISF multipass reference](https://docs.isf.video/ref_multipass.html)).

**P1 Strands (LIC)**
- Purpose: the main strand image.
- Inputs: `field` (linear filtered), uniforms `spacing`, `density`, `length` (K), `band`, `ribbon` (0–1, blends Technique 3 settings to Technique 4).
- Per pixel: generate S procedurally (no texture: hash the cell of the sample point, distance to the hashed dot, `S = 1 − smoothstep(r0, r1, d)` with `r1` growing with `ribbon`); RK2 trace both ways, K steps; windowed sum; mask m; strand id from backward end; edge factor.
- Output: `strands`, full res, RGBA16F: R = mask, G = id (0..1), B = edge factor, A = split flag.

**P2 Trails (persistent)**
- Purpose: draw mode.
- Inputs: `field`, `trails` (previous frame), uniforms `speed`, `decay`, `dots`, `clear` (event).
- Per pixel: back-trace one step, sample previous, multiply by decay, inject dots, write. On `clear`, write 0.
- Output: `trails`, full res (or 1/2 res at 4K), PERSISTENT, FLOAT.

**P3 Composite**
- Purpose: colour and output.
- Inputs: `strands`, `trails`, uniforms `palette` (0–3), `draw` (0–1), `grain` (0–0.05), `bg` colour.
- Per pixel: colour = palette[ floor(id · 5) ] (5 strand colours per palette, weighted so colour 0 covers about 50 %, colours 1–4 the rest); multiply by edge factor; `out = mix(bg, colour, m)`; add `trails.r · colour(trails.g) · draw`; add grain `(hash(uv, frame) − 0.5) · grain`.
- Output: final RGBA8 at canvas resolution.

## Color scheme

Hobbs notes that short curves keep colour regions separate and long curves blend them ([essay](https://tylerxhobbs.com/words/flow-fields)); the palettes below are designed for few, clearly separated colours. They are design choices, not Fidenza's actual palettes.

| palette | bg (shadow) | base (≈50 %) | accent 1 | accent 2 | accent 3 | highlight |
|---------|-------------|--------------|----------|----------|----------|-----------|
| Ink (default) | #0B0B0F | #E8E2D0 cream | #E0533A vermilion | #F2B33D ochre | #2F6FB5 cobalt | #FFFFFF |
| Paper | #B8AF9E (dimmed warm paper) | #1E2A38 ink | #C8442E red | #E7A93B yellow | #3F7F74 teal | #F4EDE0 |
| Mono | #000000 | #0FD3E0 cyan | #0A8C96 dark cyan | #0FD3E0 | #7FF6FF | #FFFFFF |
| Ember (drop) | #0A0604 | #F26A1B orange | #FFD27A gold | #8E1E12 oxblood | #F7F1E5 bone | #FFFFFF |

- Mapping: discrete lookup by strand ID, never a gradient across the strand. Discrete colours are what makes the textile look.
- Over time: palette is fixed within a phrase. Switch palettes only on a drop or a 16-bar phrase start, as a 1-beat crossfade between the two lookups (or a hard cut on the drop).
- Black level: Ink and Mono use near-black backgrounds; keep bg at or above #0B0B0F on LED walls that crush blacks, so the empty space still reads as a surface. Paper is a full-brightness image; dim it to about 70 % luminance (the hex above), or it becomes a glaring white wall with high power draw.
- Contrast: strands at full palette value, bg at 4–8 % luminance. No gamma tricks needed; thin lines need contrast, not glow.

## Blending and compositing

- P3 composites strands over the bg with the mask as alpha (Normal). Additive would brighten crossings, but strands do not cross, so Normal keeps colours true.
- Trails (P2) are added on top (Add), so a growing line brightens where it meets a static strand. In Paper mode use Multiply instead, so trails read as ink on paper.
- Over footage: put the flow layer in Resolume on top of a video layer with blend mode Multiply (Paper palette, dark strands on footage) or Add (Ink palette on dark footage). For a mask, render P1 mask only (white on black) and use it as a Luma Key matte for the video layer.
- Feedback mix: only in P2, through `decay` (0.95–0.995). There is no global feedback; global feedback would smear the crisp strands.
- Post chain in order: (1) Bloom, threshold 0.8, small radius, intensity 0.3–0.6, only to lift the highlight colour; (2) grain 1–3 % in P3 for a printed feel; (3) no chromatic aberration and no sharpen, both make thin parallel lines shimmer on LED.

## Motion and timing

- Drift: field offset moves at `drift` = 0.02–0.2 noise units per second. Lock it to tempo: at 128 BPM, one noise unit per 8 bars (drift ≈ 0.067/s) looks slow and alive.
- Rotation: one full turn per 32 bars by default, so the dominant direction slowly sweeps.
- Kick: `snap` jumps to 1.0 and decays to 0 over 1 beat (exponential, half-life 120 ms). The image ticks into a 45° grid and relaxes back.
- Bar / phrase: re-seed with a 1-beat crossfade every 4 bars (selectable 1, 2, 4, 8). Palette may change on 16-bar phrase starts.
- Build-up: `length` ramps from 12 to 40 over 8 bars (strands grow from fur to liquid) and `turbulence` from 0.6 to 1.4.
- Drop: hard cut to `ribbon` = 1, palette Ember, `snap` held at 1 for the first bar with N = 8, then released over 2 beats.
- Break: `density` down to 0.15, `draw` to 1, `length` to 0 (P1 off), so only advected dots draw lines across the dark; `drift` halves.
- Easing: all macro changes with smoothstep over 1 beat, except drop cuts.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|------------------------|----------------------------|
| `warp` (noise scale) | 0.5–8 | 2.0 | size of the swirls: low = wide sweeping waves, high = tight busy curls | KeyStep 37 mod strip or BeatStep Pro encoder 1; bass envelope adds −0.5 |
| `turbulence` | 0–3 | 1.0 | from parallel combed lines to spirals and eddies | encoder 2; build-up ramp |
| `snap` | 0–1 | 0 | blends the smooth field into π/4 (or π/10) steps, organic to architectural | kick trigger (BeatStep Pro drum pad, note C1) pulses 1 → 0 over 1 beat; encoder 3 for manual hold |
| `density` | 0.05–1 | 0.7 | how many strands; low = sparse elegant lines, high = dense textile | encoder 4; hi-hat envelope adds +0.1 |
| `length` | 0–48 steps | 24 | curve length: short furry tufts to long fluid lines | encoder 5; 8-bar ramp in build-ups |
| `ribbon` | 0–1 | 0 | thin strands to thick Fidenza-like bands | pad toggle on the drop (note D1) |

Secondary (no knob needed): `drift` (BPM-locked), `rotation` (32-bar LFO), `palette` (pad select), `draw` (break toggle), re-seed (every 4 bars, or pad).

## Build recipes

### Resolume Arena
- Layer 1: Solid Color source, #0B0B0F (or a video clip for the footage variation).
- Layer 2: the "FlowField" Wire patch (below) as a source clip, blend mode Normal (Alpha) over layer 1, or Multiply / Add over footage as in Blending. Resolume runs custom ISF shaders through Wire's ISF node ([Resolume ISF](https://resolume.com/support/en/isf)), so the custom part lives in Wire and is loaded in Arena as a source.
- Effects on layer 2: Bloom (threshold 0.8, low intensity). Hue Rotate only as a quick palette variation if you skip the palette input.
- Clip panel: publish `warp`, `turbulence`, `snap`, `density`, `length`, `ribbon`, `palette`, `draw`. Map them with Shortcuts (MIDI learn) to the BeatStep Pro encoders. Set `drift` and `rotation` to BPM-synced dashboard parameters, and `snap` to a parameter with an envelope triggered by the kick pad.
- Re-seed: a pad mapped to the patch's `reseed` event; for automatic re-seeding, a Wire timer inside the patch counting bars (see Wire).
- Optional mask route: a second instance of the patch with `maskOnly` on, used as a Luma Key matte above a footage layer.

### Resolume Wire
- **ISF node "FlowField"**: one multipass ISF with P0 `field` (FLOAT, `$WIDTH/4`, `$HEIGHT/4`), P1 `strands` (FLOAT), P2 `trails` (PERSISTENT, FLOAT) and P3 to output ([ISF multipass reference](https://docs.isf.video/ref_multipass.html)). Float INPUTS with MIN/MAX for the six stage parameters plus `drift`, `rotation`, `seedMix`, `snapSteps`, `palette`, `draw`, `band`; event inputs `reseed` and `clear`; optional image input `logo`.
- **Version caveat**: the Resolume ISF page does not cover multipass or persistent buffers, and Wire has no vertex shaders ([Resolume ISF](https://resolume.com/support/en/isf)). Test that `trails` keeps its state. If it does not, drop P2 (the draw mode) and keep P0, P1 and P3, which need no state if the re-seed crossfade is driven from outside via `seedA`, `seedB` and `seedMix` inputs.
- **Control nodes**: BPM / beat inputs from the Wire host feed a bar counter; every 4 bars it picks a new random `seedB` and ramps `seedMix` 0 → 1 over one beat (a ramp or LFO set to one-shot), then latches. The kick input (MIDI note or audio band level) drives an envelope node into `snap`.
- **Exposed parameters**: warp, turbulence, snap, density, length, ribbon, palette, draw, reseed.

### Unreal Engine 5.7
Two routes. Route A is the same shader chain; Route B uses real particles for a 3D or depth-of-field variant.
- **Route A, materials into render targets**: three Render Target 2D assets (field 480×270 RG16f, trails 1920×1080 RGBA16f ×2 for ping-pong, output 1920×1080). A Blueprint actor on Tick calls Draw Material to Render Target for P0 (Material Domain: Surface, Unlit, using Noise or a texture-based fBm, then Cosine/Sine for the vector), P1 (a Custom node with the RK2 trace loop, since a fixed-length loop is impractical with nodes), P2 (ping-pong: read A, write B, swap), and P3. Show the output on a plane in front of an orthographic camera, or send it directly.
- **Route B, Niagara**: GPU Compute Sim emitter. Spawn Rate 2,000–20,000/s; Initialize Particle lifetime 2–6 s, sprite size 2–4 px equivalent; Shape Location box covering the frame plus a 10 % margin (Hobbs also covers a margin, [essay](https://tylerxhobbs.com/words/flow-fields)). Particle Update: a Scratch Pad module that samples the field render target (Texture Sample through a Render Target 2D data interface) and sets Velocity = field · speed; Solve Forces and Velocity. Trails: render the sprites with an orthographic Scene Capture 2D into a render target and accumulate with a fading feedback material (P2's decay). Curl Noise Force is a quick built-in alternative, but it gives a different, more fluid-like field; use it only as a sketch.
- **Remote Control**: create a Remote Control Preset exposing the material parameter collection (or Niagara User Parameters) `Warp`, `Turbulence`, `Snap`, `Density`, `Length`, `Ribbon`, `Palette`, plus a `Reseed` function on the Blueprint. Bind encoders via the MIDI protocol, and Resolume or a sequencer via OSC.
- **Output**: Spout through a Spout sender plugin (for example Off World Live) to Resolume on the same machine, or the NDI SDK for Unreal Engine plugin for a second machine.

### Godot
- **Shader route**: a SubViewport (size = canvas, `render_target_update_mode` Always) with a ColorRect running a `canvas_item` shader for P0+P1+P3 combined (field computed inline; at HD the duplicated noise lookups are cheap enough). Uniforms: `warp`, `turbulence`, `snap`, `snap_steps`, `density`, `length`, `ribbon`, `band`, `seed_a`, `seed_b`, `seed_mix`, `palette` (as a `sampler2D` 5×4 palette strip).
- **Trails**: a second SubViewport with `render_target_clear_mode` Never; a ColorRect in it samples its own previous output (ViewportTexture) back-traced along the field, times decay, plus injected dots. Use it in the main shader as `trails`. If self-sampling causes read/write artefacts in your Godot version, use two viewports and swap every frame.
- **Particle route**: GPUParticles2D with a custom `shader_type particles` shader; in `process()` sample a NoiseTexture2D (FastNoiseLite, Simplex, seamless) at `TRANSFORM[3].xy · warp`, turn the value into an angle and set `VELOCITY = vec2(cos θ, sin θ) · speed`. Enable trails (`trail_enabled`, `trail_lifetime` 0.5–2 s) for drawn curves. Amount 5,000–20,000.
- Expose all uniforms through a small script that listens to MIDI (`InputEventMIDI`) and OSC (via an addon), and send out over Spout or NDI with a community plugin if needed.

## Audio reactivity

| band | drives | smoothing | threshold / notes |
|------|--------|-----------|-------------------|
| Kick onset (40–100 Hz transient) | `snap` pulse 1 → 0 | attack 0 ms, release 1 beat (≈ 470 ms at 128 BPM) | onset when the band level rises 6 dB above its 300 ms average; ignore repeats within 150 ms |
| Bass level (40–120 Hz) | `warp` −0.5 at full level (wider swirls), `rotation` +0.1 rad | attack 40 ms, release 400 ms | slow modulation; never full range or the image pumps |
| Mids (300 Hz–2 kHz) | `turbulence` +0.3 | attack 100 ms, release 800 ms | adds restlessness to dense passages |
| Hi-hats (6–12 kHz) | `density` +0.1, and in draw mode dot injection rate ×2 | attack 5 ms, release 120 ms | gate below −30 dBFS so silence does not sparkle |
| Overall loudness (RMS) | `drift` ×(0.7–1.3) | attack 500 ms, release 2 s | ties the field's breathing to energy |

All design suggestions, not taken from the sources. Keep beat-locked events (re-seed, palette) on the clock, not on audio, so they stay musical.

## Performance tips

- P1 is the cost: 2 × K RK2 steps per pixel, each 2 field samples plus a procedural seed. At 1920×1080 and K = 24 that is about 200 M texture reads per frame; budget 2–4 ms on a current mid-range GPU (estimate, measure on your rig). Cap K at 32 for 4K, or render P1 at full width but reduce K and raise step h to 2 px.
- P0 at 1/4 resolution costs almost nothing. Do not run P1 at half resolution and upscale: thin strands go soft and lose their character. If you must save, halve P2 instead.
- Thin parallel lines on LED walls: strands under 2 LED pixels wide flicker as they drift (aliasing against the pixel grid, moiré at regular spacing). Set `spacing` so strands are at least 4 LED pixels apart and the mask at least 2 LED pixels wide. Think in LED pixels, not canvas pixels, when the canvas is scaled to the wall.
- Odd aspect ratios (e.g. 6:1 strips): the aspect correction in P0 keeps cells square, but `warp` then means fewer swirls across the height. Reduce `warp` by about 1/√(aspect / 1.78) or the strip looks like noise.
- Angle wrap seams: always store and filter vectors, never raw angles.
- Re-seed jumps: a re-seed without crossfade looks like a dropped frame on a big wall. Keep it to drops only.
- Niagara route: 20,000 GPU sprites plus a capture are cheap; the Scene Capture 2D is the expensive part. Capture only the particle layer (show-only list) at output resolution.

## Further references

- [Tyler Hobbs, Flow Fields](https://tylerxhobbs.com/words/flow-fields): the grid of angles, step lengths, rounded angles, collision spacing and obstacles, the basis of P0 and the parameter ranges.
- [The Coding Train, Coding Challenge #24: Perlin Noise Flow Field](https://TheCodingTrain.com/challenges/24-perlin-noise-flow-field): the particle version step by step, the model for the Niagara and Godot particle routes.
- [Derivative, Flow Field Particle System in TOPs](https://derivative.ca/community-post/tutorial/flow-field-particle-system-tops/69679): a GPU, texture-based flow-field particle system in TouchDesigner.
- [Line integral convolution (Wikipedia)](https://en.wikipedia.org/wiki/Line_integral_convolution) and [Cabral and Leedom, SIGGRAPH 1993](https://history.siggraph.org/?p=118617): the gather technique behind P1.
