# Ferrofluid Spike Fields — design

## Look

A pool of glossy black liquid fills the frame, seen from a low camera at 25 to 45 degrees above the surface. In a quiet passage it is a flat mirror. You see only the dim studio it reflects and two long white softbox highlights sliding across it. When the field comes on, the pool rises into a regular hexagonal lattice of sharp cones. They are tallest and packed tightest under each invisible magnet and shrink to nothing at the edge of its reach. Each cone is almost black, but its flanks carry a thin white streak from the softboxes, and a violet rim light from behind outlines every tip. On the kick the spikes shoot up in a few frames, then slump back over half a second. They do not just shrink: they melt, rounding off into the puddle. Magnets drift across the pool on slow LFOs, and the crowns follow them and lean toward them. On the drop the lattice cross-fades into a maze of labyrinth ridges, as in a thin layer of ferrofluid between plates ([Harrison 2010](https://arxiv.org/pdf/1209.1746)), then snaps back to spikes. The reference is Steve Jurvetson's photo of a ferrofluid dish over a neodymium magnet ([Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Ferrofluid_in_magnetic_field.jpg)), and in mood Sachiko Kodama's *Protrude, Flow*, where room sound drives the field and black spikes rise and fall in sync ([SIGGRAPH Digital Art Archive](https://digitalartarchive.siggraph.org/?p=15187)). The feel is sculptural, cold, slightly menacing, with order (the lattice) fighting liquid (the slump).

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid #050507 | Normal | 100 % | not pure black, so LED modules stay alive and the black pool still reads as darker |
| 2 | Environment source (hidden) | any live layer or clip: VJ footage, a gradient, a camera | not composited (routed into P2 as `envTex`) | 0 % on output | the pool reflects it; optional, the procedural studio works without it |
| 3 | Field and height | P0 + P1: hex-lattice cones scaled by the magnet field, plus mound and maze; temporal rise/slump buffer | inside the shader | — | the "physics"; never shown directly |
| 4 | Ferrofluid surface | P2: heightfield raymarch, Fresnel mirror, softboxes, rim light | Normal over layer 1 | 100 % | the hero layer |
| 5 | Highlights only (optional) | P2 output through Brightness/Contrast or a luma key at 0.6 | Add | 30–60 % | feeds extra glow onto other layers below without the black body |
| 6 | Post | Bloom, then grain | see compositing | — | bloom mostly on softbox streaks and rim tips |
| 7 | Overlay (optional) | type or logo | Screen or Add | 0–100 % | the pool is mostly black, so anything bright reads on top |

Alternative use: put layer 4 in **Multiply** over other footage. The black body cuts holes in it and the highlights keep it lit. This is the "mask" use from the research.

## Techniques

**1. Hex-lattice cones (the spike array)**
Same idea as the shadcn.io ferrofluid shader: a cone on every cell of a hex lattice, scaled by a bell-shaped field around the magnet ([shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)).
1. Pool coordinates: `p = (uv * 2 - 1) * vec2(aspect, 1)`, so the pool spans y in [-1, 1] and the lattice stays regular on any aspect ratio.
2. Cell spacing `s = 2 / density` (density = spikes per pool height, 6–24, default 14, the same range as the reference shader).
3. Find the nearest hex centre `c` for `p`: convert to axial coordinates, round to the nearest hex with cube rounding, convert back ([Red Blob Games: hexagonal grids](https://www.redblobgames.com/grids/hexagons/)). With cone radius at most `s / 2` (the hex inradius), one cell lookup per sample is enough; no neighbour loop.
4. Cone profile: `r = |p - c - lean| / R`, `cone = max(0, 1 - r) ^ k`, k = 1.6–2.2 (1 is a straight cone, 2 gives the concave flanks of real spikes). Height `h_spike = H * F_eff(c) * cone`, with `H = 1.6 * s * intensity` so spikes are about 1.6 times taller than they are wide.
5. Radius follows field: `R = 0.5 * s * mix(0.55, 0.95, F_eff)`. Weak-field cells give thin, short spikes; strong-field cells give fat, packed ones.

**2. Magnet field with a critical threshold**
1. Up to 3 magnets `m_i` with weights `w_i` (0–1, each driven by its own band, see Audio). Field at a cell: `F = Σ w_i * exp(-|c - m_i|² / (2 * reach²))`, reach 0.1–0.8 in pool units, default 0.35 (reference shader range).
2. Rosensweig threshold: real spikes appear only above a critical field ([Wikipedia: Ferrofluid](https://en.wikipedia.org/wiki/Ferrofluid)). `F_eff = F * smoothstep(fc, fc + 0.12, F)`, fc = 0.15 by default. Below it the cell is flat; this keeps a clean mirror border around every crown instead of a soft fade.
3. Lean: shift the apex toward the strongest magnet, `lean = clamp(0.25 * s * normalize(m - c) * F_eff, 0.15 * s)` (clamp the length to 0.15 s so the cone stays inside its cell).
4. Mound: a low hill under each magnet, `h_mound = 0.35 * H * Σ w_i * exp(-|p - m_i|² / (2 * (1.3 * reach)²))`. It is evaluated per pixel (not per cell) and lifts the whole crown, as in the reference shader.
5. Total target height `h_target = h_mound + mix(h_spike, h_maze, maze)`.

**3. Labyrinth mode**
Thin ferrofluid layers between plates branch into maze stripes ([Harrison 2010](https://arxiv.org/pdf/1209.1746)). Fake it with the zero isolines of smooth noise.
1. `n = noise(p * f + 0.4 * noise(p * f * 0.5 + t * 0.05))`, 2-octave simplex or value noise, f = 0.6–1.0 × density (stripe pitch ≈ spike pitch, so the cross-fade does not jump in scale).
2. Ridge: `ridge = 1 - smoothstep(0, wdt, |n|)`, wdt = 0.08–0.15. Zero crossings of band-limited noise form connected, worm-like stripes that look like a labyrinth.
3. Round the ridge profile with `ridge ^ 0.6` and scale: `h_maze = 0.5 * H * ridge * (0.3 + 0.7 * F_mask)`, where F_mask is the field smoothstep, so the maze also lives near the magnets.
4. `maze` (0–1) cross-fades; on the drop ramp it 0 → 1 over 1 beat and back over 2 bars.

**4. Rise and slump (temporal height buffer)**
The difference between "graphics" and "liquid" is how the spikes fall.
1. A persistent float buffer holds the displayed height `h`. Each frame, read `h_prev` and the new `h_target` from P0.
2. Asymmetric smoothing: `rate = (h_target > h_prev) ? rise : fall`, then `h = h_prev + (h_target - h_prev) * (1 - exp(-dt / rate))`. Rise τ = 15–40 ms, fall τ = 150–800 ms (the `slump` parameter).
3. While falling, blend `h_prev` with its own 3 × 3 blur (5 taps are enough) by `0.3 * slumpAmount`. Tips round off and widen before they vanish, so the spike melts into the puddle instead of scaling down.
4. Add a tiny hi-hat ripple on top after smoothing: `h += hat * 0.04 * H * sin(40 * |p - c| - 30 t) * cone`, so it never smears through the buffer.

**5. Heightfield raymarch and black-mirror shading**
1. Camera: orbit around the pool centre, pitch 25–45°, FOV 35°, distance so the pool fills the frame. Pool plane at height 0, max height `Hmax = 1.4 * H`.
2. Intersect the ray with the slab 0 ≤ y ≤ Hmax; start at the top plane hit. March with `t += max(0.002, 0.45 * (pos.y - h(pos.xz)))`, 64–96 steps, then 4–5 bisection steps between the last two samples. This is the standard terrain-marching approach ([Inigo Quilez: terrain raymarching](https://iquilezles.org/articles/terrainmarching)).
3. Normal from central differences of the height buffer, 1 texel apart.
4. Shading: almost no diffuse (`#0A0A0D * max(N·L, 0)`), Schlick Fresnel with F0 = 0.05, and a reflection `env(reflect(V, N))`. Spike flanks seen at a grazing angle turn bright; faces pointing at the camera stay black. This is the look.
5. env: a procedural studio, as in the reference shader (dark backdrop, two softboxes, violet back light; [shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)). Optional live video replaces or tints the backdrop.

## Shaders

Render order per frame: **P0 → P1 (persistent, ping-pong) → P2 → P3**.

**P0, field and target height**
- Purpose: compute `h_target` and a field mask.
- Inputs: `density`, `intensity`, `reach`, `fc`, `maze`, `magnet[3]` (xy + weight), `kSharp`, `time`, aspect.
- Per pixel: pool coordinate → nearest hex centre → field at centre → F_eff, R, lean → cone height → mound → maze ridge → mix.
- Output: RG16F (or RG32F), R = h_target, G = F_eff (used for rim tint and AO). Resolution: 1024 × 1024 for a 16:9 pool, or match the pool aspect at about 1 texel per output pixel along the long edge ÷ 1.5. Half resolution (512) is fine for density ≤ 14.

**P1, slump buffer**
- Purpose: rise fast, melt slowly (technique 4).
- Inputs: P0 output, own previous frame `hPrev` (persistent), `rise`, `slump`, `TIMEDELTA`, `hat`.
- Per pixel: read target and previous; choose rate; blend toward the 5-tap blur of `hPrev` when falling; exponential step with dt; add hat ripple into a separate channel (G) so it is not fed back.
- Output: RG16F, same size as P0; R = smoothed h (fed back), G = h + ripple (read by P2). In ISF: a PERSISTENT, FLOAT target ([ISF multipass reference](https://docs.isf.video/ref_multipass.html)).

**P2, raymarch and shade**
- Purpose: the visible surface.
- Inputs: P1 (G channel, bilinear), P0 G (field), `camPitch`, `camYaw`, `fov`, `envTex` (optional), `envMix`, colours (`fluid`, `backdrop`, `softbox`, `rim`), `rimGain`, `gloss`.
- Per pixel:
  1. Build the ray from the orbit camera.
  2. Slab intersection; miss above the pool → backdrop colour; miss of the pool area → backdrop with a soft vignette.
  3. March and refine (technique 5). If the hit height < 0.001, it is flat pool: normal = up, mirror.
  4. Normal, view vector V, reflection R.
  5. `env(R)`: backdrop vertical gradient `#16151B` (top) to `#050507` (horizon). Softbox A: a rectangle in direction space, elevation 55°, azimuth -35° from the camera, 32° × 10°, intensity 1.0. Softbox B: elevation 40°, azimuth +50°, 18° × 6°, intensity 0.6. Use smoothstep edges 1–2° wide so streaks stay crisp but do not alias. If `envTex` is on: `env += envMix * texture(envTex, R.xz * 0.5 + 0.5)` (a cheap planar mapping; enough for a mirror that "picks up" the other layers).
  6. Rim: a back light from behind the pool (direction away from the camera, elevation 15°). `rim = rimGain * rimColor * pow(1 - max(N·V, 0), 3) * max(N·L_rim, 0)`.
  7. AO: `ao = mix(0.5, 1, saturate(h / (0.4 * Hmax)))`, valleys between spikes darker.
  8. `col = fluid * max(N·L_key, 0) * 0.3 + gloss * F * env(R) * ao + rim`.
- Output: RGBA16F at output resolution (or 0.75× with bilinear upscale; the surface is smooth, the softbox edges are what you lose).

**P3, post**
- Purpose: bloom on highlights, grain, output levels.
- Inputs: P2, `bloomThreshold` 0.75, `bloomGain` 0.6–1.2, `grain` 1.5 %.
- Per pixel: threshold, 2-level downsample blur (1/4 and 1/8 res), add back; add grain; clamp to black floor #050507.
- Output: final RGBA8 or the host's output.

## Color scheme

| role | hex | use |
|------|-----|-----|
| Fluid body | #0A0A0D | diffuse of the liquid (reference shader default) |
| Backdrop / reflected studio | #16151B | what the flat mirror shows (reference default) |
| Floor black | #050507 | background and output black level |
| Softbox highlight | #F4F4FF | specular streaks (reference default) |
| Rim (default) | #7C5CFF | violet back light on tips (reference default) |
| Rim, cosmic variant | #2B6BFF → #00E5FF | UV-light look after "Cosmic Spikes" ([flowvis.org](https://www.flowvis.org/2024/10/27/cosmic-spikes-dhairya-agnihotry/)) |
| Rim, heat variant | #FF5A1F | for red-lit sets |

Defaults in the table marked "reference" come from the shadcn.io shader ([shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)).

- Mapping: no ramp on the surface; colour comes only from lights and the environment. The one live colour control is the rim hue. Rotate it with `rimHue` in HSV, keep saturation 0.65–0.85 and value 1.
- Field tint (optional): multiply rim by `mix(0.6, 1.4, F_eff)`, so crowns glow more than the edge of the field.
- Over time: rim hue steps one palette slot per 8 bars; softboxes stay neutral white so the liquid always reads as black, not coloured.
- LED walls: keep the floor at #050507 (about 2 % level) and let highlights reach 100 %. The contrast ratio is the effect; do not lift the blacks with Levels. On walls with poor low-level response, raise the backdrop to #1C1B22 rather than the floor, so the mirror is visible and the body stays deepest.

## Blending and compositing

- Layer 4 Normal over the floor colour: the pool is opaque.
- Over other footage: **Multiply** (pool as a black mask that leaves highlights) or **Screen**/**Add** of the highlights-only layer 5 (bright streaks without the black body).
- Feedback: the only feedback is P1's height buffer (technique 4). Mix is not a fixed amount but the time constants: rise 15–40 ms, fall 150–800 ms. No screen-space image feedback; it would smear the reflections and kill the crispness.
- Post chain in order: Bloom (threshold 0.75, gain 0.8, radius medium) → optional Chromatic Aberration 0, pulsed to about 2 px on the drop only → grain 1–2 % (hides 8-bit banding in the dark backdrop gradient) → no sharpen (it creates halos on the softbox streaks).

## Motion and timing

- Magnets: positions on slow Lissajous LFOs, `m_i = A * (sin(ω_x t + φ), sin(ω_y t))`, A = 0.3–0.6 pool units, one cycle per 8–16 bars. Or step them with a sequencer: jump to a new position every bar with a 1-beat ease (ease-in-out cubic), and the crowns glide.
- Spikes: rise in 1–3 frames on the kick, slump over 0.2–0.8 s; with BPM 120, set fall τ ≈ 0.35 s so each kick fully recovers before the next.
- Camera: yaw drift 2–6°/s, pitch fixed. On phrase starts (every 16 bars), a 2-bar ease to a new pitch (25° or 45°).
- Density: change only on phrase boundaries, crossfading over 1 bar; a sudden density jump reads as a glitch.
- Build: raise `intensity` and lower `fc` over 8–16 bars; more cells pass the threshold, so the crown spreads.
- Drop: all three magnets at full weight, `maze` 0 → 1 in 1 beat, camera snaps 10° lower, chromatic pulse. After 2 bars, `maze` back to 0.
- Break: magnet weights to 0 over 2 bars, slump at maximum. The pool goes back to a flat mirror with the softboxes sliding (yaw keeps drifting). One soft spike cluster every 4 bars on a sequencer step keeps it alive.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|-----------------------|-----------------------------|
| field | 0–2 | 1.0 | spike height and how far the crown spreads (scales intensity and lowers fc) | KeyStep mod strip or a fader; kick envelope adds on top |
| density | 6–24 | 14 | spikes per pool height; fine sand vs. big thorns | BeatStep Pro knob, quantised to phrase changes |
| reach | 0.1–0.8 | 0.35 | magnet range; tight crown vs. whole-pool field | knob |
| slump | 0.15–0.8 s | 0.35 s | how slowly spikes melt after a hit | knob; BPM-linked: 0.7 × beat length |
| maze | 0–1 | 0 | crossfade spikes → labyrinth ridges | pad (momentary) or drop trigger, 1-beat ramp |
| rim | 0–360° hue, gain 0–2 | 252°, 1.0 | colour and strength of tip light | KeyStep note number → palette slot; gain on velocity |

Magnet positions are a seventh, optional control: BeatStep Pro sequencer CC lanes for x and y of magnet 1, one step per bar.

## Build recipes

### Resolume Arena
- **Layer 1:** Solid Color source, #050507.
- **Layer 2 (hidden):** any clip you want the pool to reflect, opacity 0 or bypassed on the output, routed into the Wire patch as an input.
- **Layer 3:** the Wire patch (below) as a source, Normal, 100 %. Resolume documents ISF only inside Wire, through the ISF node ([Resolume: ISF](https://resolume.com/support/en/isf)), so the custom shader goes through Wire. Publish field, density, reach, slump, maze, rim hue/gain and the three magnet weights to the clip panel.
- **Effects on layer 3:** Bloom (threshold about 0.75), then a Noise or grain effect at 1–2 %. Check the exact effect names in your Arena version.
- **Layer 4 (optional):** the same patch output with Brightness/Contrast to keep only the highlights, Add at 40 %, over footage on other layers.
- **Audio:** in the clip parameters, set the FFT source to the audio input; map magnet 1 weight to the low band, field to a kick-like envelope, and rim gain to the high band (Arena's per-parameter audio FFT animation).
- **Alternative:** run the UE or Godot build and bring it in as a Spout source (same machine) or NDI (other machine).

### Resolume Wire
- **Inputs:** `envIn` (video in from layer 2), Time/delta, BPM, audio analysis (low, mid, high band levels).
- **Envelope:** low band → threshold (0.55) → attack/release envelope (attack 5 ms, release 300 ms) → `kick`. High band → smoothing (attack 10 ms, release 120 ms) → `hat`.
- **Magnet LFOs:** 2 sine LFOs per magnet (x, y), rate synced to BPM at 1/8 and 1/12 bars, scaled by 0.5; magnet weights from published params + `kick` for magnet 1.
- **ISF node `Ferro`:** one ISF file with PASSES: pass 1 = P0 (TARGET `target`, FLOAT), pass 2 = P1 (TARGET `hbuf`, PERSISTENT, FLOAT), pass 3 = P2 (final). ISF float INPUTS with MIN/MAX for each parameter, `point2D` for magnets, `color` for rim, `image` for envTex ([ISF multipass reference](https://docs.isf.video/ref_multipass.html)).
- **ISF node `Post`:** P3 (bloom can also be Arena's own effect; then skip this node).
- **Output:** to the patch output.
- **Caveat:** Resolume's ISF page says Wire does not support vertex shaders and does not cover multipass or persistent buffers ([Resolume: ISF](https://resolume.com/support/en/isf)). Test the PERSISTENT pass first. If it does not keep state, drop P1 and use Wire's own feedback node around a single-pass P0, or skip slump and do the envelope release in Wire (spikes then shrink rather than melt).

### Unreal Engine 5.7
Use real geometry and Lumen for the mirror; it gives true reflections of the scene.
- **Height render target:** `RT_Height`, 1024 × 1024, RG16f. A Blueprint (Tick) calls **Draw Material to Render Target** with `M_FerroField` (P0 logic in material nodes: hex lookup via a Custom node or a small Material Function, `Exp` falloff per magnet, `SmoothStep` threshold, `Power` for the cone). A second target pair `RT_HeightA`/`RT_HeightB` swaps each frame for P1 (the slump material reads A, writes B).
- **Pool mesh:** a dense plane (for example 512 × 512 quads; or a Nanite mesh with tessellation and displacement if your project enables it). Material `M_Ferrofluid`: Default Lit (or a Substrate Slab), Base Color #0A0A0D, Metallic 0, Specular 1.0, Roughness 0.06–0.1. **World Position Offset** = up vector × `RT_Height` sample × height scale. Normal from the render target: sample 4 neighbours, build the normal in tangent space (or use the **NormalFromHeightmap** node).
- **Lights:** two **Rect Light** actors as softboxes (Source Width 300 cm, Source Height 80 cm, white #F4F4FF, set so the highlights clip on the spikes), one **Rect Light** or **Spot Light** behind the pool in #7C5CFF as rim. Sky light off or very low; studio walls as dark planes (#16151B) so Lumen has something to reflect.
- **Post Process Volume:** Exposure manual (fixed, no auto-exposure pumping), Bloom intensity 0.6, threshold 1.0, Lumen Reflections quality 2, Film Grain 0.02. TSR as anti-aliasing: it settles the specular flicker on thin tips.
- **Niagara (optional):** on the slump, spawn a few dozen droplet sprites from spike tips (sample `RT_Height` peaks in a **Grid 2D** or use simple **Spawn Burst Instantaneous** at magnet positions), with **Gravity Force** and a short lifetime (0.4 s), same black glossy material. Adds splash on big hits; keep it rare.
- **Remote Control:** put all stage parameters in a **Material Parameter Collection** `MPC_Ferro` (Field, Density, Reach, Slump, Maze, RimHue, RimGain, Magnet1–3 XY and weights). Expose the MPC values and the rim light colour in a Remote Control Preset, then bind them via the OSC and MIDI protocols (KeyStep strip → Field, BeatStep knobs → Density/Reach/Slump, pad → Maze).
- **Audio:** **Audio Synesthesia** (Loudness / Constant Q) or Audio Capture with envelope following, written into MPC values by Blueprint; or receive band levels over OSC from Resolume or another tool.
- **Output:** Spout (via a Spout plugin such as Off World Live) to Resolume on the same machine, NDI (NDI SDK for Unreal) for other machines; render at the LED canvas size.

### Godot
- **Field pass:** `SubViewport` `FieldVP` (1024 × 1024, HDR 2D on, update mode Always) with a full-rect `ColorRect` carrying a CanvasItem shader (P0).
- **Slump pass:** two `SubViewport`s `HA`/`HB` with Clear Mode Never, each with a `ColorRect` running P1; swap their textures each frame in a script (read A, write B) for a clean ping-pong.
- **Surface, option A (2.5D, cheaper):** a full-screen `ColorRect` in the main scene with the P2 raymarch as a CanvasItem shader, sampling the slump texture.
- **Surface, option B (real 3D):** `MeshInstance3D` with a `PlaneMesh` (subdivide width/depth 511), spatial shader: vertex displaces `VERTEX.y` by the height texture, fragment sets `ALBEDO` #0A0A0D, `METALLIC` 0, `ROUGHNESS` 0.07, `SPECULAR` 1.0, normal from texture differences. Two `OmniLight3D`/`SpotLight3D` as softboxes, one violet back light; `ReflectionProbe` or SSR on in the `WorldEnvironment`.
- **Post:** `WorldEnvironment` with Glow on (HDR threshold about 0.9, intensity 0.8), tonemap Filmic or AgX, fixed exposure.
- **Uniforms to expose:** `density`, `intensity`, `reach`, `fc`, `maze`, `k_sharp`, `slump_tau`, `rise_tau`, `magnets` (vec3 array: xy + weight), `rim_color`, `rim_gain`, `gloss`, `env_tex`, `env_mix`, `cam_pitch`, `cam_yaw`.
- **Audio:** `AudioEffectSpectrumAnalyzer` on the input bus; read band magnitudes per frame, envelope them in script, write to the uniforms.
- **Output:** a Spout or NDI addon if you need it in Resolume; check the addon for your Godot version.

## Audio reactivity

| band | drives | smoothing | threshold / notes |
|------|--------|-----------|-------------------|
| Kick 40–100 Hz, transient | `field` pulse (+0.6) and magnet 1 weight | attack 5 ms, release 250–400 ms; P1 fall τ does the rest | trigger at 0.55 of the band's running max; 80 ms re-trigger lockout |
| Bass 60–200 Hz, sustained | magnet 2 weight (a breathing crown) | attack 60 ms, release 600 ms | gate below -40 dBFS so silence gives a flat mirror |
| Mids 400 Hz–2 kHz | magnet 3 weight and magnet drift speed (×1–1.5) | attack 100 ms, release 800 ms | subtle; avoid jitter |
| Hats 6–12 kHz | `hat` tip ripple and rim gain flicker (+0.4) | attack 10 ms, release 120 ms | clamp so the rim never exceeds 1.6 |
| Overall loudness, slow | `fc` down by up to 0.08 (more cells over threshold) | 2–4 s average | builds the crown over a buildup without per-beat pumping |

This is the same principle as Kodama's works: sound sets field strength ([SIGGRAPH Digital Art Archive](https://digitalartarchive.siggraph.org/?p=15187)). Tying bands to separate magnets follows the research's variation list, and the EQ-band idea behind the Hackaday drum synth ([Hackaday](https://hackaday.com/2023/06/15/ferrofluid-drum-synth-dances-to-the-beat)).

## Performance tips

- The height-field fake is cheap: the reference shader reports about 3.3 ms per frame at 1280 × 720 on an M2 Max ([shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)). Most of the cost is P2's march.
- P0 and P1 at 512–1024 px cost almost nothing. P2: 64 steps + 4 bisection at 1080p is fine on a mid-range GPU; at 4K render P2 at 0.75× and upscale, or drop to 48 steps (slab intersection makes most rays short).
- Specular aliasing is the main artefact: thin bright streaks on thin tips sparkle. Fixes: soft softbox edges (1–2°), minimum radius at the tip (clamp `cone` with a tiny rounded cap, `r` floor 0.03), normals from the bilinear height buffer rather than analytic, and a bloom that slightly spreads the highlights.
- Lattice vs. LED pixel pitch: keep cell spacing at least 12 output pixels, or moiré appears on low-res walls. On a 1920 × 384 strip, density counts per pool height, so a density of 14 gives fat spikes; raise it to 18–24 there.
- Odd aspect ratios: keep the pool in aspect-corrected coordinates (technique 1). For very wide walls, lower the camera pitch (20–25°) so the pool fills the width without huge empty sky; for tall walls, raise it to 50–60°.
- UE: WPO on 260k quads is cheap; Lumen reflections are the cost. Use few reflective surfaces in the scene and fixed exposure.
- Wire: if PERSISTENT passes are not supported, do not try a Spout round trip just for the slump; the envelope fallback looks fine at 120+ BPM.

## Further references

- [Ferrofluid Shader (shadcn.io)](https://www.shadcn.io/shaders/ferrofluid-shader) — the hex-lattice cone heightfield, mound, softboxes and violet rim this design builds on; parameter ranges and default colours.
- [Inigo Quilez: Terrain raymarching](https://iquilezles.org/articles/terrainmarching) — marching a heightfield with adaptive steps, the basis of P2.
- [Red Blob Games: Hexagonal Grids](https://www.redblobgames.com/grids/hexagons/) — pixel-to-hex conversion and cube rounding for the lattice lookup.
- [Resolume: ISF in Wire](https://resolume.com/support/en/isf) and [ISF multipass reference](https://docs.isf.video/ref_multipass.html) — the ISF node, inputs, PASSES and PERSISTENT buffers for the Wire build.
