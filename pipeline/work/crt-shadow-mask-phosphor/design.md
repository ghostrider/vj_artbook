# CRT Shadow Mask and Phosphor Glow — design

## Look
Any live image (video, text, Unreal 3D, feedback) looks as if it is shown on a big colour tube filmed up close. Horizontal scanlines get fatter in bright areas and thin to black gaps in dark ones. A fine grid of red, green and blue phosphor dots or stripes shows up only near the screen, and highlights bleed a warm halo into the dark glass around them. The picture bulges slightly, the corners round off and fall to black, and towards the edges the three colour channels drift apart into thin red and blue fringes. Mostly the tube is calm and warm. On the music it misbehaves, after Nam June Paik's manipulated sets ([Tate Papers](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik), [Whitney: Magnet TV](https://whitney.org/collection/works/6139)). A kick sets off a degauss wobble with a colour swirl, a virtual magnet bends the raster, a drop squeezes the picture into one glowing line (after *Zen for TV*, [SAAM](https://americanart.si.edu/artwork/zen-tv-76252)), and once per bar a hum bar rolls through the picture. The mood is nostalgic, physical and slightly unstable.

## Layer stack
Bottom to top. In Resolume, layers 1–2 are the content. Layers 3–9 form one effect chain on the group or composition, in this order.

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 0 | Bezel / glass | Black frame outside the curved screen, glass black `#07090A` inside | — | 100 % | Pure `#000000` outside the tube, so the LED wall stays off there |
| 1 | Source | Any footage, generative clip, Spout/NDI input from UE or TouchDesigner | Normal | 100 % | Works best with high contrast and saturated colour |
| 2 | Optional overlay | Text, logos, second clip | Alpha / Add | 0–100 % | Composited *before* the CRT pass so it gets scanlines too |
| 3 | Raster distortion | Magnet warp, degauss wobble, Zen line collapse, V-roll | — (UV warp inside pass B) | — | Driven by triggers and MIDI |
| 4 | Beam (scanline) pass | Source resampled to a virtual line count with a Gaussian beam profile whose width depends on brightness | — | 100 % | Core of the look |
| 5 | Convergence | R, G, B sampled at different offsets that grow towards the corners | — | 0–100 % amount | Inside the beam pass |
| 6 | Phosphor mask | Aperture grille, slot mask or delta (shadow-mask) triads in output pixel space | Multiply (inside the pass) | 0–100 % | Must run at final output resolution |
| 7 | Phosphor persistence | Ping-pong buffer, `max(current, previous * decay)` | Lighten (max) | decay 0–0.85 | Optional; gives light trails on fast motion |
| 8 | Halation / bloom | Bright pass at 1/4 resolution, blurred twice (wide and tight) | Add | 15–60 % | Warm tint; bass swell |
| 9 | Curvature mask and vignette | Rounded-rect screen edge, corner shadow, glass reflection | Multiply | 100 % | Last pass; defines the tube shape |

## Techniques

**1. Virtual line count and beam profile (scanlines)**
1. Choose a virtual vertical resolution `lines` (240, 288, 480 or 576 for broadcast feel; 120–180 for chunky lines). The tube redraws the source at this many lines, whatever the output resolution.
2. For each output pixel, `y_src = uv.y * lines`. The two nearest line centres are `floor(y_src - 0.5) + 0.5` and the next one up.
3. Sample the source at each line centre (horizontal blur of 1–2 source pixels in linear light). The beam weight is `w = exp(-d² / (2·σ²))`, where `d` is the distance to the line centre in line units.
4. Make the beam width depend on brightness: `σ = mix(σ_min, σ_max, luma)` with `σ_min ≈ 0.12`, `σ_max ≈ 0.32`. Dark lines are thin with black gaps between them; bright lines swell and close the gaps. That is the most important cue for "real CRT" and the core of crt-lottes' `hardScan` idea ([godotshaders port of CRT-Lottes](https://godotshaders.com/shader/crtlottes-for-godot-4-x/)).
5. Sum the two lines' contributions. Do all of this in linear light (decode sRGB, about gamma 2.2, first, then encode again at the end), or bright lines look muddy.

