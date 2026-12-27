# Sabattier Solarisation — design

## Look

Live footage of a face, dancer or object looks like a darkroom print that someone flashed with the light halfway through development. Shadows and midtones stay photographic. Above a moving fold point the highlights run back down to grey and black, so cheeks, shoulders and hands look like brushed silver, with tonal ramps that reverse in the middle of a surface. Thin bright lines, like a Mackie line, trace the strong tone edges, as on Man Ray's *Sleeping Woman* (1929) or his solarised profile of Meret Oppenheim (1933). The default look is cool silver monochrome. The colour route follows Avedon's 1967 Beatles posters: the folded tones go through a Day-Glo gradient map, magenta, yellow, cyan and orange, over deep black. The mood is surreal, slightly uncanny and elegant. It is not a strobe: the image breathes between positive and negative with the music and flips fully only on accents.

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|--------------------|-----------|---------|-------|
| 1 | Background | solid #050506 | Normal | 100% | near-black floor, so LED panels never show a hard 0 next to lit areas |
| 2 | Source | camera, NDI feed, performer clip or portrait loop | Normal | 100% | needs bold, contrasty input; flat footage gives mud |
| 3 | Prep | Levels (black in 0.04, white in 0.96, gamma 1.0–1.2), 1 px Gaussian blur on a copy for edge detection only | on source | 100% | stretches the tonal range so the fold has something to fold |
| 4 | Fold (core) | folded tone curve on luma or per channel (pass A) | replaces source | Dry/Wet 0–100% | the Sabattier reversal |
| 5 | Contour | Mackie / equidensity line, Sobel on prepped luma gated by distance to fold (pass B) | Add | 0–100% | thin bright outlines; can be routed alone to feedback |
| 6 | Colour map | gradient ramp on the folded value (silver, selenium or Day-Glo) | Normal over 4 | 0–100% ("tint") | 0% = silver print, 100% = Avedon poster |
| 7 | Mask (optional) | performer matte, depth, or Resolume Background Removal | Alpha / luma matte on 4–6 | 100% | depth-selective flash: one zone stays photographic |
| 8 | Post | Bloom on contour only, grain, vignette | Add / Overlay | see below | keep subtle |

## Techniques

**1. Folded tone curve (the reversal)**
1. Compute luma `L = dot(rgb, (0.2126, 0.7152, 0.0722))` after Levels.
2. Single fold at point `f` (0.2–0.95): below `f` output = `L`; above `f` output runs back down linearly, `out = f * (1 - L) / (1 - f)`, so pure white maps to black and `f` stays the peak.
3. Soften the knee with `softness s` (0–0.15): blend between straight and folded curves using `smoothstep(f - s, f + s, L)`. Hard knee = graphic, soft knee = chemical.
4. Multi-fold: replace the curve with a triangle wave, `out = tri(L * folds + phase)`, `folds` 1–4. More folds give more metallic banding (Agfacontour-like).
5. Why: this is the digital equivalent of the second exposure. Moving `f` decides which tones read as positive and which as negative, as described in research.md.

**2. Mode: luma, RGB, or band-split**
1. Luma mode: fold `L`, then rebuild colour as `rgb_out = rgb * (out / max(L, 0.001))`, clamped. This keeps hue and gives the silver-print look on grey input.
2. RGB mode: fold each channel separately with the same `f`. Colour shifts and complementary fringes appear, closer to Sabattier on colour paper (see the 35mmc reference in research.md).
3. Band-split: separate `fR`, `fG`, `fB` driven by low, mid and high audio bands (Variation 5). Use it sparingly; it reads as psychedelic.

