# Ben-Day CMYK Halftone Pop — design

## Look

Any footage comes out as a printed comic page blown up to wall size. Four ink screens (cyan, magenta, yellow and black dots) sit on warm newsprint white. Each screen is a rigid grid at its own angle, and where they overlap they form small rosettes. From a distance the eye mixes the dots back into colour: skin turns into pink dot fields, shadows into dense black dots, sky into cyan dots with a yellow haze. Up close, and on an LED wall everyone is "up close", the dots are what you see. The design has two styles you can blend between. **Process** is the photographic halftone, where dot size follows the image. **Ben-Day** is the Lichtenstein pop look: the image is flattened into a few solid primaries, mid-tones become fields of *equal-sized* dots, and a thick black ink line traces the edges. In the research's terms, true Ben-Day dots have one size, while halftone dots change size ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)). The dots move with the music. They swell toward solid colour on the kick, jump from newsprint grain to giant comic dots on the bar (a "dot dolly", like zooming in on a page), and the four plates drift out of register and snap back on the drop. The mood is loud, graphic and cheerfully mechanical: Whaam! as a live camera filter.

Design rules: **(1) inks only subtract.** Every plate darkens the paper, so nothing is ever brighter than the paper. **(2) dot size is always set in output pixels**, never in normalised UV. **(3) something about the screen is always moving** (size, register or angle). A frozen grid reads as a filter preset (research.md, "boring risks").

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Paper | flat paper colour `#F4EEDC` (newsprint) or `#FBF8F0` (clean comic white), plus optional low-contrast fibre noise (amplitude 2–4 %) | Normal | 100 % | the white of the print; never pure `#FFFFFF` on LED walls (see Color scheme) |
| 2 | Source | any clip, camera, text, or a Spout/NDI feed from UE or TouchDesigner | feeds the effect only | — | big shapes and faces work best; busy wide shots turn to mush above 32 px dots |
| 3 | Prefilter | levels and gamma lift, then a box blur to cell scale (pass P0) | inside the effect | — | stops dark footage printing as solid black and stops dots shimmering |
| 4 | Separation | RGB → C, M, Y, K coverages with adjustable black generation (Process), or palette posterise into flat inks (Ben-Day) | inside the effect | — | `style` cross-fades between the two |
| 5 | Edge plate | Sobel edges of the prefiltered luma → thick black outline (pass P1) | Multiply, inside the effect | 0–100 % via `line` | Ben-Day style only; fades out in Process style |
| 6 | Yellow plate `#FFE600` | dot screen at 0°, own offset | Multiply onto paper | 100 % | the weakest ink, so it takes the angle most prone to moiré |
| 7 | Magenta plate `#E5007E` | dot screen at 75° | Multiply | 100 % | |
| 8 | Cyan plate `#009FE3` | dot screen at 15° | Multiply | 100 % | |
| 9 | Black plate `#1A1718` | dot screen at 45°, or solid fills in Ben-Day style | Multiply | 100 % | printed last, carries the drawing |
| 10 | Ink spread | 0.3–0.6 px blur plus a slight multiply darkening where dots overlap (optional) | inside the effect | — | softens the digital edge; never sharpen after this |
| 11 | Dry/wet | effect output against the untouched source | Resolume effect Opacity / Lerp | 0–100 % via `mix` | lets you fade the print in on a build |
| 12 | Output | at wall-native resolution, no scaling after layer 10 | — | — | scaling after the print blurs or aliases the dots |

