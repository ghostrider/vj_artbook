---
tags:
  - fractal
  - math
  - ifs
  - generative
  - particles
---

# Fractal Flames and Electric Sheep

> A creature of light made from a few functions and millions of points, turning into the next creature on the beat.

## The idea

A fractal flame is an iterated function system (IFS) fractal. Start at a random point. Pick one of a few functions by weight and apply it, again and again. Each function is an affine transform followed by a nonlinear "variation", such as sinusoidal or spherical. Every visited point goes into a histogram, and the picture is that histogram ([Wikipedia: Fractal flame](https://en.wikipedia.org/wiki/Fractal_flame)).

Two things give flames their look. Each function carries a colour, and a point blends colour along the path it took. Brightness follows the logarithm of the hit count, so faint wisps stay visible next to a dense core ([Draves and Reckase](https://flam3.com/flame_draves.pdf)). The result is glowing, feathery, smoke-like filaments on black.

On a club screen this works because a flame is light on black and never holds still. Its parameters can be morphed continuously, so the form breathes and rotates like a living thing. A jump to a new genome on the downbeat gives the hard cut that a drop needs. The weakness is a single slow morph speed with one palette. The remedy is a BPM-synced jump, plus fast and slow layers.

## Origins and references

- **Scott Draves** created fractal flames in 1992 and released the code as open source. It was later ported to Adobe After Effects and the Apophysis editor ([Wikipedia: Fractal flame](https://en.wikipedia.org/wiki/Fractal_flame)). The formal description is Draves and Reckase, [The Fractal Flame Algorithm](https://flam3.com/flame_draves.pdf).
- **Electric Sheep**, Scott Draves, 1999 to today. Named after Philip K. Dick's *Do Androids Dream of Electric Sheep?*. Idle computers around the world render morphing "sheep", and viewers vote with the keyboard ([Wikipedia: Electric Sheep](https://en.wikipedia.org/wiki/Electric_Sheep), [electricsheep.org](https://electricsheep.org)). The genome is bred by crossover and mutation, and sheep with negative or no votes are dropped. It has been shown at MoMA, LACMA, ZKM Karlsruhe and the Museum of the Moving Image, and won an Honorable Mention at Prix Ars Electronica ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)).
- **Dreams in High Fidelity**, Scott Draves, from 2005. A 24" x 42" "painting that evolves": a small computer drives a large HD display with non-repeating morphing animation, in an edition of four ([SIGGRAPH History Archive](https://history.siggraph.org/?p=9933)).
- **Apophysis** and the GIMP and After Effects ports made flames a popular still-image art form ([Wikipedia: Fractal flame](https://en.wikipedia.org/wiki/Fractal_flame)).
- **cuburn**, Steven Robertson. A CUDA flame renderer built for animation, with spline-based parameter animation and a claimed speed-up of up to 100x over CPU ([GitHub](https://github.com/stevenrobertson/cuburn)).
- **GPU nonlinear IFS**, Orion Lawlor, 2011. Renders animated nonlinear fractals in real time, with open-source code and a WebGL port called "Ablaze" ([project page](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/)).

## Visual language

Glowing filaments on black. Spirals and vortices, often with mirrored or radial symmetry. Soft gradients where colour paths cross and mix. The log tone map gives a bright core and a faint halo, with deep contrast between them. Slow continuous morphing reads as organic and dreamlike.

Not every flame works. Viewers of Electric Sheep rated flames of intermediate fractal dimension highest, so neither the sparsest nor the busiest forms are liked best ([Sprott et al.](https://sprott.physics.wisc.edu/pubs/paper303.htm)). The design notes use a simple audit: after two seconds, 15 to 50 percent of screen pixels should be lit.

The proposed palette runs from a near-black base (#030208) through deep violet (#2A0B4A), magenta (#B0207A), flame orange (#FF7A1A) and gold (#FFC857) to a warm-white core (#FFF4E0). Each function gets its own colour index, so each arm has its own hue. Alternative palettes for phrase changes are "Sheep blue", "Ember" and "Toxic".

## See it

- [Electric Sheep](https://electricsheep.org) — official project page with downloads and the idea of the evolving flock.
- [Dreams in High Fidelity, SIGGRAPH archive](https://history.siggraph.org/?p=9933) — description of the "evolving painting" built on flames.
- [Lawlor, real-time GPU nonlinear IFS](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/) — real-time animating fractals with code and a WebGL port.

## Code design

The design runs a chaos game on the GPU. About two million persistent particles each take several steps per frame, using a genome of 3 to 5 transforms with seven variations (linear, sinusoidal, spherical, swirl, horseshoe, polar, handkerchief). Hits go into a histogram with temporal decay. A cheap density estimate blurs sparse pixels, then a log-density tone map with gamma and vibrancy produces the image. A feedback echo adds afterglow. Symmetry comes from extra rotation and mirror transforms, as in the paper. Genome changes morph smoothly, because the particle cloud flows onto the new attractor. Morphing decomposes each affine into rotation, scale and shear first, since blending raw matrices collapses the flame mid-morph. A NaN guard is mandatory, because spherical and horseshoe divide by the radius.

=== "Resolume Wire"
    Wire has no vertex stage ([Resolume ISF](https://resolume.com/support/en/isf)), so a point-cloud chaos game is not practical there. The recommended route is Wire as a control and colour patch. A Spout receiver feeds an ISF node that does the palette lookup, shift, highlight and flash. A feedback branch adds the echo, then bloom and output. A BPM clock drives a bar counter for the genome index, and an LFO with a period of the spin length drives rotation.

    The second option is a fragment-only, flame-like image feedback IFS. Lawlor's deterministic approach iterates images instead of points and has much less sampling noise ([Lawlor](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/)). Each new frame is the weighted sum of the previous frame sampled through the inverse of each transform, using only invertible pieces: affine, swirl, spherical and polar. It looks smoother and less smoky than the chaos game, but runs at 1080p on modest GPUs.
=== "Unreal Engine 5.7"
    A Niagara GPU system, about 2 million particles (1 million on laptops), runs the chaos game in a Custom HLSL scratch pad. The genome lives in a Niagara float array that Blueprint sets, and morph interpolation also runs in Blueprint. Additive 1 px sprites are drawn through an orthographic camera. A post-process material replaces the tonemapper and uses luminance as the hit count. Temporal decay and density estimation run as render-target ping-pong with extra materials. Turn off TSR/TAA, motion blur and auto exposure. A Remote Control preset exposes genome, morph, spin, twist, symmetry, trails, gamma, palette shift and flash over OSC and MIDI. Output goes to Resolume via Spout or NDI.
=== "GODOT"
    The best path is compute shaders on the main RenderingDevice, as in the [Godot compute shader docs](https://docs.godotengine.org/en/stable/tutorials/shaders/compute_shaders.html). A state buffer, four uint count buffers, a genome uniform buffer and a palette image feed the passes: iterate and splat, resolve with decay, blur. The result is shown through `Texture2DRD`, with a `canvas_item` tone map on top. Split large dispatches to avoid Windows TDR timeouts, which the docs warn about. The fallback for the Compatibility renderer is `GPUParticles2D` with about one million particles, one chaos-game step per frame, additive rendering into a `SubViewport`, and a second viewport for decay.

## On stage

**Audio reactivity.**

| band | drives |
|------|--------|
| kick | extra rotation of one transform (+6 degrees, 250 ms release), a flash, a short dip in trail decay |
| bass | twist (swirl or spherical weight) plus a final-transform scale of 1.0 to 1.08 |
| mids | vibrancy, which sets colour saturation in the halo |
| hi-hats | palette shift steps of 1/32, small gamma flicker |
| bar clock | spin phase, genome morph every 8 bars, palette swap every 16 bars |

Keep audio changes to the affines small (under 10 degrees and +/-0.15 on weights). Flames are chaotic, and large audio-driven jumps make the form flicker between unrelated shapes. Big changes should come from the genome table.

**MIDI.** On the BeatStep Pro, pads 1 to 16 pick the genome. A held "cut" pad sets morph time to zero, and a sequencer step can advance to the next genome per bar. On the KeyStep 37, a knob sets morph time (0 to 2 bars, default 1), another sets spin in BPM-locked steps (1 to 32 bars per turn), and a fader or the mod strip sets twist. Symmetry (1 to 8) goes on a stepped knob and applies on the next bar. Trails (decay 0.6 to 0.98, default 0.90) sit on a fader.

**Song structure.**

- Build: spin doubles every 4 bars, echo rises to 40 percent, gamma climbs from 2.6 to 3.5 so more wisps appear.
- Drop: genome jump with morph time 0 on the downbeat, echo off, decay 0.7, full flash, a symmetry change, then spin at 2 bars per turn.
- Break: decay 0.97 for a long exposure, spin at 32 bars per turn, the "Sheep blue" palette, a softer and smokier density threshold.

**Layering.** Flames sit on black, so use Add or Screen at 70 to 100 percent over footage. Their luminance also works as a Luma Key matte, or as a displacement map (2 to 4 percent of width) that gives footage smoky edges. Turn echo off on genome jumps so the old creature does not ghost into the new one. Post chain in order: bloom, film grain, vignette.

**Performance.**

- Fewer active variations per transform is the biggest speed-up. Random transform choice makes threads diverge, so keep 3 or 4 active at most.
- For hero moments, use pre-rendered loops. True flam3 quality is far beyond real time, and Electric Sheep frames took about one CPU-hour each ([SIGGRAPH](https://history.siggraph.org/?p=9933)).
- Send tone-mapped 8-bit output over Spout or NDI, never raw histograms.
- On LED walls, keep gamma at 2.2 to 2.6 and the black level at #030208, so the form reads from a distance and the modules do not look dead.
- On 32:9 strips, render two instances side by side, or zoom so the arms crop at top and bottom.
- Pitfalls: a missing NaN guard, linear morphing of raw matrices, TAA or auto exposure in Unreal, and unaudited genomes that fill the frame as a blob.

## Variations

1. **Pre-rendered flock as clips.** Render a library of your own genomes to loops (DXV or HAP) and trigger them in Resolume. Spin by a full 360 degrees makes 8-bar loops seamless.
2. **Live GPU flame in Unreal or TouchDesigner.** Transform parameters on MIDI, output via Spout.
3. **Genome jump on the beat.** Crossfade between two stored genomes every bar, with a BeatStep Pro pattern as the "gene" step.
4. **Flame as modulation source.** Use it as displacement or matte on live footage so the footage gets feathered, smoky edges.
5. **Audience vote.** Let the crowd vote on sheep for the next set, as Electric Sheep itself does.
6. **Live mutate.** Bind a pad to a small random change of one transform and keep a "favourite" slot to return to. This echoes how Electric Sheep breeds genomes ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)).

## Did you know?

- The Electric Sheep genome is about 130 parameters according to [Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep), and about 240 floating-point numbers according to the [SIGGRAPH archive](https://history.siggraph.org/?p=9933).
- The Dreams in High Fidelity library holds about 55 GB of 1280x720 video in 1,000 thirty-second clips, sequenced in real time ([SIGGRAPH](https://history.siggraph.org/?p=9933)).
- Electric Sheep grew to over 500,000 active monthly users and runs on Linux, macOS, Windows, Android and iOS ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)).
- Licensing matters. Computer-generated sheep are CC-BY-NC and hand-made parameters are CC-BY ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)). Check the [licence page](https://electricsheep.org/license/) before using sheep clips in a show. For paid work, design your own genomes in an editor such as Apophysis or with flam3 ([Wikipedia](https://en.wikipedia.org/wiki/Fractal_flame)).

## Sources

- [Wikipedia: Fractal flame](https://en.wikipedia.org/wiki/Fractal_flame)
- [Wikipedia: Electric Sheep](https://en.wikipedia.org/wiki/Electric_Sheep)
- [Draves and Reckase, The Fractal Flame Algorithm](https://flam3.com/flame_draves.pdf)
- [electricsheep.org](https://electricsheep.org)
- [Electric Sheep licence](https://electricsheep.org/license/)
- [SIGGRAPH History Archive, Dreams in High Fidelity](https://history.siggraph.org/?p=9933)
- [Sprott et al., aesthetics and fractal dimension of Electric Sheep](https://sprott.physics.wisc.edu/pubs/paper303.htm)
- [Lawlor, GPU nonlinear IFS](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/)
- [cuburn](https://github.com/stevenrobertson/cuburn)
- [Resolume ISF](https://resolume.com/support/en/isf)
- [Godot compute shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/compute_shaders.html)
