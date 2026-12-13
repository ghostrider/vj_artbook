---
tags:
  - look
  - crt
  - scanlines
  - retro
  - display
---

# CRT Shadow Mask and Phosphor Glow

> Any image, re-lit as if it glowed on a colour tube: scanlines, RGB dots, a warm halo, and a raster that misbehaves on the beat.

## The idea

This look re-draws a live image as a cathode-ray tube would. A beam sweeps line by line and excites phosphors. In a colour tube, three guns fire through a punched metal plate, the shadow mask. Each beam reaches only its own red, green or blue dots, usually arranged in triangular triads ([Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)).

The shadow-mask idea was patented by Werner Flechsig in 1938. RCA built the first working colour tubes in 1950, and every colour TV sold until 1968 used RCA's concept (same page). Today the look lives on in emulation shaders. crt-royale, for example, models shadow mask, aperture grille and slot mask, phosphor bloom, halation, convergence offsets, curvature and interlacing ([libretro docs](https://docs.libretro.com/shader/crt_royale/)).

On a club screen it reads instantly as "screen" and "retro". It is a finishing layer: it suits any footage or generative image, and works best on high-contrast, saturated material. That includes video, text, 3D from Unreal and feedback. Because the tube can misbehave in time with the music, it also gives you a way to play the screen itself.

## Origins and references