Layers 3–10 are one effect (one ISF, one UE post-process material, one Godot canvas shader). The screen angles 15°, 75°, 0° and 45° for C, M, Y and K follow [Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/) and the [WebGL halftone shader tutorial](https://itn-web.it.liu.se/~stegu76/webglshadertutorial/shadertutorial.html).

## Techniques

**1. Prefilter (average per cell, lift the darks)**
1. Downscale the source to 1/2 resolution, then box blur it with a radius of about `cell / 4` output pixels. Each dot then shows the average colour of its cell, not one random pixel. Point sampling makes the dots flicker on moving footage.
2. Apply levels: `rgb = pow(rgb, gamma)` with `gamma` 0.6–1.0 (default 0.8), then `rgb = mix(black_lift, 1, rgb)` with `black_lift` 0–0.15. This answers the research's warning that dark footage "prints mostly black dots".
3. Optional saturation boost of 1.0–1.6×. Comic print lives on saturated primaries.

**2. CMYK separation with black generation (Process style)**
1. `k = 1 - max(r, g, b)`. This is the simple conversion from [Ameye](http://ameye.dev/notes/halftone-shader/).
2. `c = (1 - r - k) / (1 - k)`, and likewise for m (green) and y (blue). Clamp the divisor to at least 0.001 so pure black does not divide by zero.
3. Black amount (UCR): `k_out = k * ucr` with `ucr` 0–1. Add the removed black back into the colours: `c_out = c * (1 - k_out) + (k - k_out)`, and likewise for m and y. At `ucr = 0` the blacks are built from overlapping CMY dots, giving muddy brown "cheap comic" shadows. At `ucr = 1` the blacks are crisp and printed by K.
4. Dot gain curve per ink: `cov = pow(cov, gain_gamma)` (0.7–1.4), then the kick pump `cov = cov + pump * (1 - cov) * 0.6`. The pump pushes every dot toward solid ink without changing the grid.
5. Cap K at 0.9 so the deepest shadows still show a sliver of paper and keep the dot texture.

**3. Rotated dot screen with neighbour search**
1. Work in output pixels: `p = fragCoord - centre`. Rotate by the plate angle `a_i + spin`, then add the plate offset `o_i` (misregistration) and divide by `cell`. `cell_id = floor(q)`, `f = fract(q)`.
2. Optionally use a staggered grid, shifting odd rows by half a cell ([Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/)). This packs the dots like the hexagonal arrays in many comics. Use it as a toggle; the default is a square grid.
3. For each of the 3×3 neighbour cells: get its centre, rotate it back into screen space, sample the separation at that point, and compute the dot radius `r = r_max * sqrt(cov)` with `r_max = 0.72` of a cell. Using the square root of coverage makes the dot *area* track the ink ([Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/)). Because `r_max` is above 0.5, neighbouring dots merge into solid ink at high coverage, which is why the neighbour search is needed. Paper's shader samples about 36 neighbouring cells per pixel for the same reason ([Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader)).
4. Signed distance to the dot is `d = length(pixel - centre) - r`. The coverage mask is `1 - smoothstep(-aa, aa, d)`, with `aa = 0.75 * fwidth(d)` for crisp but clean edges ([WebGL halftone tutorial](https://itn-web.it.liu.se/~stegu76/webglshadertutorial/shadertutorial.html)).
5. Combine the neighbours with `max`, the clean print. For the gooey ink variant, merge them with a polynomial smooth-min on `d` (k = 0.05–0.3 cells) ([Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/)).
6. Edge roughness: add value noise (frequency 3–6 per cell, amplitude 0–0.08 cell) to `d`. This gives dots the hand-pressed edge of cheap stock.

**4. Ben-Day posterise (Lichtenstein style)**
1. From the prefiltered colour, find the nearest of five ink targets: paper, yellow, red (M+Y), blue (C+M) and black, by squared RGB distance weighted (0.3, 0.59, 0.11). That gives a flat zone ID.
2. Within each zone, the luma decides between solid and dots. If luma is below `solid_thresh` (default 0.45), the zone is solid ink. If it is between that and `paper_thresh` (default 0.82), the zone gets **equal-sized dots** (fixed `cov = benday_cov`, default 0.35) of the zone ink on paper. Above `paper_thresh`, the zone is bare paper. Light warm tones (skin) thus become red/magenta dots on white, the classic pink.
3. The zone ink is then expressed as C, M, Y and K coverages, either solid (1.0) or `benday_cov`. That way the same plate renderer (technique 3) draws it, and all four screens keep their angles.
4. `style` (0 = Process, 1 = Ben-Day) lerps the per-plate coverages between techniques 2 and 4 *before* the dot renderer. The dots morph smoothly instead of cross-fading two images.

**5. Black ink outline (Ben-Day style)**
1. Run Sobel on the luma of the prefiltered image at 1/2 resolution and get the gradient magnitude `g`.
2. `edge = smoothstep(line_thresh, line_thresh + 0.08, g)`, with `line_thresh` 0.10–0.35.
3. Thicken it with a 5-tap max (dilate) in output space, sized by `line_px` 2–8 px at 1080p.
4. Multiply `1 - edge * line` with the black ink colour onto the result. Lichtenstein's lines are solid, so they are never screened.

**6. Misregistration (plate drift)**
1. Each plate gets an offset `o_i = drift * (static_dir_i + 0.5 * lfo_i(t))`. The `static_dir_i` are unit vectors at 0°, 120°, 240° (C, M, Y), and K stays at (0, 0) as the key plate.
2. `lfo_i` is a slow sine at 0.05–0.2 Hz with a phase per plate, so the plates wander independently.
3. The kick adds an impulse along `static_dir_i` that decays over half a beat.
4. Offsets are applied in pixels *before* the cell lookup, so the whole screen moves and not just the dot content. This gives colour fringes at edges, as in cheap four-colour print.

## Shaders

Render order: **P0 → P1 → P2 → (P3)**. No feedback and no ping-pong; every frame is independent.

**P0 Prefilter**, 1/2 output resolution, RGBA8
- Inputs: `source` texture, `gamma`, `black_lift`, `saturation`, `cell`.
- Per pixel: (1) box blur the source with a radius of `cell / 4` px, 5×5 taps or the mip level `log2(cell / 4)`; (2) apply saturation around luma; (3) apply gamma and black lift.
- Output: `pre` texture (RGB) and luma in alpha.

**P1 Edges**, 1/2 output resolution, R8 (skip it when `line = 0`)
- Inputs: `pre`, `line_thresh`.
- Per pixel: run 3×3 Sobel on `pre.a`, then smoothstep against `line_thresh`.
- Output: `edge` mask. Dilation happens in P2 when sampling, with 5 taps in a cross of radius `line_px`.

**P2 Print**, full output resolution, RGBA8
- Inputs: `pre`, `edge`, `cell`, `angles[4]` (defaults 15°, 75°, 0°, 45°), `spin`, `detune`, `offsets[4]` (from drift, LFO and kick), `ucr`, `gain_gamma`, `pump`, `style`, `benday_cov`, `solid_thresh`, `paper_thresh`, `ink[4]` colours, `paper` colour, `gooey`, `rough`, `stagger`, `line`, `line_px`, `TIME`.
- Per pixel:
  1. For each plate i in C, M, Y, K: rotate and offset the pixel coordinates, then find the cell (technique 3, step 1).
  2. For each of the 9 neighbour cells: compute the cell centre's uv, sample `pre`, separate into Process coverage (technique 2) and Ben-Day coverage (technique 4), lerp by `style`, apply gain and pump, then compute the dot distance.
  3. Merge the 9 distances (max or smooth-min) and apply roughness, which gives `mask_i`.
  4. Subtractive composite: `col = paper`, then for each plate `col *= mix(vec3(1), ink_i, mask_i)`. The order Y, M, C, K is irrelevant for multiply but keep it for readability.
  5. Outline: `col *= mix(vec3(1), ink_K, edge_dilated * line * style)`.
- Output: the printed frame.
- Cost: 4 plates × 9 cells = 36 texture reads of the small `pre` texture per pixel, the same order as Paper's ~36 samples.

**P3 Ink spread (optional)**, full resolution
- Inputs: the P2 result and `spread` (0–0.6 px).
- Per pixel: a 5-tap blur at radius `spread`, then `col = mix(col, col * col / paper, 0.15)`. This slightly darkens overlaps, like wet ink soaking in.
- Output: the final image. Then dry/wet mix against the source with `mix`.

## Color scheme

**Process ink set (default)**. These are approximate sRGB renderings of process inks, chosen as design values:

| role | hex | notes |
|------|-----|-------|
| paper (base) | `#F4EEDC` | newsprint cream; `#FBF8F0` for clean comic white |
| cyan | `#009FE3` | |
| magenta | `#E5007E` | |
| yellow | `#FFE600` | |
| black (shadow, line) | `#1A1718` | warm near-black, not `#000000`, so overprints still read as ink |

**Alternative ink sets** (switch with `ink_set`, per scene or on a phrase):
- **Lichtenstein primaries:** paper `#F7F2E4`, red `#E2231A` (drives M+Y), yellow `#FFD200`, blue `#1F4FA3` (drives C+M), black `#111111`. Best with `style = 1`.
- **Neon riso:** fluo pink `#FF48B0`, teal `#00A99D`, yellow `#FFE800`, purple `#765BA7` as K. Club look, less "comic".
- **Newsprint mono:** K plate only `#222222` on `#E9E2CF`, with the C, M and Y plates muted (mask × 0). For breaks.
- **Duotone:** K = `#1A1718`, a single spot ink `#FF5A1F` replaces all three colour plates (coverage = max(c, m, y)).

**Mapping:** colours come from the source via the separation. The ink colours replace the CMYK primaries in the multiply composite, so swapping an ink set re-colours the whole print while the dot structure stays the same. Swap inks on a hard cut (phrase start), never with a cross-fade. Halfway between two ink sets is just muddy.

**Over time:** keep the palette fixed within a phrase. Movement comes from dot size, register and angle, not hue.

**LED walls:** max paper brightness 85–90 % (`#F4EEDC` is about 92 % luma). A full-white field is a lot of light, so on high-nit walls dim the paper or set the wall to 60–70 % output. Black ink at `#1A1718` gives about 1 % luma, which keeps detail in dense dot areas without crushing. Contrast comes from the dots, so do not add a contrast curve after the print.

## Blending and compositing

- **Inside the effect:** all plates use Multiply onto paper. This is the only blend mode that behaves like transparent ink: cyan over yellow gives green, magenta over yellow gives red, and all three give a dirty near-black. Screen or Add would make light, which ink never does.
- **On top of other footage:** put the whole printed layer in **Multiply** over a colour clip (the research suggests this). The paper turns transparent-white and only the dots darken the clip below. Set the paper to exact `#FFFFFF` inside the effect for this use, or the clip below picks up a cream cast.
- **Masked use:** apply the effect to one layer only (a face, a logo, text) and keep the background as plain colour or video. For a "comic panel" frame, add a black border 1–2 % of the frame height via Resolume's crop or a simple rectangle mask, multiplied on top.
- **Dry/wet:** `mix` 0–100 %. Below 40 % it looks like a broken filter, so ramp through it quickly (half a beat) rather than parking there.
- **Post chain after the print, in order:** (1) ink spread P3, optional, 0.3–0.6 px; (2) nothing else. No bloom (ink does not glow), no chromatic aberration (misregistration already is the colour fringe), no film grain (the screen is the grain), no sharpen (it rings around dot edges). If the wall needs a global brightness trim, do it as a level on the output, not a curve.

## Motion and timing

- **Dot dolly (bars):** `cell` steps through presets 8 → 16 → 32 → 64 px (at 1080p) on bar boundaries, either one per bar going up and resetting each phrase, or random. The transition eases out exponentially over 1/2 beat. Scale the grid around the frame centre so dots appear to grow out of the middle, like a camera pushing into a printed page.
- **Kick pump:** `pump` 0 → 0.6 with a 10 ms attack and 180 ms release. Dots swell into near-solid ink on every hit and open up again.
- **Spin (beats):** all four screens rotate together by `spin`. Option A: +7.5° per beat, stepped with a 1/16-note ease. Option B: a continuous 1–4°/s. Rotating them together keeps the rosette intact.
- **Detune (bass):** a slow offset on the magenta angle, `detune` 0–8°, driven by the low-band envelope with a 400 ms release. Moiré blooms across the wall as the angles leave their ideal 60° spacing, then clears ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone) on screen angles and moiré).
- **Plate drift:** the LFOs run all the time at a `drift` of 1–4 px (subtle). During a build, raise `drift` to 12–24 px over 4–8 bars so the print falls apart.
- **Drop:** on beat 1, drift snaps to 0 (everything back in register), `cell` jumps to 48–64 px, `style` cuts to 1 (Ben-Day, outlines on), and the ink set switches to Lichtenstein primaries. The register snap carries the impact.
- **Break:** newsprint mono ink set, `cell` 8–10 px, `style` 0, spin off, slow drift at 0.05 Hz. The image calms down into a quiet newspaper photo.
- **Easing:** size and style changes use ease-out (exponential). Pump uses an envelope follower, not easing. Angle steps snap within 1/16 note; longer eases look like a mistake.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|----------------------|---------------------------|
| `dot_size` (`cell`) | 6–96 px (at 1080p, ×2 for 4K) | 18 px | from newsprint grain to giant comic dots | KeyStep 37 knob 1; BeatStep Pro sequencer step → preset sizes on bars |
| `pump` | 0–1 | 0 (audio adds up to 0.6) | swells all dots toward solid ink | kick envelope; BeatStep Pro drum track gate → OSC/MIDI CC |
| `drift` | 0–24 px | 2 px | plates fall out of register and back | fader 1; snap to 0 on the drop by a MIDI note |
| `spin` | 0–360° (wraps) | 0° | rotates all four screens together | per-beat stepped +7.5° from BPM; or knob 2 |
| `style` | 0 Process – 1 Ben-Day | 0.3 | from photographic halftone to flat Lichtenstein pop with black outlines | fader 2; note-triggered cut to 1 on the drop |
| `ink_set` | 0–4 (integer) | 0 Process CMYK | palette swap: CMYK, Lichtenstein, neon riso, mono, duotone | KeyStep pads / notes C1–E1, on phrase start |

Secondary controls (set once per show, not performed): `ucr` 0.7, `gamma` 0.8, `black_lift` 0.05, `detune` (bass-driven), `gooey` 0, `rough` 0.03, `stagger` off, `line_px` 4, `mix` 100 %.

## Build recipes

### Resolume Arena

- **Recommended:** build the effect as a Wire patch ("BenDayPrint", next section) and save it as a Wire effect. Arena then loads it like any built-in effect. Resolume documents ISF shaders as running inside Wire through the ISF node, not directly in Arena ([Resolume: ISF](https://resolume.com/support/en/isf)).
- **Placement:** use it as the last effect on the composition for a whole-show print look, or on a single layer or group for masked use (a face or a logo printed over clean video).
- **Layer stack in Arena:** Layer 1, Solid Color `#F4EEDC` (only needed when the effect is used with Multiply over other clips). Layer 2, the content clip with BenDayPrint. For "print over video", set layer 2's blend mode to Multiply with the effect's paper colour at `#FFFFFF`.
- **Audio and BPM:** in Arena, animate `pump` with the parameter's audio FFT option on the low band, with gain about 1.5 and falloff set short. Set `spin` to BPM sync. Map `dot_size` to a MIDI knob and use the BeatStep Pro sequencer to send stepped CC values on the bar.
- **Native fallback without Wire (rough):** duplicate the clip in two layers. The lower one runs a strong posterise or threshold and a Hue Rotate to an ink colour. The upper one runs the built-in PolkaDot effect ([Resolume effects reference 7.7](https://resolume.com/support/en/7.7/effects)) in Multiply. This gets you a single-plate dot look, not the four-screen rosette. Check which dot and colour effects your Arena version ships.

### Resolume Wire

- **Input:** effect Input Texture → **ISF** node "BenDay_P0" (prefilter, rendered at half size) → **ISF** node "BenDay_P1" (Sobel edges) → **ISF** node "BenDay_P2" (print, full size, taking the source, P0 and P1 outputs as image inputs) → optional **ISF** node "BenDay_P3" (spread) → **Mix** or Lerp with the original input by `mix` → Output Texture. Alternatively, put P0–P3 into one multipass ISF using `PASSES` with `WIDTH`/`HEIGHT` expressions for the half-size passes ([ISF multipass reference](https://docs.isf.video/ref_multipass.html)).
- **ISF inputs to declare:** floats `dot_size` (MIN 6, MAX 96), `pump`, `drift` (0–24), `spin` (0–360), `style` (0–1), `detune` (0–8), `ucr`, `gamma`, `black_lift`, `gooey`, `rough`, `line_px`, `mix`; bool `stagger`; colours `paper`, `ink_c`, `ink_m`, `ink_y`, `ink_k`. Float, bool, colour and event inputs are the types the Resolume ISF page lists ([Resolume: ISF](https://resolume.com/support/en/isf)).
- **Ink sets:** a Wire switch or selector node feeding the five colour inputs from five preset colour groups, driven by an integer `ink_set` input. Expose only `ink_set` to Arena.
- **Time:** ISF's `TIME` drives the drift LFOs. Spin stepping and the dot dolly come in as Arena parameters with BPM sync, so Wire needs no beat clock.
- **Kick impulse:** an exposed `kick` float (0–1), driven in Arena by audio FFT or by OSC from a beat detector. Inside P2 it scales the drift impulse along `static_dir_i` and adds to `pump`.
- **Expose:** the six stage parameters plus `mix` as patch inputs so they show in Arena's effect panel and can be MIDI-mapped.

### Unreal Engine 5.7

**Post-process material (the main path).**
- Material Domain **Post Process**, Blendable Location **After Tonemapping**, so the separation works on display-referred colours and bloom cannot glow on the dots. Put it in an unbound Post Process Volume or on the camera.
- **Nodes:**
  - `SceneTexture:PostProcessInput0` as the source. For the prefilter, sample it at a few offsets inside a Custom node, or render the scene to a half-res Render Target with a Scene Capture 2D and sample its mips.
  - `ScreenPosition` (Pixel Position) → subtract half of `ViewSize` → `CustomRotator` or a 2×2 rotation built from `Sine`/`Cosine` per plate → add the plate offset → divide by `cell` → `Floor` / `Frac`.
  - The 3×3 neighbour loop belongs in one **Custom** node (HLSL), with the four plates unrolled. The graph alone gets unwieldy at 36 samples.
  - `DDX`/`DDY` (or `fwidth` in the Custom node) for the AA width.
  - `Lerp` chains for the Multiply composite onto the `paper` Vector Parameter.
- **Parameters:** Scalar Parameters `DotSize`, `Pump`, `Drift`, `Spin`, `Style`, `Detune`, `UCR` and `Mix`, plus Vector Parameters for paper and the four inks. Put the scalars in a **Material Parameter Collection** "MPC_BenDay" so one asset feeds every material and Blueprint.
- **Remote Control:** in a Remote Control Preset, expose the MPC scalar values (or the matching properties of a controller Blueprint). Bind `DotSize`, `Drift` and `Style` to MIDI CC from the KeyStep, and `Pump`/`Spin` to OSC from Resolume or a beat detector. For `ink_set`, expose an integer on a Blueprint that writes the four ink vectors into the MPC.
- **Output:** send the printed frame to Resolume over Spout (Off World Live plugin) when both run on one machine. Over **NDI**, send the clean render and print on the receiving side: NDI compression smears 1-pixel dot edges and fringes.

**Niagara variant (design idea, not a sourced technique; research.md variation 5).**
- Render the scene or a clip into a Render Target. Spawn a grid of sprites with **Spawn Burst Instantaneous** (count = columns × rows) and the **Grid Location** module, one emitter per ink, each emitter rotated by its screen angle.
- In Particle Update, sample the Render Target at each particle's grid UV (a Sample Texture module or a scratch pad), compute that ink's coverage, and set `SpriteSize = cell * 1.44 * sqrt(cov)` (the 0.72 radius doubled to a diameter).
- Use a translucent material with a circle mask, multiplying onto a paper-coloured plane. The ink planes sit at slightly different depths, so a camera dolly gives real parallax between the C, M, Y and K screens. Kick drives Z displacement of the dots.

### Godot

- Godot 4: put a **ColorRect** (full rect) on a top **CanvasLayer** with a `canvas_item` ShaderMaterial. Read the frame below through a `sampler2D` uniform with `hint_screen_texture` and `filter_linear_mipmap`, so `textureLod` at `log2(cell / 4)` gives the prefilter for free (P0).
- For the edges (P1), render the source in a **SubViewport** at half size with a second ColorRect shader doing the Sobel. Pass its **ViewportTexture** in as `edge_tex`.
- Video source: **VideoStreamPlayer** inside the SubViewport, or a camera/NDI texture from a plugin, if one is available for your platform.
- **Uniforms to expose:** `dot_size`, `pump`, `drift`, `spin`, `style`, `detune`, `ucr`, `gamma`, `black_lift`, `gooey`, `rough`, `stagger` (bool), `line_px`, `mix`, `paper` and `ink_c/m/y/k` (`source_color`).
- Drive them from a script: `AudioEffectSpectrumAnalyzer` on the music bus for `pump` and `detune`, and an OSC/MIDI input node (`InputEventMIDI` for the KeyStep) for the rest.

## Audio reactivity

| band | drives | smoothing | threshold / scale |
|------|--------|-----------|-------------------|
| Low, 40–120 Hz (kick) | `pump` (+0 to 0.6) and the drift impulse (up to 10 px along each plate's direction) | attack 5–10 ms, release 150–200 ms | gate at −24 dBFS relative to the band peak; below it nothing moves |
| Low-mid, 60–250 Hz, slow envelope (bassline) | `detune` on the magenta angle (0–8°) → moiré bloom | attack 200 ms, release 400–600 ms | scale so a sustained bass note gives 4–6°, never more than 8° |
| High, 6–12 kHz (hats) | `rough` (+0 to 0.06) and a 1-frame flicker of `gooey` (0 → 0.1) | attack 0 ms, release 60–80 ms | keep it subtle; hats every 16th get busy fast |
| Full-band RMS | `black_lift` (−0.03 to +0.05) | 1–2 s | quiet passages print lighter |
| Beat clock (BPM) | `spin` steps (+7.5° per beat), `dot_size` presets per bar, `ink_set` per phrase | — | via Arena BPM sync or the BeatStep Pro clock |

Rule of thumb: only one parameter reacts to the kick at a time (pump *or* drift impulse at full strength), or the dots turn to noise.

## Performance tips

- **Cost:** P2 dominates with 36 reads of a half-res texture per output pixel, plus arithmetic. That is comfortable at 1080p and 4K on a current discrete GPU. P0 and P1 at half resolution are cheap. With `gooey` > 0, moving to a 5×5 neighbourhood (100 reads) roughly triples P2's cost. Only use it when needed, and keep `cell` ≥ 16 px there.
- **Dot size against LED pitch:** a dot needs at least 6 LED pixels per cell to read as round. Below that it turns to mush or aliasing, which the research also warns about for projectors. On a wall with 2.6 mm pitch at 3840×1080, start at 24 px and go larger.
- **Moiré against the LED grid:** the 0° yellow plate lines up with the LED rows and can beat against them at small cell sizes. If you see banding, set the yellow angle to 7.5° or 90°, or push `cell` up. The 45° black plate is the most visible and the safest.
- **Odd aspect ratios:** with cells in pixels and rotation around the pixel centre, dots stay round on 32:9 strips, tall columns and mapped surfaces. If Resolume's output mapping scales slices non-uniformly, apply the effect per slice, or the dots become ellipses.
- **Resolution:** render the print at the wall's native resolution. Any scaling after P2 (Resolume slice scaling, UE screen percentage under 100 %) destroys the crisp dots. In UE, set `r.ScreenPercentage 100` and print after any upscaler (After Tonemapping does this).
- **Codecs and transport:** halftone is worst-case material for compression. Over NDI, or when recording to DXV/HAP, send or record the clean source and print live on the playback side.
- **Flicker:** on moving footage, point-sampled cells shimmer. Keep the P0 blur radius at least `cell / 4`. During dot dolly jumps, ease `cell` (never jump between non-integer sizes every frame) to avoid crawling dots.

## Further references

- [Maxime Heckel, Shades of Halftone](https://blog.maximeheckel.com/posts/shades-of-halftone/): interactive build-up of grid, rotation, sqrt dot sizing, CMYK angles, staggered grid, neighbour search and gooey smooth-min ink.
- [WebGL halftone shader tutorial (Linköping University)](https://itn-web.it.liu.se/~stegu76/webglshadertutorial/shadertutorial.html): antialiased dots with smoothstep and derivatives, rotated screens and CMYK angles, step by step.
- [Paper, HalftoneCMYK shader](https://paper.design/blog/retro-print-cmyk-halftone-shader): production WebGL CMYK halftone with dot, sharp and ink modes and ~36-cell neighbour sampling; a good look reference for the controls.
- [ISF multipass reference](https://docs.isf.video/ref_multipass.html): how to chain the prefilter, edge and print passes, with half-size targets, inside one ISF for Resolume Wire.
