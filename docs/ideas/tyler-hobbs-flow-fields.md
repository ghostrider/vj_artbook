---
tags:
  - generative
  - noise
  - lines
  - flow
  - computer-art
---

# Flow Field Curves

> Thousands of thin strands comb across the wall, bend around each other and never cross, until the kick snaps them into a rigid grid.

## The idea

A flow field is a grid of angles. Draw a curve by picking a start point, reading the nearest angle, stepping a short way in that direction and repeating. Do it from many start points and the curves lie side by side like combed hair, wind-swept grass or contour lines. Because the field is continuous, they do not cross ([Hobbs, Flow Fields](https://tylerxhobbs.com/words/flow-fields)).

This is a creative-coding technique, not a movement with one inventor. Its basic ingredient, smooth gradient noise, comes from Ken Perlin, who received a 1997 Academy technical achievement award for it ([Perlin](https://cs.nyu.edu/~perlin/doc/oscar.html)). Tyler Hobbs published his essay "Flow Fields" on 2020-02-03, describing a method he had used for years ([Hobbs](https://tylerxhobbs.com/words/flow-fields)). His Fidenza series, 999 works built on a flow-field algorithm and released in June 2021, made the look famous ([Hobbs, Fidenza](https://tylerxhobbs.com/fidenza); [Toledo Museum](https://infiniteimages.toledomuseum.org/artwork/fidenza-871)).

On a club screen it works because it is calm and precise. Few colours, many lines, slow drift. The image breathes with the tempo, and a rhythmic snap or a re-seed gives the beat something to hit. The mood is closer to a plotter drawing than to a light show.

## Origins and references

- **Tyler Hobbs, "Flow Fields" essay and works** (Unfenced Existence 2018, Fragments of Thought D 2018, Loxodography 2019, Mirror Removal #5 2019 and others). The clearest account of the technique ([Hobbs](https://tylerxhobbs.com/words/flow-fields)).

![Unfenced Existence, a flow-field drawing by Tyler Hobbs](https://cdn.sanity.io/images/6e7gp05s/production/4a5ade8ad624c193ed742aeaeff912ce40f5d9ab-6000x4500.jpg?w=1400)
*Unfenced Existence, Tyler Hobbs, 2018. © Tyler Hobbs. Shown as a quotation for reference; source: [tylerxhobbs.com](https://tylerxhobbs.com/words/flow-fields).*

- **Fidenza, Tyler Hobbs, 2021.** 999 outputs. Thick curved bands that never overlap, with probabilistic palettes. Variation covers seven scales, turbulence from none to high, and collision modes ([Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)). Hobbs says he drew on natural systems such as forest growth and geology ("wild, but there are rules"), and that a mural algorithm was a precursor ([Art Blocks interview](https://artblocks.io/article/in-conversation-with-tyler-hobbs-on-fidenza)).
- **Fidenza #871** was shown at the Toledo Museum of Art in "Infinite Images: The Art of Algorithms", July to November 2025 ([Toledo Museum](https://infiniteimages.toledomuseum.org/artwork/fidenza-871)).
- **Dean Cheesman, flow field particle system in TouchDesigner TOPs.** A tutorial for a GPU version ([Derivative](https://derivative.ca/community-post/tutorial/flow-field-particle-system-tops/69679)).
- **Daniel Shiffman, Coding Challenge #24, Perlin Noise Flow Field** (p5.js). The standard teaching version ([The Coding Train](https://TheCodingTrain.com/challenges/24-perlin-noise-flow-field)).

How Hobbs does it ([essay](https://tylerxhobbs.com/words/flow-fields)):

1. Cover the canvas, plus a margin, with a grid of angles. Spacing is about 0.5% of image width.
2. Fill the grid with Perlin noise (0 to 1), mapped to 0 to 2π. He uses it about 90% of the time and suggests building your own distortion.
3. Pick a start point, look up the nearest angle, step 0.1 to 0.5% of image width, repeat.
4. Repeat from many start points: a grid, random, or circle packing.

Rounding angles to multiples of π/4 or π/10, or randomising per row or per vector, gives rocky, chaotic or grid-like results. Other options are minimum spacing between curves, dots instead of lines, and objects that bend the field.

## Visual language

- Parallel, never-crossing strands that swirl like combed hair, wind-swept grass or contour lines.
- Short curves look furry and keep colour regions separate. Long curves look fluid and blend colours ([Hobbs](https://tylerxhobbs.com/words/flow-fields)).
- Fidenza adds thick ribbon-like bands, split-colour ends, and spiral or sharp-angle regions ([Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)).
- Strong with few colours, high line count and slow field drift.

The default "Ink" look in this design puts cream and a few accents (vermilion, ochre, cobalt) on near-black. The colours sit in separate regions, so the wall reads like a woven textile seen from close by. The field drifts slowly and the swirls travel across the wall over many bars. On the kick, the angles snap for a moment into a rigid 45° grid: organic to architectural and back. On the drop, the strands thicken into Fidenza-like ribbons in a new palette. On a break, the image empties to sparse dots that slowly draw their lines across the dark.

Colour is a discrete lookup by strand ID, never a gradient across a strand. The palettes below are design choices, not Fidenza's actual palettes.

| palette | background | base | accents |
|---------|-----------|------|---------|
| Ink (default) | #0B0B0F | #E8E2D0 cream | #E0533A vermilion, #F2B33D ochre, #2F6FB5 cobalt |
| Paper | #B8AF9E | #1E2A38 ink | #C8442E red, #E7A93B yellow, #3F7F74 teal |
| Mono | #000000 | #0FD3E0 cyan | #0A8C96 dark cyan, #7FF6FF |
| Ember (drop) | #0A0604 | #F26A1B orange | #FFD27A gold, #8E1E12 oxblood, #F7F1E5 bone |

## See it

- [Hobbs, Flow Fields essay](https://tylerxhobbs.com/words/flow-fields) — step-by-step images of grids, short and long curves, rounded angles and finished works
- [Hobbs, Fidenza](https://tylerxhobbs.com/fidenza) — the series with scale, turbulence and style variants
- [Fidenza #871, Toledo Museum of Art](https://infiniteimages.toledomuseum.org/artwork/fidenza-871) — a single Fidenza in museum context
- [TouchDesigner flow field particle tutorial](https://derivative.ca/community-post/tutorial/flow-field-particle-system-tops/69679) — a GPU flow-field build (video embedded in the page)

## Code design

The design is fragment-only, so it runs as one multipass chain. Four passes: P0 builds the angle field as unit vectors at 1/4 resolution, P1 draws the strands, P2 holds persistent draw trails, P3 does colour and output. Store vectors (cos θ, sin θ), never raw angles, or bilinear filtering breaks at the 0/2π wrap.

Strands come from line integral convolution (LIC): each pixel averages a sparse dot pattern along its own streamline, traced forward and backward with a second-order midpoint step. Pixels on one streamline see the same samples, so strands stay parallel and never cross, the same property Hobbs relies on. A gather shader cannot reproduce his discrete curves with collision checks exactly, so the Fidenza ribbons are an approximation. The draw mode advects injected dots along the field with a decaying buffer, a fragment-only stand-in for "step a short distance and repeat".

Key steps in the field: aspect-correct coordinates, fBm noise with slow drift, `θ = n · 2π · turbulence + rotation`, optional snap to π/4 (N = 8) or π/10 (N = 20) steps, and a re-seed crossfade between two noise offsets over one beat. A blurred logo mask can bend the field around an outline, since Hobbs lists objects that distort the grid as a technique.

=== "Resolume Wire"
    One multipass ISF node "FlowField" with P0 `field` (FLOAT, `$WIDTH/4` by `$HEIGHT/4`), P1 `strands`, P2 `trails` (PERSISTENT) and P3 to output ([ISF multipass reference](https://docs.isf.video/ref_multipass.html)). Float inputs for `warp`, `turbulence`, `snap`, `density`, `length`, `ribbon`, `palette`, `draw`, `drift`, `rotation`, `seedMix`, `snapSteps`, `band`, plus event inputs `reseed` and `clear`, and an optional `logo` image.

    Caveat: the Resolume ISF page does not cover multipass or persistent buffers, and Wire has no vertex shaders ([Resolume ISF](https://resolume.com/support/en/isf)). Test that `trails` keeps its state. If not, drop P2 and keep P0, P1 and P3, driving the crossfade from outside through `seedA`, `seedB` and `seedMix`.

    Control nodes count bars from the host BPM. Every 4 bars they pick a new `seedB` and ramp `seedMix` 0 to 1 over one beat. The kick (MIDI note or audio band) drives an envelope into `snap`. In Arena, use the patch as a source clip over a Solid Color layer, with Bloom on the layer.
=== "Unreal Engine 5.7"
    Two routes. Route A is the same chain as materials and render targets: a field target at 480x270, two 1920x1080 trail targets for ping-pong, one output. A Blueprint actor calls Draw Material to Render Target each tick for P0 to P3. The P1 trace loop goes in a Custom node, since a fixed-length loop is impractical with nodes.

    Route B is Niagara: a GPU Compute Sim emitter at 2,000 to 20,000 particles per second, spawned in a box covering the frame plus a 10% margin (Hobbs also covers a margin, [essay](https://tylerxhobbs.com/words/flow-fields)). A Scratch Pad module samples the field render target and sets velocity. Trails come from an orthographic Scene Capture 2D with a fading feedback material. Curl Noise Force is a quick sketch, but it gives a more fluid-like field.

    Expose `Warp`, `Turbulence`, `Snap`, `Density`, `Length`, `Ribbon`, `Palette` and a `Reseed` function through a Remote Control Preset, bound to MIDI or OSC. Send out through Spout (for example with the Off World Live plugin) or NDI.
=== "GODOT"
    Shader route: a SubViewport with a ColorRect running one `canvas_item` shader for P0, P1 and P3 combined, with the field computed inline. Uniforms follow the stage parameters, with the palette as a 5x4 `sampler2D` strip. Trails live in a second SubViewport with `render_target_clear_mode` Never, sampling its own previous output back-traced along the field. If self-sampling causes artefacts, use two viewports and swap every frame.

    Particle route: GPUParticles2D with a custom `shader_type particles` shader. In `process()`, sample a seamless Simplex NoiseTexture2D, turn the value into an angle and set `VELOCITY`. Enable trails (0.5 to 2 s) for drawn curves, 5,000 to 20,000 particles. Drive uniforms from `InputEventMIDI` and an OSC addon.

## On stage

Design suggestions, not claims from the sources.

| control | range | default | effect | mapping |
|---------|-------|---------|--------|---------|
| `warp` (noise scale) | 0.5 to 8 | 2.0 | low = wide sweeping waves, high = tight curls | KeyStep 37 mod strip or BeatStep Pro encoder 1 |
| `turbulence` | 0 to 3 | 1.0 | parallel combed lines to spirals and eddies | encoder 2 |
| `snap` | 0 to 1 | 0 | organic to π/4 grid | kick pad (C1) pulses 1 to 0 over a beat; encoder 3 to hold |
| `density` | 0.05 to 1 | 0.7 | sparse lines to dense textile | encoder 4 |
| `length` | 0 to 48 steps | 24 | short furry tufts to long fluid lines | encoder 5 |
| `ribbon` | 0 to 1 | 0 | thin strands to Fidenza-like bands | pad toggle on the drop (D1) |

Audio reactivity:

- **Kick onset (40 to 100 Hz):** `snap` pulse, instant attack, release one beat. Ignore repeats within 150 ms.
- **Bass level:** `warp` down by 0.5 at full level and a small rotation push. Slow, never full range, or the image pumps.
- **Mids:** `turbulence` +0.3 in dense passages.
- **Hi-hats (6 to 12 kHz):** `density` +0.1, doubled dot injection in draw mode. Gate below -30 dBFS so silence does not sparkle.
- **Loudness:** `drift` scaled 0.7 to 1.3.

Keep beat-locked events (re-seed, palette change) on the clock, not on audio, so they stay musical.

Timing:

- **Drift:** at 128 BPM, one noise unit per 8 bars looks slow and alive. Rotation: one full turn per 32 bars.
- **Re-seed:** a one-beat crossfade every 4 bars. A re-seed without the crossfade looks like a dropped frame on a big wall.
- **Build-up:** `length` ramps from 12 to 40 over 8 bars, `turbulence` from 0.6 to 1.4.
- **Drop:** hard cut to `ribbon` = 1, palette Ember, `snap` held at 1 for a bar, then released over 2 beats.
- **Break:** `density` to 0.15, `draw` to 1, strands off, so only advected dots draw lines across the dark.

Layering: put the layer over footage with Multiply (Paper palette) or Add (Ink on dark footage). For a mask, render the strand mask only and use it as a Luma Key matte over a video layer. Keep the post chain to a small Bloom (threshold 0.8) and 1 to 3% grain. Skip chromatic aberration and sharpen, which make thin lines shimmer on LED.

Performance: P1 is the cost, two K steps per pixel. Budget 2 to 4 ms at 1920x1080 and K = 24 (an estimate; measure on your rig), and cap K at 32 for 4K. Do not run P1 at half resolution, as thin strands go soft. On LED walls, strands under 2 LED pixels wide flicker, so keep them at least 4 LED pixels apart. On very wide strips, reduce `warp` or the image turns to noise. Paper is a full-brightness image; dim it to about 70% luminance.

## Variations

- The field drives text or logo outlines: an object distorts the grid, as Hobbs lists.
- A quantised angle field that morphs between smooth and π/4 grid on every drop.
- Fidenza-style thick bands with no-overlap collision, palette changing per bar.
- Dots instead of lines, so lines reveal the field only in a flash.
- Field angles from video luminance, so footage steers the curves.

## Did you know?

- Hobbs's essay is dated 2020-02-03 ([Hobbs](https://tylerxhobbs.com/words/flow-fields)).
- Fidenza has 999 outputs and was published on 2021-06-11 ([Toledo Museum](https://infiniteimages.toledomuseum.org/artwork/fidenza-871); [Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)).
- Fidenza's collision modes are No Overlap, Relaxed and Anything Goes ([Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)).
- Hobbs aimed for acceptable quality in 99% of output while giving the program wide freedom ([Art Blocks interview](https://artblocks.io/article/in-conversation-with-tyler-hobbs-on-fidenza)).
- Hobbs says Perlin noise is overdone and recommends building your own distortion ([Hobbs](https://tylerxhobbs.com/words/flow-fields)).

## Sources

- [Tyler Hobbs, Flow Fields](https://tylerxhobbs.com/words/flow-fields)
- [Tyler Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)
- [Art Blocks, In conversation with Tyler Hobbs on Fidenza](https://artblocks.io/article/in-conversation-with-tyler-hobbs-on-fidenza)
- [Toledo Museum of Art, Fidenza #871](https://infiniteimages.toledomuseum.org/artwork/fidenza-871)
- [Ken Perlin, Academy award page](https://cs.nyu.edu/~perlin/doc/oscar.html)
- [Derivative, TouchDesigner flow field tutorial](https://derivative.ca/community-post/tutorial/flow-field-particle-system-tops/69679)
- [The Coding Train, Challenge 24](https://TheCodingTrain.com/challenges/24-perlin-noise-flow-field)
- [ISF multipass reference](https://docs.isf.video/ref_multipass.html)
- [Resolume ISF support](https://resolume.com/support/en/isf)
