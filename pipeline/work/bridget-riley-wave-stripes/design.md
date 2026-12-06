# Bridget Riley Wave Stripes — design

## Look

The wall is one field of parallel stripes, edge to edge, warm off-white on near black. The stripes are not straight: each one carries the same slow sine curve, shifted a little from the stripe before it, so the eye stops seeing lines and starts seeing a surface that rises into ridges and sinks into valleys, as in Riley's *Current* (1964, [MoMA](https://www.moma.org/collection/works/79998)). From top to bottom the curves tighten, the broad-to-tight profile of *Fall* (1963), which Riley built from one hand-drawn curve repeated by template at near-equal spacing ([Tate Papers](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate)). Near the centre the stripes bunch into a lens and the surface seems to bulge toward the audience. On the kick the bulge swells and relaxes; across a phrase the waves crawl slowly sideways. In colour mode the black/white pair becomes vermilion against turquoise with thin grey edges and a hot red centre, after *Cataract 3* (1967, [Yale catalogue raisonne](https://bridget-riley.publications.britishart.yale.edu/catalogue/32/)). In a third mode the curves straighten into vertical three-band "chords" that jump to a new colour set on the snare, after *Concerto 1 and 2* ([Tate etc.](https://www.tate.org.uk/tate-etc/issue-66-summer-2025/true-stripes-bridget-riley)). The mood is exact, cool, physical: no blur, no glow, no texture, only edges and the eye's own flicker.

Two design rules hold everywhere:
1. **One continuous phase field draws everything.** Stripes are the zero crossings of a single function, so curvature, row-to-row shift, lens and taper are added terms, never extra layers. This is Riley's method (one rule, applied row by row) and it keeps edges clean.
2. **A safety limiter sits at the end of every build and cannot be bypassed.** A full-screen, high-contrast, moving stripe field is exactly what UK broadcast guidance names as a seizure-risk pattern (details under Blending and compositing). The limiter bounds the risky quantities; it does not make the effect "certified safe".

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid #0B0B0C | Normal | 100 % | only visible where the safety area mask cuts the field |
| 2 | Amplitude map (optional) | luma of a live video input, blurred 2 % of short side, 1/4 res | (input to P0) | — | variation "footage-driven waves"; off by default |
| 3 | Phase field | base stripe phase + wave + row shift + taper + lens (techniques 1–3) | (inside P0) | — | the whole drawing |
| 4 | Stripe fill | filtered square wave from the phase, duty cycle, grey edges | (inside P0) | — | anti-aliased with the pixel footprint |
| 5 | Colour map | B/W, colour pair, Cataract cluster sequence or Concerto triple | (inside P0) | — | see Color scheme |
| 6 | Footage matte (optional) | P0 output used as luma matte or Multiply over a video layer | Multiply | 60–100 % | research "Layering"; never together with the moire chapter's layers |
| 7 | Safety limiter | contrast ceiling, area mask, flash/reversal rate gate, saturated-red guard | (P1, last pass) | 100 % | always on, always last, after any other layer or effect |
| 8 | Post | none, except an optional vignette 0.15 | Multiply | 100 % | no bloom, no grain, no sharpen, no feedback (see compositing) |

Layers 3–5 are one fragment shader (P0). Layer 7 is a separate pass (P1) so it also catches anything stacked above P0 in the mixer.

## Techniques

**1. Stripes as one phase field (the Riley rule)**
1. Pixel coordinates centred on the wall: `p = fragCoord - 0.5 * resolution`. Define `S = min(resolution.x, resolution.y)` (short side) and express all lengths as fractions of S, so the look is the same on 16:9, 32:9 or portrait.
2. Stripes run vertically (orientation parameter rotates p by 0°/90°/any angle). Base phase in stripe cycles: `φ0 = p.x / w`, where w = stripe pair width in px (one light + one dark band).
3. Add the wave: `φ = φ0 + A · sin(θ(y) + δ · φ0 + ψ(t))`. A = amplitude in stripe cycles (0–3), θ(y) = vertical wave phase (technique 2), δ = row-to-row phase shift in radians per stripe (0–0.6), ψ(t) = travelling phase driven by the clock.
4. The δ term is Riley's "small, regular change from one line to the next": every stripe carries the same curve, slightly later than its neighbour. δ = 0 gives identical parallel waves (flat corrugation); δ around 0.15–0.3 makes diagonal ridges and the surface starts to tilt and swell; above 0.5 it reads as interference and becomes busy.
5. Because `φ0` is continuous, δ shifts smoothly across the field instead of per discrete stripe. That is what the eye integrates anyway and it avoids seams at stripe boundaries. Research "Shader sketch in plain words" is the source of steps 3–4.

