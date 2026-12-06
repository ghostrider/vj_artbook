# Differential Growth Curves — research

## Origin
Differential growth is a model from morphogenesis: tissue that grows faster than its surroundings or its own boundary has to buckle and fold. Nature examples are leaves, flower petals, walnuts, cabbage layers and intestines ([Inconvergent, Differential Line](https://inconvergent.net/generative/differential-line)).

Three creative-coding lineages matter here:
- Andy Lomas, "Cellular Forms: an Artistic Exploration of Morphogenesis" (2014), growth-rule simulations that aim at archetypal forms shared across nature ([SIGGRAPH History Archive](https://history.siggraph.org/experience/cellular-forms-an-artistic-exploration-of-morphogenesis-by-lomas)).
- Nervous System (Jessica Rosenkrantz and Jesse Louis-Rosenberg), Floraform: a simulated differentially growing elastic surface, described as a "digital garden", nominated for the 2016 S+T+ARTS Prize ([STARTS Prize](https://starts-prize.aec.at/floraform)) and shown at Ars Electronica 2016 ([Ars Electronica archive](https://webarchive.ars.electronica.art/festival/2016/radicalatoms/en/index.html%3Fp=2303.html)).
- The "differential line" algorithm in 2D, written up on Inconvergent. The author says the first attempt grew from a randomised Koch snowflake and failed. About six months later came the insight to add nodes as in the snowflake but let them move relative to each other, like pearls on a string ([Inconvergent](https://inconvergent.net/generative/differential-line)). It was then taught widely as a Houdini tutorial by Entagma in August 2016 ([Entagma](https://entagma.com/differential-line-growth/)).

## Key works and artists
- **Floraform**, Nervous System, 2016: growing surfaces turned into 3D-printed sculptures and jewellery. Starting shape, spatial growth signal and body-contact constraints steer the result. It was inspired by Celosia cristata, kale, lettuce and sea slugs ([Parametric House / Nervous System](https://parametrichouse.com/differential-growth-2)).
- **Differential Line**, Inconvergent: closed loops grown by node insertion, with a large curvature-weighted image that took about 40 hours to compute ([Inconvergent](https://inconvergent.net/generative/differential-line)). A companion essay describes stroking along the outline instead of filling it ([Shepherding Random Growth](https://inconvergent.net/2016/shepherding-random-growth)).
- **Cellular Forms**, Andy Lomas, 2014 ([SIGGRAPH History Archive](https://history.siggraph.org/experience/cellular-forms-an-artistic-exploration-of-morphogenesis-by-lomas)).
- **Differential Line Growth** by SHISHKOVDIMA, Houdini scene rendered in Octane, 2016 ([SideFX Gallery](https://www.sidefx.com/gallery/differential-line-growth)), and **Nymph Growth** by PHOEHSL, 2018, a variation with VDB processing ([SideFX Gallery](https://www.sidefx.com/gallery/nymph-growth/)).
- Tooling: AlgoMesh's free Cinema 4D add-on, Differential Line Growth, 2026 ([Digital Production](https://digitalproduction.com/2026/03/03/cinema-4d-plugin-for-organic-line-growth-hits-the-web.md)), and a Houdini Vellum tutorial by Junichiro Horikawa, 2021 ([SideFX](https://www.sidefx.com/tutorials/houdini-algorithmic-live-differential-growth-with-vellum/)).

## How it works
Each point is a node on a line or closed loop. Per frame ([Inconvergent](https://inconvergent.net/2016/shepherding-random-growth)):
1. Attraction: each node is pulled toward its two neighbours to keep the line connected and reasonably tight.
2. Rejection: every node is pushed away from all other nodes within a set radius, so the line avoids crowding.
3. Splitting: when an edge gets too long, a node is inserted at its midpoint. Growth can also split random edges, or favour edges at high curvature (probability roughly 1 minus the absolute dot product of neighbouring edge directions).

Main parameters: insertion intensity (growth rate), minimum edge length, rejection distance. There is no collision detection. The line is kept apart only by the repulsion field. Because the length keeps growing inside a fixed region, it must fold. Houdini versions drive growth with a noise field and the Point Relax SOP ([Entagma](https://entagma.com/differential-line-growth/)).

## Visual language
- Single continuous outline that wrinkles into labyrinth, brain, coral or kale-edge patterns, dense and self-similar at every scale.
- Two readings: the outline as a thin line (plotter, neon, oscilloscope feel) or the filled shape (cell, leaf, jewellery). Painting the curve's position over time gives a different, textural result ([Inconvergent](https://inconvergent.net/generative/differential-line)).
- Motion is slow, organic, pushing growth fronts. It reads as something alive, not as a loop.
- Works well in strong contrast: bright line on black, or two inks.

## Live potential
(Design proposals, not sourced claims.)
- Kick: trigger a growth burst (raise insertion intensity for a few frames). Bass: modulate rejection radius, so folds swell and relax. Hi-hats: small noise jitter on node positions or flash on newly inserted nodes.
- BPM: sync a cycle of growth (grow 8 bars), freeze, then shrink or re-seed on the downbeat. Growth should be rhythmic, not constant.
- MIDI faders: repulsion radius, growth rate, noise amount, line thickness, colour by age or curvature. A fader for max edge length changes smooth versus jagged.
- Layering: line-only output on alpha works over any footage or as a mask or displacement source for other layers. Feed it into feedback, blur plus threshold or a fill layer with Resolume blend modes.
- Runs in real time only up to a point count (all-pairs repulsion is quadratic), so a spatial grid, GPU compute or Niagara is needed. Cap the nodes and restart when full.
- Boring risks: a loop that fills the screen and just stalls; fix by seeding multiple loops, resetting on phrase boundaries, and keeping a slow camera zoom or a moving boundary.

## Variations
1. Open line or several loops seeded from text or logo outlines, so the 1000a mark wrinkles into coral.
2. Growth signal from audio: bass spectrum mapped around the loop, so only some sectors grow (compare the spatial growth signal in Floraform).
3. Constrained container: grow inside a moving mask (circle that pulses with the kick), so the folds compress against it.
4. Age colouring and trailing: colour by node age, leave history trails as plotter-like strokes.
5. 3D surface version in UE5 Niagara or with Spout out to Resolume, rendered as a glowing ribbon.

## Facts
- The differential line algorithm needs no collision detection, only local attraction and repulsion ([Inconvergent](https://inconvergent.net/generative/differential-line)).
- One large Inconvergent curvature-weighted piece took about 40 hours to compute ([Inconvergent](https://inconvergent.net/generative/differential-line)).
- Floraform started from an unusual flower, Celosia cristata, and used 19th-century zoetropes as an inspiration for animated physical prints ([Parametric House](https://parametrichouse.com/differential-growth-2)).
- The first Floraform sculptures were made for the "Growing Objects" exhibition at Stony Brook University ([Parametric House](https://parametrichouse.com/differential-growth-2)).
- The Entagma Houdini tutorial dates from 22 August 2016 and calls the effect a classic ([Entagma](https://entagma.com/differential-line-growth/)).
- A free Cinema 4D differential line growth add-on appeared in March 2026 ([Digital Production](https://digitalproduction.com/2026/03/03/cinema-4d-plugin-for-organic-line-growth-hits-the-web.md)).

## Visual references
- [Inconvergent, Differential Line](https://inconvergent.net/generative/differential-line) — animations of uniform and curvature-weighted growth plus a large final image.
- [Entagma, Differential Line Growth](https://entagma.com/differential-line-growth/) — Houdini tutorial page with an embedded video of the effect.
- [SideFX Gallery, Differential Line Growth](https://www.sidefx.com/gallery/differential-line-growth) — rendered 3D version by SHISHKOVDIMA.
- [SideFX Gallery, Nymph Growth](https://www.sidefx.com/gallery/nymph-growth/) — Vimeo piece, line growth with VDB processing.
- [Nervous System Floraform at Parametric House](https://parametrichouse.com/differential-growth-2) — Floraform jewellery and prints showing ruffled growth.

## Lead image
- kind: similar
- image_url: https://images.unsplash.com/photo-1762336219274-3daf871ae18c?w=1400
- page_url: https://unsplash.com/photos/close-up-of-intricate-brain-coral-texture-W3sIGCvXRok
- shows: close-up of brain coral texture (Saint-Barthélemy), the labyrinthine folds differential growth produces
- author: Rémi METIN (https://unsplash.com/@rems99)
- license: Unsplash License, https://unsplash.com/license

## Quotation images
none

## Sources
- https://starts-prize.aec.at/floraform
- https://webarchive.ars.electronica.art/festival/2016/radicalatoms/en/index.html%3Fp=2303.html
- https://inconvergent.net/2016/shepherding-random-growth
- https://inconvergent.net/generative/differential-line
- https://parametrichouse.com/differential-growth-2
- https://entagma.com/differential-line-growth/
- https://www.sidefx.com/gallery/differential-line-growth
- https://www.sidefx.com/gallery/nymph-growth/
- https://www.sidefx.com/tutorials/houdini-algorithmic-live-differential-growth-with-vellum/
- https://digitalproduction.com/2026/03/03/cinema-4d-plugin-for-organic-line-growth-hits-the-web.md
- https://history.siggraph.org/experience/cellular-forms-an-artistic-exploration-of-morphogenesis-by-lomas
- https://unsplash.com/photos/close-up-of-intricate-brain-coral-texture-W3sIGCvXRok
