# Pixel Sorting Streaks — design

## Look
Any footage (camera, Unreal via Spout, a clip) stays readable in its dark parts, while everything above a brightness threshold melts into hard, axis-aligned streaks. Inside each bright run the pixels line up from dark to light, so faces, lights and edges turn into combed gradients that drip downward like a waterfall or a barcode fused onto the photo ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)). The streaks are not blurred: every stripe is one pixel (or one chunky LED pixel) wide, with crisp ends where the threshold cuts. Live, the streaks grow while the music builds, snap back to the clean image on a kick or a bar, and a sorted band can sweep across the frame once per bar. Default mood: cold and technical, close to the Kim Asendorf stills ([Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)), with a hue-sort mode that turns highlights into rainbow stripes for peaks.

## Layer stack
| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|------------|---------|-------|
| 1 | Background | solid `#050507` | Normal | 100 % | near-black so unsorted shadows sit on a true floor |
| 2 | Source | footage, Levels/Contrast pre-grade | Normal | 100 % | strong luma contrast is required, flat footage sorts to mush |
| 3 | Clean copy | same source, untouched | Normal | 0–100 % ("mix") | crossfades back to the clean image for resets |
| 4 | Pass A: key and mask | sort key + threshold mask (+ band window, optional depth matte) | internal | — | feeds pass B only |
| 5 | Pass B: sort engine | odd-even transposition sort in a persistent ping-pong buffer, K steps per frame | Normal over 2 | 100 % | the main look; alt engine "drip" for cheap setups |
| 6 | Pass C: unrotate / upscale | rotate back from sort space, nearest upscale | internal | — | only when angle ≠ 0° or sort res < output res |
| 7 | Post: bloom | Bloom, threshold 0.75, intensity 0.6, small radius | in-chain | 100 % | lifts the bright ends of the streaks, keep it subtle |
| 8 | Post: RGB split (optional) | 1–3 px shift along the sort axis | in-chain | 0–100 % | on drops only; along the axis so it reads as streak, not as blur |