**2. Taper: the *Fall* profile (chirp along y)**
1. Normalised vertical position `v = (p.y / S) + 0.5`, 0 at the bottom.
2. Wave frequency should rise toward the bottom: `k(v) = k0 · (1 + taper · (1 - v))`, with k0 = 1.5–4 waves per short side.
3. Use the integral, not `k(v) · v`, so the wave stays continuous: `θ(v) = 2π · k0 · (v' + taper · v'²/2)` with `v' = 1 - v` (flip sign to taper upwards).
4. taper = 0 gives even waves (*Current*); taper 1.5–3 gives the broad-at-top, tight-at-bottom cascade of *Fall* ([Tate Papers](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate)).

**3. Lens bulge (stripe density changes, no geometry)**
1. A bulge is a local change of stripe density: where stripes crowd together the surface seems to turn away; where they open it swells. Research notes narrowing stripes toward a line makes a bulge.
2. Replace `φ0 = p.x / w` with `φ0 = (p.x - cx)/w + bulge · (R/w) · tanh((p.x - cx)/R)`. Its slope is `1 + bulge · sech²(...)`: density peaks (bulge > 0) or opens up (bulge < 0) at cx, fading over radius R.
3. For a round lens (the UX Pilot homage uses one, [UX Pilot](https://uxpilot.ai/labs/op-art-generator/riley-current)) use radial distance: multiply the tanh term by `exp(-(p.y - cy)² / R²)`.
4. Ranges: bulge −0.7 to +2.0, R = 0.15–0.5 S. Keep bulge > −0.9; at −1 the density hits zero and stripes tear.
5. The kick drives bulge, not A, by default: it reads as the surface breathing rather than the lines shaking (see safety, technique 5).

**4. Clean edges (anti-aliasing without blur)**
1. Per-pixel footprint in cycles: `aa = fwidth(φ)` (or `length(vec2(dFdx(φ), dFdy(φ)))` for better diagonal behaviour).
2. Stripe value from the fractional phase: `f = fract(φ)`, then a filtered square wave: light where f < duty, with each edge smoothed over ±0.5 · aa. Duty 0.5 default (equal bands); 0.3–0.7 range.
3. When stripes get too fine (`aa > 0.3`, a pair narrower than ~3.3 px), fade contrast to flat mid-grey by `aa = 0.5`. Fake bands from aliasing are never allowed; this is the same band-limit rule as [Inigo Quilez: band limiting](https://iquilezles.org/articles/bandlimiting/).
4. Hard floor: w ≥ 8 px on the wall. Riley's lines in *Fall* sit about 5-6 mm apart, judged by eye; we do not copy that scale, we keep a constant number of stripes per screen (30–90 pairs across the short side).

**5. Safety limiting by construction (temporal frequency per pixel)**
1. The risky thing is not the stripe, it is how often each pixel flips between light and dark. That rate is `ft = |∂φ/∂t|` in cycles per second, and it can be computed from the parameters, so the limiter can clamp the inputs before anything is drawn.
2. Travelling wave: `ψ = 2π · fw · t` gives a peak `ft = 2π · A · fw`. Example: A = 1.5, fw = 0.5 Hz (one cycle per bar at 120 BPM) gives 4.7 Hz, too fast. Clamp `fw ≤ ftMax / (2π · A)`; with ftMax = 3 Hz and A = 1.5, fw ≤ 0.32 Hz, so one wave cycle per 2 bars at 120 BPM (0.25 Hz, ft = 2.4 Hz).
3. Sideways drift of the whole field at speed vd px/s gives `ft = vd / w`. Clamp `vd ≤ ftMax · w`.
4. Oscillation from audio pulses (kick on A or bulge): limit the pulse depth so no pixel shifts by more than 0.25 cycle per pulse. Below a quarter period no pixel fully reverses light to dark, so pulses read as breathing, not flashing.
5. Contrast reversals (light↔dark swap, colour pair flip, hard phase jump of 0.5) are discrete events: rate-gated to at least 400 ms apart, see P1.

## Shaders

Render order per frame: P0 stripe field → (mixer: optional footage, other layers) → P1 safety limiter → output. Both passes run at the native pixel size of the wall.

**P0 — Stripe field (single pass)**
- Purpose: draw the complete Riley field.
- Inputs (uniforms): resolution, time, beatPhase (0–1 per bar), w (stripe pair width, px), duty, orientation (deg), A (amplitude, cycles), k0 (waves per S), taper, delta (rad/stripe), psi (travelling phase, rad, already clamped on CPU), drift (px offset, already clamped), bulge, lensR, lensCentre (xy), mode (0 B/W, 1 pair, 2 Cataract, 3 Concerto), colour set index + next set + setMix (0–1), greyEdge (0–0.15 of a period), saturationPeak (0–1). Optional texture: ampMap (luma, 1/4 res).
- Per pixel:
  1. Centred pixel coords, rotate by orientation.
  2. φ0 with lens term (technique 3) plus drift/w.
  3. θ(v) with taper (technique 2). If ampMap is on, `A_local = A · mix(1, luma, mapAmount)`.
  4. `φ = φ0 + A_local · sin(θ + delta · φ0 + psi)`.
  5. Filtered square wave (technique 4) gives `s` in 0..1; also keep `i = floor(φ)` (stripe index) and `e` = distance to nearest edge in cycles.
  6. Colour per mode (Color scheme): B/W mixes base/highlight by s; pair mode uses colour A/B; Cataract picks the pair by `i` cluster and pushes saturation by distance from lens centre; Concerto uses three bands per stripe unit (A | B | A at widths 0.35/0.30/0.35).
  7. Grey edge: where `e < greyEdge`, mix toward the edge grey (anti-aliased with aa).
  8. Output linear RGB, alpha 1.
- Output: RGBA8 (or RGBA16F inside UE), native resolution.

**P1 — Safety limiter (always last)**
- Purpose: hard ceilings on contrast, stripe area, reversal rate and red flashes, whatever P0 or the mixer sends.
- Inputs: the composited frame, previous frame's mean luminance (1 float, from a 1×1 mip or a 32×18 reduction), safety (0–1), contrastMax, areaMask on/off, red guard on/off, hold-off timers from CPU.
- Per pixel:
  1. Luminance `Y = 0.2126 R + 0.7152 G + 0.0722 B` (linear).
  2. Contrast ceiling: `out = mid + (in - mid) · c`, with mid = frame mean colour and `c = mix(1.0, contrastMax, safety)`; contrastMax default 0.35.
  3. Area mask (safety ≥ 0.75 or manual): outside a centred ellipse covering 25 % of the screen, fade the stripes to flat mid colour over a soft 6 % edge. This matches the 25 % area limit for moving patterns in the [Ofcom guidance](https://www.ofcom.org.uk/__data/assets/pdf_file/0021/16248/gn_flash.pdf).
  4. Flash gate: CPU compares this frame's mean Y with a 1 s running min/max. If a step over 0.1 (relative) is requested within 400 ms of the last one, the step is eased over 400 ms instead of cut.
  5. Red guard: if the frame's mean saturated-red share (R > 0.6, G and B < 0.25) changes by more than 10 % of the screen within 400 ms, ease it. Ofcom counts any transition to or from saturated red as a potentially harmful flash, regardless of brightness.
- Output: RGBA8, native resolution, to the LED processor, Spout or NDI.
- The CPU-side clamps of technique 5 (fw, drift, pulse depth) live in the same module as P1 and read the same `safety` value, so one fader controls both.

## Color scheme

Linear-light relative luminance (Y) given for each colour so swaps can be checked; pairs are chosen near-isoluminant so a colour flip is a hue change, not a brightness flash.

| role | hex | Y | use |
|------|-----|---|-----|
| base / black | #0B0B0C | 0.003 | dark bands, B/W mode |
| highlight / canvas | #F2EFE6 | 0.86 | light bands, warm off-white like primed canvas |
| edge grey | #807F7B | 0.21 | grey edges in colour modes, safety mid colour |
| pair A, turquoise | #2E8E84 | 0.22 | colour pair, cool / recedes |
| pair B, vermilion | #E4472B | 0.21 | colour pair, warm / advances |
| Cataract hot red | #D3202A | 0.15 | saturation peak at the lens centre only |
| Cataract green | #2FA05A | 0.27 | cluster colour |
| Concerto set 2 A / B | #3D7FB0 / #B0704A | 0.19 / 0.21 | blue / terracotta |
| Concerto set 3 A / B | #9C6FC0 / #3E8C6E | 0.22 / 0.21 | violet / green |
| Concerto set 4 A / B | #B85C9E / #2E8E84 | 0.20 / 0.22 | magenta / turquoise |

- **B/W mode** (default, the 1960s look): `mix(#0B0B0C, #F2EFE6, s)`. Highest contrast, strongest illusion, highest risk; safety contrast applies here first.
- **Pair mode**: vermilion against turquoise on equal luminance gives the edge-colour effects the research describes for complementary pairs ([The Art Story](https://www.theartstory.org/artist/riley-bridget/artworks/)) without a large brightness swing. Edge grey #807F7B, greyEdge 0.06 period.
- **Cataract mode**: cluster index `c = floor(i / 4)`; cycle turquoise → green → turquoise → vermilion over clusters, crossfading within the last stripe of each cluster so clusters blend. Saturation is a ramp from 0.55 at the edges to 1.0 at the lens centre; the hot red #D3202A replaces vermilion only within 0.2 S of the centre. Kick envelope raises saturationPeak 0.7 → 1.0 (slow, attack 200 ms, release 800 ms; red guard watches it).
- **Concerto mode**: stripes straight (A = 0, taper 0), each unit three bands A | B | A. Snare moves to the next set with a 120 ms crossfade, gated to one change per 400 ms minimum (in practice per bar).
- **Over time**: phrase (16 bars) cycles mode B/W → pair → Cataract → Concerto, changing on a downbeat at a moment of low amplitude.
- **LED walls**: black at #0B0B0C (not 0, so dark bands keep a faint structure and LED black-level steps do not show). Peak white held at 0.86 linear; with safety at default, effective contrast is 35 % of full. A 1500-nit wall at full B/W contrast is far beyond any comfort level; run the wall at 30–50 % global brightness for this chapter.

## Blending and compositing

- **Everything inside P0.** Do not build the field by stacking stripe clips in the mixer: every scale or rotation in the mixer resamples fine stripes and adds unplanned moire (see [Moire Interference Layers](../../../docs/ideas/moire-interference-layers.md)).
- **No feedback, no blur, no bloom.** Riley's surfaces have hard edges and the after-images come from the viewer's eye; a feedback trail on stripes also doubles the flicker. Bloom on a white/black stripe field raises the dark bands and washes out the edge.
- **Over footage**: P0 in Multiply over video at 60–100 % gives a striped "engraving" of the clip; as luma matte (track matte on the layer above) the video shows only in light bands. Do not stack this with the moire layers; research says it gets busy and the combined pattern is less predictable for safety.
- **Why the limiter, and what it is based on**: the [Ofcom guidance note on flashing images and regular patterns](https://www.ofcom.org.uk/__data/assets/pdf_file/0021/16248/gn_flash.pdf) treats clearly visible stripes with more than five light-dark pairs (straight or curved) as potentially harmful; it calls stripes that oscillate, flash or reverse contrast higher risk than still ones and exempts smooth motion in one direction; it bounds moving patterns to 25 % of the screen and still patterns to 40 %; and it allows isolated flashes or flashes with leading edges 9 or more frames apart (at 25 fps about 360 ms; we use 400 ms). The international equivalent is [ITU-R BT.1702](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1702-3-202311-I!!PDF-E.pdf). This chapter's full-screen field breaks the pattern rule by design, so on stage: (1) keep travel smooth and one-directional (P0 parameters), (2) keep each pixel's light/dark rate at or under 3 Hz (technique 5), (3) gate reversals and red changes (P1), (4) offer the 25 % area mask and the contrast ceiling for sensitive settings, (5) post a photosensitivity warning at the venue and in any stream. The riloid study also rated wavy stripes more uncomfortable than straight ones and did not test seizure risk ([Frontiers/PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4589386)).
- **Exposure time**: Ofcom notes sequences over 5 s can be risky even within limits. The limiter's "burst timer" lets full contrast (safety < 0.25) last at most 4 s, then eases back to the safety contrast over 1 s.
- **Post chain in order**: P0 → optional footage blend → optional vignette 0.15 (Multiply, soft) → P1 limiter → output. Nothing after P1.

## Motion and timing

- **Travelling wave ψ**: smooth, one direction only, eased at start and stop over 1 beat. Default one wave cycle per 2 bars (0.25 Hz at 120 BPM), capped by technique 5. Direction changes only at phrase boundaries with a 1-bar ease through zero speed.
- **Drift**: the whole field slides sideways, 0–3 stripes/s, also capped.
- **Kick**: bulge +0.4 (or A +0.25 cycles max), attack 120 ms, release 450 ms. The lens breathes.
- **Hi-hat (beat-stepped phase, research variation 1)**: delta steps by +0.03 rad, eased over 80 ms, wrapping within a 0.1–0.4 band. The ridges tilt in small increments, like Riley's row-by-row shifts. No colour flip on hats; that would be a contrast reversal at hat rate.
- **Snare**: in Concerto mode, next colour set (min 400 ms gap). In other modes, nothing.
- **Bar**: lens centre moves to the next of 4 preset positions with a 1-beat ease (cosine).
- **Phrase (16 bars)**: mode change on the downbeat.
- **Build (8 bars)**: w shrinks from 0.06 S to 0.025 S (more, finer stripes), taper rises 0 → 2, delta rises to 0.3. Amplitude A rises, and the CPU clamp automatically slows ψ to keep ft ≤ 3 Hz, so the build gets denser, not faster.
- **Drop**: cut to B/W at A = 2, bulge 1.2, safety stays where it is. The one allowed hard cut is this mode change; it counts as one flash and the gate blocks another for 400 ms.
- **Break**: Concerto mode, straight stripes, slow drift 0.5 stripes/s, contrast at safety minimum. Calm chords.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|----------------------|----------------------------|
| swell | 0–3 cycles | 1.0 | wave amplitude A: flat stripes to deep ridges | KeyStep knob 1; kick adds up to +0.25 |
| density | 30–90 stripe pairs per short side (w floor 8 px) | 48 | number of stripes; fine = shimmer, coarse = bold graphic | fader; automate up in builds |
| tilt | 0–0.6 rad/stripe | 0.2 | row-to-row phase shift delta; ridges lean and the surface twists | KeyStep knob 2; hi-hat steps |
| lens | −0.7 to +2.0 | 0.6 | bulge strength at the lens centre | kick envelope + knob 3 |
| flow | 0–1 (mapped to fw and drift, clamped) | 0.4 | travelling speed of the waves | BPM-synced: 1 = one cycle per bar before clamp |
| safety | 0–1 | 0.6 | 0 = full contrast (4 s burst max), 1 = strict: contrast 0.35, 25 % area mask, ftMax 2 Hz | dedicated fader, labelled; never on audio |

Hard ceilings that no fader overrides: ftMax 3 Hz per pixel, reversal and set changes ≥ 400 ms apart, pulse depth ≤ 0.25 cycle, burst timer 4 s.

## Build recipes

### Resolume Arena

- **Source**: P0 as an ISF shader inside a Wire patch, exported to Arena as a source. Resolume documents ISF support in Wire (ISF node, inputs of type float, bool, color, event; no vertex shaders), not in Arena directly ([Resolume ISF support](https://resolume.com/support/en/isf)). Expose swell, density, tilt, lens, flow, mode, colour set.
- **Limiter**: P1 as a second Wire patch exported as an **effect**, placed **last on the Composition effect chain** so it also limits other layers, cross-fades and any clip stacked over the stripes. Lock its safety parameter on a dashboard control coloured red.
- **Layers**: Layer 1 Solid Color #0B0B0C; Layer 2 the Riley source, Normal 100 %; optional Layer 3 video below with the Riley layer switched to Multiply.
- **Transforms**: leave Scale 100 %, Rotation 0, Position 0 on the Riley layer; rotate via the orientation parameter inside the shader. Composition size = wall pixel map, Advanced Output slices 1:1, scaling off on the LED processor.
- **Timing**: BPM from Arena's tempo (tap or Ableton Link); kick/snare/hat from Arena's audio analysis bands on parameter animation. Send beat phase into the Wire patch.
- **Dashboard mapping**: KeyStep knobs → swell, tilt, lens; fader → density; BeatStep Pro pads → mode (quantised to the bar) and Concerto set; separate fader → safety.
- **No Wire available**: render P0 in UE or TouchDesigner, bring it in through Spout, and still put a brightness/contrast cap on the composition (Arena's Brightness/Contrast-type effects on the composition, contrast reduced by 50–65 %). The rate gate then has to live in the rendering app.

### Resolume Wire

Two patches.
- **Riley source**: `BPM`/beat-phase → `Math` (2π · flow · rate) → **clamp node chain** computing `fw ≤ ftMax/(2π·A)` and `drift ≤ ftMax·w` → `Integrate`/accumulator for ψ (so speed changes do not jump the phase) → ISF node P0. `Audio Analysis` low band → `Envelope` (attack 120 ms, release 450 ms) → `Math` multiply by min(depth, 0.25) → add to lens. High band onset → `Counter` → delta step. `Counter` on bars (wrap 16) → mode. Exposed: swell, density, tilt, lens, flow, mode, set, safety (input, forwarded to the limiter via a shared parameter or OSC).
- **Safety limiter effect**: input texture → ISF node P1 (contrast ceiling, area mask, red share). Mean luminance via a downscale to a small size (e.g. 32×18) and an average; a `Timer`/hold-off logic that blocks a second large step within 400 ms and runs the 4 s burst timer. Exposed: safety only.
- Node names follow Wire's library naming and may differ by version; the structure (accumulated phase, clamps before the shader, limiter last) is the part that matters.

### Unreal Engine 5.7

- **Material approach**: P0 as a **post-process material** (Blendable Location After Tonemapping) or an **unlit material** on a plane or curved mesh (research variation 5: on a curved mesh, use the mesh UVs as p, and the stripes follow the geometry). Build φ from TexCoord or ScreenPosition × ViewSize, `Sine` nodes, a Custom node for `tanh` and `fwidth` (DDX/DDY nodes also work), `Frac`, `SmoothStep`.
- **Parameters**: Material Parameter Collection `MPC_Riley` with Swell, Density, Tilt, Lens, LensCentre, Psi, Drift, Mode, SetA, SetB, SetMix, Safety. A Blueprint actor owns the clock: it accumulates Psi each tick with the clamp of technique 5, runs the 400 ms gate and the 4 s burst timer, and writes the MPC. The material never gets raw speed.
- **Limiter**: a second post-process material, placed last (highest priority), implementing P1's contrast ceiling, area mask and red guard; mean luminance from a Scene Capture at low res or from the eye adaptation histogram is optional, since the analytic clamps in the Blueprint already cover the main risk.
- **Post-process volume**: Bloom 0, Motion Blur 0, Exposure manual, Screen Percentage 100. Turn TSR/TAA off for this view: temporal AA jitters and smears hard stripe edges; P0 does its own AA.
- **Niagara**: not needed for the field. Optional: a CPU emitter with 1–3 particles on noise paths whose positions write LensCentre into the MPC (control only, nothing rendered).
- **Remote Control**: preset exposing Swell, Density, Tilt, Lens, Flow, Mode and Safety. MIDI bindings for KeyStep knobs and BeatStep pads; OSC from Resolume for kick envelope and beat phase. Do **not** expose the clamp constants (ftMax, gate, burst).
- **Output**: Spout through a third-party plugin (for example Off World Live's toolkit) or NDI through the NDI SDK for Unreal, at wall resolution; Resolume then applies its own composition limiter as a second line.

### Godot

- **Main**: `ColorRect` full screen with a `canvas_item` shader (P0). Uniforms with `hint_range`: `swell`, `stripes_per_short_side`, `tilt`, `lens`, `lens_centre` (vec2), `taper`, `psi`, `drift`, `mode` (int), `set_a`, `set_b` (`source_color`), `set_mix`, `grey_edge`. Use `FRAGCOORD.xy` for pixel coordinates and `fwidth` for AA.
- **Clock and clamps**: a GDScript on the node accumulates psi and drift in `_process(delta)` with the technique 5 clamps, runs the 400 ms gate and 4 s burst timer, and sets the uniforms.
- **Limiter**: render the scene into a `SubViewport` (size = window, update always), show it through a `TextureRect` with a second `canvas_item` shader (P1) as the last thing drawn. Optional mean luminance: a second tiny `SubViewport` (32×18) sampling the same texture; reading it back each frame stalls the GPU, so do it every 4th frame or rely on the analytic clamps.
- **Project**: stretch mode disabled, viewport = wall resolution, MSAA and FXAA off for this viewport.
- **Control**: `InputEventMIDI` for knobs, faders and pads; `AudioEffectSpectrumAnalyzer` on the music bus for low (40–120 Hz), snare (150–300 Hz + 2–5 kHz) and hat (6–12 kHz) bands.

## Audio reactivity

| band | drives | smoothing | threshold |
|------|--------|-----------|-----------|
| kick, 40–120 Hz onset | lens +0.4 (or swell +0.25 max) | attack 120 ms, release 450 ms; depth capped at 0.25 cycle displacement | onset +6 dB over 1 s average |
| bass, 60–250 Hz level | swell 0.8 → 1.6 (CPU clamp slows flow as swell rises) | attack 300 ms, release 1.5 s | none, continuous |
| snare, 150–300 Hz + 2–5 kHz onset | Concerto set change; in Cataract mode saturationPeak +0.2 | change: 120 ms crossfade; saturation attack 200 ms, release 800 ms | onset gate; ≥ 400 ms gap enforced |
| hi-hat, 6–12 kHz onset | tilt step +0.03 rad | 80 ms ease | −30 dBFS gate; max one step per 1/8 note |
| full-band loudness | density +10 stripes in loud sections | attack 1 s, release 3 s | none |

Never map audio to safety, to contrast reversal or to colour flips. Audio depth is deliberately small: a strong drive turns the whole field into flicker, which is both ugly and the risk case.

## Performance tips

- **Cost**: P0 is one tanh, two sines, a fract and a few smoothsteps per pixel, well under 40 ALU; trivial at 4K and fine at 8K. P1 adds a few ops plus a small reduction for mean luminance. No buffers, no feedback.
- **Native resolution**: render at the wall's pixel map and map 1:1. Any scaler (Arena layer transform, LED processor, projector keystone) resamples the stripes and adds moire; if scaling is unavoidable, raise the w floor to 12 px measured after scaling.
- **Density vs viewing distance**: keep the stripe count tied to the short side, not to pixels, so a wide 32:9 strip gets more stripes across, not wider ones. On coarse walls (P3.9 and above) stay at 30–45 pairs; at 90 pairs the stripes approach the pixel grid.
- **Comfort**: the riloid study found finer stripes (about 9 cycles per degree) the most comfortable and wavy stripes less comfortable than straight ones ([Frontiers/PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4589386)). On a large wall seen from far away, stripes subtend fine angles; close to the stage they are coarse. Check from the front row, not from FOH.
- **Cameras and streams**: stripes beat against the camera sensor and the LED grid. When cameras are live: w ≥ 12 px, orientation 3–7° off vertical, safety ≥ 0.75. Video compression also smears fine stripes into mush; Concerto mode (wide bands) survives streaming best.
- **Odd aspect ratios**: all lengths in S units; lens centre presets as fractions of the wall; for portrait screens set orientation 90° so the waves run along the long side.
- **Pitfalls**: integrating ψ as `speed · time` (jumps when speed changes, use an accumulator); w under 8 px; bloom or feedback on the field; hat-rate colour flips; leaving TSR on in UE; putting the limiter anywhere but last.

## Further references

- [Ofcom: Guidance note on flashing images and regular patterns](https://www.ofcom.org.uk/__data/assets/pdf_file/0021/16248/gn_flash.pdf) — the flash and stripe criteria behind the safety limiter (pairs, area, contrast, frame spacing).
- [Tate Papers 39: technical study of *Fall* and *Hesitate*](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate) — how Riley built a wave field from one template curve; the model for techniques 1–2.
- [UX Pilot: Riley Current generator](https://uxpilot.ai/labs/op-art-generator/riley-current) — interactive homage with about fifty wavy lines, a lens and a seamless loop; useful to audition density and distortion.
- [Inigo Quilez: band limiting](https://iquilezles.org/articles/bandlimiting/) — filtering a periodic pattern by the pixel footprint, the basis of the AA and fade-to-grey rule.