**3. Mackie contour line**
1. Sobel on the blurred prepped luma gives `edge = length(gx, gy)`, normalised by `edgeGain` (1–8).
2. Gate by proximity to the fold: `near = 1 - smoothstep(0, width, |L - f|)`, `width` 0.01–0.12.
3. `line = edge * near` for the Mackie line along tone boundaries that cross the fold, or `line = near` alone (no Sobel) for equidensity contours that also cross smooth gradients.
4. Thicken the line with a 3x3 max (dilate) and add a 2–4 px blur halo at 30% to mimic developer diffusion across the boundary (see [Mackie line](https://en.wikipedia.org/wiki/Mackie_line)).
5. Why: the drawn outlines around faces and hands are half the recognisability of the look.

**4. Uneven tray (spatial fold)**
1. `f(x, y) = f + trayAmt * (fbm(uv * 1.5 + t * 0.03) - 0.5)`, `trayAmt` 0–0.3, 2–3 octaves of value noise.
2. Correct UV for aspect (`uv.x *= width / height`) so the noise blobs stay round on wide LED walls.
3. Result: the reversal crawls across the frame like uneven light in a print tray.

**5. Chemical clock (kick flash)**
1. On each kick an envelope `e` jumps to 1 and decays over one beat (exponential, release about 60% of a beat).
2. `f_live = f - e * flashDepth` (flashDepth 0–0.4): the flash pulls the fold down so more of the image reverses, then it "develops" back.
3. Optional latch: on the kick, copy the current source frame into a hold buffer and crossfade `mix(live, held, e * 0.5)` before the fold. The reversed ghost of the flash moment fades out over the beat.
4. Never let `e` drive a full-frame 0 to 1 inversion on every kick (see Performance tips, photosensitivity).

## Shaders

Render order per frame: Prep → (Hold buffer copy on kick) → Pass A Fold → Pass B Contour → Pass C Colour/Composite → Post. No ping-pong is needed except the optional hold buffer (one extra texture, written only on kicks).

**Pass A, Fold** (full output resolution)
- Inputs: `srcTex`, optional `holdTex`, `maskTex`; uniforms `fold`, `softness`, `folds`, `phase`, `mode` (0 luma, 1 RGB, 2 band-split), `fR/fG/fB`, `trayAmt`, `time`, `flashEnv`, `levelsBlack`, `levelsWhite`.
- Per pixel: sample source, mix with hold by `flashEnv * 0.5` if latch is on → apply levels `(c - black) / (white - black)` → compute `f_local` (base fold − flash + tray noise) → compute the folded value with the soft knee → rebuild colour according to `mode` → mix with dry source by `dryWet` and by `maskTex` (mask 1 = solarised).
- Output: RGBA8 or RGBA16F folded image; also write `L` and `f_local` into a second target or alpha so Pass B does not recompute them.

**Pass B, Contour** (half resolution is fine on 4K walls, upsampled bilinear)
- Inputs: prepped luma (from Pass A), `f_local`; uniforms `edgeGain`, `width`, `lineMode` (Mackie / equidensity), `lineBoost` (snare).
- Per pixel: 3x3 Sobel on luma → gate with `near` → dilate 3x3 max → output single-channel line strength, clamp 0–1.
- Output: R8 line texture.

**Pass C, Colour map and composite** (full resolution)
- Inputs: Pass A image, Pass B lines, `rampTex` (256x1 gradient) or 5 palette uniforms; uniforms `tint`, `lineColor`, `lineOpacity`, `rampShift`.
- Per pixel: folded luma → ramp lookup at `fract(value + rampShift)` → `mix(passA, ramp, tint)` → add `line * lineColor * lineOpacity` → clamp.
- Output: final RGB to Post.

**Post**: Bloom only on the line texture (threshold 0.6, intensity 0.8–1.5, radius 4–8 px at 1080p) added on top; grain 3–6% luma, monochrome; optional vignette 15%.

## Color scheme

| role | Silver print (default) | Selenium / Teske brown | Avedon Day-Glo |
|------|----------------------|----------------------|----------------|
| shadow | #050506 | #1E120C | #07040A |
| low mid | #3A3C40 | #5A3A28 | #FF2E88 (magenta) |
| high mid | #8C9096 | #B08A68 | #FF6A00 (orange) |
| highlight / fold peak | #E6E4DE | #F1E4CF | #FFE600 (yellow) |
| contour line | #FFFFFF | #FFF3E0 | #00E5FF (cyan) |

- Mapping: a gradient ramp indexed by the folded value, not by original luma. The reversed highlights then land on the same colours as the shadows, which is what makes Avedon-style posters read as "wrong" in a good way.
- Contour-only duotone (Variation 3): image at tint 0, contrast reduced to 40% (output range #0A0A12 to #3A3A48), lines in #FF3B1F.
- Over time: `rampShift` drifts 0.01–0.03 per bar in Day-Glo mode; palette swaps silver to Day-Glo on phrase boundaries (16 or 32 bars), crossfading `tint` over 1 bar.
- LED walls: floor black at #050506 and cap peak white at about 90% (#E6E6E6) for the silver mode; Day-Glo yellow and cyan are very bright on LED, so scale the ramp to 85% value. Use gamma 1.1–1.2 in Prep, because LED processors often crush the low mids where the metallic ramps live.

## Blending and compositing

- Fold replaces the source (it is a colour transform), with Dry/Wet as the main safety. 60–85% wet keeps a photographic trace, which reads more like Man Ray than 100%.
- Contour in **Add**, so lines only brighten and never darken. Switch to **Screen** if lines clip on bright skin.
- Colour map in **Normal** by `tint`. For a printed-poster feel use **Multiply** of the ramp over the silver result at 70%.
- Masks: performer matte (Resolume Background Removal, a keyed camera, or UE `SceneDepth`) as the Pass A mix factor. Invert the mask to keep the performer photographic and solarise the room.
- Feedback (optional): only the line texture goes into a feedback layer (zoom 1.01, rotate 0.2 degrees per frame, feedback 0.85, in Add). Never feed back the folded image, because it turns into grey mush in seconds.
- Post chain in order: line bloom → grain → vignette → final Levels clamp for LED. No chromatic aberration in silver mode; 1–2 px is allowed in Day-Glo mode.

## Motion and timing

- Fold point: slow bass drift ±0.05 around the fader value, smoothed over 0.5–1 s. A manual sweep of 0.95 → 0.35 over 4–8 bars is the build-up gesture.
- Kick: flash envelope, attack 0 ms, release about 60% of a beat (≈ 280 ms at 128 BPM), depth 0.15–0.25 in verses.
- Snare: line opacity +40% and width +0.02, release 150 ms.
- Hi-hats: grain +3%, release 80 ms.
- Every 4 or 8 bars: `folds` steps 1 → 2 → 3 → 1 (hard cut on the downbeat; the change reads like a new print).
- Break: tint to 0, fold up to 0.9 (almost positive), contour-only duotone, tray noise 0.2 crawling slowly. Quiet, photographic, lines breathing.
- Drop: on the downbeat jump fold to 0.35, folds to 2, tint to 100% Day-Glo, flash depth 0.35 for 8 bars, then settle back to 0.2.
- Easing: faders on exponential smoothing (time constant 80–150 ms) so MIDI steps do not show as jumps, except the deliberate hard cuts on bar lines.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|----------------------|----------------------------|
| fold | 0.2–1.0 | 0.6 | 1.0 = plain positive, 0.5 = classic Sabattier, 0.2 = near negative | KeyStep 37 mod strip or main fader; bass drift added |
| flash | 0–0.4 | 0.2 | how far each kick pulls the fold down | BeatStep Pro kick track gate → envelope; knob for depth |
| folds | 1–4 (stepped) | 1 | number of reversals, from one fold to metallic banding | BeatStep Pro sequencer step every 4/8 bars, or pads 1–4 |
| contour | 0–1 | 0.5 | Mackie line opacity and width | knob; snare adds a boost |
| tint | 0–1 | 0 | silver print → Day-Glo poster | knob, crossfade on phrase boundaries |
| tray | 0–0.3 | 0.05 | uneven, crawling fold across the frame | knob; LFO 1/16 note rate for the noise speed if wanted |

## Build recipes

### Resolume Arena
- Layer 1: Solid Color #050506.
- Layer 2: source clip (camera, NDI source, or a Spout input from UE or TouchDesigner).
- On layer 2, in order: **Levels** or Brightness/Contrast (contrast +15 to +30) → a custom **ISF effect "Sabattier Fold"** holding Pass A, B and C (ISF supports multiple passes and persistent buffers, see the ISF docs below), with the parameters above published as ISF inputs → **Bloom** (threshold high, about 0.8, so only the lines bloom).
- Without a custom shader, a rough built-in version: duplicate the source to layer 3, put **Invert RGB** on it and a **Threshold** or luma key so only the highlights stay, then blend layer 3 over layer 2. This gives a hard-knee single fold only. Add **Edge Detection** on a further copy in Add for the lines. Exact built-in effect names vary between Resolume versions; check your effect browser.
- Depth-selective flash: put Resolume's Background Removal effect (added in 7.28) on a copy of the source and use that layer as a mask for the solarised layer.
- Mapping: in the ISF effect, right-click a parameter → MIDI learn for fold, flash, contour, tint; set flash to be driven by the BeatStep Pro kick note (note on → parameter to max, use the parameter's envelope/decay setting or BPM-sync the release); use Resolume's BPM-synced parameter animation for `folds` stepping every 4 bars.
- REST/OSC: expose `fold` and `tint` via the [Resolume REST API](https://resolume.com/docs/restapi/) or OSC for automation from a sequencer script.

### Resolume Wire
- Patch input: Texture In (the layer's video). Outputs: Texture Out.
- Chain: Texture In → Levels/colour adjust node → **Shader node (GLSL)** "Fold" (Pass A, outputs folded RGB and a luma/fold texture) → Shader node "Contour" (Pass B, rendered at half size via a resize node) → Shader node "Composite" (Pass C, takes Fold, Contour and a 256x1 gradient texture made with a gradient/ramp node or an image file) → Texture Out.
- Control: BPM/beat clock node → envelope (attack 0, decay in beats, 0.6) → multiply by `flash` → subtract from `fold` → feed Fold's uniform. Counter on bars modulo 4 → select 1–4 → `folds`.
- Optional: a noise node into the tray uniform, or compute fbm inside the Fold shader (cheaper).
- Exposed patch parameters (publish to Arena): fold, flash, folds, contour, tint, tray, dry/wet.

### Unreal Engine 5.7
- Approach: **post-process material** on a Post Process Volume (Infinite Extent / Unbound), Material Domain *Post Process*, Blendable Location *After Tonemapping*, so the fold acts on display-referred values.
- Material graph: `SceneTexture:PostProcessInput0` → Desaturation or a dot product with (0.2126, 0.7152, 0.0722) for L → fold logic with `If`/`SmoothStep`, `Abs`, `Frac` nodes for the triangle wave → for the contour, sample `PostProcessInput0` at 8 neighbour offsets using `ScreenPosition` + `SceneTexelSize` × offset, build Sobel gx/gy → multiply by the fold proximity → `Lerp` against the dry input by DryWet → Emissive Color.
- Ramp: a 256x1 texture (sRGB off for exact hex values) sampled with the folded value as U, or a `Lerp` chain of 4 Vector Parameters.
- Depth-selective flash: `SceneTexture:SceneDepth` → `SmoothStep(nearCm, farCm)` as the Lerp mask (for example near 300, far 600 cm), or Custom Depth/Stencil on the performer mesh for a clean matte.
- Kick flash and bass drift: a **Material Parameter Collection** `MPC_Sabattier` with Fold, Flash, Folds, Contour, Tint, Tray, DryWet. Drive Flash from a Blueprint timeline or the Audio Synesthesia/envelope follower, or directly from MIDI.
- Remote Control: expose the MPC scalar parameters in a Remote Control Preset; bind Fold and Tint to KeyStep 37 CCs via the MIDI protocol, and Flash to the BeatStep Pro kick note (or OSC from Resolume). Set Remote Control interpolation off for Flash so the hit stays sharp.
- Footage in: a Media Texture (NDI or capture card) on a screen plane in front of a Cine Camera, or a Spout receiver plugin; the post material then treats it like any scene. Output: Spout sender or NDI back to Resolume for the final mix.

### Godot
- Scene: `Control` root → `TextureRect` (or `VideoStreamPlayer` / camera texture) with the source → `ColorRect` full screen on top carrying a **CanvasItem shader** that reads the screen with `uniform sampler2D screen_texture : hint_screen_texture, filter_linear`.
- For the half-res contour and the hold buffer: one `SubViewport` (half size, Update Mode *Always*) running the contour shader, and one `SubViewport` with *Update Mode Once*, re-triggered from GDScript on each kick, as the hold frame.
- Uniforms: `fold`, `softness`, `folds` (int), `phase`, `mode` (int), `tray`, `flash_env`, `edge_gain`, `line_width`, `line_color` (`source_color`), `tint`, `ramp` (sampler2D, `source_color`), `dry_wet`.
- Audio: `AudioEffectSpectrumAnalyzer` on the music bus; read low/mid/high magnitudes in `_process`, smooth, and set the uniforms. MIDI via `InputEventMIDI` for faders.

## Audio reactivity

| band | Hz | drives | attack / release | threshold |
|------|----|--------|------------------|-----------|
| sub/kick | 40–120 | flash envelope (onset trigger) | 0 ms / 0.6 beat | onset when the band rises more than 6 dB over its 300 ms average; 120 ms refractory |
| bass body | 60–250 | fold drift ±0.05 | 400 ms / 900 ms | none (continuous, normalised) |
| snare / mids | 1–4 kHz | contour opacity +40%, width +0.02 | 5 ms / 150 ms | onset +5 dB |
| hats / highs | 6–12 kHz | grain +3%, `rampShift` nudge +0.005 | 2 ms / 80 ms | gate at 30% normalised level |
| band-split mode | low / mid / high | fR / fG / fB around fold ±0.15 | 50 ms / 300 ms | continuous |

Use a clean kick trigger from the BeatStep Pro (MIDI note) when available instead of audio onset; it never misfires on bass-heavy tracks.

## Performance tips

- Cost: Pass A is one texture read plus a few ALU ops; Pass B is 9 reads (Sobel) plus 9 (dilate). It is the most expensive and fine at half resolution. Total stays well under 1 ms at 1080p on any current GPU; at 4K and above run Pass B at half resolution.
- Prep blur before Sobel matters more than resolution: noisy camera input or LED-wall moiré from a filmed screen turns into contour speckle. Use 1–2 px Gaussian, or a cheap temporal denoise (mix 0.3 with the previous frame) on the luma copy only.
- Odd aspect ratios (ultra-wide strips, columns): aspect-correct the tray noise UVs, and keep Sobel offsets in pixels (texel size), not UV, so line width stays the same horizontally and vertically.
- Pixel-pitch: on coarse LED walls (P4 and above) lines thinner than 2 source pixels vanish or alias; raise `width` and dilate once more.
- Photosensitivity: full-frame positive/negative flips faster than 3 per second are a seizure risk. Keep the flash depth below 0.4 and wet below 100% during kick flashes, and never map the fold to a 1/16 LFO.
- 8-bit banding: the multi-fold curve multiplies gradients; with folds 3–4 use an RGBA16F target for Pass A or add 1/255 blue-noise dither before output.
- Boring-check (from research.md): do not leave a static fold for minutes; keep the bass drift or tray crawl on, and use faces and bodies rather than abstract graphics as input.

## Further references

- [Wikipedia: Sabattier effect](https://en.wikipedia.org/wiki/Sabattier_effect): history, chemistry and the Agfacontour equidensity link that inspires the multi-fold mode.
- [Wikipedia: Mackie line](https://en.wikipedia.org/wiki/Mackie_line): the development border effect behind the contour pass.
- [TouchDesigner Palette: solarize](https://docs.derivative.ca/Palette:solarize): ready component with light and dark thresholds, a softness for each, and dry/wet. A good parameter model for the fold and softness controls.
- [ISF documentation](https://docs.isf.video/): format for the multi-pass custom effect in Resolume.
- [Godot: CanvasItem shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/canvas_item_shader.html): shader type used in the Godot recipe.
