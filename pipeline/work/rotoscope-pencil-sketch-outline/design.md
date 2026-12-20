# Rotoscope Pencil-Sketch Outline — design

## Look
Live footage turns into a pencil drawing on warm off-white paper. Dark graphite outlines trace every contour, slightly too thick in some places and broken in others. The lines "boil": they redraw at about 12 drawings per second, so each new drawing sits a pixel or two away from the last, like a hand tracing each frame again. Shadows get loose diagonal hatching, and midtones get a light stipple. Flat colour is mostly held back. When it appears, it is a few posterised washes that sit a little off the lines, like a cel painted by someone else. On accents the photo breaks through the paper, as in the world-crossing of a-ha's "Take On Me" (1985). The mood is intimate and handmade, a comic panel that is alive. The visual reference is the Patterson/Reckinger pencil animation over Steve Barron's live action ([Animation Magazine](https://animationmagazine.net/2022/04/take-on-me-revisiting-the-making-of-a-has-trailblazing-animated-music-video)), with the shimmering drift of Rotoshop in *Waking Life* ([AWN](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)).

## Layer stack
| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Paper | flat `#F2EDE1` plus a tiling paper-fibre texture (procedural value noise, 2 octaves, scale 3 px and 40 px) | Normal | 100 % | the base "white". Never pure white on LED |
| 2 | Photo | the original source (camera, clip, Spout from UE/TD) | Normal | 0–100 % (fader **reveal**) | revealed by the wipe mask (layer 7) or by a global crossfade |
| 3 | Colour fill | source posterised to 4 levels, desaturated to 60 %, offset 4–10 px from the lines, edges blurred 2 px | Multiply | 0–80 % (fader **fill**) | the "cel painted by another hand". Off by default, on at the drop |
| 4 | Hatching | luma-driven diagonal line pattern, 2 directions (45° and −45°) at 2 luma thresholds | Multiply | 70 % | only below luma 0.45. Re-seeded on each boil step |
| 5 | Stipple / smudge | gradient noise × local gradient, as in Codrops | Multiply | 40 % | gives curved areas their texture. Flat areas stay clean |
| 6 | Outline | Sobel on jittered, boil-held luma, thresholded with smoothstep, then line weight via dilation | Multiply (over paper) or alpha (lines-only output) | 100 % | the core layer. Colour `#2B2622` graphite |
| 7 | Reveal mask | soft-edged wipe (straight or brush-shaped), drives layer 2 | Mask / Alpha | — | snare-triggered sweep, 1 bar |
| 8 | Post | paper grain 3 %, vignette 15 %, no bloom | — | — | bloom ruins pencil, so leave it off |

Lines-only variant: layers 1 and 2 are off, and layer 6 outputs alpha so it sits over any generative visual.

## Techniques

### 1. Boil (held, jittered redraw)
1. Quantise time to a drawing rate: `tStep = floor(time * boilFps) / boilFps`, with boilFps 8–12 (Fleischer drew 16 per second ([Fleischer Studios](https://fleischerstudios.com/rotoscope)); 12 reads as "on twos" at 24 fps).
2. Optionally hold the source too: sample a frame-hold buffer that only updates on each step, so lines and image stay in sync like a real traced frame.
3. Derive a per-step seed: `seed = hash(tStep)`. Every noise lookup in the line, hatching and stipple passes adds `seed * 17.3` to its coordinates, so each "drawing" is new but constant until the next step.
4. BPM mode: replace boilFps with a note division (1/8 or 1/16 of the beat clock). At 128 BPM, 1/8 is 4.3 drawings/s (heavy and chunky) and 1/16 is 8.5 drawings/s (close to hand-drawn).

### 2. Hand-wobble displacement
1. Sample smooth 2D noise (value or gradient noise, frequency 3–6 cycles per screen height) at `uv * freq + seed`.
2. Offset the sampling UV for the edge pass by `(n.xy - 0.5) * jitter`, where jitter is 0.002–0.012 in UV (about ±2–13 px at 1080p). Codrops' cloud-texture offset implies about ±0.01 UV ([Codrops](https://tympanus.net/codrops/2022/11/29/sketchy-pencil-effect-with-three-js-post-processing/)).
3. Add a second, lower-amplitude noise at 4× frequency (25 % of jitter) for the wavering of the pencil inside one stroke.
4. Region drift (Waking Life variation): scale jitter by local edge density (blurred Sobel magnitude, 16 px), so detailed areas like faces slide more than plain walls.

### 3. Outline extraction
1. Luma `L = 0.299 R + 0.587 G + 0.114 B` (weights as in Codrops).
2. Pre-blur 1–2 px (Gaussian) to kill sensor noise. Without it, camera noise boils on its own and the lines look dirty.
3. 3×3 Sobel on the wobbled UV gives `g = length(Gx, Gy)`.
4. `line = smoothstep(lo, lo + 0.04, g)`, with lo from 0.06 (many lines) to 0.25 (only strong contours). Codrops uses smoothstep 0.01–0.03 on a rendered scene; camera footage needs higher values.
5. Line weight: max-filter (dilate) the line mask with a radius of 0–2 px, then multiply by a pressure noise (0.6–1.0, low frequency) so strokes thin out and break like a real pencil.

### 4. Hatching and stipple
1. Hatch pattern A: `fract((uv.x + uv.y) * hatchFreq + seed)` stepped to a thin line (width 0.15), with hatchFreq 80–200 lines per screen width.
2. Pattern B at −45° is added only where L < 0.25. Pattern A is used where L < 0.45. This threshold method follows Arri's CC0 pencil shader on Godot Shaders ([Godot Shaders](https://godotshaders.com/shader/pencil-screen-space-shader/)).
3. Warp the hatch coordinates with the same wobble noise × 0.5, so hatching is not machine-straight.
4. Stipple: gradient noise at a 1–2 px grain × (1 − L) × local gradient magnitude, clipped at 0.6, as in Codrops' noise-modulated stippling.

### 5. Reveal wipe
1. Mask = `smoothstep(p - soft, p + soft, dot(uv, dir) + brushNoise * 0.05)`, with p swept from −0.1 to 1.1.
2. The sweep runs over 1 bar with ease-in-out. It starts on a snare or pad hit.
3. Draw a heavy line (3 px, `#2B2622`) along the mask edge, like a page being drawn in.

## Shaders
Render order: 0 → 1 → 2 → 3 → 4. All passes at output resolution unless noted.

**Pass 0: Hold and pre-blur.** Purpose: freeze the source per boil step and denoise it. | Inputs: source texture, `tStep`, `holdSource` (bool). | Per pixel: if a new step started, copy the source into the hold buffer, otherwise keep the old value. Then do a separable Gaussian, radius 1.5 px, on luma. | Output: RGBA hold buffer (RGB colour, A blurred luma). Ping-pong is not needed; a single persistent buffer that is only written on step change is enough. Half resolution is acceptable for the luma channel.

**Pass 1: Wobble and Sobel.** Purpose: outline mask. | Inputs: pass 0, `jitter`, `seed`, `edgeLo`, `lineWeight`. | Per pixel: (1) compute the noise offset from seed, (2) sample the 3×3 neighbourhood of blurred luma at uv + offset, (3) Sobel magnitude, (4) smoothstep threshold, (5) multiply by pressure noise. | Output: R8 line mask, plus edge density in G (pass for the drift variation: mip or 16 px blur of R).

**Pass 2: Dilate.** Purpose: line weight. | Inputs: pass 1, `lineWeight` 0–2 px. | Per pixel: max over a disc of radius lineWeight (at most 13 taps for 2 px). | Output: R8 final line mask. Skip this pass when lineWeight < 0.5.

**Pass 3: Shade and fill.** Purpose: hatching, stipple and posterised colour. | Inputs: pass 0 (colour + luma), `seed`, `hatchDensity`, `fill`, `fillOffset`. | Per pixel: (1) hatch A/B from luma thresholds, (2) stipple, (3) colour = posterise(source sampled at uv + fillOffset, 4 levels), mixed toward grey at 40 %. | Output: RGBA (RGB fill colour, A hatch/stipple darkness).

**Pass 4: Composite.** Inputs: passes 0–3, paper texture, `reveal`, wipe mask, `lineColor`. | Per pixel: `paper` → multiply `mix(1, fillRGB, fill)` → multiply `1 - shadeA * 0.7` → multiply `mix(1, lineColor, line)` → `mix(result, photo, reveal * mask)` → grain 3 %. Lines-only mode: output `lineColor` with alpha = line. | Output: final RGBA to the screen or Spout.

## Color scheme
| role | hex | use |
|------|-----|-----|
| paper (base) | `#F2EDE1` | background, warm off-white |
| paper shadow | `#D9D2C3` | fibre texture darks, vignette |
| graphite (line) | `#2B2622` | outlines, never pure black |
| hatching | `#5A534C` | lighter grey so the outline stays dominant |
| accent wash 1 | `#C9573C` | warm red-orange fill, only at the drop |
| accent wash 2 | `#3E6C8F` | cool blue fill |
| highlight | `#FFF8EC` | paper highlights where luma > 0.9 |

Mapping: the fill uses the source's own posterised colour, pulled toward the paper colour by 40 % so it reads as watercolour or marker. For a stricter palette, map posterised luma through a 4-stop ramp: `#2B2622` → `#5A534C` → `#C9573C` (or `#3E6C8F`) → `#F2EDE1`. Over time: black-and-white for verses and colour only on the drop (variation "colour held back"), and accent 1 vs 2 swapped per phrase (16 bars).

LED walls: a paper look is a bright full-screen field, so it is very hot on LED. Cap paper at about 70 % output brightness (master or a Levels output white of 0.7). Keep the line at `#2B2622`, not zero, to avoid black crush and dead-pixel shimmer on low-bit panels. Line-to-paper contrast is about 10:1. For dark clubs, the inverted variant (chalk `#E8E2D4` lines on `#1A1816` board) is kinder to eyes and power budgets.

## Blending and compositing
- Lines, hatching and fill all use **Multiply** over the paper. Graphite only darkens, so Multiply behaves like real pencil, and overlapping strokes get darker the way real ones do.
- The photo comes in through a **mask** (wipe) or a plain crossfade, not a blend mode, so the photo stays photographic. The crossing between two worlds is the story.
- Lines-only output: premultiplied alpha. In Resolume, put the layer in **Alpha** or **Multiply** over a light generative layer, or invert the line colour and use **Add** or **Screen** over a dark layer.
- No feedback loop. Persistence comes from the hold buffer, not from smearing. An optional "smudge": 10 % mix of the previous composite blurred 3 px, only on breaks.
- Post chain in order: paper grain (3 %, static per boil step, not per frame) → vignette (15 %, `#D9D2C3`) → optional sharpen 0.2. No bloom, no chromatic aberration.

## Motion and timing
- **Boil:** 12 drawings/s free-running, or 1/16 note BPM-locked. Jitter 0.004 UV at rest.
- **Kick:** jitter jumps to 2.5× on the step after the kick and decays over 2 steps. Line weight steps +0.5 px for 1 beat.
- **Hi-hats:** re-seed the hatch noise only (an extra step for the hatching layer), so the shading flickers faster than the outline.
- **Snare / pad:** trigger the reveal wipe, 1 bar sweep, ease-in-out sine. Alternate direction each time.
- **Build:** edgeLo goes down from 0.2 to 0.08 over 8 bars, so more and more lines are drawn and the page fills up.
- **Drop:** colour fill snaps from 0 to 70 % on beat 1, boil goes to 1/8 (chunkier) for 4 bars, and the photo flashes through at 100 % for 1/16 then drops back.
- **Break:** fill 0, hatching off, lines only and thin, boil slowed to 4 drawings/s. The image feels like a sketchbook page being looked at.
- Avoid constant uniform wobble on a static shot (research: boring on a big screen). Something should change every 8 bars: density, fill or reveal.

## Parameters
| name | range | default | what it does on stage | suggested mapping |
|------|-------|---------|----------------------|-------------------|
| boil | 2–16 drawings/s (or 1/4–1/32 note) | 12 / 1/16 | how fast the drawing redraws; low = jerky, high = shimmer | BeatStep Pro encoder; BPM-sync toggle on pad |
| jitter | 0–0.012 UV | 0.004 | how far lines wander from the image | KeyStep mod strip; kick envelope adds up to 2.5× |
| density | edgeLo 0.3–0.05 (inverted on the fader) | 0.15 | how many lines are drawn, from contours only to the full page | fader; automate over the build |
| weight | 0–2 px | 0.7 | pencil thickness | encoder; kick step +0.5 |
| fill | 0–0.8 | 0 | colour wash amount | fader; snap to 0.7 on drop (pad) |
| reveal | 0–1 | 0 | photo breaking through (crossfade or wipe position) | fader for crossfade, pad triggers 1-bar wipe |

## Build recipes

### Resolume Arena
- **Quick chain from built-in effects** (check names in your version's effects browser): source clip → Blur (small, about 1–2 px) → Edge Detection → Invert RGB (dark lines on white) → Threshold or Levels (crush to line and paper) → Colorize to tint toward graphite. Put a solid colour `#F2EDE1` on the layer below, and set the line layer to Multiply. Add a Displace or wave-type distortion with a small amount for wobble. For the boil, use a Strobe- or Stutter-style frame hold if your version has one, or lower the clip's frame rate in clip settings. This gives a usable look, but the jitter is not stepped and there is no hatching.
- **Proper version as a custom ISF effect** (fits one effect slot on the source layer): a multi-pass ISF with passes 0–4 above. Pass 0 uses a `PERSISTENT` buffer for the hold. Inputs exposed as sliders: boil, jitter, density, weight, fill, reveal, hatchDensity, plus a `linesOnly` bool and colour inputs for paper and line. ISF docs in Resolume: [resolume.com/support/en/isf](https://resolume.com/support/en/isf).
- Layer setup: L1 paper (solid colour + paper texture), L2 source with the ISF (lines-only off), L3 the photo duplicate with the wipe mask clip (Alpha mode) for reveals. Map the reveal wipe to a clip triggered by a BeatStep Pro pad. Set the boil parameter's BPM sync in the ISF's time input from Resolume's beat clock.
- REST/OSC: expose the six parameters on the dashboard so they can be driven from the [Resolume REST API](https://resolume.com/docs/restapi/) or OSC.

### Resolume Wire
- Inputs: `Texture In` (source), `BPM / Beat` clock node, six exposed `Float` parameters, a `Bool` linesOnly.
- Boil: Beat clock → Multiply by division (2, 4) → Floor → this is `tStep`. Hash it into `seed` with a small math chain (sin × 43758.5, fract). Change-detect on tStep → trigger.
- Hold: a frame-hold/sample-and-hold texture node, or a feedback node that only writes on the trigger. Then Gaussian Blur, small radius.
- Lines: a GLSL/shader node for wobble + Sobel (pass 1) fed by seed and jitter. Then a second shader node for dilate, or skip it.
- Shade: shader node for hatch, stipple and posterise (pass 3).
- Composite: shader node or a chain of Blend nodes in Multiply: paper colour → fill → shade → line. Then Mix with the source by reveal × wipe mask (mask from a Gradient or Ramp node with an animated offset).
- Audio: FFT node → low band → envelope (attack 5 ms, release 200 ms) → add to jitter; mid band → weight. Exposed on the patch: boil, jitter, density, weight, fill, reveal.

### Unreal Engine 5.7
- **Post Process Material** (Material Domain: Post Process, Blendable Location: Before Tonemapping for scene-linear control, or After Tonemapping for exact paper hex values; after is easier for this look).
- Nodes: `SceneTexture:PostProcessInput0` for colour, `SceneTexture:WorldNormal` and `SceneDepth` for clean object edges (the Codrops approach of adding normal edges to colour edges, weight 0.6 colour and 0.3 normal). Sobel via 8 `SceneTexture` samples with `ScreenPosition` + offsets (`Custom` node or a Material Function holding the 3×3 kernel). Wobble: `Noise` node or a tiling noise texture sampled at `ScreenPosition * freq + seed`, added to the UVs. Boil: `Time` → Multiply boilFps → `Floor` → Divide → hash → seed.
- Hatching: `Rotator` on the screen UV at 45° → `Frac` → `Step`, gated by luma thresholds via `If` or `SmoothStep`.
- Post Process Volume (Unbound): add the material to Post Process Materials. Turn Bloom, Lens Flares, Chromatic Aberration and Film Grain off, and set Exposure to a fixed value (Manual) so the paper does not drift.
- Remote Control: expose the Material Parameter Collection values `Boil`, `Jitter`, `Density`, `Weight`, `Fill`, `Reveal`, map them to OSC addresses and MIDI CCs from the KeyStep/BeatStep. Send the BPM from Resolume as OSC, so the boil locks.
- Niagara source swap: render a Niagara scene (ribbons or meshes) under the post material, and normal edges will draw each particle as a sketch. Output through the Spout plugin to Resolume (lines-only with alpha for overlay) or via NDI to others.

### Godot
- Godot 4, `CanvasLayer` → `ColorRect` full-screen with a `canvas_item` shader reading `hint_screen_texture` (for 2D or video), or a full-screen quad with a spatial post shader reading `hint_screen_texture`, `hint_depth_texture` and `hint_normal_roughness_texture` for 3D (Forward+).
- Hold buffer: a `SubViewport` with `render_target_update_mode` set to Once, re-armed by a script each boil step. Its `ViewportTexture` feeds the line shader.
- Start point: Arri's CC0 [Pencil screen space shader](https://godotshaders.com/shader/pencil-screen-space-shader/) for luma-threshold hatching (uses 4 threshold uniforms; a Godot 4 fix is in the comments). Add the Sobel and wobble on top.
- Uniforms to expose: `boil_fps`, `jitter`, `edge_lo`, `line_weight`, `fill`, `reveal`, `hatch_density`, `paper_color`, `line_color`, `lines_only`. Drive them from an OSC or MIDI script (Godot has `InputEventMIDI`).

## Audio reactivity
| band | drives | smoothing | threshold |
|------|--------|-----------|-----------|
| sub/kick 40–120 Hz | jitter burst (+150 %) and weight step (+0.5 px) | attack 5 ms, release 180 ms; applied only at the next boil step (sample-and-hold), so the line jumps between drawings, not within one | onset > 0.6 of the running peak |
| snare 1–3 kHz transient | trigger reveal wipe | onset trigger, 1-bar lockout | onset > 0.7 |
| hi-hat 6–12 kHz | extra hatch re-seed, stipple density +20 % | attack 2 ms, release 80 ms | > 0.5 |
| overall RMS | density (edgeLo −0.05 at full level) | attack 300 ms, release 1.5 s | none |

Rule: audio only changes values on boil steps. Smooth audio motion between steps breaks the hand-drawn illusion.

## Performance tips
- Cost at 1080p: the hold and blur pass is cheap. Sobel is 9 taps (cheap). Dilate at 2 px is about 13 taps (moderate). Shade is cheap. The whole chain is well under 1 ms on a mid-range GPU. At 4K, run passes 0–1 at half resolution and upscale the line mask with bilinear filtering; lines get a soft pencil edge for free.
- Big LED walls with low pixel pitch: 1 px lines vanish. Scale line weight and hatch frequency to the output resolution (think in "lines per wall height", hatch 60–100 per height). Do not use the camera's own resolution.
- Odd aspect ratios (32:9 strips, columns): compute noise and hatch in aspect-corrected UV (`uv.x *= width / height`), or hatching turns into different angles and the wobble stretches.
- Camera noise and compression blocks create false edges. Keep the pre-blur, and add a little light on the subject. Footage with clear silhouettes and mid-tone backgrounds works best.
- The stepped hold means the output is effectively at 8–12 fps by design. Do not "fix" it with frame blending.
- Bright paper on a full LED wall draws a lot of power and blinds the front row. Cap brightness (see Color scheme) or use the inverted chalkboard variant.

## Further references
- [Codrops: Sketchy pencil effect with Three.js post-processing](https://tympanus.net/codrops/2022/11/29/sketchy-pencil-effect-with-three-js-post-processing/) — Sobel on colour + normals, noise stipple and UV offset wobble. The basis of passes 1 and 3.
- [Godot Shaders: Pencil screen space shader (Arri, CC0)](https://godotshaders.com/shader/pencil-screen-space-shader/) — luma-threshold hatching layers on a paper texture.
- [Resolume: ISF](https://resolume.com/support/en/isf) — how to load custom multi-pass ISF effects in Arena.
- [AWN: Waking Life and Liquid Caricature](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature) — the visual language of drifting features and wobbling lines.
