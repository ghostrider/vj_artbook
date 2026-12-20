---
tags:
  - math
  - chaos
  - fractal
  - physics
  - shader
---

# Magnetic Pendulum Fractal Basins

> Every pixel is a pendulum that swings over a few magnets, and its colour is the magnet where it finally rests.

## The idea

A bob hangs over a plane with fixed magnets, usually three at the corners of an equilateral triangle. Friction slows it, and it comes to rest above one magnet. Which one depends so sensitively on the start point that the map "start point to final magnet" is a fractal ([Yale fractals lab](https://gauss.math.yale.edu/fractals/Labs/MagPendulumLab/MagPendulumLab.html), [Yale background page](https://gauss.math.yale.edu/public_html/People/frame/Fractals/MandelSet/ComplexNewton/Basins/MagBasinBdry/MagBasinBdry.html)).

Colour each pixel by the winning magnet and you get flat lobes near the centre and thin spiral arms further out. Computing such an image once took hours: about 3 hours for 512x512 pixels on a fast computer of that era ([R. Taylor, TRU](https://faculty.tru.ca/rtaylor/pendmag/index.html)). Today every pixel runs its own simulation in a GPU shader ([Reusser, 2024](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum)).

On a club screen it gives hard-edged graphic colour with a live mechanism behind it. Kicks can move the magnets, so the arms whip around and re-form. The risk is a static three-colour picture with a slow zoom. It needs moving parameters and a strong palette. It is also expensive: every pixel integrates a trajectory.

## Origins and references

- [Fractal Basins of Attraction in a Magnetic Pendulum](https://faculty.tru.ca/rtaylor/pendmag/index.html) (Thompson Rivers University): basin images, a trajectory image and two deep zoom sequences, up to about 10 million times magnification.
- [Yale fractals lab](https://gauss.math.yale.edu/fractals/Labs/MagPendulumLab/MagPendulumLab.html) and its [background page](https://gauss.math.yale.edu/public_html/People/frame/Fractals/MandelSet/ComplexNewton/Basins/MagBasinBdry/MagBasinBdry.html): the classic teaching material. It points to H.-O. Peitgen's videotape *Fractals: an Animated Discussion*.
- [Chaotic Magnetic Pendulum](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum), Ricky Reusser (2024): interactive notebook with draggable magnets, a GLSL shader with adaptive RK4(5) integration, and a WebGPU version.
- [Magnet Pendulum shader](https://quasarbright.github.io/p5js/shaders), quasarbright (p5.js): magnets moving radially, pan and zoom, pixels darkened by how long the pendulum took to settle.
- [The magnetic pendulum](https://chalkdustmagazine.com/features/the-magnetic-pendulum/), James Christian and Holly Middleton-Spencer, Chalkdust (2018): the model and damping series in figures.
- [Basins of Attraction: A Dynamical Zoo](https://arxiv.org/pdf/2504.01580), Alexandre Wagemakers (2025): places the magnetic pendulum in a catalogue of basin types.

## Visual language

Near the centre: large, smooth, single-colour lobes with three-fold symmetry. Further out the three colours interleave into thin spiral arms and filaments that persist under zoom ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)).

Colouring by magnet gives flat, graphic areas. Darkening by settling time, as in the [quasarbright shader](https://quasarbright.github.io/p5js/shaders), adds depth and glow along the boundaries. Higher damping gives fewer, simpler arms. Lower damping gives dense chaotic noise.

The designer's look: a black field, saturated flat lobes, chaotic arms that read as deep shadowed grooves, and a thin warm-white line along every basin boundary that blooms softly. Think marbled paper cut with a scalpel. The mood is precise and slightly hypnotic, not a soft nebula.

Palette: one discrete colour per magnet, no gradient across a lobe.

| role | hex |
|------|-----|
| base | `#000000` |
| magnet 1 | `#FF3B1F` red-orange |
| magnet 2 | `#00B3FF` cyan |
| magnet 3 | `#FFC400` amber |
| magnet 4 | `#8A2BFF` violet |
| magnet 5 | `#00E07A` green |
| magnet 6 | `#FF2D95` magenta |
| magnet 7 | `#E8E4D8` bone |
| seams | `#FFF3D6` warm white |

The first three are far apart in hue, so neighbouring arms always contrast. For a generated palette, space hues by the golden ratio, like Reusser's quasirandom spread ([Reusser](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum)). An alternative "ink" palette (paper `#F2EFE6`, magnets `#111111`, `#C8102E`, `#1F3A93`, seams off) suits breaks.

## See it

- [Fractal Basins of Attraction in a Magnetic Pendulum](https://faculty.tru.ca/rtaylor/pendmag/index.html) — gallery of basin images, trajectory and zoom sequences
- [Chaotic Magnetic Pendulum (Reusser)](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum) — interactive basin map with draggable magnets, rainbow palette
- [Magnet Pendulum shader (quasarbright)](https://quasarbright.github.io/p5js/shaders) — live GPU shader, magnets moving radially, settling-time darkening
- [Harvey Mudd demo (Jacobsen)](https://math.hmc.edu/jacobsen/?p=145) — three-magnet basin plot in green, blue, red plus a sample run movie
- [Chalkdust article](https://chalkdustmagazine.com/features/the-magnetic-pendulum/) — basin figures at several damping values

## Code design

The model follows the [Chalkdust article](https://chalkdustmagazine.com/features/the-magnetic-pendulum/): x'' + b x' + x = sum over magnets of (X_n - x) / (|X_n - x|^2 + h^2)^(5/2). Each pixel is a start point. The bob starts at rest and is integrated with a fixed-step semi-implicit Euler (dt 0.03–0.05) until it is within a small radius of a magnet and nearly stopped. The shader records the winner and the settle time. Winner gives flat colour. Settle time gives darkening and glowing ridges.

Layer stack: black background, basin colour layer (Normal, half resolution upscaled), seams layer (Add, 40–100 %), optional footage inside one basin used as a matte, then Bloom, a little Chromatic Aberration on drops and output levels.

Four passes:

- **P1, full integration:** up to 500 steps (cap 800), early exit on capture, output winner and settle to a half-resolution RG16F target.
- **P2 and P3, develop mode:** state (position and velocity) kept in a persistent 32-bit float buffer and advanced 8–32 steps per frame. The map grows from swirling colour noise into sharp basins in about a second, like a photo developing. A reset on a kick or phrase start re-seeds it. It also spreads the cost over frames.
- **P4, shade, seams, isolate:** turns winner and settle into the image. Seams come from a 4-neighbour edge test plus a settle-time ridge. The isolate mode makes a white matte for one basin.

Symmetry breaking: rotating all magnets rigidly equals rotating the view, so the orbit is just `viewAngle`. Real shape changes come from one magnet's radius pulsing, unequal strengths, or a change in magnet count (3 to 7).

=== "Resolume Wire"
    - Wire hosts the same ISF file in an ISF node. Persistent buffers are owned by the node. Expose the ISF inputs as patch parameters.
    - Outline: Resolution (comp size) to ISF node `MagPendulum` (mode shade), then Mix/Add with a second ISF node (mode seams), then Output. Feed both from the same parameter nodes.
    - Control side: a beat counter modulo N picks `activeMagnet`. A beat trigger through an envelope (attack 10 ms, release 250 ms) times `pulse` gives the radius offset. A bar trigger fires `reset`. A sine LFO over 16 bars maps to friction 0.08–0.25. The low audio band is subtracted from friction, clamped at 0.06.
    - Exposed: chaos, height, pulse, magnets, zoom, seams, develop, reset, palette. Node names differ between Wire versions, so check the node browser.
    - Caveat: the designer could not confirm that Resolume's ISF host supports float buffers for develop mode. This is undocumented. If basins look blocky, the buffer is 8-bit: use the full-integration mode only. For Arena, the ISF multipass setup is described in the [ISF multipass reference](https://docs.isf.video/ref_multipass.html) and [ISF JSON reference](https://docs.isf.video/ref_json.html). Parameters can also be driven over OSC, see the [Resolume REST API](https://resolume.com/docs/restapi/).
=== "Unreal Engine 5.7"
    - Route A (recommended): full integration in a material, drawn into a render target. `RT_Basin` is 960x540, RG16f, filter Nearest. `RT_Out` is 1920x1080 RGBA8. `M_BasinSim` is an Unlit material with a Custom node holding the loop, which needs the `[loop]` attribute and a constant max (800) with the live `MaxSteps` as early break. `M_BasinShade` reads `RT_Basin` with five samples (centre and four neighbours) for the edge test. A Blueprint Tick draws both materials into their targets.
    - Route B (develop mode): a Niagara Grid2D Collection at 960x540 with `Pos`, `Vel`, `Winner` and `Settle`. An Init stage on reset, a Step stage with Num Iterations equal to stepsPerFrame, then a Render Target 2D data interface. Epic describes this pattern in the [fluid simulation overview](https://dev.epicgames.com/documentation/en-us/unreal-engine/fluid-simulation-in-unreal-engine---overview).
    - Remote Control: a Material Parameter Collection `MPC_Pendulum` (Friction, Height, Pulse, ActiveMagnet, MagnetCount, Zoom, CenterX/Y, ViewAngle, Seams, Darken, Mode) plus a Blueprint `Reset` function and `StepsPerFrame` in a Remote Control Preset. Bind OSC from Arena or Wire and MIDI from the BeatStep Pro.
    - Output: `RT_Out` via Spout or NDI into Arena. Keep bloom in Arena so the look stays consistent across sources.
=== "GODOT"
    - Godot 4.x, Forward+.
    - Full integration: a SubViewport at 960x540 with a ColorRect and a `canvas_item` shader doing P1, writing winner and settle into R and G (`use_hdr_2d = true` keeps 16-bit precision). A second full-resolution ColorRect does P4, sampling the ViewportTexture with `filter_nearest`.
    - Develop mode: a compute shader with two RGBA32F storage images (state ping-pong) and one RG32F `aux` image, 8x8 workgroups, one dispatch per frame with `stepsPerFrame` substeps. Show the result via `Texture2DRD` ([compute shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/compute_shaders.html), [Texture2DRD](https://docs.godotengine.org/en/stable/classes/class_texture2drd.html)). Do not use SubViewport ping-pong here: its 16-bit buffers are too coarse for positions.
    - Expose `friction`, `height`, `exponent`, `pulse_env`, `active_magnet`, `magnet_count`, `zoom`, `center`, `view_angle`, `seams`, `darken`, `mode`, `isolate_index`, `palette[7]`, `max_steps`, `dt`.
    - Audio: AudioEffectSpectrumAnalyzer on the music bus. Send the image out via a Spout GDExtension if available, or NDI.

## On stage

**Audio reactivity**

| band | drives | smoothing |
|------|--------|-----------|
| Kick, 40–120 Hz onset | `pulse` on the active magnet and advances `activeMagnet` (or fires a develop reset) | attack 10 ms, release 250 ms |
| Bass RMS, 40–200 Hz | lowers friction b by up to 0.08 | attack 300 ms, release 1.5 s |
| Hi-hat, 6–12 kHz onset | flash on the seams, +0.5 | attack 5 ms, release 120 ms |
| Mids, 300 Hz–2 kHz RMS | hue rotate within ±15°, or `darken` 0.5–0.9 | attack 200 ms, release 800 ms |

Smooth the bass slowly: friction repaints the whole map, and fast changes look like flicker. Keep magnet count and palette shifts off audio. They belong to phrase changes.

**MIDI**

| control | parameter |
|---------|-----------|
| BeatStep Pro knob 1 | chaos (friction, inverted; bass RMS pulls it down) |
| BeatStep Pro knob 2 | height h, fat soft lobes versus thin arms |
| BeatStep Pro knob 3 | pulse, times the kick envelope |
| BeatStep Pro knob 4 | seams brightness |
| KeyStep keys C to F# | magnet count 3–7, quantised to the phrase |
| KeyStep touch strip | zoom, exponential curve |
| pads | `reset`, palette step, `develop` on/off |

**Arrangement**

- Intro and verse: 3 magnets, seams 40 %, slow `viewAngle` (one turn per 16 bars) or locked upright.
- Drop: 3 to 5 magnets, friction to 0.07, seams 100 %, chromatic aberration on, develop reset on every beat for one bar, then the kick pulse.
- Final chorus: 7 magnets.
- Break: friction 0.3, height 0.45, seams 30 %, ink palette or a slow zoom into a boundary point, factor 2 per 4 bars, up to about 200 times, then a hard cut back on a downbeat.
- Rotate the palette assignment by one slot every 8 bars, as a hard cut on the downbeat.
- Footage: the isolate matte lets a clip play inside one basin. Move to the next basin on each bar. Edge-only seams over video work well in Add.

**Performance**

- Cost is pixels times steps times magnets. At 960x540, 500 steps and 3 magnets that is about 0.8 billion force evaluations per frame. A laptop GPU may need 300 steps or quarter resolution. Make `maxSteps` a live parameter. The [quasarbright](https://quasarbright.github.io/p5js/shaders) page warns that its shader is GPU-heavy.
- Low friction and wide views full of lace are the expensive case: one chaotic pixel keeps its GPU thread group busy to `maxSteps`.
- Never filter the winner buffer bilinearly. It blends magnet indices into wrong colours. Sample it nearest.
- Keep dt in 0.03–0.05. Above 0.06 the bob overshoots near magnets and gives wrong basins.
- Develop mode costs only stepsPerFrame steps per pixel per frame, so it is the safe choice on weak machines and big canvases.
- Ultra-wide LED walls: coordinates are height-normalised, so the sides fill with the most chaotic outer arms. Set zoom so the width covers about ±3 world units, or use two magnet rings. Simulate at 1920 px width at most and upscale.
- Single-pixel seams vanish or shimmer on coarse LED walls. Widen the edge test to 2 texels or blur the seams layer by 1 px before bloom. Peak is capped at 0.92 so bloom does not clip into white blocks.

## Variations

- Magnets as audio-reactive objects: 3 to 7, count switched on song sections.
- Settling-time shading as the main image (glowing ridges) instead of flat basin colours.
- Slow infinite zoom into a boundary point, with friction drifting on a long LFO.
- Feed the basin map into a displacement or feedback layer over live camera or clips.
- A driving force (a shaken table) timed to BPM so the map breathes.
- A 0.85 feedback trail on the seams layer only during breaks, for ghost seams as the magnets move.

## Did you know?

- The boundaries of the three-magnet pendulum have the Wada property: every boundary point touches all three basins ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/), [Yale](https://gauss.math.yale.edu/public_html/People/frame/Fractals/MandelSet/ComplexNewton/Basins/MagBasinBdry/MagBasinBdry.html)).
- The measured uncertainty dimension is about 1.32 at friction b = 0.1 and about 1.16 at b = 0.2. Lighter damping means more fractal ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)).
- Stable rest positions are not exactly at the magnets, but slightly inside the magnet circle ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)).
- A 2025 survey calls the boundary a "slim fractal": it looks fractal but is smooth at very small scales ([Wagemakers](https://arxiv.org/pdf/2504.01580)). That is why deep zoom is capped around 200 times here.

## Sources

- [Yale fractals lab](https://gauss.math.yale.edu/fractals/Labs/MagPendulumLab/MagPendulumLab.html)
- [Yale background page](https://gauss.math.yale.edu/public_html/People/frame/Fractals/MandelSet/ComplexNewton/Basins/MagBasinBdry/MagBasinBdry.html)
- [R. Taylor, TRU](https://faculty.tru.ca/rtaylor/pendmag/index.html)
- [Reusser, Chaotic Magnetic Pendulum](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum)
- [Chalkdust, The magnetic pendulum](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)
- [Wagemakers, Basins of Attraction: A Dynamical Zoo](https://arxiv.org/pdf/2504.01580)
- [quasarbright, Magnet Pendulum shader](https://quasarbright.github.io/p5js/shaders)
- [Jacobsen, Harvey Mudd demo](https://math.hmc.edu/jacobsen/?p=145)
- [ISF multipass](https://docs.isf.video/ref_multipass.html)
- [ISF JSON reference](https://docs.isf.video/ref_json.html)
- [Resolume REST API](https://resolume.com/docs/restapi/)
- [Epic, fluid simulation overview](https://dev.epicgames.com/documentation/en-us/unreal-engine/fluid-simulation-in-unreal-engine---overview)
- [Godot, compute shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/compute_shaders.html)
- [Godot, Texture2DRD](https://docs.godotengine.org/en/stable/classes/class_texture2drd.html)
