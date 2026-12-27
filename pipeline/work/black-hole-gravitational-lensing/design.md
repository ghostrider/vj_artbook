# Black Hole Gravitational Lensing — design

## Look

A perfectly black circle sits in the frame, a bit off centre. A hair-thin white ring hugs its edge. A flat band of glowing gas crosses in front of the circle, and the far half of the same band rises up over the top and curls under the bottom, so the disc looks folded around the hole. One side of the band burns white-yellow and the other side fades to dull orange. The inner edge spins quickly while the outer edge drifts slowly, and that shear streaks the gas into fine curved strands. Behind it, stars or live footage smear into arcs and closed rings, and any feature close to the hole shows up twice, once on each side. On a kick, a bright ring starts at the inner edge and moves outwards through the disc. The shadow itself never pulses. The mood is slow, heavy and cold: black plus a narrow orange-to-white ramp. In words, the reference is NASA Goddard's tilted accretion disc still ([SVS 13326](https://svs.gsfc.nasa.gov/13326/)), with the restrained colour of *Interstellar*'s Gargantua ([James et al. 2015](https://arxiv.org/abs/1502.03808)) and the live-texture sky of Bruneton's real-time demo ([project page](https://ebruneton.github.io/black_hole_shader/)).

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | pure black #000000 | Normal | 100 % | the shadow must be true black on the LED wall |
| 2 | Sky source | equirectangular star map (4096×2048), a line grid, or live footage (Spout, NDI, camera, Resolume composition) | input to layer 3 | — | this texture gets lensed and is never shown flat |
| 3 | Lens + disc | the per-pixel ray integrator (pass P1): bends sky rays, finds disc crossings, marks captured rays black | Normal | 100 % | the core; HDR colour if the host allows (RGBA16F) |
| 4 | Temporal smoothing | persistent buffer (pass P2): `out = mix(current, previous, smooth)` | inside the shader | smooth 0–0.6 | kills shimmer on the photon ring and stars; lower it on fast camera moves |
| 5 | Bloom | bright pass of layer 3/4, wide blur (pass P3) | Add | 100 % (intensity param) | the disc's hot side and the photon ring glow |
| 6 | Shadow cut (optional) | matte output of P1: white everywhere, black inside the shadow | Multiply | 100 % | sits above overlay layers (type, other clips), so the hole eats them too |
| 7 | Overlays (optional) | type, other visuals placed around the hole | Screen or Add, under layer 6 | 30–80 % | they get swallowed by the shadow through layer 6 |
| 8 | Post | tone map, black clamp, 1–2 % grain, vignette 0.15 (pass P4) | — | — | order in Blending and compositing |

## Techniques

**1. Backwards ray tracing in Schwarzschild space (the bending)**
1. Units: Schwarzschild radius r_s = 1, hole at the origin, disc in the plane y = 0. The photon sphere is at r = 1.5. The edge of the shadow corresponds to impact parameter b_c = 3√3/2 ≈ 2.6, so the black region on screen is about 2.6 times the horizon radius, which matches NASA's note that the shadow is about twice the size of the horizon ([SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
2. Per pixel: `uv = (fragCoord * 2 - res) / res.y`. Camera at distance D (default 16, range 6–60) on an orbit, looking at a target point that can sit off the hole. `rd = normalize(uv.x * right + uv.y * up + 2.0 * forward)`. A focal length of 2.0 gives about 53° vertical field of view.
3. Instead of solving the geodesic equation, move a fake Newtonian particle along the ray under the central force `a = -1.5 * h² * p / |p|^5`, where `h² = |p × v|²` is computed once at the start. This is the trick used in rantonels' *Raytracing a Black Hole* ([starless](https://rantonels.github.io/starless/)). The orbit equation of light, `u'' + u = 1.5 u²` with `u = 1/r`, has the same Binet form, so the particle path is the light path.
4. Integrator: RK4 for quality, or velocity Verlet for speed. Step size `dt = 0.08 * |p|`, clamped to 0.02–1.5, so steps are long far out and short near the photon sphere. Up to 200 steps (range 100–400).
5. Termination: `|p| < 1` means the ray is captured and the pixel is black. If `|p| > max(2D, 40)` and `dot(p, v) > 0`, the ray has escaped and the sky is sampled with `normalize(v)`. Running out of steps counts as captured, which hides stray speckles at the ring edge.
6. Lens strength ("mass") is applied as `p = p / lens` at ray start with the camera and sky fixed, so the shadow and the bending grow while the framing stays put. NASA notes that a hole ten times heavier, seen from ten times farther, looks the same ([SVS 14619](https://svs.gsfc.nasa.gov/14619)), so a plain mass knob would only read as zoom.

**2. Disc crossings (folded disc, secondary images, photon ring)**
1. After each step, check whether `y` changed sign between `p_prev` and `p_new`. If so, `f = p_prev.y / (p_prev.y - p_new.y)` and `hit = mix(p_prev, p_new, f)`.
2. If `r_in ≤ |hit.xz| ≤ r_out` (defaults r_in = 3, the innermost stable orbit, and r_out = 12), shade the disc at that point (technique 3). Do not stop the ray: accumulate front to back, `col += T * emission * opacity` and `T *= 1 - opacity`, with disc opacity 0.85 (range 0.3–1).
3. Allow up to 3 crossings. Crossing 1 is the near disc in front, crossing 2 is the far side lifted over and under the shadow, and crossing 3 is the thin photon ring. This is the over-and-under arc in NASA's visualizations ([SVS 14619](https://svs.gsfc.nasa.gov/14619)).
4. If the ray then escapes, add `T * sky`. If it is captured, add nothing, so the shadow stays black and the disc in front of it still shows.
5. Optional thick mode: on every step with `|y| < H(r)` (H = thickness × 0.04 r), add `density(r, φ, y) * dt` to the emission instead of using plane crossings. This costs about 30 % more but gives a puffy, volumetric disc for breaks.

**3. Disc emission: temperature, texture, Doppler**
1. Radial profile: `T(r) = T_in * (r / r_in)^-0.75`. T_in is the heat parameter (3000–12000 K, default 6500 K). The r^-3/4 law follows the realistic disc in [starless](https://rantonels.github.io/starless/). Brightness profile: `I(r) = (r / r_in)^-2.2 * smoothstep(r_in, r_in + 0.4, r) * (1 - smoothstep(r_out - 3, r_out, r))`, which gives a soft inner lip and a fade at the outer rim.
2. Rotation: polar coordinates `(r, φ)` at the hit point. Angular speed `ω(r) = ω_in * (r / r_in)^-1.5` (Kepler). With ω_in at one turn per bar, r = 3 turns once per bar and r = 12 turns once every 8 bars. This is the fast-inside, slow-outside shear from the research ([SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
3. Gas texture: 4-octave fBm noise in `(6 * log r, φ * 12 / 2π)`, with integer angular frequency so the seam at φ = ±π stays invisible. Advect φ by `ω(r) * t`. Endless shear would wind the strands tighter and tighter, so use two noise layers with phases `t mod P` and `(t + P/2) mod P` (P = 8 bars), crossfaded with a triangle weight. This is the standard two-phase flow-map trick, and it never pops. Contrast: `n = pow(n, 1.6)` for dark gaps between the strands.
4. Doppler and gravitational shift: the gas velocity direction is `normalize(cross((0,1,0), hit))` times the spin sign, with `β = min(sqrt(0.5 / (r - 1)), 0.9)` (0.5 at r = 3). Use `cosθ = dot(v_gas, -normalize(v_ray))`, `D = 1 / (γ (1 - β cosθ))` and `g = D * sqrt(1 - 1/r)`. These are the two factors used in [starless](https://rantonels.github.io/starless/).
5. Apply with a doppler amount d (0–1.5): `brightness *= mix(1, g^4, d)` and `T_obs = T * mix(1, g, d)`. Full physics (d = 1) is very lopsided. The *Interstellar* team left it out because the shadow became hard to read ([James et al.](https://arxiv.org/pdf/1502.03808)), so the default is d = 0.45.
6. Colour lookup: `T_obs` indexes a 1D ramp texture (technique in [starless](https://rantonels.github.io/starless/); palette under Color scheme). Emission = `ramp(T_obs) * I(r) * n * brightness * exposure`.

**4. Sky sampling with prefiltering**
1. Equirect mode: `u = atan2(dir.z, dir.x) / 2π + 0.5`, `v = acos(dir.y) / π`.
2. Pick the mip level from screen-space derivatives of the direction vector, not of the wrapped uv: `lod = log2(max(|dFdx(dir)|, |dFdy(dir)|) * texWidth / 2π)`, then sample with explicit LOD. Near the Einstein ring the direction changes fast between neighbouring pixels, so the sky blurs there automatically. This is a cheap stand-in for Bruneton's beam filtering ([paper](https://arxiv.org/abs/2010.08735)) and stops the ring from sparkling.
3. Backdrop mode (live footage): put the final direction into camera space `(dx, dy, dz)`. If `dz > 0.05`, `uv = 0.5 + 0.5 * vec2(dx / (dz * aspect), dy / dz) * skyZoom`, with mirrored repeat. Rays bent backwards (`dz ≤ 0.05`) fade to black over 0.05–0.15. Faces and type then wrap into Einstein rings (research variation 1).
4. Grid mode: lines at every 10° of longitude and latitude, width from `fwidth` for anti-aliasing, white on black. This shows the bending as graphic design ([SVS 14619](https://svs.gsfc.nasa.gov/14619) grid versions).
5. Procedural stars (no texture): hashed cells on the cube-mapped direction, one star per cell with 15 % probability, radius at least 1.5 px, brightness 0.05–0.35. Stars stay well below the disc so the disc rules the frame.

**5. Kick ripple and hi-hat knots (inside P1)**
1. Ripple radius `R(t) = r_in + age * 5` (5 r_s per beat), envelope `A = pulse * exp(-age * 3)`, with age in beats since the kick.
2. Disc brightness `*= 1 + A * exp(-((r - R) / 0.6)²)`. It is applied per hit, so the ripple is lensed with the disc and shows on the arc over the top too.
3. Knots: up to 8 slots in a uniform array (r 3–5, φ0, birth time). Each slot is a Gaussian blob in (r, φ) space, width 0.3 r_s by 0.25 rad, advected at ω(r), with a fade of 1.5 beats. A hi-hat fills the oldest slot.

## Shaders

**P1 — Lens and disc** (main pass, full resolution up to 1080p; 50–75 % above that)
- Inputs: sky texture (mipmapped, repeat), ramp texture (256×1, clamp), uniforms `camDist, tilt, azimuth, lookOffset, lens, heat, doppler, discOpacity, rIn, rOut, spinPhase, rippleAge, pulse, knots[8], skyMode, skyZoom, exposure, maxSteps`.
- Per pixel: (1) build the ray (technique 1.2). (2) Fast path: compute the straight-line impact parameter b. If `b > 30` and the straight ray misses the disc annulus (analytic plane test), sample the sky directly and skip the march. (3) Integrate (1.3–1.5) and handle up to 3 disc crossings (2.1–2.4) with emission (3.x) and ripple/knots (5.x). (4) Sample the sky for escaped rays (4.x). (5) `col *= exposure`. Write the matte: alpha = 0 if captured, else 1.
- Output: RGBA16F (colour plus shadow matte in alpha). Where the host only allows 8-bit, tone map here (P4 step 1) and keep bloom gentle.

**P2 — Temporal smoothing** (same resolution as P1, ping-pong pair or ISF persistent buffer)
- Inputs: P1, previous P2 output, `smooth` (0–0.6).
- Per pixel: `out = mix(P1, prev, smooth)`. Scale `smooth` down by camera angular speed (`smooth *= 1 - clamp(camSpeed * 4, 0, 1)`) so fast orbits do not leave ghosts. Keep the alpha matte from P1 unblended so the shadow edge stays crisp.
- Output: RGBA16F.

**P3 — Bloom** (downsample chain: 1/2, 1/4, 1/8, 1/16)
- Inputs: P2, `bloomThreshold` 0.8, `bloomIntensity` 1.2.
- Per pixel: bright pass `max(col - threshold, 0)`, 13-tap downsample at each level, tent upsample back up and sum. Weight the 1/8 and 1/16 levels at 1.3× for a wide, soft halo around the hot side.
- Output: bloom texture at 1/2 resolution, added in P4.

**P4 — Composite and tone map** (output resolution)
- Inputs: P2 (bilinear upscale if P1 ran at a reduced scale), P3, `grain`, `vignette`.
- Per pixel: (1) `col = P2 + bloom * intensity`. (2) Tone map `col / (1 + col)` per channel, or ACES fit in UE. (3) Where the matte is 0, force black (`col *= matte` after bloom, softened by 1 px) so bloom never fogs the shadow. (4) Grain 1–2 % (luma only, only where luma > 0.02, so black stays black). (5) Vignette 0.15.
- Output: 8-bit sRGB to the wall. The matte also goes out as a separate greyscale for layer 6.

Render order per frame: P1 → P2 (reads last frame's P2) → P3 → P4.

## Color scheme

| role | hex | use |
|------|-----|-----|
| shadow / base | #000000 | the hole and empty sky; never lifted |
| ember (shadow side of disc) | #3A0D02 | dim receding side, outer rim |
| deep orange | #C2410C | mid disc, ~2500 K equivalent |
| amber | #FF8A2A | main disc body |
| hot | #FFD08A | inner disc, approaching side |
| white | #FFF6EC | photon ring, peak of the hot side |
| blue-white highlight | #CFE0FF | only at extreme Doppler, approaching inner edge |
| star tint | #AFC4FF at 5–35 % | stars, kept cool and dim against the warm disc |

- Mapping: the 256-px ramp runs #3A0D02 → #C2410C → #FF8A2A → #FFD08A → #FFF6EC → #CFE0FF over T_obs 1500 K → 20000 K, with the ramp position at `log(T_obs / 1500) / log(20000 / 1500)`. This is an art-directed approximation of blackbody colour, with more steps in the orange part where the disc spends most of its time.
- Over time: heat drifts ±800 K on a 16-bar sine. Bass adds up to +2000 K. On the drop, heat jumps to 9000 K for 4 bars so the whole disc goes white-hot, then eases back over 2 bars.
- Alternate modes: a mono grid (#FFFFFF lines on #000000, disc as white outline bands), and an ink-dot mode after Luminet's 1979 plot ([CNRS](https://cnrs.fr/en/node/3764)): invert to #F4F1EA paper with #111111 dots, stipple density = disc luminance, from a blue-noise threshold.
- LED walls: shadow at exactly 0. Disc peak at about 90 % white after tone mapping, so the ring still reads as brighter than the disc. Stars capped at 35 % so they do not compete. Apply a 2.2 gamma check on the actual wall: the dark orange ember turns muddy below about 8 % output, so set the ember floor at 10 %.

## Blending and compositing

- The lens, disc and sky are one pass (P1), so their order is physical, not a blend mode: the disc in front covers the far arc, and the far arc covers the sky.
- Bloom is added (Add) because light only adds. Then the matte forces the shadow back to black, which keeps the hard edge that makes the image read from the back of the room.
- Shadow cut (layer 6) is Multiply: white leaves layers below unchanged, black deletes them. Any overlay (type, another clip) under it falls into the hole.
- Overlay layers go in Screen or Add, under the shadow cut, at 30–80 %. Using Normal would cover the disc.
- Temporal smoothing mix 0.4 by default, 0 during fast camera moves, 0.6 on still shots with a star sky.
- Post chain in order: bloom (threshold 0.8, intensity 1.2, wide radius) → tone map → shadow-black clamp → grain 1–2 % → vignette 0.15. No chromatic aberration by default: it puts colour fringes on the photon ring and makes it look like a lens fault. As an optional drop accent, use 1.5 px for 1 beat. No sharpen.

## Motion and timing

- Disc spin: ω_in = 1 turn per bar at r_in, with ω ∝ r^-1.5 (outer edge 1 turn per 8 bars). `spinPhase` is BPM-locked, so the strands rotate on the bar.
- Camera azimuth: one full orbit per 32 bars (16 bars in the main section). The Doppler-bright side follows the camera, so this alone keeps the image changing.
- Tilt (camera height above the disc plane): default 8° (the near-edge-on *Interstellar* view). It drifts between 4° and 14° on a 16-bar sine with sine-in-out easing. On a pad hit it goes to 70° (top view, concentric rings) over 2 bars.
- Framing: every 16 bars, ease the look-at offset to a new third-line position (hole at x = ±0.33 of the width, y = ±0.1) over 4 beats. This breaks the screensaver centring the research warns about.
- Distance: slow push from 22 to 14 over a 32-bar build, eased in.
- Kick: ripple from r_in outwards, 5 r_s per beat, plus an exposure lift of +0.3 EV with 0 ms attack and 250 ms release. Shadow size stays fixed.
- Hi-hats: a knot near the inner edge, 1.5-beat fade.
- Drop: tilt snaps to 3° on the downbeat (0.25-beat ease-out), heat to 9000 K, pulse ×2, orbit speed ×2 (16 bars per orbit), sky switches to the grid or the crowd camera.
- Break: the lens toggle cuts bending to 0 for 1 bar (a flat ellipse disc, stars straight), then eases back to 1 over 2 bars so the disc visibly folds over the hole. Tilt rises to 40–60°, temporal smoothing goes to 0.6, and the thick disc mode comes on.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|------------------------|-----------------------------|
| lens | 0–1.5 | 1.0 | bending strength and shadow size with fixed framing; 0 = flat disc, no lensing | KeyStep 37 fader/knob 1; pad = momentary 0 |
| tilt | 0–90° | 8° | edge-on band and arc (low) to concentric top-view rings (high) | knob 2; 16-bar sine LFO from BeatStep Pro |
| heat | 3000–12000 K | 6500 K | disc colour from dull orange to white-hot | knob 3, plus bass RMS |
| doppler | 0–1.5 | 0.45 | left/right imbalance; 0 = symmetric, 1 = physical, 1.5 = exaggerated | knob 4 |
| pulse | 0–2 | 0.8 | strength of the kick ripple and exposure lift | kick trigger from BeatStep Pro drum track (note 36) or audio onset; knob 5 sets depth |
| distance | 6–60 r_s | 16 | camera distance, i.e. zoom on the hole | knob 6; 32-bar ramp on builds |

Also internal, not for the stage: `discOpacity` 0.85, `rIn` 3, `rOut` 12, `smooth` 0.4, `maxSteps` 200, `skyMode` (stars / grid / backdrop) on pads.

## Build recipes

### Resolume Arena
- Layer 1: the sky clip. Use an equirect star map (4096×2048 still), a grid clip, or a Spout/NDI source (Unreal, TouchDesigner, a camera). Put the custom ISF effect "BH Lens" on this layer. It takes the layer's image as `inputImage`, uses it as the sky, and runs P1 and P2 (ISF persistent buffer) in one effect. Inputs: the six stage parameters plus skyMode (long, 3 values), skyZoom, smooth and maxSteps.
- Spin and orbit phases: in the ISF, expose `spinPhase` and `azimuth` as 0–1 floats. In Arena, set each parameter's animation to BPM Sync (spinPhase loops over 4 beats, azimuth over 128 beats) instead of using the ISF TIME input, so they lock to the deck BPM.
- Kick: set the `rippleAge` parameter animation to BPM Sync, 1 beat, sawtooth, retriggered by the BeatStep Pro note through a MIDI shortcut. Alternatively, drive `pulse` from the parameter's Audio (FFT) animation on the low band with a fast fall.
- Layer 2 (optional): type or other clips in Screen at 30–80 %.
- Layer 3 (optional): a second instance of the same ISF with matte output on (white with a black shadow), blend mode Multiply, so layer 2 falls into the hole.
- Composition effects: Bloom (threshold about 0.8, intensity about 1.2, large size), then a light Noise/grain at 1–2 % if you want it. Keep the composition at 8-bit-safe levels: tone map inside the ISF.
- Dashboard: map the six parameters to the KeyStep knobs, and lens-off, top-view and skyMode to pads.

### Resolume Wire
- Patch as an effect: `Texture In` (the sky) → `ISF/GLSL shader` node running P1 (inputs: sky texture, ramp texture from an image node, float inputs for all uniforms) → a second shader node for P2, with its output fed back through a frame-delay/feedback node into its own "previous" input → `Bloom` (or a bright-pass shader → Gaussian blur → Add) → a P4 shader (tone map, matte clamp, grain) → `Texture Out`.
- Timing: a BPM/transport node feeds `spinPhase = beat / 4 mod 1` and `azimuth = beat / 128 mod 1` through Math nodes. A kick input (MIDI note or the audio analysis node) resets a ramp that becomes `rippleAge`.
- Exposed parameters on the effect panel: lens, tilt, heat, doppler, pulse, distance, skyMode, smooth.
- The matte goes to a second `Texture Out` if you need the Multiply cut on another layer.

### Unreal Engine 5.7
- Material approach (recommended): a post-process material (Material Domain Post Process, Blendable Location Before Tonemapping so UE's bloom and tonemapper act on the HDR disc), assigned to an unbound Post Process Volume. The P1 loop sits in a Custom (HLSL) node. Inputs: a TextureCube parameter (an HDRI star cubemap) or a Texture2D parameter for backdrop mode, the ramp as a Texture2D, and scalar/vector parameters for the uniforms.
- Live sky with depth: a SceneCaptureComponentCube writing to a TextureRenderTargetCube, placed at the hole. Everything in the level (Niagara debris fields, meshes, a big video plane fed by a Spout receiver plugin) becomes the sky and gets lensed. Keep capture resolution at 1024 per face, and capture every second frame if needed.
- Niagara (optional): the disc stays in the material because real geometry would not be lensed. Use Niagara for far debris inside the cube capture: a Sphere Location spawn at radius 80–150, a Vortex Velocity module around Y, and Curl Noise Force at a low amount. Sprites at 2–4 px emissive, so they turn into arcs after lensing.
- Post Process Volume: Exposure Metering Mode Manual, Exposure Compensation driven by `exposure`. Bloom Method Standard, intensity 1.0–1.5, threshold about 1.0 in HDR. Lens Flares off (or a subtle flare for the film look, which *Interstellar* modelled from the shoot's lenses, per [James et al.](https://arxiv.org/pdf/1502.03808)). Motion Blur off. Film grain 0.02.
- Remote Control: a Blueprint actor `BP_BlackHole` with exposed float variables (lens, tilt, heat, doppler, pulse, distance, smooth, skyMode), which writes them each tick into a Dynamic Material Instance. Expose the variables in a Remote Control Preset and bind them to OSC addresses (`/bh/lens` etc.) and MIDI CCs from the KeyStep. Camera orbit and tilt can also stay as Blueprint logic, driven by a BPM float that comes in over OSC.
- Output: a Spout sender plugin into Resolume (then Resolume adds overlays and the Multiply cut), or NDI out for a shared network. Send the matte as a second Spout stream from a separate render target if needed.

### Godot
- Node setup: `SubViewport` (size = render scale × output, `render_target_update_mode = Always`) containing a full-rect `ColorRect` with the P1+P2 `canvas_item` shader. A second `SubViewport` with `render_target_clear_mode = Never` holds the persistent P2 result: the shader reads it as a `ViewportTexture` uniform and ping-pongs it. A final full-rect `ColorRect` on the main canvas does P3/P4. Alternatively, a `WorldEnvironment` with Glow enabled (HDR threshold 0.8, bloom 0.2) does bloom if you render P1 in a 3D `Camera3D` quad.
- Uniforms: `sampler2D sky : filter_linear_mipmap, repeat_enable` (equirect or footage), `sampler2D ramp : filter_linear, repeat_disable`, and floats for lens, tilt, heat, doppler, pulse, distance, spin_phase, ripple_age, smooth, sky_mode (int), max_steps (int).
- Live sky: a `VideoStreamPlayer` texture, a `CameraTexture`, or a texture from an external capture addon, assigned to `sky`.
- Timing and audio: a GDScript node computes the beat phase from BPM and sets uniforms. An `AudioEffectSpectrumAnalyzer` on a bus gives band energies for kick and bass (see Audio reactivity). MIDI comes in via `InputEventMIDI`.

## Audio reactivity

| band | drives | smoothing | threshold / notes |
|------|--------|-----------|-------------------|
| kick onset, 40–120 Hz | ripple trigger (`rippleAge = 0`), exposure +0.3 EV × pulse | attack 0 ms, release 250 ms | onset when energy > 1.4 × its 1 s average, 120 ms re-trigger lockout |
| bass RMS, 40–150 Hz | heat +0 to +2000 K; disc noise contrast 1.6 → 2.2 | attack 60 ms, release 500 ms | gate below 15 % to keep quiet passages stable |
| low mids, 200–800 Hz | thick mode thickness 0 → 1 (breaks only) | attack 200 ms, release 1 s | only when the thick mode is enabled |
| highs onset, 6–12 kHz | spawn a hi-hat knot | attack 0, knot fade 1.5 beats | max 1 knot per 1/16 note |
| air, 10–16 kHz RMS | star twinkle ±20 % brightness | attack 30 ms, release 150 ms | stars only, never the disc |

Never drive lens, distance or the shadow from audio. A pumping shadow reads as a cheap zoom and breaks the sense of mass.

## Performance tips

- Cost is P1: up to 200 RK4 steps per pixel (Verlet roughly halves it). Captured rays stop early, and the straight-line fast path skips the march for about 40–60 % of the pixels at distance 16. P2–P4 are cheap (under 0.5 ms at 1080p).
- Bruneton precomputes the ray solutions into small textures for constant cost per pixel, and reports about 150 fps at 1080p on a GTX 960 against about 45 fps for ray marching at similar precision ([paper](https://arxiv.org/abs/2010.08735)). For a non-spinning hole, a cheap version of this idea is a 1D table of deflection angle against impact parameter for the current camera distance (1024 entries, rebuilt only when distance or lens changes). It can replace the march for the sky. The disc still needs crossings, so keep the march for pixels whose ray passes the annulus.
- Resolution: full res up to 1920×1080. For 4K or wide LED processors, render P1 at 50–75 % and upscale in P4. The disc is soft, so this hides well. The photon ring should be at least 2 px wide at output: widen its smoothstep, or lower lens slightly, on coarse-pitch walls.
- Shimmer: single-pixel stars and the photon ring alias when the wall's processor scales the image. Use mip-based sky prefiltering (technique 4.2), stars of at least 1.5 px, and temporal smoothing 0.3–0.5. Test at the real output resolution, as the research advises.
- Odd aspect ratios: `uv` is height-normalised, so wider walls show more disc, not a stretched hole. On very wide walls (32:9 and up), push the hole to one third and raise r_out to 16 so the disc fills the width. On tall portrait walls, raise tilt to 25–40° so the arc over the top fills the height.
- Float precision: wrap `spinPhase` and the flow-map phase with `mod` (per 8 bars) and never feed raw seconds into the noise. Long sets otherwise make the disc strands jitter.
- Step budget per quality preset: Low 100 steps / Verlet / 50 % scale, Mid 200 / RK4 / 75 %, High 300 / RK4 / 100 %. Bind the preset to a pad so you can drop quality if the frame rate dips.

## Further references

- [Eric Bruneton, real-time black hole shader](https://ebruneton.github.io/black_hole_shader/): demo, gallery and [paper](https://arxiv.org/abs/2010.08735) on precomputed lensing, beam-filtered star fields and Doppler; BSD-licensed [code](https://github.com/ebruneton/black_hole_shader).
- [rantonels, *Raytracing a Black Hole* (starless)](https://rantonels.github.io/starless/): the Newtonian-force trick for light rays, RK4 integration, and the blackbody, Doppler and gravitational redshift handling of the disc.
- [James, von Tunzelmann, Franklin, Thorne, "Gravitational lensing by spinning black holes in astrophysics, and in the movie *Interstellar*"](https://arxiv.org/abs/1502.03808): why the film left out Doppler, ray-bundle filtering and the lens flare.
- [NASA SVS 13326, Black Hole Accretion Disk Visualization](https://svs.gsfc.nasa.gov/13326/): labelled views from every inclination, useful for checking the arc, the photon rings and the Doppler side.
