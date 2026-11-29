# Thermal False-Colour Palettes — design

## Look

Any footage turns into a thermal-camera view. The picture is reduced to one "temperature" value per pixel and recoloured through a 1D palette, as a real thermal camera does ([FLIR](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)). Bodies, faces, lamps and smoke glow as soft, slightly smeared blobs, and the surround is cold indigo or black. Resolution is visibly low, edges bleed, and moving figures leave a warm trail that cools, like the sensor lag of the *Predator* heat-vision shots ([Befores & Afters](https://beforesandafters.com/2022/08/04/predator-vfx-supe-joel-hynek-recalls-the-days-of-optical-compositing-thermal-cameras-and-that-red-suit/)). The default mood is ironbow surveillance (the "CREEPIN'" feel, [FLIR](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/)). On the drop the whole frame "heats up": it slides from arctic blue through iron to white-hot, then cools back over a bar. Breaks switch to White Hot grayscale with a single isotherm band strobing across it.

## Layer stack

Bottom to top. Layers 1–3 are sources. Layers 4–8 run as one effect chain on the master group or the composition.

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|------------|---------|-------|
| 1 | Background | flat black #000000 | Normal | 100 % | becomes the coldest palette colour after mapping |
| 2 | Source A | footage with clear figure/ground: dancers, hands, faces lit from the side, smoke, live camera | Normal | 100 % | the "scene" being measured |
| 3 | Heat sources (optional) | soft white blobs (noise clip, a radial gradient on the performer, Spout from UE with stencil heat) | Add | 30–70 % | adds "body heat" where the footage is flat; brighter = hotter |
| 4 | Temperature pass | luma plus warm-bias → a single scalar; downscale to sensor resolution; blur | effect | 100 % | P0 |
| 5 | Heat lag | feedback on the scalar, fast heating, slow cooling | effect | 100 % | P1, ping-pong |
| 6 | Range window | low/high window, offset ("heat"), gamma | effect | 100 % | P2, the main performance controls |
| 7 | Palette map | sample a palette atlas, crossfade two palettes, isotherm band | effect | 100 % | P3. Below 100 % the original colours leak and the thermal look breaks |
| 8 | Sensor finish | fixed-pattern noise, temporal grain, slight vignette, nearest-neighbour or bilinear upscale | effect | 100 % | P3, last stage |
| 9 | HUD (optional) | crosshair, min/max readout, palette name in a thin monospace font, #FFFFFF at 80 % | Normal, above the chain | 80 % | outside the palette so it stays legible |

## Techniques

**1. Temperature extraction (luma to scalar)**
1. Compute luma `Y = 0.2126 R + 0.7152 G + 0.0722 B` (Rec.709).
2. Add warm bias so red/orange things read as hotter than blue ones of equal brightness: `warm = clamp(R - B, 0, 1)`, `T = mix(Y, clamp(Y + 0.5 * warm, 0, 1), warmBias)`, with `warmBias` 0–1, default 0.4. Skin and tungsten lamps then glow before blue LED wash does.
3. Optionally add the heat-source layer (layer 3) before this pass, so it raises T where it is white.
4. Why: a thermal image is a single-channel field; everything after this works on T only, so palettes can be swapped without touching the data, the same idea FLIR describes.

**2. Sensor resolution and blur**
1. Render T into a small buffer: `sensorRes` 120–480 lines tall (default 240, matching a 320 × 240 consumer sensor as in the [Digitec](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853) test camera), width from the output aspect.
2. Downsample with a box filter (average 4 × 4 taps), not point sampling, or fine detail aliases into sparkle.
3. Gaussian blur radius 0.5–2 sensor pixels (default 1) for the bleeding edges.
4. Upscale at the end: bilinear for a soft, smeared look (default); nearest for a visible pixel grid (good on coarse LED walls at 6–10 mm pitch, where it reads as deliberate).

**3. Heat lag (asymmetric feedback)**
1. Keep last frame's T in a persistent buffer `Tprev` at sensor resolution.
2. If `T > Tprev` (heating): `Tout = mix(Tprev, T, attack)`, attack 0.5–1.0 (default 0.8).
3. Else (cooling): `Tout = mix(Tprev, T, release)`, release 0.02–0.3 (default 0.08 at 60 fps, which is roughly a 0.2 s half-life).
4. Write `Tout` back to `Tprev`. Moving bodies leave warm ghosts that fade towards the background colour, not to black, because the decay is in temperature space before the palette.
5. Why asymmetric: heating fast and cooling slow is how a lagging sensor and real warm surfaces look; symmetric trails look like a video echo instead.

**4. Range window ("level and span")**
1. Thermal cameras show a temperature span between a low and a high limit. Here: `t = (Tout - low) / (high - low)`, then `t = t + heat`, then `t = clamp(t, 0, 1)^gamma`.
2. `low` 0–0.6 (default 0.1), `high` 0.4–1.0 (default 0.85), `heat` −0.5 to +0.6 (default 0), `gamma` 0.5–2.0 (default 1.0).
3. Narrow window = high contrast, hard blobs. Wide window = flat, misty image.
4. Optional auto-range: read the mean of T from the lowest mip (1 × 1) and set the window to `mean ± span/2`, smoothed over 0.5 s. This imitates camera auto-gain so flat footage still fills the palette. Off by default; turn on for unknown live camera input.

**5. Palette lookup with crossfade**
1. A palette atlas texture: 256 × 8 px, RGBA8, one palette per row (see Color scheme), sampled with linear filtering and clamp-to-edge.
2. Sample row A and row B at `u = t`, `v = (row + 0.5) / 8`; output `mix(colA, colB, palMix)`.
3. Crossfade A to B in RGB is fine between neighbour palettes (Arctic to Iron to White Hot); for Rainbow mix it can pass through gray, so cut to it on a beat instead.
4. Rows are linear ramps between 5–8 stops. Precompute them, never evaluate the stops per pixel in a loop.

**6. Isotherm band**
1. Pick a band centre `iso` 0–1 and width `isoW` 0.02–0.15 (default 0.06).
2. Inside the band: replace the palette colour with the isotherm colour; outside: show the White Hot gray of t (or the current palette at 40 % saturation). Soft edge with `smoothstep` over 0.01.
3. FLIR uses isotherms to flag a chosen temperature range over a gray image ([FLIR](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)); on stage the band becomes a moving contour line that sweeps through the bodies.

## Shaders

Render order: P0 → P1 → P2+P3 (merged). P0 and P1 run at sensor resolution, P3 at output resolution. One persistent buffer (P1).

**P0 — temperature**
- Purpose: turn the input picture into a scalar T at sensor resolution.
- Inputs: `inputImage` (the composed source), uniforms `warmBias`, `sensorRes`.
- Per pixel: (1) 4 × 4 box-average the input around the sensor texel; (2) compute Y and the warm term; (3) mix to T; (4) 9-tap separable Gaussian with the chosen radius (can be a second sub-pass).
- Output: R16F texture, sensor resolution (for example 427 × 240 at 16:9). R16F, not R8, so the window stretch in P2 does not band.

**P1 — heat lag**
- Purpose: asymmetric temporal smoothing.
- Inputs: P0 output, `Tprev` (its own last output, persistent), uniforms `attack`, `release`.
- Per pixel: compare T with Tprev, choose attack or release, mix, write.
- Output: R16F, sensor resolution, ping-pong (ISF: `PERSISTENT: true` buffer, [ISF multipass](https://docs.isf.video/ref_multipass.html)). On the first frame or a resolution change, initialise Tprev = T to avoid a white flash.

**P3 — window, palette, isotherm, sensor finish**
- Purpose: everything the audience sees.
- Inputs: P1 output (sampled bilinear or nearest by the `pixelGrid` toggle), `paletteAtlas` (256 × 8), uniforms `low`, `high`, `heat`, `gamma`, `palA`, `palB`, `palMix`, `iso`, `isoW`, `isoAmt`, `noise`, `TIME`.
- Per pixel: (1) sample Tout; (2) window and gamma to t; (3) atlas lookups A and B, mix; (4) isotherm: compute gray = t, band mask, `out = mix(paletteCol, mix(gray, isoColour, mask), isoAmt)`; (5) noise: add `noise * (0.6 * fixedPattern + 0.4 * temporal)` to t before step 3, where fixedPattern is a hash of the sensor-texel index (static column/row stripes at 1–2 % look like a real microbolometer) and temporal is a hash of texel + frame; (6) vignette, multiply by `1 - 0.25 * r^2`.
- Output: RGBA8 at output resolution.

Cost is tiny: P0 + P1 at 240 lines are a fraction of a millisecond; P3 is two texture reads and arithmetic per pixel.

## Color scheme

Palette atlas, 8 rows. Stops are evenly spaced from t = 0 (cold) to t = 1 (hot). These are design ramps in the style of the FLIR palettes, not FLIR's exact tables.

| row | palette | stops, cold → hot | role |
|-----|---------|-------------------|------|
| 0 | Iron | #000000, #1C0B4F, #5A0F8A, #A0207A, #D8402A, #F58A1F, #FCD24A, #FFF8E0 | default, surveillance mood |
| 1 | Arctic | #02040F, #0A1F5C, #1F5FA8, #5BA9D9, #B9E2F0, #E8C866, #FFF1B8 | the "cold" state before a drop; gold = warm, blue = cold |
| 2 | Lava | #000000, #0B1E3A, #0F5560, #3A7F4A, #C7462A, #F2A23A, #FFFFFF | body heat in low-contrast footage |
| 3 | Rainbow HC | #000000, #20007A, #0050FF, #00D0D0, #30E030, #FFF000, #FF6000, #FF0040, #FFFFFF | psychedelic peaks only |
| 4 | White Hot | #000000 → #FFFFFF | break, clinical |
| 5 | Black Hot | #FFFFFF → #000000 | inverted shock frame, use for 1 beat only |
| 6 | House | #000000, #0D0630, your club accent (for example #00C2A8), #F4F1EA | custom: dark → club hue → near-white, keeps the iron structure so figures still read |
| 7 | Isotherm gray | #0A0A0A → #D0D0D0 (capped, so the band colour is always brightest) | base for isotherm mode |

- Isotherm colour: #00FF7A (acid green) default, alternative #FF00B4 (magenta). Pick one that is absent from the current palette.
- HUD: #FFFFFF at 80 %.
- Mapping: 1D gradient ramp lookup from a texture (or a 3D `.cube` LUT in Arena, see Build recipes). Rainbow is not perceptually uniform and can show false edges; that is its point here. For a smooth ironbow reference, Matplotlib's `inferno` and `magma` are close, perceptually uniform relatives ([Matplotlib colormaps](https://matplotlib.org/stable/users/explain/colors/colormaps)).
- Over time: the palette is a state, not a constant hue drift. Arctic (intro) → Iron (groove) → White Hot flare (drop) → Iron (back in) → White Hot + isotherm (break). Rainbow only for 2–4 bars at the peak.
- LED walls: true black at t = 0 (Iron, Lava, White Hot start at #000000) so the cold surround is off on the wall and the glow reads. Cap the hot end of long white areas: for Iron, if more than about 30 % of the frame sits above t = 0.9 for longer than 2 bars, lower `heat`; full-white fields on a big wall are blinding and pull power. Keep `gamma` ≥ 0.8 on LED walls, because lower gamma lifts the cold end and greys the blacks.

## Blending and compositing

- Sources are composed **before** the chain (Normal for footage, Add for heat blobs), because heat must add up in temperature space. Adding coloured layers **after** the palette breaks the "one data channel" logic.
- The palette layer runs at 100 % opacity. For a deliberate "thermal scope" reveal, use a mask instead of opacity: duplicate the source group, the top copy carries the thermal chain and a circular or rectangular mask (soft edge 5 % of height) that moves across the frame. Inside the lens it is thermal, outside it is the normal picture (the Glass Animals split between normal and thermal views, [Promonews](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011)). For the "heat canvas" variation, outside the lens is flat #050505 instead of the normal picture, a nod to Mogyorósi's board that looks like black slate until the camera sees it ([FLIR](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/)).
- Feedback mix: only inside P1 (heat lag), never as an RGB trail after the palette.
- Post chain after P3, in order: (1) optional Bloom, threshold 0.85, intensity 0.6, radius small, only for Iron/Lava hot ends; (2) no chromatic aberration (real thermal has none, and it fakes a lens); (3) grain is already in P3; (4) no sharpen, since softness is the look.
- HUD sits above everything in Normal.

## Motion and timing

- The image itself moves with the footage; the effect animates the "temperature".
- **Heat pulse (kick):** `heat` += 0.12–0.25 on each kick, attack 10 ms, release 200–350 ms, ease-out exponential. The frame flares towards the hot end and cools back.
- **Bar:** optional palette step on the downbeat of each bar or every 4 bars (hard cut, `palMix` jumps 0 → 1 then A := B).
- **Phrase (16 bars):** slow `iso` sweep 0 → 1 over 8 bars, ease in-out sine, when the isotherm is on.
- **Build-up:** over the last 8 bars, ramp `heat` from −0.3 to +0.2 and narrow the window (`high` 0.85 → 0.6), so more of the frame tips into the hot end. Palette at Arctic.
- **Drop:** on beat 1 cut palette to White Hot or Iron, `heat` +0.5 for one beat, release over 1 bar to +0.05. Release on the lag goes up to 0.25 for the first bar (crisper), then back to 0.08.
- **Break:** White Hot or Isotherm gray, lag release down to 0.02 (long ghosts), isotherm band on, hi-hats flash `isoAmt` 0 → 1 with 60 ms release.
- Speed ranges: palette crossfades 0.25–2 bars; nothing in this look should move faster than a beat apart from the hi-hat isotherm flashes.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|-----------------------|----------------------------|
| heat | −0.5 … +0.6 | 0.0 | global temperature offset, cold blue to white-hot flare | KeyStep 37 mod strip or a fader; plus kick envelope added on top |
| window | 0.15 … 0.9 (span = high − low, centred on the current mid) | 0.75 | contrast: narrow = hard glowing blobs, wide = flat mist | BeatStep Pro encoder 1; bass RMS narrows it |
| palette | 0 … 7 (int) + palMix 0 … 1 | 0 (Iron) | palette select and crossfade | BeatStep Pro pads 1–8 select palB; encoder 2 or a 1-bar BPM ramp drives palMix |
| lag | 0 … 1 (maps release 0.3 → 0.02) | 0.3 | how long warm trails stay | encoder 3; break macro to 0.9 |
| isotherm | 0 … 1 (band position) + amount 0 … 1 | pos 0.7, amount 0 | sweeping colour contour over gray | encoder 4 for position; hi-hat trigger or pad 16 (momentary) for amount |
| sensor | 120 … 480 lines + noise 0 … 0.05 | 240 lines, noise 0.015 | how "cheap camera" it looks: low = blocky, noisy | encoder 5; leave fixed most of the set |

## Build recipes

### Resolume Arena

**Path A — native, no shader code (3D LUT bank).** The LUT effect loads `.cube` files and can sit on a clip, layer, group or the composition, with opacity and blend mode ([Resolume: LUT](https://resolume.com/support/de/lut)).
1. Make one 3D `.cube` per palette (size 33, or 65 for smoother ramps). For each grid node (r, g, b): compute Y with Rec.709 weights, add the warm bias (fixed at 0.4 inside the LUT), look up the palette ramp at that value, write the RGB. It must be a 3D LUT: a 1D LUT maps each channel independently and cannot turn a gray value into orange. Any tool that writes the `.cube` text format works ([colour-science .cube module](https://colour.readthedocs.io/en/develop/_modules/colour/io/luts/iridas_cube.html)).
2. Master group chain, top to bottom: **Blur** (small amount, the sensor softness) → **Feedback** or **Trails** at low feedback (about 0.3) for heat lag. Note this is a symmetric RGB trail, so it is only an approximation of P1, and it must stay before the LUT → **Brightness** (this is `heat`) → **Contrast** (this is `window`) → **LUT** `thermal_iron.cube` at 100 %.
3. Palette switching: stack LUT effects for Arctic, White Hot and Rainbow below, bypassed, and map each bypass to a BeatStep Pro pad; only one active at a time. For a crossfade, use two copies of the group, each with its own LUT, and fade the top one's opacity (both groups run the same footage).
4. Sensor resolution: run the master group at a reduced size and scale it up, or leave it to the ISF path; Blur alone already gives most of the effect.
5. Audio: Brightness parameter on the audio FFT, kick band (see Audio reactivity). Map Contrast to a BeatStep encoder.
6. Isotherm: not possible with a single LUT and live band position. Use Path B.

**Path B — custom ISF effect (full control).** Put a multi-pass ISF effect (P0, P1 with a `PERSISTENT` buffer, P3) as the last effect on the master group or composition. Inputs: float `heat`, `low`, `high`, `gamma`, `warmBias`, `attack`, `release`, `iso`, `isoW`, `isoAmt`, `noise`, `palMix`; long or float `palA`, `palB`; bool `pixelGrid`; image `paletteAtlas` (ISF `IMPORTED` image, the 256 × 8 PNG). Arena shows each input as a parameter that can be mapped to MIDI, BPM or audio ([ISF JSON reference](https://docs.isf.video/ref_json.html), [Resolume: ISF](https://resolume.com/support/en/isf)).

### Resolume Wire

- **Effect texture input** → **ISF** node (the multi-pass thermal shader above, with the atlas as an image input from an image/texture resource node) → **Effect output**. Wire shows the ISF JSON inputs on the node ([Resolume: ISF](https://resolume.com/support/en/isf)).
- No-shader variant: Effect input → **LUT** node, with a **LUT 3D Resource** node holding the palette bank as a collection and an index input selecting the palette ([Resolume: LUT](https://resolume.com/support/de/lut)). Before the LUT node, use Wire's blur and brightness/contrast math on the texture.
- Control logic in the patch: a beat/BPM input → counter → modulo 4 → palette index (bar-stepped palettes); an envelope (attack 10 ms, release 250 ms) on the kick trigger → add to `heat`.
- Expose on the patch: `heat`, `window`, `palette` (int), `palMix`, `lag`, `isoPos`, `isoAmt`, `sensor`. These become effect parameters in Arena and are MIDI-mappable there.

### Unreal Engine 5.7

Two options: thermal look on a rendered scene, or "real" thermal from object tags.
- **Post Process Material** (Material Domain: Post Process; Blendable Location: After Tonemapping, so the palette hex values are not regraded; [Epic: post process materials](https://dev.epicgames.com/documentation/unreal-engine/post-process-materials-in-unreal-engine)).
  1. `SceneTexture: PostProcessInput0` → `Dot` with (0.2126, 0.7152, 0.0722) → Y. Add the warm term (`R − B`, Saturate, × warmBias).
  2. Optional real heat: enable **Custom Depth-Stencil Pass** = Enabled with Stencil in Project Settings; on performer and hot actors turn on Render CustomDepth Pass and set the stencil value as temperature (for example 200 = body, 255 = engine). `SceneTexture: CustomStencil` / 255 → `Max` with Y × 0.4. Now characters glow regardless of lighting, the closest thing to the real sensor.
  3. Window: `(T − low) / (high − low) + heat` → Saturate → `Power` gamma.
  4. Palette: `Texture Sample` of the 256 × 8 atlas (Filter: Bilinear, Address: Clamp, sRGB on), UV = (t, (row + 0.5) / 8); two samples, `Lerp` by palMix.
  5. Isotherm: band mask from `abs(t − iso) < isoW` (via SmoothStep), Lerp between palette colour, gray and isotherm colour.
  6. Sensor look: drive Screen Percentage down (50 %) or quantise UV to `sensorRes` with Floor before sampling; grain with a noise texture panned by Time.
- **Heat lag:** a Blueprint draws a small material into a Render Target each tick (Draw Material to Render Target), mixing the current T with the previous target using the attack/release rule, ping-ponging two Render Targets of 427 × 240 R16F. The post material samples the current one instead of computing T directly.
- **Remote Control:** put all scalars in a **Material Parameter Collection** (`Heat`, `Window`, `PalA`, `PalB`, `PalMix`, `Lag`, `IsoPos`, `IsoAmt`, `Noise`) and expose them in a Remote Control Preset; map via the OSC and MIDI protocols ([Epic: Remote Control protocols](https://dev.epicgames.com/documentation/en-us/unreal-engine/remote-control-protocols-in-unreal-engine)). BeatStep Pro pads → `PalB`, encoders → the rest.
- **Niagara (optional):** sprite emitters for "breath" and steam with additive bright sprites before the post process, so they read as hot plumes.
- **Output:** Spout to Resolume through a third-party plugin (for example Off World Live), or NDI through the NDI SDK for Unreal. Prefer sending the finished thermal image over Spout; over NDI, send the scalar T (gray) and apply the palette in Resolume, because chroma subsampling smears the thin coloured isotherm band.

### Godot

- Scene: footage in a `VideoStreamPlayer` (or camera feed) inside a `SubViewport` A at sensor resolution (for example 427 × 240), with a `CanvasItem` shader doing P0 (luma, warm bias, blur).
- Heat lag: `SubViewport` B with **Clear Mode: Never** and a `ColorRect` shader that reads A's texture and B's own previous frame (ping-pong via two SubViewports alternating each frame, or a single viewport reading its own last texture through a `ViewportTexture` copy), applying attack/release ([Godot: SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html)).
- Final: a full-screen `TextureRect` with B's `ViewportTexture`, `texture_filter` nearest or linear (the `pixelGrid` toggle), and a `CanvasItem` shader doing P3.
- Palette: either an atlas PNG as `sampler2D` uniform with `filter_linear, repeat_disable`, or one `GradientTexture1D` per palette, editable in the inspector, which is the fastest way to design new house palettes ([Godot: GradientTexture1D](https://docs.godotengine.org/en/latest/classes/class_gradienttexture1d.html)).
- Uniforms to expose: `heat`, `low`, `high`, `gamma`, `warm_bias`, `attack`, `release`, `pal_a`, `pal_b`, `pal_mix`, `iso_pos`, `iso_width`, `iso_amount`, `noise_amount`. Drive them from OSC or MIDI input via script (Godot has `InputEventMIDI`).

## Audio reactivity

| band | drives | shaping |
|------|--------|---------|
| Kick (40–120 Hz, onset) | `heat` += 0.15 (0.25 on the drop) | attack 10 ms, release 250 ms; threshold so only kicks above −12 dB of the recent peak fire |
| Bass RMS (40–200 Hz) | narrows `window` by up to 0.25 | attack 80 ms, release 400 ms; slow, so the image "breathes" rather than flickers |
| Snare / mids (1–4 kHz onset) | optional palette nudge: `palMix` +0.3 towards palB, decays in 1 beat | attack 5 ms, release 300 ms |
| Hi-hats (6–12 kHz onset) | `isoAmt` flash 0 → 1 | attack 0 ms, release 60 ms; only when isotherm mode is armed (a pad toggle) |
| Overall loudness (slow) | `lag` release lower in quiet passages (longer trails) | 2 s averaging |

Clamp the summed `heat` to +0.6 so the frame never goes full white for more than a beat. Never map broadband volume straight to `heat`; it turns the whole set into a white pump.

## Performance tips

- **Cheap:** whole chain under 1 ms on a mid-range GPU, even at 7680 × 2160, because P0/P1 run at about 240 lines. The sources cost more than the effect.
- **Sensor resolution on odd aspects:** compute sensor width from the output aspect (for example a 10:1 strip at 240 lines = 2400 × 240), or the blobs stretch. On very tall or wide walls, set sensor lines on the short axis.
- **Use R16F** for T and the lag buffer. With R8 the window stretch and slow cooling (release 0.02) show stepped banding and the trails never fully fade (they stall at 1/255).
- **Apply the palette last and at the wall's native pixel map.** Scaling after the palette is fine for smooth ramps but blurs the isotherm band; NDI and codecs smear the band's chroma (see UE output note).
- **Low-contrast footage gives mush** (the Digitec experience with flat scenes). Keep a set of contrast-safe sources, use auto-range, or add the heat-blob layer.
- **Brightness and power:** Iron and White Hot can push large near-white areas; on LED walls watch the hot-area share and keep the default `heat` at or below 0.
- **Rainbow fatigue:** full-saturation Rainbow for long stretches looks busy on a big screen; limit it to peaks.
- **Pixel grid on coarse walls:** nearest-neighbour upscale works on 6–10 mm pitch walls and reads as intent; on fine-pitch walls, use bilinear plus blur, or the grid aliases against the camera filming the show.

## Further references

- [FLIR: picking a thermal colour palette](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/) — what each standard palette (Ironbow, Rainbow, Arctic, Lava, White/Black Hot, Isotherms) is for; the basis of the palette bank.
- [Resolume: LUT](https://resolume.com/support/de/lut) — the LUT effect in Arena and the Wire LUT nodes used in Path A.
- [ISF multipass and persistent buffers](https://docs.isf.video/ref_multipass.html) — how to declare the sensor-resolution passes and the heat-lag ping-pong buffer.
- [Matplotlib: choosing colormaps](https://matplotlib.org/stable/users/explain/colors/colormaps) — why perceptually uniform maps (inferno, magma) read smoothly and why rainbow maps create false edges; useful when designing house palettes.
