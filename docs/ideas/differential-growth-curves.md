---
tags:
  - biology
  - growth
  - generative
  - simulation
  - lines
---

# Differential Growth Curves

> One thin loop keeps getting longer in a space that does not, so it buckles into coral, brain and kale-edge folds.

![Close-up of brain coral texture, the labyrinthine folds differential growth produces](https://images.unsplash.com/photo-1762336219274-3daf871ae18c?w=1400)
*Similar look, not the original work. Photo: [Rémi METIN](https://unsplash.com/photos/close-up-of-intricate-brain-coral-texture-W3sIGCvXRok) on [Unsplash](https://unsplash.com/license).*

## The idea

Differential growth is a model from morphogenesis. Tissue that grows faster than its surroundings, or faster than its own boundary, has to buckle and fold. Leaves, flower petals, walnuts, cabbage layers and intestines work this way ([Inconvergent](https://inconvergent.net/generative/differential-line)).

In 2D the model becomes a closed line of nodes. Each node is pulled toward its two neighbours, pushed away from every node nearby, and new nodes are inserted where an edge gets too long ([Inconvergent](https://inconvergent.net/2016/shepherding-random-growth)). No collision detection is needed. The repulsion field alone keeps the line from crossing itself ([Inconvergent](https://inconvergent.net/generative/differential-line)).

On a club screen it reads as something alive. The growth fronts push slowly outward, the folds fold again, and the image gets denser at every scale. A beat can trigger a growth burst, a break can freeze the form like a fossil, and the next phrase starts a new seed.

## Origins and references

- **Differential Line**, Inconvergent: closed loops grown by node insertion. One large curvature-weighted image took about 40 hours to compute ([Inconvergent](https://inconvergent.net/generative/differential-line)). The author's first attempt grew from a randomised Koch snowflake and failed. Months later came the idea to let the nodes move relative to each other, like pearls on a string. A companion essay describes stroking along the outline instead of filling it ([Shepherding Random Growth](https://inconvergent.net/2016/shepherding-random-growth)).
- **Floraform**, Nervous System (Jessica Rosenkrantz and Jesse Louis-Rosenberg), 2016: a simulated, differentially growing elastic surface, a "digital garden". It was nominated for the S+T+ARTS Prize ([STARTS Prize](https://starts-prize.aec.at/floraform)) and shown at Ars Electronica 2016 ([Ars Electronica archive](https://webarchive.ars.electronica.art/festival/2016/radicalatoms/en/index.html%3Fp=2303.html)). The surfaces became 3D-printed sculptures and jewellery. Starting shape, spatial growth signal and body-contact constraints steer the result. Celosia cristata, kale, lettuce and sea slugs were inspirations ([Parametric House](https://parametrichouse.com/differential-growth-2)).
- **Cellular Forms**, Andy Lomas, 2014: growth-rule simulations that aim at archetypal forms shared across nature ([SIGGRAPH History Archive](https://history.siggraph.org/experience/cellular-forms-an-artistic-exploration-of-morphogenesis-by-lomas)).
- **Differential Line Growth** by SHISHKOVDIMA, a Houdini scene rendered in Octane, 2016 ([SideFX Gallery](https://www.sidefx.com/gallery/differential-line-growth)), and **Nymph Growth** by PHOEHSL, 2018, a variation with VDB processing ([SideFX Gallery](https://www.sidefx.com/gallery/nymph-growth/)).
- Teaching and tools: the Entagma Houdini tutorial, August 2016 ([Entagma](https://entagma.com/differential-line-growth/)), a Houdini Vellum tutorial by Junichiro Horikawa, 2021 ([SideFX](https://www.sidefx.com/tutorials/houdini-algorithmic-live-differential-growth-with-vellum/)), and AlgoMesh's free Cinema 4D add-on, 2026 ([Digital Production](https://digitalproduction.com/2026/03/03/cinema-4d-plugin-for-organic-line-growth-hits-the-web.md)).

## Visual language

- A single continuous outline that wrinkles into labyrinth, brain, coral or kale-edge patterns, dense and self-similar at every scale.
- Two readings of one simulation. **Line**: a thin plotter, neon or oscilloscope stroke. **Fill**: the inside of the loop as a solid, leaf-like or cell-like body with a glowing rim. Painting the curve's position over time gives a third, textural result ([Inconvergent](https://inconvergent.net/generative/differential-line)).
- Motion is slow, organic and pushing. Fresh growth glows warm white and coral at the fronts. Older folds cool to teal and fade back.
- Strong contrast: bright line on true black. The mood is a petri dish on a 10 m wall.
- Palette: black `#000000`, old growth `#0E3B43`, mature teal `#0FB5A6`, young coral `#FF5A4E`, front highlight `#FFE3C2`. Fill, if used, runs dark plum to wine (`#2A0F2E` to `#6B1F3A`) at low luma.

## See it

- [Inconvergent, Differential Line](https://inconvergent.net/generative/differential-line) — animations of uniform and curvature-weighted growth plus a large final image.
- [Entagma, Differential Line Growth](https://entagma.com/differential-line-growth/) — Houdini tutorial page with an embedded video of the effect.
- [SideFX Gallery, Differential Line Growth](https://www.sidefx.com/gallery/differential-line-growth) — rendered 3D version by SHISHKOVDIMA.
- [SideFX Gallery, Nymph Growth](https://www.sidefx.com/gallery/nymph-growth/) — Vimeo piece, line growth with VDB processing.
- [Nervous System Floraform at Parametric House](https://parametrichouse.com/differential-growth-2) — Floraform jewellery and prints showing ruffled growth.

## Code design

The design follows Inconvergent's rules ([Inconvergent](https://inconvergent.net/2016/shepherding-random-growth)). Per node and step: attraction to the midpoint of its two neighbours, rejection from all nodes within radius R, and a split when an edge exceeds a maximum length. Extra random splits are weighted by curvature and by a per-node growth value. A cap on the node count freezes the form and cues the reseed. Because length grows inside a fixed container, the line must fold. R sets fold width, and Lmax/R sets smooth (0.4) versus jagged (1.0).

Resolume cannot insert nodes or search neighbours in its effects, so the sim runs outside (Rust, TouchDesigner, Godot or UE) and Arena composites it. All-pairs rejection dies at about 2k nodes, so a uniform grid with cell size R is needed, visiting 3×3 cells only. Keep the loop ordered on CPU, or draw separate segments on GPU, which need no order.

=== "Resolume Wire"
    Wire handles the post stage, not the sim.

    - Spout Receiver (`DG_Line`) into an ISF node with a persistent buffer for trails (`out = max(prev * decay, line)`), then Bloom or a blur plus add chain, then a Mix with a second Spout Receiver (`DG_Fill`).
    - A second output sends the line as alpha matte for an Arena mask layer.
    - Exposed: `trails`, `bloom`, `fill`, `lineGain`, `hueRotate`.
    - `growth`, `fold`, `wobble`, `jag` and `reseed` go out from Wire as OSC to the sim app, so one dashboard drives both.
    - In Arena: black solid, `DG_Fill` clip (Alpha, fader default 0), `DG_Line` clip in Add with Feedback, Bloom (threshold about 70 %) and Levels as black crush. A slow group scale of 100 to 115 % over 16 bars gives the dive.
    - Fallback with no external app: an ISF "fake growth" effect using iso-lines of domain-warped fbm. It looks similar but has no true growth, so call it a lookalike.

=== "Unreal Engine 5.7"
    Recommended: the sim runs in C++ (or the external Rust app) on the CPU at a fixed 60 Hz with a uniform grid, 20k to 40k nodes. Each step pushes positions and ages into a Niagara system through the array data interfaces.

    - `NS_DiffGrowth`: a GPU emitter reads the arrays by particle index. A Ribbon Renderer with link order along the loop draws the line, 0.15 to 0.5 cm wide. Ribbon ID is the loop number for multi-seed.
    - `M_DGLine`: Unlit, Additive, emissive gradient ramp sampled by normalised age, emissive strength 3 to 8 so bloom catches the front. A second sprite renderer adds sparks on nodes younger than 0.3 s.
    - Post Process Volume: bloom intensity 1.5, threshold 1.0, fixed exposure, no auto exposure, film grain 0.02.
    - Remote Control preset: `Growth`, `FoldRadius`, `Wobble`, `Jag`, `Freeze`, `Reseed`, `HueShift`, `FillAmount`, bound to OSC (`/dg/growth` etc.) and MIDI.
    - Output: Spout with alpha to Resolume, NDI for collaborators.
    - A fully GPU variant with Niagara's Neighbor Grid 3D and simulation stages is possible. Insertion and ribbon order are hard there, so it is only worth it beyond 50k nodes.

=== "GODOT"
    - Sim: a Godot 4 compute shader through `RenderingDevice`, or a Rust GDExtension (godot-rust) on the CPU. Plain GDScript manages only about 2 to 3k nodes, enough for a sketch.
    - Render: a `MultiMeshInstance2D` with one quad per segment and a `canvas_item` shader for anti-aliasing and the age ramp.
    - Trails: a `SubViewport` with Clear Mode Never, or two in ping-pong, running `max(prev * decay, line)`, shown in Add.
    - Fill: `Polygon2D` up to about 10k points.
    - Exposed: `growth_rate`, `repel_radius`, `noise_amp`, `split_ratio`, `trail_decay`, `line_width`, `hue_shift`, `fill_amount`, `reseed()`, `freeze`. Drive from `InputEventMIDI` or an OSC addon, and send out via a Spout GDExtension on Windows.

## On stage

**Audio.**

- Kick: growth burst times 4 for about 120 ms, container radius down 4 % and eased back, front flash.
- Bass level: fold radius plus or minus 20 %, so folds breathe. Release at least 300 ms, or the whole form shivers.
- Mids: split into 8 to 16 bands around the loop, one per sector, so only loud sectors grow and the form gets lopsided lobes.
- Hi-hats: wobble plus 0.1 and spark opacity.
- Never map audio straight to step size or maximum edge length. Nodes tunnel through each other and the line tangles.

**MIDI (KeyStep 37 / BeatStep Pro).**

| control | parameter |
|---------|-----------|
| knob 1 | growth |
| knob 2 | fold (rejection radius) |
| knob 3 | wobble |
| knob 4 | jag |
| knob 5 | trails |
| BeatStep Pro pads | reseed (quantised to the next bar), freeze toggle, fill fade over 1 beat, three seed shapes |

**Phrase.** Grow 8 bars, hold or slow for 4, dissolve for 2, reseed on the downbeat with a circle, the logo outline or 3 to 7 small loops. On the drop, reseed with 5 loops and run growth at maximum for 2 bars. On a break, freeze and let trails decay so only the crisp fossil remains. On the build, unfreeze while noise rises.

**Layering.** The line works over any footage. As alpha it is a mask (footage above in Mask blend) or, blurred 8 px, a displacement source for other layers. Rotate the palette hue by 30 to 60 degrees on every new seed.

**Tips.** Keep average picture level under about 25 % on LED walls and never invert to ink on paper. Use 3 to 4 px lines on coarse walls. On 32:9 strips use an elliptical container and seed several loops along the long axis. Run a fixed 60 Hz timestep and skip substeps on frame drops. Send premultiplied alpha over Spout to avoid dark fringes. Reseed instead of letting a form grow forever. A slow zoom hides the late-cycle stall.

## Variations

1. Open line, or several loops seeded from text or logo outlines, so the 1000a mark wrinkles into coral.
2. Audio-driven growth signal around the loop, compare the spatial growth signal in Floraform ([Parametric House](https://parametrichouse.com/differential-growth-2)).
3. A moving container, a circle that pulses with the kick, or any alpha mask, so the folds compress against it.
4. Age colouring and trails, history left as plotter-like strokes.
5. A 3D surface version in UE5 Niagara, or sent via Spout to Resolume, rendered as a glowing ribbon.
6. Mask mode: growth follows the brightness of an input texture such as a logo or a dancer's silhouette over NDI.

## Did you know?

- The differential line algorithm needs no collision detection, only local attraction and repulsion ([Inconvergent](https://inconvergent.net/generative/differential-line)).
- One large Inconvergent curvature-weighted piece took about 40 hours to compute ([Inconvergent](https://inconvergent.net/generative/differential-line)).
- Floraform started from an unusual flower, Celosia cristata, and drew on 19th-century zoetropes for animated physical prints. The first sculptures were made for the "Growing Objects" exhibition at Stony Brook University ([Parametric House](https://parametrichouse.com/differential-growth-2)).
- A free Cinema 4D differential line growth add-on appeared in March 2026 ([Digital Production](https://digitalproduction.com/2026/03/03/cinema-4d-plugin-for-organic-line-growth-hits-the-web.md)).

## Sources

- [Inconvergent, Differential Line](https://inconvergent.net/generative/differential-line)
- [Inconvergent, Shepherding Random Growth](https://inconvergent.net/2016/shepherding-random-growth)
- [STARTS Prize, Floraform](https://starts-prize.aec.at/floraform)
- [Ars Electronica archive, Radical Atoms 2016](https://webarchive.ars.electronica.art/festival/2016/radicalatoms/en/index.html%3Fp=2303.html)
- [Parametric House, Differential Growth](https://parametrichouse.com/differential-growth-2)
- [Entagma, Differential Line Growth](https://entagma.com/differential-line-growth/)
- [SideFX Gallery, Differential Line Growth](https://www.sidefx.com/gallery/differential-line-growth)
- [SideFX Gallery, Nymph Growth](https://www.sidefx.com/gallery/nymph-growth/)
- [SideFX, Differential Growth with Vellum](https://www.sidefx.com/tutorials/houdini-algorithmic-live-differential-growth-with-vellum/)
- [Digital Production, Cinema 4D plugin](https://digitalproduction.com/2026/03/03/cinema-4d-plugin-for-organic-line-growth-hits-the-web.md)
- [SIGGRAPH History Archive, Cellular Forms](https://history.siggraph.org/experience/cellular-forms-an-artistic-exploration-of-morphogenesis-by-lomas)
- [Unsplash, brain coral photo](https://unsplash.com/photos/close-up-of-intricate-brain-coral-texture-W3sIGCvXRok)
