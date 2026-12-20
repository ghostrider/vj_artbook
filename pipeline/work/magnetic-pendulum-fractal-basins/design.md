# Magnetic Pendulum Fractal Basins — design

## Look

A black field filled with large flat lobes in three (up to seven) saturated colours, arranged with three-fold symmetry around the centre. Toward the edges the lobes split into thin spiral arms where all colours interleave, finer and finer, like marbled paper cut with a scalpel. Every pixel is one pendulum: its colour says which magnet it finally lands on. Pixels that wander long before settling are darker, so the chaotic arms read as deep shadowed grooves. A thin white-hot line traces every basin boundary and blooms softly. On stage the map does not sit still: on each kick one magnet jumps outward and the arms whip around and re-form. In "develop" mode the map grows from swirling colour noise into sharp basins over about a second, like a photo developing in a tray. The mood is precise, scientific and slightly hypnotic: hard-edged graphic colour, not soft nebula. Reference in words: the basin plots in the [Chalkdust article](https://chalkdustmagazine.com/features/the-magnetic-pendulum/) and the interactive map by [Reusser](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum), but with a black background, glowing seams and beat-driven magnets.

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|------------|---------|-------|
| 1 | Background | Solid black `#000000` | Normal | 100 % | Keeps true black on LED walls between lobes when the shade mode darkens. |
| 2 | Basin colour | Per-pixel pendulum simulation (pass P1 or P2+P3), flat basin colour, darkened by settling time (pass P4, mode `shade`) | Normal | 100 % | The main image. Half resolution, upscaled. |
| 3 | Seams | Same simulation result, edge render only: boundary lines plus settling-time ridges (pass P4, mode `seams`) | Add | 40–100 % | Hi-hats flash this layer. Alone over video it is the "line" look. |
| 4 | Footage (optional) | Any clip, multiplied by a single-basin white matte (pass P4, mode `isolate`, basin n) | Multiply over a copy of the clip, or clip on top in Screen at 50 % | 0–100 % | Video only shows inside one basin; the matte jumps to the next basin on each bar. |
| 5 | Post | Bloom, then subtle Chromatic Aberration, then output levels | composition effects | – | See post chain below. |

## Techniques

**1. Per-pixel pendulum integration (the basin map)**
1. Map the pixel to a start point in world units: `uv = fragCoord / res`, `p0 = (uv * 2 - 1) * vec2(aspect, 1) * zoom`, then rotate by `viewAngle` and add `center`. Magnets sit on a circle of radius 1, so `zoom` 2.0–2.5 shows the whole pattern.
2. Start at rest: `p = p0`, `v = 0`.
3. Acceleration each step: `a = -k * p - b * v + S * sum_n( s_n * (M_n - p) / (|M_n - p|^2 + h^2)^e )`. `k` is the pull to the centre (gravity), `b` friction, `h` the bob height (softening), `s_n` per-magnet strength, `e` the falloff exponent. The model in the [Chalkdust article](https://chalkdustmagazine.com/features/the-magnetic-pendulum/) uses the form `x'' + b x' + x = sum (X_n - x) / (|X_n - x|^2 + h^2)^(5/2)`. Treat `e` as a style knob: 1.5 gives broader lobes, 2.5 the article's form.
4. Integrate with a fixed step: semi-implicit Euler (`v += a * dt`, then `p += v * dt`), dt 0.03–0.05. It is cheap and stable enough for visuals. For accuracy at deep zoom, use RK4 or adaptive RK4(5) as [Reusser](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum) does.
5. Early exit: when the bob is within `captureR` (0.15) of a magnet and `|v| < 0.05`, stop. Record `winner = n` and `settle = step / maxSteps`. If it never settles, set `winner` to the nearest magnet at the end and `settle = 1`.
6. Why: the winner gives flat colour areas, and `settle` gives the depth and glow along boundaries (the darkening idea from the [quasarbright shader](https://quasarbright.github.io/p5js/shaders)).

**2. Develop mode (time-sliced integration, the stage trick)**
1. Instead of running the whole trajectory in one frame, keep every pixel's state `(p.x, p.y, v.x, v.y)` in a persistent float buffer and advance it by `stepsPerFrame` (8–32) each frame.
2. Colour each pixel by the magnet nearest to its current position. At first this is swirling colour noise; as bobs settle, it converges to the exact basin map.
3. A second persistent buffer stores the frame when each pixel settled, so the shade/seam passes still have a settle time.
4. On reset (a kick, a phrase start, a MIDI pad) re-seed the state to `p = p0, v = 0`. The map dissolves and regrows in 0.5–2 s (at 60 fps: 600 total steps / 16 steps per frame = 37 frames).
5. Why: full integration is expensive and freezes when parameters jump. Develop mode spreads the cost over frames and turns the computation itself into the animation.

**3. Symmetry breaking with magnets**
1. Magnet positions: `M_n = r_n * (cos(phi_n), sin(phi_n))`, `phi_n = 2*pi*n/N + ringAngle`, base `r_n = 1`.
2. Rotating all magnets rigidly is the same as rotating the view, because the centre pull and friction do not depend on direction. So drive the "orbit" with `viewAngle` only: free, no re-simulation needed in develop mode.
3. Real changes in shape come from non-rigid moves: one magnet's radius pulses (`r_n += pulse * 0.15`), unequal strengths `s_n` (0.6–1.4), or a change in N (3 to 7).
4. Why: it keeps the clean symmetry most of the time and breaks it on the beat, so the arms visibly whip and snap back.

**4. Boundary seams**
1. Read `winner` at the pixel and its 4 neighbours. If any differs, it is a boundary pixel (`edge = 1`).
2. Ridge term from settle time: `ridge = smoothstep(0.35, 0.9, settle)`. Long-settling pixels cluster near boundaries.
3. `seam = max(edge, ridge * ridgeGain)`, coloured warm white.
4. Why: thanks to the Wada property (each boundary point touches all three basins, see the [Chalkdust article](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)), the seams form a dense, connected lace in the chaotic zone and clean curves near the centre.

## Shaders

Render order per frame: P1 (or P2 → P3) → P4 → upscale → host post. The simulation runs at half output resolution (960×540 for a 1080p comp). P4 runs at full resolution and reads the half-res buffers with nearest sampling.

**P1 — Basin, full integration (default mode)**
- Purpose: compute winner and settle time for every pixel, from scratch, in one frame.
- Inputs: uniforms `zoom`, `center`, `viewAngle`, `N` (3–7), `r[7]`, `s[7]`, `k` (1.0), `b` friction, `h` height, `e` exponent, `dt`, `maxSteps`, `captureR`.
- Per pixel: (1) start point as in Technique 1; (2) loop up to `maxSteps` (default 500, cap 800): acceleration, semi-implicit Euler, capture test, break; (3) write the result.
- Output: RG16F target `basin`: R = `winner / 7`, G = `settle` (0–1). Half resolution, no persistence.

**P2 — Develop step (develop mode, replaces P1)**
- Purpose: advance every pixel's pendulum by `stepsPerFrame`.
- Inputs: persistent RGBA32F buffer `state` (reads its own previous frame, the standard ISF feedback pattern), same physics uniforms, `reset` flag.
- Per pixel: if `reset` or first frame, write `(p0, 0, 0)`. Otherwise read `p, v`, run `stepsPerFrame` substeps (skip if already captured), write `p, v`.
- Output: `state`, RGBA32F, half resolution. Must be 32-bit float; 16-bit positions drift and give blocky basins.

**P3 — Develop bookkeeping**
- Purpose: record when each pixel settled, and its winner.
- Inputs: new `state`, persistent RG16F buffer `aux` (its own previous frame), `frameSinceReset`, `maxFrames` = maxSteps / stepsPerFrame.
- Per pixel: nearest magnet `n` to the current `p`. If captured and `aux.G` is still empty, write `settle = frameSinceReset / maxFrames`. Always write `winner = n`. On reset, clear G to 1.
- Output: `aux` with the same layout as P1's `basin`, so P4 does not care which mode is on.

**P4 — Shade / seams / isolate**
- Purpose: turn winner and settle into the final image.
- Inputs: `basin` (or `aux`), palette `col[7]`, `mode` (shade, seams, isolate), `isolateIndex`, `darken` (0–1), `gamma` (0.6), `ridgeGain`, `seamColor`, `flash`.
- Per pixel: (1) sample `winner`, `settle` with nearest filter at the half-res texel; (2) shade: `rgb = col[winner] * mix(1.0, 0.12, darken * pow(settle, gamma))`; (3) seams: 4-neighbour edge test on winner (neighbour offset = one half-res texel) plus ridge term, `rgb = seamColor * seam * (0.6 + flash)`; (4) isolate: `rgb = winner == isolateIndex ? white : black`, softened by one texel of box blur for clean upscaled edges; (5) clamp to 0.92 peak.
- Output: RGBA8 at full output resolution.

## Color scheme

| role | hex | use |
|------|-----|-----|
| base | `#000000` | background, darkened chaos |
| shadow | `#07080C` | lowest shade value inside lobes (never pure black inside a lobe, so lobes keep their form) |
| magnet 1 | `#FF3B1F` | red-orange |
| magnet 2 | `#00B3FF` | cyan |
| magnet 3 | `#FFC400` | amber |
| magnet 4 | `#8A2BFF` | violet |
| magnet 5 | `#00E07A` | green |
| magnet 6 | `#FF2D95` | magenta |
| magnet 7 | `#E8E4D8` | bone |
| highlight | `#FFF3D6` | seams, warm white |

- Mapping: one discrete colour per magnet (flat lookup by `winner`), then multiplied by the settle-time darkening. No gradient across a lobe: the graphic flatness is the look.
- Order matters: the first three are the three-magnet set and are far apart in hue (warm, cold, warm-yellow) so neighbouring arms always contrast. For a generated palette, space hues by the golden ratio, `hue_n = fract(0.03 + n * 0.618)`, saturation 0.9, value 1.0. This is like Reusser's quasirandom spread of palette colours ([Reusser](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum)).
- Over time: rotate the palette assignment by one slot every 8 bars (magnet 1 takes colour 2, and so on). It is a hard cut on the downbeat, not a fade. A slow hue rotate of ±15° on the mids is fine; more destroys the contrast between arms.
- Alternative palette "ink": `#F2EFE6` paper base, magnets `#111111`, `#C8102E`, `#1F3A93`, seams off. Use it for breaks or daylight shows.
- LED walls: black stays at 0. Peak is capped at 0.92 in P4, so the bloom does not clip into flat white blocks. Saturation stays high, but cap the bone and amber channels if the wall's white point is cold.

## Blending and compositing

- Layer 2 Normal over black: flat opaque colour, no need for blending.
- Layer 3 seams in Add: the lines only brighten, and dark chaos zones fill with lace. 40 % in verses, 100 % on drops.
- Footage: use P4 `isolate` as a matte. In Arena put the clip on the layer above the matte and choose Multiply on the clip layer, or use the matte as a mask for the clip (see Arena recipe). Then the video plays inside one basin's spiral arms. Change `isolateIndex` on each bar.
- Feedback: none on the main image (the sim already has memory in develop mode). Optional: a 0.85 feedback trail on the seams layer only during breaks, for ghost seams as the magnets move.
- Post chain in order: (1) Bloom, threshold 0.75, intensity 1.2, radius medium, on the composition; (2) Chromatic Aberration 1–2 px at 1080p, only on drops; (3) no grain (it fights the crisp edges); (4) no sharpen (seams are already one texel wide).

## Motion and timing

- `viewAngle`: 1 full turn per 16 bars (very slow), or locked at 0 for the clean upright triangle. Linear, no easing.
- Kick pulse: the magnet `n = beatCount mod N` jumps outward, `r_n = 1 + pulse * envelope`, envelope attack 10 ms, release 250 ms (exponential). With full integration (P1) the arms whip on each kick. In develop mode the kick instead fires `reset`, and the map regrows each beat or each bar (choose with a switch).
- Friction `b`: an LFO between 0.08 and 0.25 over 16 bars (sine). Low friction gives dense chaos and is more expensive; high friction gives simple lobes.
- Height `h`: 0.2–0.5. Raise it on breaks for soft, fat lobes.
- Zoom: 2.2 by default. On breaks a slow exponential zoom into a boundary point near `(1.3, 0.4)`, factor ×2 per 4 bars, up to ×200 at most. The boundary is "slim" (it becomes smooth at very small scales, [Wagemakers 2025](https://arxiv.org/pdf/2504.01580)) and float32 plus fixed dt cannot resolve deeper. At ×200 cut back to 2.2 on a downbeat.
- Magnet count N: 3 in the intro and verse, 5 on the drop, 7 for the final chorus. Switch only on phrase starts (8 or 16 bars), as a hard cut, with a develop-mode reset so the change looks deliberate.
- Drop: N 3 → 5, friction snaps to 0.07, seams to 100 %, chromatic aberration on, develop reset on every beat for 1 bar, then the kick pulse.
- Break: friction 0.3, height 0.45, seams 30 %, ink palette or a slow zoom, viewAngle turning.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|-----------------------|----------------------------|
| chaos (friction b, inverted) | b 0.30 → 0.06 | b 0.15 | Turns simple lobes into dense spiral lace | BeatStep Pro knob 1; bass RMS pulls b down |
| height (h) | 0.15–0.6 | 0.3 | Fat soft lobes vs. sharp, thin arms | BeatStep knob 2 |
| pulse | 0–1 | 0.5 | How far a magnet jumps on each kick | BeatStep knob 3 × kick envelope |
| magnets (N) | 3–7 | 3 | Symmetry order of the whole map | KeyStep keys C–F♯ select N 3–7; quantise to phrase |
| zoom | 2.5 → 0.01 (log) | 2.2 | Wide view vs. deep dive into a seam | KeyStep touch strip, exponential curve |
| seams | 0–1 | 0.4 | Brightness of boundary lines and ridges | BeatStep knob 4; hi-hat flash adds +0.5 |

Extra switches: `develop` (on/off), `reset` (pad, or BPM: every beat / bar / phrase), `palette` (step through 3 palettes on a pad).

## Build recipes

### Resolume Arena

- Arena has no built-in effect for this; it needs a custom ISF source with multiple passes (or a Spout input from UE / Godot / TouchDesigner).
- ISF generator `MagPendulum.fs`: inputs `chaos`, `height`, `pulse`, `magnets` (long 3–7), `zoom`, `center` (point2D), `viewAngle`, `seams`, `mode` (long: shade, seams, isolate), `isolateIndex`, `develop` (bool), `reset` (event), `palette` (long). Passes as in the Shaders section: P1 (or P2 + P3) into half-size targets (`WIDTH = $WIDTH/2`, `HEIGHT = $HEIGHT/2`), with `PERSISTENT` and `FLOAT` set on `state` and `aux`, then P4 with no target at full size ([ISF multipass](https://docs.isf.video/ref_multipass.html), [ISF JSON reference](https://docs.isf.video/ref_json.html)). Test whether your Arena version honours `FLOAT`. If basins look blocky in develop mode, the buffer is 8-bit: use P1 mode only.
- Layer 1: Solid Color clip, black.
- Layer 2: `MagPendulum` clip, `mode = shade`, Normal 100 %.
- Layer 3: a second instance of the clip, `mode = seams`, blend mode Add, opacity 40 %. Link all physics parameters of layers 2 and 3 to the same dashboard knobs, otherwise the seams do not match. Cheaper alternative: one clip outputs shade + seams mixed inside P4 (`seams` slider), and skip layer 3.
- Layer 4 (optional): footage clip. Below it a third instance in `mode = isolate`; set the footage layer to Multiply, or put the matte into a Mask slot of the clip if your Arena version provides one.
- Kick pulse: in the clip's parameter animation set `pulse` to Audio → Low band with fast fall. Set `reset` from a BPM-synced trigger (1 beat or 1 bar). Set `viewAngle` to a BPM LFO at 64 beats per cycle, linear sawtooth.
- Composition effects: Bloom (threshold 0.75, intensity 1.2), Chromatic Aberration (amount low, bypassed except on drops; map its bypass to a pad).
- Map the parameters to the BeatStep Pro via Arena's MIDI shortcuts. Or drive them over OSC; see the [Resolume REST API](https://resolume.com/docs/restapi/) for setting clip parameters from an external controller.

### Resolume Wire

- Wire hosts the same ISF file in an ISF node; persistent buffers are owned by the node. Expose the ISF inputs as patch parameters.
- Node outline: Resolution (comp size) → ISF node `MagPendulum` (mode shade) → Mix/Add with a second ISF node (mode seams) → Output. Feed both from the same parameter nodes.
- Control side: BPM / beat node → counter (beat count) → modulo N → `activeMagnet` index; beat trigger → envelope (attack 10 ms, release 250 ms) × `pulse` → per-magnet radius offset (pass `activeMagnet` and `pulseEnv` as two floats, the shader applies it). Bar trigger → `reset`. LFO (sine, period 16 bars) mapped to 0.08–0.25 → friction. Audio analysis low band → subtract from friction (clamp at 0.06).
- Exposed parameters: chaos, height, pulse, magnets, zoom, seams, develop, reset, palette. Node names for envelope, counter and LFO differ between Wire versions; check the node browser.

### Unreal Engine 5.7

- Route A (recommended): full integration in a material, drawn into a render target.
  - `RT_Basin`: Texture Render Target 2D, 960×540, RTF RG16f, filter Nearest. `RT_Out`: 1920×1080 RGBA8.
  - `M_BasinSim`: domain Surface, Unlit, emissive output. A Custom node holds the integration loop (P1); inputs from TexCoord and scalar/vector parameters. The loop must use the `[loop]` attribute and a constant max (800), with the live `MaxSteps` as an early break.
  - `M_BasinShade`: reads `RT_Basin` with 5 Texture Samples (centre + 4 neighbours, offset `1/960, 1/540`) for the edge test. Palette as 7 Vector Parameters or a Curve Atlas row indexed by `winner`. Settle darkening via Power and Lerp.
  - Blueprint Tick: Draw Material to Render Target `M_BasinSim` → `RT_Basin`, then `M_BasinShade` → `RT_Out`.
- Route B (develop mode): Niagara Grid2D Collection 960×540 with attributes `Pos` (Vector2), `Vel` (Vector2), `Winner` (int), `Settle` (float). Simulation stage "Init" on reset; stage "Step" with Num Iterations = stepsPerFrame. A final stage writes to a Render Target 2D data interface, then `M_BasinShade` as above. Epic describes Grid2D Collections and Num Iterations in the [fluid simulation overview](https://dev.epicgames.com/documentation/en-us/unreal-engine/fluid-simulation-in-unreal-engine---overview).
- Remote Control: a Material Parameter Collection `MPC_Pendulum` with `Friction`, `Height`, `Pulse`, `ActiveMagnet`, `MagnetCount`, `Zoom`, `CenterX/Y`, `ViewAngle`, `Seams`, `Darken`, `Mode`. Add a Blueprint `Reset` function and `StepsPerFrame` (int) to a Remote Control Preset; bind OSC from Arena / Wire and MIDI from the BeatStep Pro.
- Output: `RT_Out` via a Spout plugin or NDI into Arena (layer 2), keeping post (bloom) in Arena so the look stays consistent across sources.

### Godot

- Godot 4.x, Forward+.
- Full-integration route: a SubViewport 960×540 with a ColorRect and a `canvas_item` shader doing P1, writing winner/settle into R/G (`use_hdr_2d = true` keeps 16-bit precision for settle). A second full-res ColorRect on the main viewport does P4, sampling the ViewportTexture with `filter_nearest`.
- Develop route: a compute shader with two RGBA32F storage images (state ping-pong) plus one RG32F `aux` image, 8×8 workgroups, dispatched once per frame with `stepsPerFrame` substeps inside. Show the result via `Texture2DRD` ([Godot docs, compute shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/compute_shaders.html), [Texture2DRD](https://docs.godotengine.org/en/stable/classes/class_texture2drd.html)). Do not use SubViewport ping-pong for develop mode: its 16-bit buffers are too coarse for positions.
- Uniforms to expose: `friction`, `height`, `exponent`, `pulse_env`, `active_magnet`, `magnet_count`, `zoom`, `center`, `view_angle`, `seams`, `darken`, `mode`, `isolate_index`, `palette[7]`, `max_steps`, `dt`.
- Audio: AudioEffectSpectrumAnalyzer on the music bus; send out via a Spout GDExtension if available, or NDI.

## Audio reactivity

| band | drives | smoothing | threshold |
|------|--------|-----------|-----------|
| Kick, 40–120 Hz onset | `pulse` envelope on the active magnet, advances `activeMagnet` (or fires develop `reset`) | attack 10 ms, release 250 ms | onset when the band exceeds 1.4 × its 1 s running mean |
| Bass RMS, 40–200 Hz | lowers friction `b` (up to −0.08) | attack 300 ms, release 1.5 s (slow: friction repaints the whole map, fast changes look like flicker) | gate below −30 dBFS |
| Hi-hat, 6–12 kHz onset | `flash` on the seams (+0.5) | attack 5 ms, release 120 ms | 1.6 × running mean |
| Mids, 300 Hz–2 kHz RMS | palette hue rotate ±15°, or `darken` 0.5–0.9 | attack 200 ms, release 800 ms | none |

Keep `magnets` and palette shifts off audio; they belong to phrase changes so they stay readable.

## Performance tips

- Cost is pixels × steps × magnets. At 960×540, 500 steps and 3 magnets, about 0.8 billion force evaluations per frame. A current desktop GPU handles this at 60 fps; a laptop GPU may need 300 steps or quarter resolution (480×270). The [quasarbright](https://quasarbright.github.io/p5js/shaders) page itself warns that its shader is GPU-heavy.
- Early exit saves most of the work inside the big lobes, but GPU threads run in groups: one chaotic pixel keeps its group busy to `maxSteps`. Low friction and wide views with lots of lace are the expensive case. Make `maxSteps` a live parameter so you can lower it if the frame rate drops.
- Do not bilinear-filter the winner buffer (blends magnet indices into wrong colours). Sample it nearest and filter only the final colour image, or upscale P4's output.
- Develop mode costs only `stepsPerFrame` steps per pixel per frame (16 vs. 500), so it is the safe choice on weak machines and big canvases.
- Fixed `dt` above 0.06 makes the bob overshoot near magnets and gives noisy, wrong basins; below 0.02 needs too many steps. Stay in 0.03–0.05.
- Ultra-wide LED walls (e.g. 32:9 or 7680×1080): coordinates are height-normalised, so the triangle sits in the centre and the sides fill with outer arms, which are the most chaotic and most expensive. Either set zoom so the width covers ±3 world units, or place a second magnet ring per side (two centres, each with its own pull) so the wall shows two linked flowers. Simulate at a fixed max of 1920 px width and upscale.
- Single-pixel seams vanish or shimmer on coarse-pitch LED walls. Widen the edge test to a 2-texel radius, or blur the seams layer 1 px before bloom.

## Further references

- [Chaotic Magnetic Pendulum, Ricky Reusser (2024)](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum): GPU shader with adaptive RK4(5) integration, draggable magnets, quasirandom palette.
- [The magnetic pendulum, Chalkdust (2018)](https://chalkdustmagazine.com/features/the-magnetic-pendulum/): the equation of motion, basin figures at several friction values, Wada property.
- [Magnet Pendulum shader, quasarbright](https://quasarbright.github.io/p5js/shaders): live p5.js shader with moving magnets and settle-time darkening.
- [ISF multipass and persistent buffers](https://docs.isf.video/ref_multipass.html): the buffer setup needed for the Resolume ISF route.