- **Nam June Paik**: from 1963 he bent and broke TV sets to change what the beam draws. In 1963 he modified about a dozen sets for his Wuppertal show *Exposition of Music – Electronic Television* ([Tate Papers](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)).
- ***Magnet TV* (1965)**: a 17-inch black-and-white set with an industrial magnet on top. The field warps the broadcast image into abstract forms that change as the magnet moves ([Whitney](https://whitney.org/collection/works/6139)).
- ***Zen for TV* (1963, this version 1976)**: a set that arrived broken and showed the signal as a single line of light. Paik kept the fault as the work ([Smithsonian American Art Museum](https://americanart.si.edu/artwork/zen-tv-76252)).
- ***Kuba TV* (1963) and *Participation TV* (1966)**: in *Kuba TV* a tape recorder's sound expanded or contracted the picture. In *Participation TV* audiences spoke into microphones to alter a colour set's image ([Tate Papers](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)). Another version let visitors see themselves transformed in multiple colours in real time ([EAI](https://www.eai.org/supporting-documents/690)). This is the closest historical match to an audio-reactive CRT.
- **Paik's Wobbulator (Raster Manipulation Unit)**: a CRT TV with extra circuitry so external signals distort the display into abstract, geometric patterns ([Make](https://makezine.com/2010/11/16/nam-june-paiks-wobbulator/)).
- **STRANDKØNZERT (Spiegelbilder Studio, 2018)**: a wall of 29 old CRT TVs driven by 24 Raspberry Pis, showing one continuous image behind a band ([Raspberry Pi blog](https://www.raspberrypi.com/news/crt-video-walls/)).
- **crt-royale by TroggleMonkey**: the most complete shader model of the tube ([libretro docs](https://docs.libretro.com/shader/crt_royale/)).

## Visual language

Horizontal scanlines get fat in bright areas and thin to black gaps in dark ones. A fine grid of red, green and blue dots or stripes shows up only close to the screen. Highlights bleed a warm halo into the dark glass around them. The picture bulges slightly, the corners round off and fall to black, and towards the edges the three colour channels drift apart into thin red and blue fringes.

At rest the tube is calm and warm: almost static, with a faint hum bar drifting down and a brightness flicker of about 1.5 %. Then it misbehaves. A kick sets off a degauss wobble with a colour swirl. A virtual magnet bends the raster. On a drop the picture squeezes into one glowing line and opens again. Once per bar a hum bar rolls through. The mood is nostalgic, physical and slightly unstable.

The image keeps the colours of its source. The tube adds its own palette:

| role | hex |
|------|-----|
| Glass black | `#07090A` |
| Phosphor red | `#FF3B1F` |
| Phosphor green | `#3DFF6E` |
| Phosphor blue | `#2B5CFF` |
| Halation | `#FFB070` |
| Highlight | `#FFF4E0` |
| Mono tubes | green `#33FF66`, amber `#FFB000` |

## See it

- [Whitney: Magnet TV, 1965](https://whitney.org/collection/works/6139) — museum page for Paik's magnet-warped TV.
- [Magnet TV, 1965 (Whitney, video)](https://www.youtube.com/watch?v=44DJOtaU-b8) — video of the work, YouTube channel Art Data.
- [Zen for TV (Smithsonian American Art Museum)](https://americanart.si.edu/artwork/zen-tv-76252) — the single line of light on a broken set.
- [Participation TV (EAI)](https://www.eai.org/supporting-documents/690) — documentation of the colour, real-time transformed image.
- [CRT video walls, Raspberry Pi](https://www.raspberrypi.com/news/crt-video-walls/) — wall of old CRTs behind a band.
- [crt-royale docs](https://docs.libretro.com/shader/crt_royale/) — the shader's feature list and parameters.

## Code design

The look is a short chain of passes. A prep pass linearises the source and sets a virtual line count (for example 480 or 160 lines). A tube pass does everything geometric at output resolution: raster warp, barrel curvature, per-channel convergence offsets, a two-line Gaussian beam whose width grows with brightness, and the phosphor mask. Bloom and halation come from the pre-mask image, blurred at quarter resolution, so the glow is smooth and fills the gaps between triads. A composite pass adds the glow, an optional persistence buffer (`max(current, previous * decay)`), the hum bar and the sRGB encode. Use 16-bit float buffers. A cheap mode folds everything into one pass with a fake bloom. The beam idea follows Timothy Lottes' `hardScan` ([godotshaders port](https://godotshaders.com/shader/crtlottes-for-godot-4-x/)); bloom and halation as separate stages follow crt-royale ([libretro docs](https://docs.libretro.com/shader/crt_royale/)).

Six controls cover the stage: `scan`, `mask`, `glow`, `bulge`, `converge` and a `degauss` trigger. Mask type (grille, slot, delta), the Zen collapse and the magnet position are secondary.

=== "Resolume Wire"
    Build a Wire effect patch (texture in, texture out) and use it in Arena as the last effect on a composition or group. Node names may differ by version; check them in the node browser.

    1. Effect input texture goes into a shader node "Prep", sized `lines*aspect x lines`.
    2. Prep feeds the "Tube" shader node, with `scan`, `mask`, `bulge` and `converge` as uniforms. Its output size equals the effect input size.
    3. The Tube's beam output goes through a Blur node at 1/4 size, then a second, wider Blur for halation.
    4. The masked image and both blurs go into a "Composite" shader. A Feedback node returns its output as `prevFrame`.
    5. A Trigger input runs an exponential envelope (0.6 s) for `degauss`. Another trigger runs an ADSR-style envelope for the collapse (1 beat down, 2 beats up), timed from the BPM node.
    6. A BPM / Transport node drives the V-roll (one phase per bar) and the hum bar.
    7. Expose scan, mask, glow, bulge, converge, degauss, maskType, collapse, magnetX and magnetY.

    In Arena, set the composition to exactly the output resolution and map slices 1:1 in Advanced Output. The built-in effects cannot make the mask and beam profile. Two helpers from the [9 new effects pack](https://www.resolume.com/blog/23113) are useful: *Screen Shake* as a cheap BPM-synced degauss jolt, and *VHSifyer* for a quick scanline comparison (a VHS look, not a phosphor mask).
=== "Unreal Engine 5.7"
    Use a Post Process Material on an unbound Post Process Volume, Blendable Location *After Tonemapping*. For an external Spout or NDI feed, use a Media Texture on a full-screen material with the same nodes.

    - Pass B in nodes: `ScreenPosition` into the curvature maths, `SceneTexture: PostProcessInput0` sampled three times with UV offsets for convergence, `ViewSize` for output pixel coordinates, `Fmod`/`Frac`/`Floor` for the mask index, `Exp` for the beam Gaussian. Put the two-line beam lookup in one `Custom` node if the graph grows.
    - Bloom: switch on UE's own Bloom (Standard, Intensity 0.6 to 1.2, Threshold about 1.0). It runs before the tonemapper, so the glow is not dotted. Add halation from a lower mip or a soft Convolution kernel.
    - Persistence: a Render Target ping-pong in Blueprint, or skip it.
    - Anti-aliasing: TSR and TAA smear the mask. Run at Screen Percentage 100, with FXAA or none for the cleanest mask.
    - Remote Control: keep all scalars in a Material Parameter Collection `MPC_CRT` and expose it in a Remote Control Preset. Bind KeyStep CCs and OSC addresses such as `/crt/scan`. A Blueprint Timeline (0.6 s exponential) fires the degauss from a MIDI note.
    - Optional Niagara: a grid of planes, each with this material and a random `MaskPhase` and `Bulge`, for the wall of tubes.
    - Output: send over Spout to Resolume or NDI to collaborators, or apply the CRT in Resolume only and send UE clean, so the mask stays at Resolume's output resolution.
=== "GODOT"
    Start from a `CanvasLayer` (layer 100) with a full-rect `ColorRect` and a `canvas_item` ShaderMaterial reading `hint_screen_texture`. The CC0 [CRTLottes for Godot 4.x](https://godotshaders.com/shader/crtlottes-for-godot-4-x/) port works this way and already exposes `hardScan`, `hardPix`, `warpX`, `warpY`, `maskDark`, `maskLight`, `shadowMask`, `brightBoost` and `bloomAmount`.

    - Multipass version: the scene renders into `SubViewport` A (size `lines*aspect x lines`, linear filter). `SubViewport` B at output size holds a `TextureRect` with the Tube shader. A bloom `SubViewport` at 1/4 size reads B. The final ColorRect composites.
    - Persistence: a `SubViewport` with `render_target_clear_mode = Never` and update mode Always, drawing `max(current, previous * decay)`, or two viewports in ping-pong.
    - Uniforms: `scan`, `mask`, `mask_type`, `glow`, `bulge`, `converge`, `degauss_env`, `collapse`, `magnet` and `output_size`. Set `output_size` from script on resize, because the port needs `screen_size` and `viewport_size` set by hand.
    - Triggers: a `Tween` for the degauss (1 to 0 over 0.6 s, `TRANS_EXPO`, `EASE_OUT`). MIDI arrives through `InputEventMIDI`.

## On stage

**Place in the chain.** Last. Put it on the composition or a group, after any text, logos or overlays, so everything gets scanlines. The raw mask is a Multiply inside the tube pass, never a separate mask layer at canvas resolution.

**Audio.** Let sound drive deflection (warp, convergence, collapse) more than brightness. That keeps it from becoming a flash-on-kick effect, and it is Paik's model in *Kuba TV* ([Tate Papers](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)).

| band | drives |
|------|--------|
| Bass, 30-120 Hz | `glow` swell, up to +0.4; attack 10 ms, release 250 ms; gate under -30 dB |
| Kick onset | `degauss` trigger; threshold 1.4x running average, 300 ms lockout |
| Low mids, 120-500 Hz | red convergence offset |
| High mids, 500 Hz-4 kHz | green offset (1 px at most), magnet strength |
| Highs, 4-16 kHz | blue offset and scanline flicker of 3 % |
| Overall RMS | hum bar depth 0.05 to 0.2, release 1 s |

**MIDI.** KeyStep 37 knobs 1 to 4: `scan`, `mask`, `glow`, `bulge`. Mod wheel: `converge`. A BeatStep Pro drum pad fires `degauss` for full control. Three pads select the mask type, one pad holds the collapse, and the touch strips (or OSC from a phone) move the magnet.

**Arrangement.**

- Rest: calm, with a bloom swell of about 30 % per beat.
- Build-up: convergence rises from 0.5 to 3 px and the line count falls from 480 to 160 over 8 bars. An optional V-roll, once per bar, only here; too much tires the eye.
- Drop: Zen collapse on the beat before (1 beat down), then open on the drop (2 beats up) with bloom at 100 % for a beat.
- Phrase change: switch mask type on the downbeat, or sweep the mask pitch from 24 px down to 4 px over a phrase.
- Break: amber monochrome, maximum curvature, persistence at 0.85, a slow magnet drifting on a Lissajous path.

**Performance tips.**

- Moire is the main risk. Compute the mask on the final output pixel grid and do not scale afterwards (Advanced Output, LED processor, keystone). Use an integer pitch of 3, 6, 9 or 12 px.
- A true shadow mask needs about 1440p and up to read well ([libretro docs](https://docs.libretro.com/shader/crt_royale/)). On coarse LED walls (P3.9 and up) turn the mask off, or use at least 6 LED pixels per triad, and let scanlines and bloom carry the look.
- Pick `lines` so that output height / lines is 3 or more (1080 / 270 = 4), or clearly below that. Near half the height you get beating bands.
- The mask costs 40 to 60 % of the brightness. Compensate in the shader, not on the wall, so black stays black. Keep glass black at `#07090A` or lower and cap highlights near 92 %.
- Constant scanlines turn into wallpaper. Keep the effect moving.
- The chain costs under 1 ms on a mid-range GPU at 1080p. Use 16-bit float buffers to avoid banding.

## Variations

1. **Magnet mode.** A moving virtual magnet, driven by MIDI or OSC, bends scanlines and mask locally, after *Magnet TV*.
2. **Zen line collapse.** On a drop the picture squashes to one line of light and blooms back, after *Zen for TV*.
3. **Per-band convergence.** Bass shifts red, mids green, highs blue, so the spectrum becomes colour fringing.
4. **Wall of tubes.** Split one image over a grid of small curved bezels, each with its own mask phase, like STRANDKØNZERT.
5. **Mask scale as a zoom.** Sweep the triad size from huge, visible RGB dots to invisible, so the image appears out of the grid.
6. **Mono tube.** Desaturate, tint green or amber, and use a single-colour aperture mask.

## Did you know?

- Every colour TV sold until 1968 used RCA's shadow-mask concept. Sony's Trinitron, with an aperture grille instead of round holes, arrived in spring 1968 ([Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)).
- crt-royale offers spherical, alternative spherical and cylindrical (Trinitron-style) curvature, and ships a full-bloom and a cheaper "fake bloom" preset ([libretro docs](https://docs.libretro.com/shader/crt_royale/)).
- When the three beams miss their dots, you see colour fringes (convergence error). Aligning them across the screen, especially in the corners, needs extra electronics. A magnetised mask shifts colours, which automatic demagnetising normally fixes ([Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)).
- The STRANDKØNZERT wall used 29 CRT screens and 24 Raspberry Pis ([Raspberry Pi blog](https://www.raspberrypi.com/news/crt-video-walls/)).

## Sources

- [Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)
- [libretro docs: crt-royale](https://docs.libretro.com/shader/crt_royale/)
- [libretro docs: CRT shaders overview](https://docs.libretro.com/shader/crt/)
- [Whitney: Magnet TV](https://whitney.org/collection/works/6139)
- [Smithsonian American Art Museum: Zen for TV](https://americanart.si.edu/artwork/zen-tv-76252)
- [Tate Papers: Video Commune, Nam June Paik](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)
- [EAI: Participation TV](https://www.eai.org/supporting-documents/690)
- [Make: Nam June Paik's Wobbulator](https://makezine.com/2010/11/16/nam-june-paiks-wobbulator/)
- [Raspberry Pi: CRT video walls](https://www.raspberrypi.com/news/crt-video-walls/)
- [CRTLottes for Godot 4.x (godotshaders, CC0)](https://godotshaders.com/shader/crtlottes-for-godot-4-x/)
- [blurbusters/crt-beam-simulator (MIT)](https://github.com/blurbusters/crt-beam-simulator)
- [Resolume blog: 9 new effects](https://www.resolume.com/blog/23113)
- [Magnet TV, 1965 (YouTube, Art Data)](https://www.youtube.com/watch?v=44DJOtaU-b8)
