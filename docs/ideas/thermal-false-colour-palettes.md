---
tags:
  - look
  - false-colour
  - color-grading
  - gradient-map
  - thermal
---

# Thermal False-Colour Palettes

> Reduce any footage to one "temperature" value per pixel, paint it with a heat-camera palette, and let the whole frame flare from cold blue to white-hot on the drop.

## The idea

A thermal camera stores one temperature reading per pixel. A palette, which is a lookup table, decides the colour of each reading. Change the palette and the look changes, but the data does not ([FLIR](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)). In VJ terms it is a luminance-to-gradient map: take brightness, apply a 1D colour ramp, and treat the result as heat.

Film and music video borrowed the look early. The heat-vision POV in *Predator* (1987) came from a real thermal camera with a smeared, abstract image ([Befores & Afters](https://beforesandafters.com/2022/08/04/predator-vfx-supe-joel-hynek-recalls-the-days-of-optical-compositing-thermal-cameras-and-that-red-suit/)). "CREEPIN'" by The Weeknd went for a surveillance mood ([FLIR](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/)). On a club screen the effect works because bodies, faces, lamps and smoke already become glowing blobs against a dark surround, and the colour state can change on a beat.

**Suits this footage:** material with clear figure and ground: dancers, hands, faces lit from the side, smoke, light shapes, a live camera. Flat, evenly lit footage gives mush; see the tips below.

## Origins and references

- **Thermal imaging palettes.** Standard palettes are Ironbow, Rainbow, Rainbow HC, Arctic, Lava, White Hot, Black Hot and Isotherms ([FLIR](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)).
- ***Predator* (1987)**, VFX supervisor Joel Hynek. A roughly 250-line thermal image with sensor lag, combined with a film-camera background through a beam-splitter rig. It was filmed off a monitor because the output could not be recorded to videotape ([Befores & Afters](https://beforesandafters.com/2022/08/04/predator-vfx-supe-joel-hynek-recalls-the-days-of-optical-compositing-thermal-cameras-and-that-red-suit/)).
- **"Your Love (Déjà Vu)"**, Glass Animals, director Jamie Whitby, 2020. Each shot was filmed twice, once normally and once thermal, with motion control ([Promonews](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011)).
- **"CREEPIN'"**, The Weeknd with 21 Savage, Diddy and Metro Boomin, director Christian Breslauer. Shot on a FLIR A8303 plus a thermal drone, exported in several palettes ([FLIR](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/)).
- **"Hidden Wavelength: Contemporary Scenes in Infrared"**, Márton Mogyorósi, Dutch Design Week, October 2024. Thermal images of Brazilian nightlife, plus a steel board that makes the picture from heat ([FLIR](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/)).
- **David Lee, Digitec.** A casual "thermal art" experiment with a 320 x 240 camera, a useful look study in low contrast and noise ([Digitec](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853)).

## Visual language

Soft, low-resolution glowing blobs. Bodies are bright against a cold dark surround, edges bleed, and detail is lost in hot regions. Moving figures leave a warm trail that cools slowly.

Each palette has its own mood. Ironbow is menacing and surveillance-like. Rainbow is psychedelic and scientific. White Hot is cold and clinical. Arctic uses gold for warm and blue for cold. Isotherms lay bright bands over a gray image to flag a chosen range ([FLIR](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)).

Hot objects can look flat: a fully hot espresso pot showed little variation ([Digitec](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853)). That is why the design adds a range window and optional heat sources.

## See it

- [FLIR: picking a thermal colour palette](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/) — describes each palette; compare ironbow, rainbow, arctic, lava, white hot.
- [FLIR: "CREEPIN'" in thermal](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/) — music video made in thermal, surveillance mood, several palettes.
- [FLIR: Painting with heat, Márton Mogyorósi](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/) — thermal canvas and heated steel board, nightlife scenes.
- [Digitec: useless thermal images as art](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853) — raw consumer thermal stills with a palette filter.
- [Promonews: Glass Animals "Your Love (Déjà Vu)"](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011) — a video that doubles normal and thermal footage.
- [NASA/JPL Spitzer: hands in a bag, visible vs infrared](https://www.spitzer.caltech.edu/image/sig08-004-hands-in-a-bag-color-visible-vs-infrared-light) — side-by-side where a plastic bag vanishes in the thermal view.

## Code design

The picture is composed first, then reduced to one scalar "temperature" T: Rec.709 luma plus a warm bias, so skin and tungsten lamps glow before blue LED wash. T is rendered small (default 240 lines), blurred, and passed through an asymmetric lag buffer that heats fast and cools slow. A range window (low, high, heat offset, gamma) feeds a palette atlas of 8 rows, 256 x 8 px, with crossfade between two rows and an optional isotherm band. A last stage adds fixed-pattern noise, grain and a slight vignette. Everything after the first pass works on T only, so palettes swap without touching the data.

Palette bank (design ramps in the style of FLIR, not FLIR's exact tables): Iron (default), Arctic (the cold state before a drop), Lava, Rainbow HC (peaks only), White Hot, Black Hot (one beat only), a custom House ramp in the club's accent colour, and an Isotherm gray. Iron, Lava and White Hot start at true black so the cold surround is off on an LED wall.

=== "Resolume Wire"

    - **Path A, no shader code.** Arena's LUT effect loads 3D `.cube` files, one per palette, and runs on a clip, layer, group or composition ([Resolume: LUT](https://resolume.com/support/de/lut)). It must be a 3D LUT: a 1D LUT treats channels independently and cannot turn gray into orange. Chain on the master group: Blur, then Feedback or Trails at low feedback for lag (a symmetric approximation), Brightness (this is `heat`), Contrast (this is `window`), then the LUT at 100 %. Stack bypassed LUTs for Arctic, White Hot and Rainbow and map the bypasses to BeatStep Pro pads. Any tool that writes the `.cube` text format works ([colour-science](https://colour.readthedocs.io/en/develop/_modules/colour/io/luts/iridas_cube.html)).
    - **Path B, custom ISF effect.** A multi-pass ISF effect (temperature, heat lag with a `PERSISTENT` buffer, window plus palette plus isotherm plus sensor finish) as the last effect. Inputs: `heat`, `low`, `high`, `gamma`, `warmBias`, `attack`, `release`, `iso`, `isoW`, `isoAmt`, `noise`, `palMix`, `palA`, `palB`, `pixelGrid`, and the palette atlas as an imported image ([ISF multipass](https://docs.isf.video/ref_multipass.html), [ISF JSON](https://docs.isf.video/ref_json.html), [Resolume: ISF](https://resolume.com/support/en/isf)). Isotherm with a live band position needs this path.
    - **In Wire.** Effect input, ISF node, effect output. No-shader variant: effect input, LUT node, with a LUT 3D resource holding the palette bank and an index input. Add a beat counter modulo 4 for bar-stepped palettes, and an envelope (attack 10 ms, release 250 ms) on the kick that adds to `heat`. Expose `heat`, `window`, `palette`, `palMix`, `lag`, `isoPos`, `isoAmt`, `sensor` as Arena parameters.

=== "Unreal Engine 5.7"

    - **Post Process Material**, Blendable Location After Tonemapping so the palette colours are not regraded ([Epic: post process materials](https://dev.epicgames.com/documentation/unreal-engine/post-process-materials-in-unreal-engine)). Steps: `PostProcessInput0` dotted with (0.2126, 0.7152, 0.0722) for luma, add the warm term, apply the window `(T - low) / (high - low) + heat`, Saturate, Power for gamma, then two samples of the 256 x 8 atlas (bilinear, clamp) lerped by `palMix`. Isotherm mask from `abs(t - iso)` with SmoothStep.
    - **Real heat from tags.** Enable Custom Depth-Stencil Pass with Stencil, turn on Render CustomDepth on performers and hot actors, and use the stencil value as temperature. Characters then glow regardless of lighting.
    - **Heat lag.** A Blueprint draws a small material into a Render Target each tick, mixing current T with the previous target by the attack and release rule, ping-ponging two 427 x 240 R16F targets.
    - **Sensor look.** Lower Screen Percentage or quantise UVs to `sensorRes`; grain from a panned noise texture.
    - **Remote Control.** Put the scalars in a Material Parameter Collection and expose them in a Remote Control Preset, driven by OSC and MIDI ([Epic: Remote Control protocols](https://dev.epicgames.com/documentation/en-us/unreal-engine/remote-control-protocols-in-unreal-engine)). BeatStep Pro pads set `PalB`, encoders the rest.
    - **Output.** Send the finished thermal image to Resolume over Spout via a third-party plugin such as Off World Live. Over NDI, send the gray scalar T and apply the palette in Resolume, since chroma subsampling smears a thin coloured isotherm band. Optional Niagara sprites add steam and breath as hot plumes before the post process.

=== "GODOT"

    - **Pass 1.** Footage in a `VideoStreamPlayer` or camera feed inside a `SubViewport` at sensor resolution (for example 427 x 240), with a `CanvasItem` shader for luma, warm bias and blur.
    - **Pass 2, heat lag.** A second `SubViewport` with Clear Mode Never and a `ColorRect` shader that reads the first viewport and its own previous frame, applying attack and release ([Godot: SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html)).
    - **Pass 3.** A full-screen `TextureRect` showing the lag viewport, with nearest or linear filtering for the pixel-grid toggle, and a shader for window, palette, isotherm and sensor finish.
    - **Palette.** An atlas PNG as `sampler2D`, or one `GradientTexture1D` per palette, editable in the inspector, which is the fastest way to design house palettes ([Godot: GradientTexture1D](https://docs.godotengine.org/en/latest/classes/class_gradienttexture1d.html)). Drive the uniforms (`heat`, `low`, `high`, `gamma`, `attack`, `release`, `pal_a`, `pal_b`, `pal_mix`, `iso_pos`, `iso_amount`, `noise_amount`) from OSC or `InputEventMIDI`.

## On stage

**Chain position.** Put it last: the final effect on the master group or composition. Compose sources before it (Normal for footage, Add for heat blobs), because heat must add up in temperature space. Colours added after the palette break the one-channel logic. Keep the palette layer at 100 %; below that the original colours leak. For a "thermal scope" reveal, use a moving mask on a duplicate group instead of opacity, as in the Glass Animals split between normal and thermal ([Promonews](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011)). An optional HUD (crosshair, min/max readout, palette name in thin monospace, white at 80 %) sits above everything.

**Audio reactivity.**

| band | drives | shaping |
|------|--------|---------|
| Kick | `heat` +0.15 (0.25 on the drop) | attack 10 ms, release 250 ms; only kicks within 12 dB of the recent peak |
| Bass RMS | narrows `window` by up to 0.25 | attack 80 ms, release 400 ms, so the image breathes |
| Snare / mids | `palMix` +0.3 towards palette B | attack 5 ms, release 300 ms |
| Hi-hats | `isoAmt` flash 0 to 1 | release 60 ms, only when isotherm mode is armed |
| Loudness (slow) | longer trails in quiet passages | 2 s average |

Clamp summed `heat` to +0.6. Never map broadband volume straight to `heat`; it turns the set into a white pump.

**MIDI mapping.**

| control | target |
|---------|--------|
| KeyStep 37 mod strip | `heat` |
| BeatStep Pro encoder 1 | `window` |
| BeatStep Pro pads 1-8 | select palette B |
| Encoder 2, or a one-bar BPM ramp | `palMix` |
| Encoder 3 | `lag` (break macro to 0.9) |
| Encoder 4 | isotherm position |
| Pad 16 (momentary) | isotherm amount |
| Encoder 5 | `sensor` lines and noise; leave fixed most of the set |

**Timing arc.** Arctic in the intro, Iron in the groove, a White Hot flare on the drop, Iron again, then White Hot with an isotherm band in the break. Rainbow only for 2-4 bars at the peak.

- **Build-up:** over the last 8 bars ramp `heat` from -0.3 to +0.2 and narrow the window (`high` 0.85 to 0.6), palette at Arctic.
- **Drop:** on beat 1 cut to White Hot or Iron, `heat` +0.5 for one beat, release over a bar to +0.05.
- **Break:** lag release down to 0.02 for long ghosts, band on, hi-hats flash the isotherm.
- Palette crossfades take 0.25-2 bars. Nothing should move faster than a beat except the hi-hat flashes.

**Performance tips.**

- The chain costs under 1 ms on a mid-range GPU, because the heavy passes run at about 240 lines.
- Use R16F for T and the lag buffer. With R8 the slow cooling stalls at 1/255 and the trails never fade.
- Compute sensor width from the output aspect, or blobs stretch on strip walls.
- Low-contrast footage gives mush. Keep contrast-safe sources, use auto-range, or add the heat-blob layer.
- On LED walls, watch the hot share: if more than about 30 % of the frame sits above t = 0.9 for longer than 2 bars, lower `heat`. Keep `gamma` at 0.8 or higher so blacks stay black.
- Nearest-neighbour upscaling reads as intent on 6-10 mm pitch walls. On fine pitch, use bilinear plus blur to avoid aliasing against cameras.
- No chromatic aberration and no sharpening: real thermal has neither, and softness is the look.
- Rainbow at full saturation for long stretches looks busy on a big screen.

## Variations

1. **Cold-to-white-hot drop.** A macro fader slides the offset and palette crossfade from Arctic blue to White Hot on the drop.
2. **Heat lag.** A slow, asymmetric decay so moving bodies leave warm trails that cool.
3. **Isotherm strobe.** On hi-hats, a band of chosen luminance flashes a hard colour over a gray image.
4. **Touch-heat canvas.** After Mogyorósi's heated board, which looks like black slate until a thermal camera reveals it ([FLIR](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/)): show near-black (#050505) and reveal the image through a moving thermal lens mask.
5. **Custom palettes.** Ramps in the club's own colours, kept in the Iron structure (dark, hue, light) so figures still read. Matplotlib's `inferno` and `magma` are smooth, perceptually uniform relatives to study ([Matplotlib](https://matplotlib.org/stable/users/explain/colors/colormaps)).

## Did you know?

- A palette only recolours stored temperature data; the data underneath does not change ([FLIR](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)).
- The *Predator* heat-vision output could not be recorded to videotape, so the crew filmed a monitor in a blacked-out van ([Befores & Afters](https://beforesandafters.com/2022/08/04/predator-vfx-supe-joel-hynek-recalls-the-days-of-optical-compositing-thermal-cameras-and-that-red-suit/)).
- In *Predator* tests, around 94°F (about 34°C) a person blended into the background on the thermal display, and ice water was used to cool the jungle (same source).
- Mogyorósi's heat board shows its image only to a thermal camera ([FLIR](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/)).

## Sources

- [FLIR: picking a thermal colour palette](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)
- [FLIR: Painting with heat](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/)
- [FLIR: Creepin' in thermal](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/)
- [Digitec: useless thermal images as art](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853)
- [Befores & Afters: Predator VFX, Joel Hynek](https://beforesandafters.com/2022/08/04/predator-vfx-supe-joel-hynek-recalls-the-days-of-optical-compositing-thermal-cameras-and-that-red-suit/)
- [Promonews: Glass Animals video](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011)
- [NASA/JPL Spitzer image sig08-004](https://www.spitzer.caltech.edu/image/sig08-004-hands-in-a-bag-color-visible-vs-infrared-light)
- [Resolume: LUT](https://resolume.com/support/de/lut)
- [Resolume: ISF](https://resolume.com/support/en/isf)
- [ISF multipass and persistent buffers](https://docs.isf.video/ref_multipass.html)
- [ISF JSON reference](https://docs.isf.video/ref_json.html)
- [colour-science: .cube module](https://colour.readthedocs.io/en/develop/_modules/colour/io/luts/iridas_cube.html)
- [Matplotlib: choosing colormaps](https://matplotlib.org/stable/users/explain/colors/colormaps)
- [Epic: post process materials](https://dev.epicgames.com/documentation/unreal-engine/post-process-materials-in-unreal-engine)
- [Epic: Remote Control protocols](https://dev.epicgames.com/documentation/en-us/unreal-engine/remote-control-protocols-in-unreal-engine)
- [Godot: SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html)
- [Godot: GradientTexture1D](https://docs.godotengine.org/en/latest/classes/class_gradienttexture1d.html)