**2. Phosphor mask (shadow mask, slot mask, aperture grille)**
1. Work in *output* pixel coordinates `p = uv * outputSize`, never in source UVs. The triad pitch `P` is given in output pixels (3–12 px).
2. Aperture grille (Trinitron): channel index `k = floor(mod(p.x, P) / (P/3))`. Channel `k` gets `maskLight` (1.2–1.6) and the other two get `maskDark` (0.3–0.6). The result is vertical RGB stripes.
3. Slot mask: as the aperture grille, plus a horizontal dark gap of 1 px every `P` rows, shifted by `P/2` rows on every other triad column. The result is brick-like slots ([Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)).
4. Delta (true shadow mask): use a hex grid. Row height is `P·0.866`, and every other row is offset by `P/2`. Inside each cell, place R, G and B dots at the corners of a triangle with dot radius `≈ 0.28·P`. The dot mask is `smoothstep(r, r·0.7, dist)`. This needs `P ≥ 6` output pixels to read; on smaller pitches it only makes moire. The crt-royale docs note that a real shadow mask needs 1440p and up ([libretro: crt-royale](https://docs.libretro.com/shader/crt_royale/)).
5. Multiply the beam colour by the mask per channel. Then compensate the brightness: `gain = brightBoost / ((maskLight + 2·maskDark)/3)`, or the image loses 40–60 % of its light.

**3. Halation and bloom (phosphor glow)**
1. Take the beam pass output before the mask (so the glow is smooth and not dotted). Downsample to 1/4 resolution.
2. Soft threshold: `b = max(c - 0.6, 0) / 0.4`.
3. Two separable Gaussian blurs, one tight (radius 4 px at 1/4 res) for bloom and one wide (radius 16 px at 1/4 res) for halation (light scattered inside the glass).
4. Tint the halation warm (`#FFB070` multiply), then add both on top of the masked image: `out = masked + bloom·0.35 + halation·0.2`. crt-royale treats bloom and halation as separate stages and offers a cheaper "fake bloom" preset ([libretro: crt-royale](https://docs.libretro.com/shader/crt_royale/)). Use the fake one (a single 1/4-res blur) on weak GPUs.

**4. Curvature, corners and convergence**
1. Centre the UVs: `c = uv*2 - 1`.
2. Barrel warp (as in crt-lottes): `c.x *= 1 + c.y²·warpX`, `c.y *= 1 + c.x²·warpY`, with `warpX 0–0.06`, `warpY 0–0.08`. Back to UVs: `uv' = c*0.5 + 0.5`. For a cylindrical Trinitron, set `warpY = 0`.
3. Screen edge: rounded-rect SDF on `uv'` with corner radius 0.03–0.08 and a 2–4 px soft edge. Outside is black.
4. Convergence: per channel, `uv_ch = uv' + o_ch · (c · |c|)`, with `o_R = (+a, 0)`, `o_B = (−a, +a·0.5)`, `o_G = 0`, and `a` = 0–3 source pixels. The error stays near zero in the centre and gets worse in the corners, as on a real tube ([Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)).
5. Vignette: `1 - 0.35·|c|^2.5`, multiplied in.

**5. Raster manipulation (Paik layer)**
1. **Degauss wobble** (trigger): envelope `e = exp(-t/0.6 s)`. Displacement `uv.x += e·0.02·sin(2π·18 Hz·t + uv.y·25)`. At the same time, rotate the mask's channel assignment by `e·hueSwirl` (blend between RGB → GBR mask weights by a slowly rotating angle that depends on screen position) to get the rainbow patches of a magnetised mask.
2. **Magnet** (X/Y from MIDI or OSC): `d = uv - M`, `f = strength · exp(-|d|²/r²)`. Bend the raster with `uv += f · (d.y, -d.x)` (swirl) plus `f·0.5·d` (pinch), and shift the mask colour locally by `f`. Radius `r` 0.1–0.4 of screen height.
3. **Zen collapse**: vertical scale `s` goes from 1 down to 0.004 (exponential ease-in over 1 beat) and back (ease-out over 2 beats). `uv.y = (uv.y - 0.5)/s + 0.5`, with brightness `× min(1/s, 6)` so the line burns into the bloom.
4. **V-roll and hum bar**: `uv.y = fract(uv.y + roll)`, where `roll` goes 0 → 1 over one bar with ease-in-out. Hum bar: `1 - 0.15·smoothstep(0.0, 0.15, band) · smoothstep(0.3, 0.15, band)` with `band = fract(uv.y - t·0.25)`.

**6. Phosphor persistence (optional)**
1. Keep the previous output frame in a buffer (ping-pong).
2. `out = max(current, previous · decay)`, with decay 0.5–0.85 per frame at 60 fps. Apply it *after* the mask, so the trails stay dotted.
3. Optionally use per-channel decay (for example green slightly longer than red and blue) as a style choice. It gives a coloured smear on fast motion.

## Shaders
Render order: A → B → C1 → C2 → D → (E). Use RGBA16F buffers so the linear-light maths does not band.

| Pass | Purpose | Inputs | Per pixel | Output / res |
|------|---------|--------|-----------|--------------|
| **A: Prep** | Linearise and limit the source | `sourceTex`, `gamma` (2.2), `inputGain` | Decode gamma: `c = pow(src, 2.2)`. Optionally downsample horizontally to `lines·aspect` columns, so footage at any resolution gets the same "pixel" width | RGBA16F at `lines·aspect × lines`, e.g. 853×480 |
| **B: Tube** | Raster warp, curvature, convergence, beam, mask | A, `outputSize`, `lines`, `scanHard` (σ range), `warpX/Y`, `converge`, `maskType`, `maskPitch`, `maskLight/Dark`, `brightBoost`, `degaussEnv`, `magnetPos/Str/Radius`, `collapse`, `roll` | 1. Raster manipulation on `uv` (technique 5). 2. Barrel warp to `uv'`. 3. Per channel, convergence offset on `uv'`. 4. Per channel, two-line Gaussian beam lookup in A (technique 1). 5. Save the result as `beam` (also written to a second target for C). 6. Mask in output pixels × gain (technique 2). 7. Edge mask and vignette | RGBA16F at full output res, two targets: `masked` and `beam` |
| **C1: Bright + down** | Bloom source | B.`beam` | Soft threshold, 13-tap box/Gaussian downsample | 1/4 res |
| **C2: Blur ×2** | Bloom and halation | C1 | Separable Gaussian H then V, tight (σ 2 px) and wide (σ 8 px at 1/4 res). Two outputs, or one blur with mip trick | 1/4 res, 2 ping-pong buffers |
| **D: Composite** | Glow + persistence + output | B.`masked`, C2 tight, C2 wide, `prevFrame`, `bloomAmt`, `haloAmt`, `haloTint`, `decay`, `humBar` | `c = masked + tight·bloomAmt + wide·haloAmt·haloTint`. Hum bar multiply. `c = max(c, prev·decay)`. Glass black lift: `c = max(c, glassBlack)` inside the screen only. Encode to sRGB (`pow(c, 1/2.2)`) and clamp | Full output res, 8-bit or 16F |
| **E: Feedback copy** | Persistence buffer | D | Copy | Full res; ping-pong with D's `prevFrame` |

Cheap mode is a single pass with B plus a fake bloom (a 9-tap blur on A, added in B). Use it for Resolume layer effects on many clips.

## Color scheme
The image keeps the source's colours. The CRT adds its own physical palette:

| role | hex | use |
|------|-----|-----|
| Glass black (shadow) | `#07090A` | Lifted black inside the tube; reads as unlit glass. Outside the tube use `#000000` |
| Phosphor red | `#FF3B1F` | Mask channel tint for R stripes/dots (slightly orange, as on real phosphors) |
| Phosphor green | `#3DFF6E` | Mask channel tint for G |
| Phosphor blue | `#2B5CFF` | Mask channel tint for B |
| Halation (accent) | `#FFB070` | Warm tint on the wide glow |
| Highlight | `#FFF4E0` | Clip target for blown highlights (warm white, not pure `#FFFFFF`) |
| Mono variants | green `#33FF66`, amber `#FFB000` | Monochrome-tube mode: desaturate the source, multiply by this colour, and use a single-colour aperture mask |

Mapping: no ramp. The mask weights per channel are a 3×3 matrix (identity × `maskLight` plus `maskDark` off-diagonal), multiplied by the phosphor tint matrix. During a degauss, rotate this matrix by angle `θ = degaussEnv · 2π · noise(uv·2)` for the colour swirl. On LED walls, keep the glass black at `#07090A` or lower (LED walls show lifted blacks as a grey haze), push contrast 1.1–1.2 after the mask, and cap the highlight at 92 % so the bloom has headroom. The colour shifts with the music only through convergence (per-band fringing, see Audio reactivity) and the degauss swirl.

## Blending and compositing
- The mask is a **Multiply** inside pass B, followed by gain compensation. Never put a mask texture on top as a separate Multiply layer at canvas resolution if the output is scaled later, because that guarantees moire.
- Bloom and halation: **Add**, taken from the pre-mask beam image, so the glow is smooth and fills the gaps between triads like real glass diffusion.
- Persistence: **Lighten / max**, decay 0.5–0.85. Do not use additive feedback; it saturates to white within a second.
- Curvature edge, vignette and hum bar: **Multiply**.
- Optional glass reflection: a soft diagonal white gradient at 3–6 %, **Screen** blend, inside the screen only.
- Post chain order: raster warp → curvature → convergence → beam → mask → bloom/halation (Add) → hum bar → persistence → glass reflection → sRGB encode. Do not add sharpen after the mask (it rings), and do not add film grain under the mask (it hides it); if you want noise, add 2–3 % luma noise in pass A so it is scanlined too.

## Motion and timing
- At rest: almost static. A hum bar drifts down at 0.2–0.3 screen heights per second, flicker is ±1.5 % brightness at 50–60 Hz-like random, and a mask "breathing" of ±0.3 px in pitch over 8 bars (very slow).
- **Per beat:** bloom swell +30 % (attack 10 ms, release 250 ms).
- **On the kick, or every 2nd beat in heavy sections:** degauss wobble, 0.6 s decay, 18 Hz wobble. On a BeatStep Pro drum pad.
- **Per bar:** optional V-roll, one full roll per bar, ease-in-out, only in build-ups (too much is tiring).
- **Phrase (8/16 bars):** switch mask type (grille → slot → delta) on the downbeat, or sweep the mask pitch from 24 px down to 4 px over a phrase so the image "condenses out of the grid" (variation 5 in the research).
- **Build-up:** convergence rises from 0.5 to 3 px, and the scanline count drops from 480 to 160 over 8 bars.
- **Drop:** Zen collapse on the beat before the drop (1 beat down), then the picture opens on the drop (2 beats up) with bloom at 100 % for 1 beat, then back to normal.
- **Break:** monochrome amber mode, curvature at max, persistence at 0.85, slow magnet drift on a Lissajous path (X at 0.05 Hz, Y at 0.07 Hz).

## Parameters

| name | range | default | on stage | MIDI / BPM mapping |
|------|-------|---------|----------|--------------------|
| `scan` | 0–1 | 0.6 | Scanline hardness and line count (0 = smooth, 480 lines; 1 = hard black gaps, 160 lines) | KeyStep 37 knob 1 |
| `mask` | 0–1 | 0.5 | Mask strength plus pitch (0 = no mask; 1 = 12 px visible dots). Gain is compensated automatically | KeyStep knob 2; phrase sweep via BPM-synced LFO, 16 bars |
| `glow` | 0–1 | 0.35 | Bloom plus halation amount | KeyStep knob 3, plus bass envelope |
| `bulge` | 0–1 | 0.3 | Curvature (`warpX = 0.06·bulge`, `warpY = 0.08·bulge`) and corner radius | KeyStep knob 4 |
| `converge` | 0–1 | 0.15 | Channel misalignment, 0–3 source px | Mod wheel; mids/highs audio |
| `degauss` | trigger | — | Wobble plus colour swirl, 0.6 s decay | BeatStep Pro drum pad (note), or the kick from audio |

Secondary controls (not for faders): `maskType` (grille, slot or delta) on 3 pads, `collapse` on one pad (momentary), magnet X/Y on the KeyStep's touch strips or OSC from a phone.

## Build recipes

### Resolume Arena
- **Composition** at exactly the output resolution (for example 1920×1080, or the LED processor's native canvas). In Advanced Output, map slices 1:1 without scaling, or the mask moires.
- **Layers 1–2:** content clips, Spout/NDI sources (Sources tab > Spout / NDI) from UE or TouchDesigner.
- **CRT effect:** put a custom shader effect (an ISF/GLSL port of passes A–D, or a Wire patch, see below) on the **composition** or on a **group**, last in the effect chain. That is where a custom effect fits; the built-ins cannot make the mask and beam profile.
- **Helpers after it:** *Vignette* (built-in) for the corners if the custom effect has none; a glow/bloom effect only if you use the cheap single-pass version (threshold about 0.6, small size). From the *9 new effects* pack, *Screen Shake* (BPM-synced trigger) gives a cheap degauss jolt, and *VHSifyer* gives a quick scanline look for comparison, though it is a VHS look, not a phosphor mask ([Resolume blog: 9 new effects](https://www.resolume.com/blog/23113)).
- **Parameter automation:** `glow` with an Audio FFT (Low band) modulation, `degauss` as a clip on a trigger layer or via a MIDI note mapping, `mask` pitch on a BPM-synced parameter animation (Timeline mode, 16 bars).
- **Dashboard:** map the six parameters to dashboard knobs and MIDI-learn them from the KeyStep.

### Resolume Wire
Build it as a Wire **effect** patch (texture in, texture out) and use it in Arena as above. Node names follow Wire's node browser; check the exact names in your Wire version.
1. **Effect input texture** → shader node "Prep" (pass A) → **Texture Size/resolution** set to `lines·aspect × lines`.
2. Prep → shader node "Tube" (pass B), with uniforms from exposed parameters (`scan`, `mask`, `bulge`, `converge`). Its output size = effect input size (the output resolution).
3. Tube beam output → **Blur** node (or two shader nodes for H/V Gaussian) at 1/4 size → second Blur with a larger radius for halation.
4. Tube masked + both blurs → shader node "Composite" (pass D). Add a **Feedback** node: Composite output → feedback → back into Composite's `prevFrame`.
5. Envelopes: a **Trigger** input (`degauss`) → envelope/decay node (exponential, 0.6 s) → Tube uniform. Collapse: a trigger → ADSR-style envelope (A = 1 beat, R = 2 beats, time from the BPM node) → Tube uniform.
6. A **BPM / Transport** node drives `roll` (phase per bar) and the hum bar.
7. Publish as **exposed parameters**: scan, mask, glow, bulge, converge, degauss (button), maskType (dropdown), collapse (button), magnetX, magnetY.

### Unreal Engine 5.7
- **Approach:** a Post Process Material on an unbound Post Process Volume (Infinite Extent), Blendable Location *After Tonemapping*, so it runs on the final image. For an external feed (Spout or NDI in), put it in a Media Texture on a full-screen material instead and use the same nodes.
- **Material nodes for pass B:** `ScreenPosition` (ViewportUV) → curvature math (Multiply, Add, `Power`), `SceneTexture: PostProcessInput0` sampled three times with UV offsets for convergence (take R, G and B with `ComponentMask`), `ViewSize` for output pixel coordinates (`uv * ViewSize`), `Fmod`/`Frac`/`Floor` for the mask index, `Exp` for the beam Gaussian, `Lerp` for the mask weights. Keep the two-line beam lookup in one `Custom` node if the graph gets large (a few lines, no loop).
- **Bloom:** turn on UE's own Bloom in the volume (Method Standard, Intensity 0.6–1.2, Threshold about 1.0). It runs before the tonemapper, so the glow is not dotted, which matches the design. Add halation as a second `SceneTexture` sample from a lower mip, or a Convolution bloom with a soft kernel.
- **Persistence:** a Render Target ping-pong via Blueprint (`Draw Material to Render Target` each tick, two RTs swapped), or skip it in UE.
- **Anti-aliasing:** TSR/TAA smear the mask. Use Screen Percentage 100 and make sure the CRT material runs at output resolution. For the cleanest mask, set the AA method to FXAA or none on the CRT render.
- **Remote Control:** put all scalars in a Material Parameter Collection `MPC_CRT` (`Scan`, `Mask`, `Glow`, `Bulge`, `Converge`, `DegaussEnv`, `Collapse`, `MagnetX`, `MagnetY`, `MaskType`). Expose them in a Remote Control Preset. Bind MIDI CCs (KeyStep) and OSC addresses (for example `/crt/scan`). Run triggers through a Blueprint Timeline (degauss 0.6 s exponential curve) that is fired by a Remote Control function or MIDI note.
- **Niagara (optional, variation 4, wall of tubes):** a grid of planes, each with this material and a per-instance `MaskPhase` and `Bulge` random, showing tiles of one render target.
- **Output:** send the final viewport over Spout (a Spout sender plugin) to Resolume, or over NDI to collaborators. Or apply the CRT in Resolume only, and send UE clean, to keep the mask at Resolume's output resolution.

### Godot
- **Tree:** `CanvasLayer` (layer 100) → `ColorRect` (full rect anchors) with a `ShaderMaterial` (`shader_type canvas_item`) reading `hint_screen_texture`. This is how the CC0 [CRTLottes for Godot 4.x](https://godotshaders.com/shader/crtlottes-for-godot-4-x/) port works, and it is a good starting point: it already exposes `hardScan`, `hardPix`, `warpX`, `warpY`, `maskDark`, `maskLight`, `shadowMask`, `brightBoost` and `bloomAmount`.
- **Multipass version:** render the scene into a `SubViewport` A (size `lines·aspect × lines`, filter linear). A `SubViewport` B at output size has a `TextureRect` with the Tube shader. A bloom `SubViewport` at 1/4 size uses B's texture. The final ColorRect does the composite.
- **Persistence:** a `SubViewport` with `render_target_clear_mode = Never` and `render_target_update_mode = Always`, drawing `max(current, previous·decay)`, or two viewports in ping-pong.
- **Uniforms to expose:** `scan`, `mask`, `mask_type` (int), `glow`, `bulge`, `converge`, `degauss_env`, `collapse`, `magnet` (vec2), `output_size` (vec2, set from script on resize, since the port above needs `screen_size` and `viewport_size` set manually).
- Drive triggers with a `Tween` (degauss: 1 → 0 over 0.6 s, `TRANS_EXPO`, `EASE_OUT`), and MIDI through `InputEventMIDI`.

## Audio reactivity
| band | drives | smoothing | threshold / notes |
|------|--------|-----------|-------------------|
| Sub/bass 30–120 Hz | `glow` +0 to +0.4 (bloom swell) | attack 10 ms, release 250 ms | Gate under −30 dB so quiet passages stay calm |
| Kick onset (transient on bass) | `degauss` trigger | — | Onset above 1.4× running average, re-trigger lockout 300 ms; or use the BeatStep Pro pad instead for full control |
| Low mids 120–500 Hz | red convergence offset | attack 30 ms, release 400 ms | Variation 3: per-band convergence |
| High mids 500 Hz–4 kHz | green offset, magnet strength | attack 30 ms, release 300 ms | Small values; green offset at most 1 px |
| Highs 4–16 kHz | blue offset plus scanline flicker ±3 % | attack 5 ms, release 120 ms | Hi-hats make the raster shimmer |
| Overall RMS | hum bar depth 0.05–0.2 | release 1 s | Like Paik's *Kuba TV*, sound modulating the picture ([Tate Papers](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)) |

Rule: audio drives *deflection* (warp, convergence, collapse) more than brightness. That keeps the look from becoming a generic flash-on-kick.

## Performance tips
- Cost: pass B is one full-res pass with 6 texture reads (2 lines × 3 channels). That is cheap even at 4K. Bloom at 1/4 res costs about 1/8 of a full-res pass. Persistence adds one full-res read and write. The whole chain runs in under 1 ms on a mid-range GPU at 1080p; the single-pass cheap mode suits many layers.
- **Moire is the main risk.** The mask must be computed at the *final* output pixel grid. Do not scale the composition afterwards (Resolume Advanced Output, LED processor scaling, projector keystone). Use an integer triad pitch (3, 6, 9 or 12 px). For LED walls with a coarse pitch (P3.9 and up, low pixel count), turn the mask off or set the pitch to at least 6 LED pixels, and let scanlines and bloom carry the look.
- Scanlines vs. output lines: with `lines` near the output height / 2, you get beating bands. Choose `lines` so that `outputHeight / lines ≥ 3` (for example 1080 / 270 = 4), or clearly below that.
- Odd aspect ratios (ultra-wide strips, portrait columns): keep the line count tied to the height and the curvature per axis (`warpX` lower on very wide canvases). For multi-screen setups, use variation 4: one tube per screen, each with its own curvature, instead of one huge bulge.
- The mask costs 40–60 % of the brightness. Compensate in the shader (gain), not by raising LED wall brightness, so the black stays black.
- Hot spots: fully white sources plus bloom at max saturate LED walls and look like a flat panel. Cap the highlight at about 92 %.
- Use 16-bit float buffers between passes. With 8-bit, the beam Gaussian and the gamma maths band visibly in dark gradients.

## Further references
- [libretro docs: crt-royale](https://docs.libretro.com/shader/crt_royale/): the most complete CRT model. Its mask types, bloom versus fake bloom, halation, curvature modes and convergence offsets are the reference for passes B–D.
- [libretro docs: CRT shaders overview](https://docs.libretro.com/shader/crt/): the whole family (crt-lottes, crt-geom, crt-guest, zfast-crt and others), useful for picking a cheaper base.
- [CRTLottes for Godot 4.x (godotshaders, CC0)](https://godotshaders.com/shader/crtlottes-for-godot-4-x/): a ready port of Timothy Lottes' scanline and mask shader, with documented uniforms and defaults.
- [blurbusters/crt-beam-simulator (MIT)](https://github.com/blurbusters/crt-beam-simulator): Mark Rejhon and Timothy Lottes' rolling-scan beam simulation, for a more physical beam and persistence.