## Techniques
**1. Sort key and threshold mask (from ASDFPixelSort)**
1. Asendorf's script finds runs in each row/column: a run starts at the first pixel that meets a condition and ends at the first that fails; only the run is sorted ([Processing forum](https://forum.processing.org/one/topic/attempting-to-modify-kim-asendorf-s-asdfpixelsort)). On the GPU this becomes a per-pixel flag: `eligible = key >= lo && key <= hi`.
2. Key options: luma `L = dot(rgb, (0.2126, 0.7152, 0.0722))` (default), hue `H` from HSV (rainbow stripes), saturation `S`, or a single channel (Jitter thresholds on red ([Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting))).
3. Default thresholds: `lo = 0.20` (Asendorf's 50/255 brightness default), `hi = 1.0`. "Invert" swaps the test, so shadows sort and highlights stay.
4. Band window: `eligible *= step(abs(y - bandPos), bandWidth/2)` (in sort space), with `bandPos` driven by the bar phase. Optional depth or edge matte from Unreal multiplies in the same way.
5. Why: the mask is what keeps the picture readable. Pixels outside it never move, so contours act as walls that cut the streaks.

**2. Odd-even transposition sort (the real sort, parallel)**
1. Each pixel pairs with one neighbour along the sort axis. Pairing alternates every step: on step `s`, pixel index `i` (column index for horizontal sort) is the left member if `(i + s)` is even, else the right member. This is the parallel bubble sort described by Alan Zucconi ([Zucconi](https://www.alanzucconi.com/2017/12/13/gpu-sorting-1/)).
2. Left member keeps `min(key)`, right member keeps `max(key)` (ascending); "direction" flips this. Each pixel decides alone, no communication needed.
3. Swap only if both pixels are eligible. Ineligible pixels never move, which reproduces the run boundaries of the original algorithm. The Godot shader include in Fragmented uses the same rule with lower/upper thresholds ([Fragmented](https://remotebranch.eu/ChaoticByte/Fragmented/src/branch/main/shaderlib/pixelsort.gdshaderinc)).
4. One step moves a pixel at most 1 px. A run of length n needs up to n steps to be fully sorted ([Zucconi](https://www.alanzucconi.com/2017/12/13/gpu-sorting-1/)). So: K steps per frame (8–64), and the buffer persists across frames. Streaks visibly grow over time, which is the performable part.
5. Alpha carries the eligibility flag computed at seed time, so it travels with the pixel and the eligible set of a run stays constant.

**3. Persistence, refresh and reset**
1. The sort buffer is fed back every frame. Before the K sort steps, fresh source is mixed in: `buf = mix(buf, source, refresh)`. The VIDVOX ISF "Sorting Smear" uses this same adapt-rate idea in a persistent pass ([ISF Sorting Smear](https://docs.rs/crate/isf/latest/source/test_files/Sorting%20Smear.fs)).
2. `refresh = 1.0`: every frame re-seeds from the source, streaks are at most K px long, it follows motion tightly (good for camera).
3. `refresh = 0.02–0.15`: streaks accumulate up to full run length, motion leaves sorted trails.
4. Reset event: hard re-seed (`refresh = 1` for one frame). Put it on kick or bar 1.

**4. Angle sort via rotated sort space**
1. Rotate the source by `-angle` into an oversized buffer, sort horizontally, rotate back by `+angle`.
2. Buffer side = `ceil(sqrt(w² + h²))` of the sort resolution so no corners are lost; outside pixels are flagged ineligible.
3. Use nearest sampling both ways, or the streaks get soft.
4. Angle 90° = vertical rain, 0° = horizontal smear, 30–60° = diagonal tear.

**5. Drip engine (cheap pseudo sort)**
For laptops or very large canvases, follow the TouchDesigner pseudo pixel sort idea of a feedback loop instead of a true sort ([Derivative](https://derivative.ca/community-post/tutorial/pixel-sorting/62656)):
1. Feedback buffer `F`. Each frame sample `up = F(uv - axis * d)` with `d = 1–4 px`.
2. Where eligible: `out = (key(up) > key(F)) ? up : F` (bright pixels win and travel downstream); elsewhere `out = source`.
3. Mix fresh source by `refresh`. Result: one-directional bright drips, not sorted gradients, at 1 pass per frame.

## Shaders
Render order per frame: A → B (K iterations, ping-pong) → C → post. Formats: RGBA8 is enough (colours are only moved, never accumulated), except the refresh mix at very low values, where RGBA16F avoids banding.

**Pass A — seed / key / mask** (sort resolution, e.g. 960×540, or rotated square buffer)
- Inputs: `source` (texture), `prevSort` (persistent texture), uniforms `lo`, `hi`, `invert`, `keyMode` (0 luma, 1 hue, 2 sat, 3 red), `angle`, `bandPos`, `bandWidth`, `refresh`, `reset`, optional `matte`.
- Per pixel: (1) rotate uv around 0.5 by `-angle`, aspect-corrected; outside 0–1 → black, flag 0. (2) sample source with nearest. (3) `key` by mode. (4) `flag = (key in [lo,hi]) XOR invert`, times band window, times matte. (5) `rgb = mix(prevSort.rgb, source.rgb, reset ? 1 : refresh)`. (6) If a pixel is not eligible, always write the fresh source (shadows never lag).
- Output: RGBA, alpha = flag.

**Pass B — odd-even step** (same resolution, run K times, ping-pong between buffers S0 and S1)
- Inputs: previous step buffer, uniforms `step` (integer, global counter, keeps parity alternating across frames), `direction` (+1/−1), `keyMode`, `activeSteps` (passes beyond it copy through).
- Per pixel: (1) `i = floor(fragCoord.x)`. (2) `left = ((i + step) mod 2 == 0)`; partner = `i + 1` if left, else `i - 1`. (3) Partner outside buffer → keep self. (4) If either flag is 0 → keep self. (5) Compare keys: left keeps the smaller (times direction), right keeps the larger; take partner's RGBA if order is wrong.
- Output: RGBA to the other buffer. The last buffer is persistent and becomes `prevSort` next frame.

**Pass C — unrotate and upscale** (output resolution)
- Inputs: final sort buffer, `angle`, `mix`, `source`.
- Per pixel: rotate output uv by `+angle` into sort space, nearest sample, then `out = mix(sorted, source, mix)`.
- Output: final RGB to post chain.

**Alt Pass B' — drip** (1 pass, persistent): see Technique 5; replaces A+B when the true sort is too expensive.

## Color scheme
The look inherits colour from the footage; the design adds a grade and a demo palette for generative sources.

| hex | role |
|-----|------|
| `#050507` | base / black floor |
| `#1B1F3B` | shadow (unsorted dark areas, cool tint) |
| `#FF6A13` | accent 1, sodium orange highlights |
| `#FF2E88` | accent 2, magenta for hue-sort peaks |
| `#19E3FF` | accent 3, cyan, cool counter-colour |
| `#F4F1EA` | highlight, warm white streak ends |

- Mapping: luma sort gives smooth dark-to-light ramps inside each streak; hue sort turns highlights into rainbow stripes. A pre-grade gradient map (shadow `#1B1F3B` → `#FF6A13` → `#F4F1EA`) before pass A gives the warm "sodium" version.
- Over time: luma key for verses, crossfade to hue key on the drop (stripes jump to full spectrum), back on the break.
- LED walls: pre-grade with Levels so black sits at 2–4 % (`#050507`), not lifted; cap the white streak ends at ~90 % (`#E6E3DC`) because long full-white streaks are bright, hot areas on LED. Contrast +15–25 % before pass A so the threshold has clean edges to bite on.

## Blending and compositing
- Sorted output over background in Normal: sorting is a re-ordering, not light, so Add would double the bright ends.
- Clean copy (layer 3) in Normal with the `mix` fader on top: the reset tool, more useful than bypassing the effect (no pop).
- Masks: band window and optional Unreal depth matte multiply into the eligibility flag (pass A), not into the final opacity. That way unmasked areas show the real image, not a fade.
- Feedback mix: `refresh` 1.0 (tight, live) to 0.02 (long trails). Below 0.02 the image freezes into a still.
- Post chain in order: Levels (pre, before pass A) → sort → Bloom (threshold 0.75, intensity 0.6) → optional RGB split along the sort axis (1–3 px) → no grain, no sharpen (the streaks are already 1-px sharp; grain kills the gradients).

## Motion and timing
- Streak growth: K steps per frame. At 60 fps, K = 16 means streaks grow at ~960 px/s at sort resolution. Range K 4–64.
- Threshold `lo`: slow drift 0.15–0.45 over 8–16 bars; kick dips it by −0.15 with 40 ms attack and 300 ms release, so a wave of melting opens on each kick and closes again.
- Band sweep: `bandPos = barPhase` (0 → 1 over one bar), linear; band width 0.1–0.4 of frame height. On hats, width shrinks 20 % and recovers.
- Direction flips on every second kick or on snares (ascending ↔ descending). Streaks reverse instantly, a strong rhythmic cut.
- Angle: steps in 90° per phrase (8 or 16 bars), or slow rotation 2–10°/s in breakdowns.
- Build: refresh falls from 1.0 to 0.05 over the riser, streaks get longer and stickier.
- Drop: reset on beat 1, K jumps to 64, `lo` to 0.1, key to hue for one bar, then back to luma.
- Break: `mix` up to 60–80 % clean, K = 4, refresh 1.0; only the band sorts.

## Parameters
| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|------------------------|-----------------------------|
| threshold | 0.0–1.0 | 0.20 | where the melting starts; lower = more of the image sorts | KeyStep knob 1; kick envelope dips −0.15 |
| flow | 4–64 steps/frame | 16 | how fast streaks grow | KeyStep knob 2; bass energy adds up to +32 |
| trail | 0.02–1.0 (refresh, inverted on the knob) | 1.0 | 1 = tight live sort, low = long sticky trails | knob 3; riser automation |
| angle | 0–360° | 90° (vertical rain) | sort direction | knob 4 in 90° detents; BeatStep Pro pad for 0/90 toggle |
| band | 0.05–1.0 of frame | 1.0 (full) | width of the sorted strip, swept per bar | knob 5; position on bar phase |
| mix | 0–100 % | 0 % | crossfade to clean source | fader; reset pad sends 100 % for 1 beat |
Switches on pads: key (luma/hue/sat), invert, direction, reset.

## Build recipes
### Resolume Arena
- Layer 1: Solid Color `#050507`. Layer 2: footage with Levels (black 0.03, gamma 0.9) and Contrast +20.
- No stock Arena effect does a true sort, so build the core as a Wire effect (below) and load it as an effect on layer 2. Resolume supports ISF through Wire, where it has its own nodes ([Resolume ISF](https://resolume.com/support/en/isf)).
- Stand-in without Wire: stock displacement or glitch effects only shift pixels, they do not give sorted gradients; use them as a fallback, not as the look.
- Layer 3: same clip, no effects, Normal, opacity = `mix`. Map opacity to a fader, and set a BeatStep pad to jump it to 100 % briefly.
- Post on composition: Bloom (threshold 0.75, intensity 0.6). Optional RGB split on drops.
- Dashboard: map the Wire effect's exposed parameters (threshold, flow, trail, angle, band, key, direction, reset) to KeyStep knobs via MIDI shortcuts; BPM-sync band position with a parameter's BPM sync, 1 bar, saw.
- Use the REST API (`/composition/layers/.../effects/...` parameters) if a sequencer or the BeatStep bridge should drive direction flips.

### Resolume Wire
- Input: Effect Input texture → ISF node "PS_Seed" (pass A as fragment shader; reads source and the persistent sort buffer).
- Sort engine: ISF node "PS_Sort" with a PASSES list of e.g. 16 entries ping-ponging between two PERSISTENT targets; each pass gets its parity from `PASSINDEX + frameStep`. `activeSteps` uniform turns passes beyond `flow` into copy-through. (ISF passes are fixed in the JSON header, so flow above 16 needs a second chained node.)
- Pass C as a third ISF node: unrotate, nearest, mix with source.
- Exposed parameters: Float threshold, Int flow, Float trail, Float angle, Float band, Float bandPos, Int key, Bool invert, Bool direction, Event reset → Effect Output.
- Caveat: Wire users have reported odd behaviour with ISF persistent buffers (precision, filtering) ([Resolume forum](https://resolume.com/forum/viewtopic.php?p=104941)). The sort only copies 8-bit colours with nearest lookups, so it is not sensitive to this, but test the reset and the trail mix early.
- Cheap fallback: build the drip engine (Technique 5) as one ISF node with one persistent pass; the VIDVOX "Sorting Smear" ISF is a ready reference for a persistent sort-like pass ([ISF Sorting Smear](https://docs.rs/crate/isf/latest/source/test_files/Sorting%20Smear.fs)).

### Unreal Engine 5.7
- Two Render Targets `RT_SortA`, `RT_SortB` (RGBA8, 960×540, filter Nearest) and `RT_Seed`.
- Materials (Material Domain: Surface, Unlit, used with Draw Material to Render Target): `M_PS_Seed` (TextureSample of SceneCapture2D or Media texture, Dot with (0.2126, 0.7152, 0.0722) for luma, RGBtoHSV-style custom math for hue, If nodes for threshold, CustomRotator for angle), `M_PS_Step` (Floor/Fmod on pixel coordinate for parity, two TextureSamples at ±1 texel via `1/TextureSize`, Lerp to pick partner).
- Blueprint (Tick): Draw Material to Render Target `M_PS_Seed` → loop Flow times: set scalar `Step` on a Dynamic Material Instance, draw into A or B alternately → final RT feeds a post-process or UMG/plane material that unrotates and mixes.
- Alternative: Niagara Grid2D Collection with a Simulation Stage, Num Iterations = flow, doing the same neighbour compare; useful if the sort should drive particles later.
- Depth-only melt: SceneCapture with SceneDepth into the seed material, `eligible *= depth < nearCut`.
- Remote Control preset: expose Threshold, Flow, Trail, Angle, BandWidth, BandPos, KeyMode, Direction, Reset (function call), Mix. Map via the Remote Control OSC and MIDI protocols to KeyStep knobs; BandPos fed by OSC from Resolume's BPM.
- Output: send the final render via a Spout plugin into Resolume, or NDI for the FOH machine.

### Godot
- Scene: Node → three SubViewports (`Seed`, `SortA`, `SortB`), each with a full-rect ColorRect running a `shader_type canvas_item` shader, Update Mode Always, Clear Mode Never on the sort viewports, texture filter Nearest.
- Each frame Godot renders each viewport once, so two sort viewports give only 2 steps/frame. For more, chain N viewports (SortA → SortB → … → SortN, last one read by Seed next frame), or use a compute shader through RenderingDevice with a loop of dispatches.
- Uniforms: `sampler2D src : filter_nearest`, `sampler2D prev : filter_nearest`, `float lo`, `float hi`, `bool invert`, `int key_mode`, `int step`, `float direction`, `float angle`, `float refresh`, `float band_pos`, `float band_width`, `float mix_clean`.
- Reference: the Fragmented project ships a Godot pixel-sort shader include based on odd-even sort ([Fragmented](https://remotebranch.eu/ChaoticByte/Fragmented/src/branch/main/shaderlib/pixelsort.gdshaderinc)).
- Output: Spout or NDI via a GDExtension, or capture the window.

## Audio reactivity
| band | drives | smoothing | threshold |
|------|--------|-----------|-----------|
| Kick (40–120 Hz, onset) | threshold dip −0.15, optional reset | attack 10–40 ms, release 250–400 ms | onset above −12 dB of running peak |
| Bass energy (40–200 Hz, RMS) | flow +0 to +32 steps | attack 80 ms, release 600 ms | none, continuous |
| Snare / clap (1–4 kHz onset) | direction flip | instant toggle, 120 ms lockout | onset |
| Hats (8–12 kHz onset) | band width −20 % | attack 5 ms, release 150 ms | onset, ignore if more than 8 per beat |
| Overall loudness | trail (refresh) down during risers | 2 s average | below −30 dBFS → refresh 1.0 (clean) |
Keep the threshold envelope slow on release: a threshold that flickers every frame makes the run boundaries buzz along contours, which reads as noise, not rhythm.

## Performance tips
- Cost: pass A and C are trivial. Pass B costs K full-screen passes of 3 texture reads each. At 960×540 and K = 16 that is ~25 M reads per frame, light for any discrete GPU. At full 4K and K = 64 it is ~1.6 G reads, too much; sort at reduced resolution.
- Sort at 1/2 or 1/4 of output resolution with nearest upscale: 4–16× cheaper, streaks travel 2–4× faster per step, and chunky streaks read better on LED walls with large pixel pitch.
- Match the sort resolution to the LED processor's real pixel map, not the 1080p canvas, otherwise 1-px streaks alias into shimmer.
- Wide or odd aspect walls (e.g. 3840×540 strips): horizontal runs get very long and need many steps; prefer vertical (90°) sorting there, or raise K only for the horizontal case.
- Rotated sort space uses a square buffer `sqrt(w² + h²)` per side, roughly 2× the pixels of a 16:9 frame; switch to 0°/90° axis-aligned mode for heavy shows.
- Parity must come from a global step counter, not from the per-frame pass index alone, or odd K values make pairs repeat and sorting stalls.
- Never use linear filtering anywhere in the sort chain: bilinear mixing of neighbours invents new colours and the streaks go soft.
- Low threshold on full-frame horizontal sort gives flat gradient mush across the whole screen; keep `lo` above ~0.12 unless a band or matte limits the area.

## Further references
- [Alan Zucconi, GPU Sorting](https://www.alanzucconi.com/2017/12/13/gpu-sorting-1/) — odd-even sort in a shader, step by step.
- [Fragmented, pixelsort.gdshaderinc](https://remotebranch.eu/ChaoticByte/Fragmented/src/branch/main/shaderlib/pixelsort.gdshaderinc) — Godot shader include for multipass odd-even pixel sorting with thresholds and colour-space keys.
- [VIDVOX ISF, Sorting Smear](https://docs.rs/crate/isf/latest/source/test_files/Sorting%20Smear.fs) — a persistent-buffer ISF sort-smear effect, usable as a Wire starting point.
- [Derivative, Pixel Sorting tutorial](https://derivative.ca/community-post/tutorial/pixel-sorting/62656) — TouchDesigner pseudo pixel sort built from a feedback loop.
