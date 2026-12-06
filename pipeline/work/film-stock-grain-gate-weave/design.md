# Film Stock Grain, Gate Weave and Halation — design

## Look
Any source (clean Unreal renders, camera feeds, stock clips, other chapters of this book) looks as if it was shot on 16 mm or 35 mm colour negative and projected from a print. A fine grain moves over the image. It changes on every film frame (24 per second, not 60) and is densest in the mid-tones and shadows, so dark areas breathe and bright skies stay smooth. Lights, LED strips and bright windows grow a soft red-orange halo that bleeds into the dark around them, as on Vision3 500T under tungsten (compare the Super 16 single take of Billie Eilish's "What Was I Made For?", research.md). The whole frame drifts by a pixel or two, slowly, the way film sits in a gate. Colour is warm, shadows are deep but not crushed to zero, highlights roll off softly. The optional "dirty print" layer adds dust specks, a hair now and then, a vertical scratch that lingers for a few seconds, and a slight lamp flicker. On a hit, the projector stutters (frame hold) or a frame burns through in a white-hot hole with a strong orange rim. The mood is intimate and analogue, "real camera, real gate". The effect has to stay subtle by default and get heavy only when the music asks for it.

## Layer stack
Bottom to top. Layers 2 to 9 are one multi-pass effect placed last in the chain (group or composition effect), so every source ends up on the same "film".

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|--------------------|-----------|---------|-------|
| 1 | Source mix | any footage, camera, UE via Spout/NDI, other effects | Normal | 100 % | clean, preferably not already sharpened or noisy |
| 2 | Film cadence | frame-rate quantiser (24 fps clock) and frame hold buffer | — | — | drives grain seed, weave, dust; holds a frame for stutter |
| 3 | Gate weave | whole-frame UV offset + tiny rotation, 1.0–1.03 overscan | — | — | applied to the source sample, at 24 fps steps |
| 4 | Film tone | toe/shoulder curve, warm split-tone, saturation, black lift | — | — | "stock" colour; can be a 3D LUT |
| 5 | Halation | highlight key, half/quarter-res blur at two radii, red-orange tint | Screen (or Add) | 0–100 % (`halation`) | in-camera effect, so under the grain |
| 6 | Grain | luminance-weighted, per-channel, cell-size noise, new every film frame | Add (signed, centred on 0) | `grain` 0–0.15 | in the emulsion, so above halation, below dust |
| 7 | Flicker | global exposure gain per film frame | Multiply | ±0–15 % | lamp, bar-lockable |
| 8 | Print damage | dust specks, hairs, vertical scratches | Normal (dark) + Screen (white) | 0–100 % (`dirt`) | belongs to print or scan, not the stock |
| 9 | Gate and frame | gate-edge mask (soft rounded corners for 8 mm), vignette | Multiply | 0–100 % | the "film format" frame |
| 10 | Burn transition | burn-through hole, white core, orange rim, char edge, feeds a halation boost | Normal over all | 0–100 % (trigger) | one-shot, 0.5–1 beat |
| 11 | Output | clamp, final black floor for LED, output to wall / Spout | — | — | no sharpen after grain |

## Techniques

**1. Film cadence (24 fps inside a 60 fps show)**
1. `filmFrame = floor(time * cadence)`, with cadence 24 by default (18 for 8 mm "home movie", 12 for a choppy music-video look).
2. Every random thing (grain seed, weave value, dust layout, flicker gain) is a function of `filmFrame`, not of the render frame. At 60 fps each film frame shows 2–3 render frames, which is exactly the "film breath" rhythm. Grain that changes at 60 fps reads as video noise.
3. The source itself keeps running at full rate unless `stutter` is on. Optionally sample the source into a hold buffer only when `filmFrame` changes, for a full 24 fps judder (cadence lock, off by default; it makes motion in UE renders look shot).
4. Stutter: when triggered, freeze `filmFrame` and the hold buffer for n beats (1/4, 1/2, 1). Grain, weave and dust freeze too, because it is the same frame being projected again. That detail sells it.

**2. Gate weave** (era difference from FX Elements, via [No Film School](https://nofilmschool.com/four-elements-film-emulation))
1. Two layers of motion per axis: a slow drift `d = smoothNoise1D(filmFrame * 0.08)` (one swing every 1–3 s) and a per-frame jitter `j = hash(filmFrame) − 0.5`.
2. Offset in frame-relative units: `dx = weave * (0.6 d + 0.4 j) * 0.002`, `dy = weave * (0.5 d' + 0.5 j') * 0.003`. Vertical gets more, because the pull-down claw causes most unsteadiness. At weave 1 that is about ±2 px horizontally and ±3 px vertically on a 1080 p frame, the subtle "1970s" setting.
3. Era dial: `era` 0..1 scales the jitter part by up to ×6 and adds rare jumps: with probability `era * 0.05` per film frame, `dy += ±0.01–0.02` (20–40 px) for one frame. This is the "1930s" end.
4. Rotation `rot = weave * 0.03° * d''` around the frame centre. Scale the sample up by `1 + 0.004 * weave * (1 + 5 era)` to hide the moving edges, or let the black gate edge show (technique 7).
5. Apply as `uv = (uv − 0.5) * R(rot) / overscan + 0.5 + (dx, dy)`, aspect-correct (multiply x by height/width before rotating, undo afterwards).

**3. Halation** (method after [Mixing Light](https://mixinglight.com/color-tutorial/emulating-film-halation-in-davinci-resolve): key highlights, blur red and green, recombine)
1. Highlight key on the toned image: `L = dot(rgb, (0.2126, 0.7152, 0.0722))`, `h = smoothstep(thr, thr + knee, L)`, thr 0.70 (range 0.5–0.95), knee 0.15. Multiply by the pixel's own brightness so a bright lamp gives more than a dim white wall: `H = h * L`.
2. Downsample H to half res, then to quarter res. Separable Gaussian blur at quarter res with two radii: tight `r1 = 6–12 px` and wide `r2 = 24–60 px` (in 1080 p pixels). `Hb = 0.6 * blur(r1) + 0.4 * blur(r2)`.
3. Edge-hugging (the second Mixing Light method): `glow = max(Hb − 0.7 * H, 0)`. This removes most of the glow from inside the bright core, so the colour lands on the dark side of the edge, where real halation shows.
4. Tint: red layer gets most, green some, blue none: `halo = glow * (1.00, 0.35, 0.08) * halation * 1.5` (tint #FF5A14 at full). Blend with Screen: `rgb = 1 − (1 − rgb)(1 − halo)`.
5. Variant "reversed halation": swap the tint to cyan #14C8FF or set the hue from the track key (see Color scheme).

**4. Grain** (luminance-driven like LiveGrain, [No Film School](https://nofilmschool.com/four-elements-film-emulation); shadow-weighted like the [Darkness-Weighted Film Grain](https://godotshaders.com/shader/darkness-weighted-film-grain-effect/) shader)
1. Grain cell size in output pixels: `cell = grainSize * formatScale`, grainSize 0.8–2.5. formatScale from the gauge, roughly inverse to the frame width: 65 mm 0.5, 35 mm 1.0, Super 16 2.0, Super 8 4.0. On a 1080 p output, 35 mm 500T lands at about 1.5–2 px per grain.
2. Noise: at grain-cell coordinates `p = fragCoord / (cell * (squeeze, 1))` (squeeze 1.0–2.0 for anamorphic, like ARRI Film Lab), take value noise from `hash(floor(p), filmFrame)` with smooth (bicubic or smoothstep) interpolation, plus a second octave at `p * 2.1` at half weight. Remap to zero-mean, roughly Gaussian (sum of the two octaves is enough). Never use a tiled texture without a per-frame random offset, or it repeats on a big wall.
3. Per-channel: three noise fields, `nR, nG, nB`, built as `n_c = mono * corr + own_c * (1 − corr)`, corr 0.7. Blue gets ×1.3 amplitude (the blue layer of colour negative is the grainiest), green ×0.9.
4. Luminance weight: `w(L) = (0.25 + 0.75 * 4L(1 − L)) * (1 − 0.6 * smoothstep(0.75, 1.0, L))`, peaks in mid-tones, stays present in shadows, fades in clipped highlights. Then `rgb += grain * w(L) * n`. Amount presets: 50D 0.025, 250D 0.045, 500T 0.07, Tri-X B&W 0.10 with corr 1.0 and saturation 0.
5. Grain goes after halation and before dust, and nothing sharpens or blurs after it.

**5. Film tone** (warm, deep shadows, lower dynamic range: research.md "Visual language")
1. Exposure and toe/shoulder curve in display space: `x = rgb * exposure`, shoulder `x / (1 + x * 0.35)` renormalised, toe `pow(x, 1.08)`. Or a filmic LUT if your host has a LUT effect.
2. Black lift to 0.025 (#060606) and white clip at 0.96: film never hits pure 0 or pure 1. For LED walls see Color scheme.
3. Split tone: shadows pushed toward #1E2B2A (teal-green), highlights toward #FFE0B5 (warm), each 10–20 %, weighted by `1 − smoothstep(0, 0.4, L)` and `smoothstep(0.55, 1, L)`.
4. Saturation ×1.10 in mid-tones, ×0.85 in highlights (dye-layer roll-off).

**6. Flicker and print damage** (dust is a scan or print addition, not the stock: [Film Emulation Showcase](https://vimeo.com/537437672))
1. Flicker: `gain = 1 + flicker * 0.12 * (hash(filmFrame) − 0.5) + flicker * 0.05 * sin(2π * beatPhase)`. Optional bar-lock: dip by 8 % on beat 1 of each bar.
2. Dust: per film frame, `count = dirt * 12` specks. For each `i`, position `hash2(filmFrame, i)`, radius 1–6 px (rare up to 14 px), soft irregular blob (circle SDF distorted by noise). 80 % dark (#0A0806 at 70–90 % alpha, dust on a print projects black), 20 % white (#F2EEE4, dust on a negative scan). Each speck lives exactly one film frame.
3. Hairs: with probability `dirt * 0.03` per film frame, a curved hair: a quadratic Bézier SDF with 1.5 px width, 40–200 px long, dark, persists 3–8 film frames with ±1 px jitter.
4. Scratches: up to 3 vertical lines. Each has an x position that drifts `±0.002` per frame (random walk), life 1–6 s, width 1–2 px, brightness either +0.4 (base scratch, white) or −0.3 (emulsion scratch, dark, slightly green #4A5A2A on colour prints). Opacity flickers per film frame 50–100 %, and the line breaks up along y with `step(0.2, noise(y * 0.02, filmFrame))`.
5. Damage is drawn in screen space *after* grain, but the scratches and dust ride with the gate weave offset (they are on the film), so add (dx, dy) to their coordinates.

**7. Gate, format and burn-through**
1. Format preset picks aspect and gate shape: 35 mm 1.85:1 hard matte, Super 16 1.66:1 with soft 1–2 % edges, Super 8 1.33:1 with rounded corners (corner radius 4 % of height) and a visible black surround, 65 mm 2.2:1. Letterbox/pillarbox into the wall's aspect; never stretch.
2. Gate mask: rounded-box SDF, edge softness 0.003–0.01. The gate is fixed; only the image moves under it, so at high `era` the image edge visibly slides against the black frame.
3. Vignette: `1 − vig * pow(length((uv − 0.5) * (1, aspect)), 2.2)`, vig 0.15–0.35, tinted slightly warm.
4. Burn-through (trigger, 0.5–1 beat): seed point `c` random. Radius `r(t) = easeIn(t) * 1.4` (frame-relative) with a noisy boundary `d = length(uv − c) − r + 0.06 * fbm(uv * 6 + t)`. Colour ramp by `d`: inside `d < −0.02` white #FFFFFF, rim −0.02..0 #FFD27A → #FF7A1A, char band 0..0.03 #2A0E02, outside untouched. Push the burn region into the halation key at ×3, so the hole glows orange around its rim.
5. Combine: on burn end, cut to the next clip under a short white (2 film frames), which is the classic film-melt transition.

## Shaders
Render order per output frame: P0 → P1 → P2 → P3 → P4. Two persistent buffers: `HOLD` (frame hold) and `SCRATCH_STATE` (optional; scratch life can also be fully hash-driven from `floor(time / life)` slots, which needs no state).

**P0 Cadence + weave + tone** (full res)
- Inputs: `src`, `HOLD` (persistent), uniforms `time`, `cadence`, `weave`, `era`, `stutter`, `holdNow` (bool), `exposure`, `formatScale`.
- Per pixel: compute `filmFrame` (frozen when stutter is active) → weave offset and rotation (technique 2) → sample `src`, or `HOLD` while holding → film tone curve, split-tone, saturation (technique 5).
- Output: `TONED` (RGBA16F if available, else RGBA8). When not holding and `filmFrame` changed, also write `TONED` into `HOLD`.

**P1 Highlight key + downsample** (half res)
- Inputs: `TONED`, uniforms `thr`, `knee`, `burnMask` (from P4 of the previous frame, or recomputed analytically, it is cheap).
- Per pixel: 4-tap box downsample → luma → `H = smoothstep(thr, thr + knee, L) * L` + burn boost.
- Output: `HKEY` half res, single channel (R16F).

**P2 Halation blur, horizontal** and **P3 Halation blur, vertical** (quarter res)
- Inputs: `HKEY` (sampled with linear filtering into quarter res), uniform `radius` (scaled by 1/4).
- Per pixel: 9–13 tap Gaussian using bilinear tap merging, two radii in one pass written to R and G channels (tight in R, wide in G).
- Output: `HBLUR` quarter res, RG16F. Ping-pong between two quarter-res buffers.

**P4 Composite** (full res, output resolution)
- Inputs: `TONED`, `HKEY`, `HBLUR` (bilinear upsample; use a 4-tap tent upsample to avoid blocky glow), uniforms `halation`, `tint`, `grain`, `grainSize`, `squeeze`, `flicker`, `dirt`, `format`, `vig`, `burn` (0..1 progress), `filmFrame`, `beatPhase`.
- Per pixel, in order: halation (`glow = max(Hb − 0.7 H, 0)`, Screen with tint) → grain (technique 4) → flicker gain → dust, hairs, scratches (technique 6) → burn-through colour ramp → gate mask and vignette → final black floor and clamp.
- Output: final frame, 8-bit is fine here because grain dithers the banding away.

Cost: P0 and P4 are a handful of ALU ops plus 1–2 texture reads; dust loops over ≤ 12 specks per pixel (do a grid lookup instead if you raise the count: split the frame into 8×8 cells, one possible speck per cell). P2/P3 at quarter res are almost free.

## Color scheme
| role | hex | use |
|------|-----|-----|
| black floor | #060606 | film base, never pure black |
| shadow tint | #1E2B2A | split-tone in shadows (cool teal-green) |
| mid warm | #C08A5A | reference skin/wood tone the curve should keep |
| highlight tint | #FFE0B5 | warm shoulder |
| halation | #FF5A14 | default red-orange glow (rgb weight 1.00 / 0.35 / 0.08) |
| halation, tungsten 500T | #FF3A0A | deeper red for night shows |
| halation, reversed | #14C8FF | cyan variant |
| dust dark | #0A0806 | print dust, hairs |
| dust light / base scratch | #F2EEE4 | negative-scan dust, white scratches |
| emulsion scratch | #4A5A2A | dark green-tinted scratch on colour prints |
| burn core / rim / char | #FFFFFF / #FF7A1A / #2A0E02 | burn-through ramp |

- Mapping: curve + split-tone (or a 3D LUT built for the stock), then halation as a fixed tint, then grain in all three channels.
- Over time: a `stock` preset (50D daylight, 250D, 500T tungsten, Tri-X B&W) sets grain amount, halation tint and split-tone together. Switch on song sections, not freely: 50D for quiet intros, 500T for the main body, Tri-X for a breakdown.
- Key-following halation (variant): hue of the halation tint = `keyIndex / 12` around the colour wheel, saturation 0.9, so the glow follows the tonic. Keep it off by default, the red-orange is the signature.
- LED walls: LED blacks are true black, and a 0.025 lift reads as grey haze on a dark stage. Set the black floor to 0.008–0.012 for LED, 0.025 for projection. Grain must stay visible after the processor's gamma: check that the shadow grain at 0.07 does not vanish under the wall's low-level dithering, and raise `grain` by ×1.3 rather than raising contrast. Keep highlights at 0.96 max, so halation has headroom and the wall does not clip flat.

## Blending and compositing
- Halation: Screen, not Add, so stacked glows saturate softly to orange-white instead of clipping. Add is fine if the result is clamped and the tint is dim.
- Grain: signed additive (`rgb += n * w`) in display space. Overlay or Soft Light of a grey grain layer also works in hosts that only offer layer blends (grain clip at 50 % grey, Overlay, opacity 10–30 %). Never Multiply, which only darkens and kills the shadow grain.
- Dust dark: Normal with alpha (or Multiply). Dust light and base scratches: Screen.
- Flicker: Multiply by a gain near 1.0 (0.88–1.06).
- Gate mask and vignette: Multiply, last before output.
- Burn-through: Normal over everything, with its rim fed into the halation key so it glows.
- Feedback: none. The look must not smear; persistence comes only from the frame hold.
- Post chain in order: weave → tone → halation (blur inside) → grain → flicker → dust/scratches → burn → gate/vignette → black floor. No sharpening and no extra bloom after grain. If a neutral bloom is wanted for the whole show, put it *before* this effect.

## Motion and timing
- Grain, dust, flicker, weave jitter: step at `cadence` (24 fps). This is the base pulse, independent of BPM.
- Weave drift: one slow swing every 1–3 s, smoothstep-eased noise. Weave jumps (era > 0.5): random, ≤ 1 per 20 film frames.
- Scratches: appear on a random film frame, last 1–6 s, drift sideways by a few px over their life.
- BPM sync:
  - Beat: flicker dip of 5 % (`beatPhase` sine), optional.
  - Bar: one forced weave jump on beat 1 when `era` ≥ 0.6 (stays random otherwise).
  - Phrase (8 or 16 bars): change stock or format preset, crossfade over 1 bar (grain amount, tint and split-tone lerp; aspect gate animates over 1 bar with ease in-out).
- Kick: grain size pulse ×1.25 for 2 film frames, exposure flash +0.15 decaying over 120 ms, short weave jump (one frame, 4–8 px vertical).
- Drop: burn-through on the first downbeat (0.5 beat), then cut to the next clip with halation at 1.0 and stock 500T. First bar after the drop: era 0.3 for extra unsteadiness, then ease back to 0.1 over 4 bars.
- Break: "dirty projector mode": dirt to 0.6, flicker 0.5, cadence 18, stock Tri-X (desaturate), stutter holds of 1/2 beat on every second snare. On the build, ramp dirt down and halation up over the last 8 bars.

## Parameters
| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|-----------------------|----------------------------|
| `grain` | 0–0.15 (amount), with `grainSize` 0.8–2.5 | 0.05 / 1.5 | from clean digital to heavy 500T | KeyStep 37 knob 1 (amount); knob 2 (size); kick → size pulse |
| `weave` | 0–3 (with `era` 0–1) | 1.0 / 0.1 | from rock-steady to a shaky 1930s print | knob 3 (weave), knob 4 (era); bar-locked jumps at era ≥ 0.6 |
| `halation` | 0–1 (with `thr` 0.5–0.95) | 0.5 / 0.75 | red glow around lights; low thr makes everything glow | BeatStep Pro knob; bass RMS lowers `thr` |
| `dirt` | 0–1 | 0.1 | dust, hairs, scratches, flicker together (print age) | fader; hi-hat onset → dust burst |
| `format` | 0–3 continuous (65 mm, 35 mm, S16, S8) | 1 (35 mm) | grain scale, gate shape, aspect, weave | BeatStep Pro pads 1–4 snap, or knob to morph; phrase change |
| `stutter` / `burn` | trigger | off | projector frame hold (1/4, 1/2, 1 beat) / burn-through flash | BeatStep Pro pads 5–8, quantised to beat |

## Build recipes

### Resolume Arena
- **Recommended: custom ISF effect "Film Gate"** with P0–P4 as ISF PASSES (half and quarter res passes via WIDTH/HEIGHT expressions, `HOLD` as a PERSISTENT buffer). Resolume loads ISF effects ([Resolume: ISF](https://resolume.com/support/en/isf)). Inputs: grain, grainSize, weave, era, halation, thr, dirt, format, stutter (event), burn (event), cadence, bpm/beatPhase. They appear as effect sliders; right-click > MIDI map.
- Put it as the **last effect on the Composition** (or on a group that holds all content layers), so every source ends up on one film. Leave the Composition's other post (if any) before it.
- Built-in fallback chain, if you have no ISF yet: **Transform** (position X/Y animated by a random LFO at small amplitude, scale 101–103 % to hide edges), **Bloom** with a low threshold-equivalent and a **Hue Rotate**/**Colorize** after it on a duplicated layer to fake red halation (layer copy in Screen, 20–40 %), **Vignette**, and a grain clip on the top layer: a pre-rendered 24 fps grain video on 50 % grey, blend mode Overlay, opacity 15–30 %. The clip must be long (≥ 10 s) and non-looping-looking, or it reads as a texture. Dust and scratches as a pre-rendered clip on black in Screen (white specks) or on white in Multiply (dark specks).
- BPM: use the parameter's BPM sync for flicker period and the Dashboard for stutter. Stutter alternative without ISF: map a pad to set the clip's playback speed to 0 for 1/2 beat, which holds the frame.
- Audio: on `halation` threshold and `grain size`, use the parameter's audio FFT option (bass / low) with Gain and Fall values from Audio reactivity.
- Output: Advanced Output to the wall; Spout out if Unreal or TouchDesigner should receive the filmed image.

### Resolume Wire
Build as an Effect patch.
- Nodes: **Effect Input** → **GLSL Shader** (P0: cadence, weave, tone; feeds a **Feedback**-style hold texture) → **Resize** to 1/2 → **GLSL Shader** (P1 key) → **Resize** to 1/4 → **GLSL Shader** (P2 blur H) → **GLSL Shader** (P3 blur V) → **GLSL Shader** (P4 composite, takes P0, P1 and P3 outputs) → **Effect Output**.
- Hold buffer: a texture feedback/delay node stores P0 output; a **Switch**/**Mux** chooses live vs. held when the stutter trigger is active.
- Time: a **Time** node → `floor(time × cadence)` via **Math** nodes = `filmFrame`, shared by all shaders.
- Beat: **BPM / Beat** node → beatPhase into P4; stutter and burn triggers → **Envelope** (attack 0, hold = 1/4–1 beat, release 0 for stutter; attack 0, decay 0.5–1 beat for burn).
- Format macro: one float input → **Map/Remap** nodes for formatScale (0.5, 1, 2, 4), aspect, gate corner radius, weave multiplier (0.7, 1, 1.4, 2).
- Exposed inputs: grain, grainSize, weave, era, halation, thr, dirt, format, stutter, burn.
- Node names differ between Wire versions; keep the connection order.

### Unreal Engine 5.7
- **Post Process Material** in a Post Process Volume (Infinite Extent, Unbound), Blendable Location **After Tonemapping** for grain, dust, gate and weave. Put halation in a second post material at **Before Tonemapping** (scene-linear, so real HDR highlights drive it: threshold in linear 1.5–4.0 instead of 0.7).
- Weave: offset UV of **SceneTexture:PostProcessInput0** with **ScreenPosition** (ViewportUV) + offset from **Time** → `Floor(Time × 24)` → a hash (**Custom** node one-liner or a noise texture lookup at `(filmFrame/256, 0)`). For a weave that also moves UE's own bloom, offset the **camera** instead: Blueprint adds tiny `SetRelativeLocation/Rotation` jitter at 24 Hz (more physical, costs nothing).
- Halation: the built-in **Bloom** (Convolution or Standard) with a red-orange **Bloom tint** on its wider Gaussian layers (Bloom 4–6 tint #FF5A14, Bloom 1–2 near neutral) and Bloom Threshold ~1.0 gets 80 % of the look for free. For the edge-hugging version, a custom post material samples a downsampled SceneColor (or **PostProcessInput** of a lower-res bloom pass), subtracts the core and tints.
- Grain: UE has a built-in **Film Grain** section in the Post Process Volume (intensity, separate shadow/midtone/highlight intensities, texel size). Use it with texel size 1.0–2.5 for a quick version, or replace it with the custom grain for per-channel noise and 24 fps cadence (the built-in grain has no cadence control).
- Dust and scratches: procedural in the After Tonemapping material (Custom node with the ≤ 12 speck loop) or a flipbook texture of scanned dust on a 24 fps **Flipbook** node, Screen/Multiply.
- Parameters: **Material Parameter Collection** `MPC_Film` with Grain, GrainSize, Weave, Era, Halation, HaloThreshold, Dirt, Format, Stutter, Burn, Cadence. Expose in a **Remote Control Preset** with OSC and MIDI bindings: KeyStep 37 knobs for continuous ones, BeatStep Pro pads for Stutter/Burn (MIDI note → Blueprint event → timeline curve into MPC).
- Stutter in UE: set **Global Time Dilation** to ~0 for the hold, or capture to a render target and show it, so the world truly freezes.
- Output: Spout via Off World Live, or NDI, into Resolume. If Resolume already applies the film effect to the mix, keep UE clean to avoid double grain.

### Godot
- Godot 4: a **CanvasLayer** at the top with a full-rect **ColorRect** and a `canvas_item` shader reading `hint_screen_texture` (single-pass version: tone, grain, dust, flicker, gate; halation with a cheap 12-tap ring blur in the same shader).
- Multi-pass: **SubViewport** chain. SV_A (full res) renders the scene + P0; SV_B (half res) P1; SV_C/SV_D (quarter res) P2/P3; final ColorRect does P4, reading the **ViewportTexture**s. Hold buffer: a SubViewport with `render_target_clear_mode = Never` and `render_target_update_mode = Once` that you re-arm only when `filmFrame` changes and stutter is off.
- Uniforms: `grain`, `grain_size`, `squeeze`, `weave`, `era`, `halation`, `halo_threshold`, `halo_tint`, `dirt`, `format`, `film_frame` (int, from GDScript), `beat_phase`, `burn`, `black_floor`.
- MIDI: GDScript `_input(InputEventMIDI)` maps CCs to uniforms; BPM clock from MIDI timing or an OSC addon.
- The [Darkness-Weighted Film Grain Effect](https://godotshaders.com/shader/darkness-weighted-film-grain-effect/) (CC0, Godot 4) is a starting point for the luminance weighting; feed it `film_frame` instead of `TIME` for 24 fps grain.

## Audio reactivity
| band | drives | smoothing | threshold |
|------|--------|-----------|-----------|
| Kick (40–100 Hz onset) | grain size ×1.25 for 2 film frames; exposure flash +0.15; one weave jump 4–8 px | attack 0 ms, release 120 ms | onset at −10 dB relative to running peak |
| Bass (30–150 Hz RMS) | halation threshold down from 0.80 to 0.55, so loud passages bloom red | attack 60 ms, release 500 ms | below −30 dB no change |
| Low-mids (200–800 Hz RMS) | grain amount +0–0.03 (density follows body of the mix) | attack 150 ms, release 800 ms | none |
| Hi-hats (6–12 kHz onset) | dust burst: dirt +0.3 for 1 film frame; re-seed grain offset | instant, 1 film frame | gate −35 dB so silence is clean |
| Overall silence (full-band RMS < −40 dB for > 2 bars) | dirty projector mode: flicker 0.5, scratches on, cadence 18 | fade 1 bar in, 1 beat out | as stated |

Smooth all continuous mappings, and never let audio drive weave continuously: constant shaking reads as a broken signal, not film.

## Performance tips
- Total cost is small: 2 full-res passes, 1 half-res, 2 quarter-res. At 3840×2160 well under 1 ms on a mid-range GPU. The only loops are the blur taps (quarter res) and the dust loop (≤ 12, or grid-based).
- Grain must be computed at **output (wall) resolution**, not at the source or a preview resolution. Grain rendered at 1080 p and scaled up to a 4K wall becomes soft blobs; at pixel-mapped LED with a low native resolution (e.g. 1152×648), set `grainSize` to 0.8–1.0 so one grain ≈ one LED pixel, otherwise it reads as video noise or vanishes.
- On LED with big pixel pitch (> 4 mm), grain amount needs ×1.3–1.5 to read from the audience; halation radius in pixels should shrink with pixel count, so define radii in frame-relative units (0.005–0.03 of height) rather than pixels.
- Odd aspect ratios (32:9 strips, columns): compute grain cells, dust radii and weave in pixel units derived from **height**, not width, so they keep their size. Gate format masks letterbox/pillarbox to the wall; on very wide walls, use 65 mm (2.2:1) or 35 mm anamorphic with squeeze 2.0.
- Cadence vs. refresh: at 50 Hz (PAL-region LED processors) 24 fps gives an uneven 2:2:2:3 pattern. Use cadence 25 on 50 Hz outputs.
- Temporal smoothing: LED processors and some codecs (NDI, H.264 Spout recorders, AV1 with grain synthesis) can blur or strip grain. Apply the effect on the final output machine, after any compression.
- Pitfalls: a static or tiled grain texture repeats visibly at wall size; grain updated at 60 fps looks like video noise; weave above ~4 px at default reads as a tracking bug; double application (UE grain + Resolume grain) gives muddy noise.

## Further references
- [Mixing Light: Emulating Film Halation in DaVinci Resolve](https://mixinglight.com/color-tutorial/emulating-film-halation-in-davinci-resolve) — highlight key, red/green blur and edge-hugging matte, the basis of technique 3.
- [No Film School: The 4 Elements That Can Make Digital Footage Look Like the 1970s](https://nofilmschool.com/four-elements-film-emulation) — colour, grain, halation and gate weave as used on *The Holdovers*.
- [Godot Shaders: Darkness-Weighted Film Grain Effect](https://godotshaders.com/shader/darkness-weighted-film-grain-effect/) — CC0 Godot 4 shader with grain weighted toward dark pixels.
- [ARRI Film Lab](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab) — reference for parameter set: grain character (50D, 200T, 500T), size, halation, gate weave, formats 8 mm to 65 mm, anamorphic squeeze.
