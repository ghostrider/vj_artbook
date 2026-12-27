# Wilfred Lumia Light Compositions — design

## Look

A dark room and, floating in it, two or three soft bodies of light that slowly turn and fold into themselves. Each body is mostly translucent haze, but where its light folds over, a bright crease forms: a thin, curved line of almost-white light that slides along the body like a flame edge. Colour is not spread evenly. The cores burn towards white, and the hues (ultramarine, gold, rose, ember) sit along the edges and in the thin outer veils, as in MoMA's 1964 description of *Lumia Suite*, where large soft forms drift with colour along their edges ([MoMA press release](https://www.moma.org/momaorg/shared/pdfs/docs/press_archives/3282/releases/MOMA_1964_0069_1964-07-13.pdf)). The forms sit at different depths: a big, blurred, slow veil at the back, a sharper, faster one at the front. Over a set the composition passes through three movements, taken from the Suite: a sideways drift, a vertical rise over a deep ultramarine field, and an elliptical whirl of interlacing rings around a shifting core. More than half of the frame stays black. Nothing flashes, nothing cuts, nothing repeats in any time the audience could notice. Wilfred called this "radiant form in dark infinite space" and compared watching it to watching clouds ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)). Our virtual instrument follows the optical chain of his machines: lamp → painted colour disc → rotating curved reflectors → screen ([Smithsonian Magazine](https://www.smithsonianmag.com/smithsonian-institution/artist-painted-light-admiring-astronomer-helped-make-him-star-180967384/)). Rule from the research: form and motion first, colour second ([Wikipedia: Lumia art](https://en.wikipedia.org/wiki/Lumia_art)).

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Dark infinite space | flat #020203, plus an optional ultramarine ground (radial, #0A1240 at centre to black at 0.8 of the frame height) | Normal | 100 % (ground 0–15 %) | the ground only in Movement II; LED black floor |
| 2 | Veil C, back | lamp → disc → two reflectors, large scale (form × 1.6), soft folds (ε high), slow (speed × 0.6) | Add (in HDR) | 45 % | depth: big, blurred, dim |
| 3 | Veil B, middle | same chain, desaturated disc (white, asymmetric) | Add (in HDR) | 80 % | Wilfred's "white asymmetrical" form in Movement II |
| 4 | Veil A, front | same chain, full-colour disc, optional mirror symmetry around x = 0 | Add (in HDR) | 100 % | the hero form, sharpest creases |
| 5 | Afterglow | ping-pong: `out = max(field, prev · 0.85)` mixed 20 % | Lighten | 0–30 % | smooths shimmer of thin creases; not a visible trail |
| 6 | Tone map | per-channel `1 − exp(−exposure · E)` on the summed HDR field | replaces | 100 % | makes bright cores turn white and leaves hues at the edges |
| 7 | Bloom | soft, wide | Add | 100 % | threshold 0.7, intensity 0.6, radius 6 % of frame height |
| 8 | Screen window | optional Clavilux Junior parabola (flame-shaped mask) and a slight concave lens warp | Multiply (mask) | 0 / 100 % | research Variation "Junior cabinet" |
| 9 | Dither | blue-noise ±1/255 | Add | 100 % | stops banding in the dark gradients on LED |

Layers 2–4 are computed in one pass and summed before tone mapping, as light is. Do not tone map each veil separately; the white cores only appear where the veils overlap and add up.

## Techniques

**1. The lamp (source plane)**
1. Each veil has a source plane with coordinates s. The lamp is a soft beam: `L(s) = exp(−|s − c|² / σ²)`, σ = 0.35–0.6 (in frame-height units, frame height = 2).
2. In Movement III the lamp is a ring instead: `L(s) = exp(−(|s − c| − r0)² / σr²)`, r0 grows from 0.1 to 0.9 over 8 bars, σr = 0.08–0.15.
3. The lamp centre c is the motion of the movement (see Motion): drift in x, rise in y, or a small orbit.
4. Why: the lamp gives the body its soft outer falloff, so every form fades into black without a hard edge.

**2. The painted colour disc (colour record)**
1. A disc sits in the source plane and turns slowly. Polar coordinates around the disc centre: `a = atan2(s) / 2π + discAngle`, `r = |s|`.
2. Procedural record: 5–7 sectors of the active palette, sector index `floor(a · N + 0.15 · noise(r · 3, a · 6))`, so the boundaries are wobbly like hand painting. Inside each sector a radial gradient from the colour to 60 % of it. 1–2 sectors are near-black (#000000 to #111111): these become gaps in the light.
3. Alternative record: any texture (a live camera, a logo, a painting), sampled in the same polar mapping. This is the "Record changer" variation.
4. Record changes (KeyStep keys) crossfade between two records over 4 bars: `C = mix(recA, recB, smoothstep(0, 1, k))`.
5. Why polar: a turning disc makes colour sweep across a form in arcs, which reads as the colour moving through the light and not as a gradient sliding over it.

**3. The rotating reflectors (domain warp)**
1. Screen point p (centred, aspect-corrected, y in −1…1), divided by `form` to get q.
2. Reflector 1: rotate q by φ1, add a smooth fold field: `q1 = q + fold · (sin(q.y · k1 + φ1), sin(q.x · k1 · 1.3 + φ1 · 0.7))`, k1 = 1.6–2.4. Then reflector 2 on q1 with its own angle φ2, k2 = 0.7 · k1, amplitude 0.6 · fold. The result is the source coordinate s = f(p). This is domain warping in the sense of f(p + h(p)) ([Inigo Quilez, Domain warping](https://iquilezles.org/articles/warp/)), but with only 2–3 low-frequency sine terms, because a crumpled aluminium sheet is smooth, not fractal.
3. φ1 and φ2 turn at slightly detuned rates (for example one turn per 32 and per 33 bars). The two reflectors drift in and out of alignment, which gives the slow "breathing" of the real two-speed reflector sets in *Untitled, Op. 161* ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)).
4. Keep `fold · k1` between 0.6 and 1.8. Below 1 there are no folds (only soft blobs); above 2 the creases multiply and it turns into busy smoke, which the research names as the failure mode.
5. Symmetric form: for Veil A in Movement II, use `p.x = |p.x|` before the warp, which gives the "symmetrical, coloured from the centre" form of the Suite.

**4. Fold brightness (the crease)**
1. Compute the Jacobian of f by finite differences: `fx = (f(p + (e,0)) − f(p)) / e`, `fy = (f(p + (0,e)) − f(p)) / e`, with e = 1.5 output pixels. `D = fx.x · fy.y − fx.y · fy.x`.
2. Fold gain `g = min(gMax, 1 / (|D| + ε))`. Where the warp folds (D near 0) the gain rises into a bright curved line. ε sets the crease softness: 0.02 = razor, 0.3 = soft glow. gMax = 6–12.
3. This is an artistic shortcut: it treats f as if it were the forward light map. It gives the right picture (bright lines at the fold, dimmer where light is spread) for a third of the cost of the exact method.
4. Exact route (UE, Godot, TouchDesigner): a forward caustic mesh. Push a 256×256 or 512×512 grid of source points through the reflectors, draw the triangles additively, and set each triangle's brightness to source area / screen area via screen-space derivatives. This is the method Evan Wallace describes for water caustics ([Rendering Realtime Caustics in WebGL](https://medium.com/@evanwallace/rendering-realtime-caustics-in-webgl-2a99a29a0b2c)). It also gives the true overlapping sheets where a fold covers itself.
5. Veil light: `E = lampGain · L(s) · C(s) · (base + creaseAmt · g)`, base = 0.35 (the haze), creaseAmt = 0.65.

**5. Colour on the edges**
1. Dispersion: sample the lamp and disc three times, at `s · (1 + δ)`, `s` and `s · (1 − δ)`, for R, G and B, δ = `edge` · 0.03. The core stays white, the rims split into colour.
2. Rim tint: `rim = 1 − smoothstep(0.2, 0.8, L(s))`. Multiply saturation by `mix(0.4, 1.3, rim)`: the edge carries more colour than the centre.
3. The tone map does the rest: where E is large, all three channels saturate and the core becomes white; where E is small, the hue survives.

**6. Long cycle (no audible loop)**
1. All periods are whole bars, chosen pairwise coprime: reflector 1 = 32 bars, reflector 2 = 33 bars, disc = 47 bars, lamp orbit = 25 bars. The full state repeats only after 32 · 33 · 47 · 25 = 1,240,800 bars, about 28.7 days at 120 BPM.
2. Optional "nine-year set": add a third reflector at a golden-ratio rate (1.618 × reflector 1). Then the state never repeats exactly. A small white-on-black counter in the corner can show the time until repeat, like Wilfred's white-on-black notation ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)), and like the 9-year cycle of *Lumia Suite* ([Yale News](https://news.yale.edu/2017/03/10/installation-once-enchanted-moma-guests-resurrected-yale-s-lumia-exhibit)).

## Shaders

Render order per frame: P1 Lumia field → P2 afterglow (ping-pong) → P3 bloom chain → P4 tone map, window, dither.

**P1 — Lumia field (one pass, three veils)**
- Purpose: lamp, disc, reflectors and creases for all veils, summed in HDR.
- Inputs: uniforms `phase1, phase2, discPhase, lampPhase` (accumulated in the host, in turns), `fold`, `form`, `edge`, `lamp`, `softness` (ε), `movement` (0–2, fractional during crossfades), `symmetry`, `recordMix`, palette colours (2 records × 6 colours, as uniforms), `aspect`; optional texture `recordTex` (live record).
- Per pixel, for each of the 3 veils (with its own scale, speed multiplier, phase offset, ε and opacity): (1) build q from p; (2) evaluate f three times (p, p + e·x, p + e·y) for s and the Jacobian; (3) fold gain g; (4) lamp L and disc C at three dispersed positions; (5) rim saturation; (6) E_veil = opacity · lamp · L · C · (0.35 + 0.65 · g). Sum the veils. During a movement crossfade, evaluate the lamp of both movements and mix (the warp is shared).
- Cost: about 9 warp evaluations and 9 disc lookups per pixel. Cheap.
- Output: RGBA16F at 75 % of output resolution (the image is soft; upscale with bilinear). Full resolution only if creases look stepped on a fine-pitch wall.

**P2 — Afterglow (ping-pong)**
- Inputs: P1, previous P2, `glow` (0–0.3).
- Per pixel: `out = mix(P1, max(P1, prev · 0.85), glow)`.
- Output: RGBA16F, two buffers swapped each frame, same resolution as P1. Purpose is anti-shimmer, not trails; keep glow ≤ 0.3.

**P3 — Bloom**
- Inputs: P2.
- Per pixel: bright pass `max(0, E − 0.7)`, then 5-level downsample/upsample chain (half, quarter … 1/32 resolution), weights falling 1.0 → 0.4.
- Output: RGBA16F at half resolution and below.

**P4 — Tone map and output**
- Inputs: P2, P3, `exposure`, `ground` (Movement II field), `window` (0/1), `windowShape`, blue-noise texture.
- Per pixel: (1) `E = P2 + 0.6 · bloom`; (2) tone map per channel `1 − exp(−exposure · E)`, exposure 1.2–2.0; (3) add the ultramarine ground under it, `max(ground, mapped)`, so the forms never darken the field; (4) window: parabolic mask `smoothstep(0.02, 0, |x| − w · sqrt(max(0, y + 1)))` scaled to frame, edges soft by 2 %, plus a 3 % barrel warp of uv when on; (5) dither ±1/255 blue noise; (6) clamp black to #020203.
- Output: 8-bit RGBA (or 10-bit if the LED processor takes it) to Spout, NDI or the output.

**P1-alt — Caustic mesh (UE, Godot, TouchDesigner only)**
- Vertex stage: grid point s0 in the source plane → screen position via the reflector map, used here in the forward direction (the same sine-warp formula, applied to s0). Pass s0 and the screen position.
- Fragment: brightness = `area(s0) / area(screen)` from screen-space derivatives (after [Wallace](https://medium.com/@evanwallace/rendering-realtime-caustics-in-webgl-2a99a29a0b2c)), times lamp L(s0) and disc C(s0). Additive blending into an RGBA16F target. One draw per veil. Replaces P1; P2–P4 stay the same.

## Color scheme

Background and constants:

| role | hex | use |
|------|-----|-----|
| space | #020203 | black floor on LED |
| ultramarine ground | #0A1240 | Movement II field, 0–15 % |
| white light | #F4F1EA | crease cores after tone map; also the "white record" for Veil B |

Colour records (painted discs). Six colours each, two of them near-black gaps:

| record | base | accent | highlight | shadow / gap | mood |
|--------|------|--------|-----------|--------------|------|
| 1 Suite | #1B2A8C ultramarine, #3A5BD9 | #D2557A rose | #E8B04A gold | #000000, #0B0B14 | MoMA, the default |
| 2 Ember | #C2185B, #FF7A1A | #6A1B9A | #FFD9A0 | #000000, #140806 | warm build |
| 3 Nocturne | #0F6B6B, #2E3FBF | #9AD1FF | #E9F7FF | #000000, #050A10 | cold, sparse |
| 4 Chalice | #7A1FA2, #E040A0 | #3BB6A0 | #F5C542 | #000000, #0E0612 | drop, richest |

- **Mapping:** colour comes only from the disc (Technique 2) multiplied by light, not from a ramp over brightness. The tone map turns high values white, so hue lives at the edges and in the haze. This is the difference to a gradient-ramp smoke look.
- **Over time:** the disc turns once per 47 bars, so hue moves through a form over minutes. Records change on phrase boundaries with a 4-bar crossfade. Suggested set arc: Nocturne (intro) → Suite (main) → Ember (build) → Chalice (peak) → Suite (outro).
- **Movement II:** Veil B uses the white record (all sectors #F4F1EA, gaps black), Veil A the colour record with symmetry on.
- **LED walls:** keep ≥ 55 % of the frame below 3 % luminance; the black is the "infinite space". Cap the tone-mapped peak at 92 % so large creases do not pull full white across the wall. Contrast core to haze about 1:8. Dither is mandatory: dark ultramarine gradients band badly on 8-bit LED processors.

## Blending and compositing

- **Veils: additive, inside one HDR pass.** Light adds. Overlaps become brighter and whiter, which creates the white cores without any extra effect.
- **Ground: Lighten (max).** The forms never darken the ultramarine field, and the field never lifts the black outside Movement II.
- **Afterglow: Lighten mix at 0–30 %.** Only for anti-shimmer.
- **Window: Multiply mask.** Hard frame for the Junior variation; soft 2 % edge.
- **As a source for other layers (in Resolume):** the black background makes it a clean Add or Screen layer under silhouettes, type or line work. As a luma mask, its luminance can reveal footage only where light falls, or drive a Displace effect on footage at low amounts.
- **Post chain, in order:** veil sum (HDR) → afterglow → bloom (threshold 0.7, intensity 0.6) → tone map → ground → window → dither. No chromatic aberration (the dispersion already does that, in the right place), no grain (it fights the smoothness), no sharpen.

## Motion and timing

- **Accumulate phases in the host:** `phase += rate · dt`, with rate in turns per bar from the BPM. Never `TIME · speed`, so speed changes never jump.
- **Base rates (at `drift` = 1):** reflector 1 = 1 turn / 32 bars, reflector 2 = 1 turn / 33 bars (direction reversed), disc = 1 / 47, lamp orbit = 1 / 25. Veil speed multipliers: back 0.6, middle 0.85, front 1.0. Even at drift = 3 a full turn takes more than 10 bars. This is a slow layer.
- **Easing:** all parameter changes glide. Use a one-pole smoother with a time constant of 1–2 bars on fold, form and lamp, so a MIDI fader move looks like a hand on a slider, not a step.
- **Movement I, horizontal (default, verses):** lamp centres drift left to right, c.x from −1.4 · aspect to +1.4 · aspect over 16 bars per veil, staggered by 5 bars, then wrap from black. Warp anisotropy: q.x × 0.7 so forms are wide.
- **Movement II, vertical (builds):** ground fades to 12 % over 4 bars. Two forms rise: c.y from −1.3 to +1.3 over 12 bars, Veil B (white, asymmetric) and Veil A (coloured, symmetric). q.y × 0.7 so forms are tall, like flames.
- **Movement III, elliptical (peak):** lamp becomes a ring (Technique 1.2), expanding over 8 bars and restarting, two rings with phases half a cycle apart. A swirl `angle += 0.6 · fold · exp(−|q|)` around a core c that orbits on a 0.15 radius. Ellipses: q.x × 0.75. The rings interlace through the fold creases.
- **Movement changes:** only on phrase boundaries (16 or 32 bars), crossfade over 4–8 bars. Never a cut.
- **Drop:** no flash. On the first beat of the drop start the change to Movement III and the Chalice record, and let `lamp` rise from 0.6 to 1.0 over 2 bars and `fold` from 0.9 to 1.4 over 4 bars. The audience feels it as the light opening up.
- **Break:** one veil only (front), lamp 0.35, fold 0.6 (almost no creases, one soft body), drift 0.5. Optional total stillness: drift to 0 over 4 bars; the disc keeps turning so it is still alive.
- **Kick:** unmapped by default. At most a 1–2 % lamp breath (attack 20 ms, release 400 ms).

## Parameters

| name | range | default | what it does on stage | suggested MIDI / BPM mapping |
|------|-------|---------|----------------------|------------------------------|
| drift | 0–3 (× base rates) | 1 | how fast the reflectors and disc turn; 0 = frozen sculpture | BeatStep Pro knob 1; BPM-locked rates |
| fold | 0.3–2.0 | 0.9 | soft blob ↔ deeply creased, flame-like body | knob 2, 1-bar glide |
| form | 0.6–1.8 | 1.0 | size of the bodies; small = several distant forms, large = one form filling the wall | knob 3; bass adds up to +8 % |
| edge | 0–1 | 0.5 | colour only at the very rim ↔ wide coloured fringes (dispersion and rim tint) | knob 4 |
| lamp | 0–1.2 | 0.8 | master light of the instrument; also scales afterglow | fader; pad level swells it |
| record | 1–4 (+ live) | 1 | which painted disc is in the projector, 4-bar crossfade | KeyStep 37: one white key per record in the colour zone |

Secondary controls: `softness` ε (0.02–0.3), `detune` (reflector 2 ratio 1.00–1.10, default 33/32), `movement` (I/II/III, on phrase), `window` (toggle), `symmetry` (toggle).

KeyStep 37 zones, after Wilfred's three key groups for form, motion and colour ([Collopy, Leonardo 2000](https://rhythmiclight.com/1998/articles/ColorFormMotion.pdf)): lowest octave = form (veil count 1–3, symmetry, window), middle octave = motion (movement I/II/III, freeze), top octave = colour (records). Velocity sets the crossfade time (soft = 8 bars, hard = 2 bars).

## Build recipes

### Resolume Arena

- **The instrument:** P1–P4 as a Wire patch (below), loaded as a source clip. Resolume documents ISF use through Wire's ISF node ([Resolume ISF](https://resolume.com/support/en/isf)), so the custom shader belongs in Wire.
- **Layer 1:** Solid Color #020203.
- **Layer 2:** the Wire Lumia source. Exposed: drift, fold, form, edge, lamp, record, movement.
- **Layer 3 (optional):** a second instance with drift × 0.6, form × 1.6, fold × 0.7 and Blur on it (about 20 %), blend Add at 40 %. That is an extra deep veil if the patch runs only two.
- **Above it:** silhouettes, type or line work in Normal or Multiply; the lumia layer underneath shows through as light.
- **BPM:** set clip transport to BPM sync so the Wire clock follows Arena's tempo; send phrase markers from the BeatStep Pro (a program change per phrase) to switch movements.
- **No-shader fallback:** render 32-bar loops from Godot or UE per movement and record (black background, ProRes or DXV at native wall resolution). Play two loops on separate layers in Add, at slightly different playback speeds (for example 100 % and 97 %), so the combination drifts and does not loop audibly.
- **Hardware hybrid input:** a camera filming a rotating crumpled mylar or aluminium sheet lit through a theatre gel disc, onto a white card, comes in as a live input layer in Add, with the digital lumia as the second layer.

### Resolume Wire

- **Clock:** BPM / transport → beats → bars. `rate × dt` per phase into an accumulator (an add-to-self loop on a number) → `phase1`, `phase2`, `discPhase`, `lampPhase`. Check the node names in your Wire version.
- **Smoothing:** each stage parameter through a smoothing / damping node, time constant 1–2 bars converted to seconds from the BPM.
- **Movement sequencer:** MIDI program change or note → selector (0, 1, 2) → a ramp node over 4–8 bars → `movement` (fractional during the crossfade). Same pattern for `recordMix`.
- **Audio:** audio analysis → low-mid level → envelope (attack 2 s, release 6 s) → add to `lamp`; bass level → envelope (1 s / 4 s) → multiply `form` by 1–1.08.
- **ISF node "lumia_field"** (P1, inputs as in Shaders) → texture → feedback loop with `max` against the faded previous frame (P2) → blur/bloom (a built-in bloom/blur node or a small ISF) → ISF "lumia_out" (P4: tone map, ground, window, dither) → output.
- **Exposed parameters:** drift, fold, form, edge, lamp, record, movement, softness, detune, window, symmetry.

### Unreal Engine 5.7

- **Route A, post-process material (direct port):** a Post Process material (Blendable Location: Before Tonemapping) on a black scene, with a Custom node running P1. Afterglow through two Render Targets swapped each frame (`Draw Material to Render Target` from a Blueprint tick). Bloom from the Post Process Volume: Bloom Method Standard, Intensity 0.6, Threshold 0.7. Use UE's own tonemapper only if you set exposure to Manual; otherwise do the `1 − exp` tone map in the material and set the tonemapper neutral.
- **Route B, caustic mesh (exact folds):** a plane Static Mesh with 256×256 quads, a material with World Position Offset that moves each vertex by the reflector map (P1-alt), Unlit, Additive blend mode, emissive = lamp · disc · area ratio (DDX/DDY nodes on the original and offset positions give the two areas). Three planes for three veils at different depths in front of an orthographic CineCamera; depth of field on the camera blurs the back veil naturally.
- **Physical route (optional):** a Niagara-free scene with a Rect Light behind a Light Function material (the disc), a crumpled metallic mesh with Roughness 0.05 rotating via `Rotating Movement`, and a white screen plane; Lumen reflections are needed for the reflected light to reach the screen, which is costly and noisy. Use it for renders, not live.
- **Remote Control:** expose drift, fold, form, edge, lamp, record, movement on a Material Parameter Collection or the Blueprint in a Remote Control preset. Map BeatStep Pro knobs through the MIDI protocol and send phrase changes and audio envelopes from Resolume over OSC ([Epic: Remote Control protocols](https://dev.epicgames.com/documentation/en-us/unreal-engine/remote-control-protocols-in-unreal-engine)).
- **Post Process Volume:** exposure Manual, Film Grain 0, Vignette 0.2, Chromatic Aberration 0.
- **Output:** Spout via a third-party plugin or NDI via the NDI SDK for Unreal, at the LED processor's native resolution, black background so Resolume can Add it.

### Godot

- **2D build:** a `SubViewport` (75 % resolution, HDR 2D on) with a `ColorRect` and a `canvas_item` shader for P1. Uniforms: `phase1, phase2, disc_phase, lamp_phase, fold, form, edge, lamp, softness, movement, symmetry, record_mix, record_a (vec3[6]), record_b (vec3[6]), aspect`, optional `sampler2D record_tex`. A second `SubViewport` with `render_target_clear_mode` = Never and a `ViewportTexture` of itself for the afterglow. A final `ColorRect` for P4. Accumulate phases in GDScript `_process(delta)`.
- **Caustic mesh build:** `MeshInstance3D` with a `PlaneMesh` (subdivide 255 × 255), spatial shader with `render_mode unshaded, blend_add`, vertex() applies the reflector map, fragment() computes the area ratio with `dFdx`/`dFdy`. An orthographic `Camera3D`. `WorldEnvironment` glow with HDR threshold 0.7 for bloom.
- **Control:** `InputEventMIDI` for knobs and keys; audio envelopes from `AudioEffectSpectrumAnalyzer` on the input bus. Output via NDI or a Spout addon if one exists for your version.

## Audio reactivity

| band / signal | drives | amount | smoothing | threshold |
|---------------|--------|--------|-----------|-----------|
| low-mid level 200 Hz – 2 kHz (pads, sustained chords) | lamp | +0 to +0.35 | attack 2 s, release 6 s | ignore below −30 dBFS |
| sub/bass 40–120 Hz (RMS, not peaks) | form | × 1.00–1.08 | attack 1 s, release 4 s | ignore below −24 dBFS |
| high-mid 2–6 kHz | edge | +0 to +0.2 | attack 1.5 s, release 5 s | optional |
| kick | lamp breath | 1–2 % | attack 20 ms, release 400 ms | off by default |
| hats, snare | nothing | — | — | stay unmapped |

Long attacks are the point: the light should swell with the harmony, not twitch with the rhythm. Set a ceiling so pads plus fader never exceed lamp 1.2.

## Performance tips

- **Cost:** P1 is about 9 sine-warp evaluations and 9 lookups per pixel per frame for three veils: well under 1 ms at 1920×1080 on a mid-range GPU. Bloom is the next cost. The caustic mesh at 512×512 × 3 veils is about 1.5 M triangles with heavy overdraw at the folds; drop to 256×256 if the frame time climbs.
- **Resolution:** render P1 and P2 at 75 % (or 50 % on 4K walls) and upscale; the image has no fine detail except the creases. If creases step, raise ε a little before raising resolution.
- **Finite differences:** set e in output pixels, not uv, or the crease width changes when you change resolution.
- **Odd aspect ratios (strips, 32:9, columns):** keep the warp in height units and extend the lamp drift range with the aspect ratio (Movement I), so forms still enter and leave from black. On tall columns, swap: Movement II becomes the main movement.
- **Banding:** 16-bit buffers throughout, dither at the end. Dark blue gradients are the worst case on LED.
- **Black:** check on the actual wall that #020203 is truly off or at the panel's floor; if the panel glows at that level, use #000000 and accept a little crush.
- **Precision:** phases grow forever. Wrap each phase with `fract` in the host before sending it, or the sines lose precision after hours (the long-cycle set runs for days).

## Further references

- [Rendering Realtime Caustics in WebGL, Evan Wallace](https://medium.com/@evanwallace/rendering-realtime-caustics-in-webgl-2a99a29a0b2c) — the area-ratio caustic mesh used in P1-alt.
- [Domain warping, Inigo Quilez](https://iquilezles.org/articles/warp/) — the f(p + h(p)) warp behind the reflectors.
- [Thomas Wilfred, "Lumia Suite, Op. 158" (Yale University Art Gallery, YouTube)](https://www.youtube.com/watch?v=LZkmYS5eG5s) — the target motion and pacing.
- [Getty, Conserving Lumia Suite](https://www.getty.edu/publications/keepitmoving/case-studies/4-snow/) — figures of the projectors and reflector tower, useful for the hardware hybrid.
