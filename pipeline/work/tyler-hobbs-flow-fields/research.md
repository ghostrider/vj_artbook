# Flow Field Curves — research

## Origin
Flow-field drawing is a creative-coding technique, not a movement with one inventor. Its basic ingredient, smooth gradient noise, comes from Ken Perlin, who received a 1997 Academy technical achievement award for Perlin Noise, a way to give computer-generated surfaces natural-looking texture ([Perlin, oscar page](https://cs.nyu.edu/~perlin/doc/oscar.html)). Tyler Hobbs published the essay "Flow Fields" on 2020-02-03 ([Hobbs](https://tylerxhobbs.com/words/flow-fields)). It describes a method he had used for years, with examples dated 2018 and 2019. Fidenza (June 2021), a series of 999 works built on a flow-field algorithm, made the look famous ([Hobbs, Fidenza](https://tylerxhobbs.com/fidenza); [Toledo Museum](https://infiniteimages.toledomuseum.org/artwork/fidenza-871)). Hobbs says he drew on natural systems such as forest growth and geology ("wild, but there are rules"), and that a mural algorithm was a precursor to Fidenza ([Art Blocks interview](https://artblocks.io/article/in-conversation-with-tyler-hobbs-on-fidenza)).

## Key works and artists
- **Tyler Hobbs, "Flow Fields" essay and works** (Unfenced Existence 2018, Fragments of Thought D 2018, Loxodography 2019, Mirror Removal #5 2019 and others), the clearest account of the technique ([Hobbs](https://tylerxhobbs.com/words/flow-fields)).
- **Fidenza, Tyler Hobbs, 2021**: 999 outputs. Thick curved bands that never overlap, with probabilistic palettes. Variation covers seven scales, turbulence from none to high, and collision modes ([Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)).
- **Fidenza #871 at the Toledo Museum of Art**, shown in "Infinite Images: The Art of Algorithms" (July to November 2025) ([Toledo Museum](https://infiniteimages.toledomuseum.org/artwork/fidenza-871)).
- **Dean Cheesman, flow field particle system in TouchDesigner TOPs**, a tutorial for a GPU version ([Derivative](https://derivative.ca/community-post/tutorial/flow-field-particle-system-tops/69679)).
- **Daniel Shiffman, Coding Challenge #24, Perlin Noise Flow Field** (p5.js), the standard teaching version ([The Coding Train](https://TheCodingTrain.com/challenges/24-perlin-noise-flow-field)).

## How it works
Hobbs's recipe ([essay](https://tylerxhobbs.com/words/flow-fields)):
1. Cover the canvas, plus a margin, with a grid of angles. Grid spacing is about 0.5% of image width.
2. Fill the grid with angles from noise. Perlin noise (0 to 1) is mapped to 0 to 2π. He uses it about 90% of the time and suggests making your own distortion.
3. Pick a start point, look up the nearest angle, step a short distance (about 0.1 to 0.5% of image width), and repeat. This draws one curve.
4. Repeat from many start points (grid, random or circle packing).

A continuous field stops curves from crossing. Rounding angles (multiples of π/4 or π/10) or randomising per row or per vector gives rocky, chaotic, or grid-like results. Extra options: minimum spacing between curves, dots instead of lines, perturbing the grid between rounds, and objects that bend the field.

## Visual language
- Parallel, never-crossing strands that swirl like combed hair, wind-swept grass or contour lines.
- Short curves look furry and keep colour regions separate. Long curves look fluid and blend colours ([Hobbs](https://tylerxhobbs.com/words/flow-fields)).
- Fidenza adds thick ribbon-like bands, split-colour ends, and spiral or sharp-angle regions ([Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)).
- Strong with few colours, high line count, and slow field drift.

## Live potential
These are design suggestions, not claims from the sources.
- **Kick**: snap the angle field to π/4 steps for a beat, or re-seed the noise offset on the downbeat.
- **Bass**: modulate noise scale (low frequency, wide swirls) or field rotation.
- **Hi-hats**: line count or step length, flicker of short curves, dot sparkle.
- **BPM / MIDI faders**: step length, turbulence, curve length, a drift speed locked to tempo, palette select. Controls arrive over OSC/MIDI in Resolume, Wire or UE Niagara.
- **Layering**: use as a mask or displacement map over footage, or as a luma layer in Resolume. Outputs via Spout or NDI.
- **Boring on a big screen**: a static field, uniform thin lines, and one colour. Keep slow evolution plus rhythmic snaps and contrast between regions.

## Variations
- Field drives text or logo outlines: add an object that distorts the grid (Hobbs lists this as a technique).
- Quantised angle field that morphs between smooth and π/4 grid on every drop.
- Fidenza-style thick bands with no-overlap collision, palette changing per bar.
- Dots instead of lines, so lines reveal the field only in a flash.
- Field angles from video luminance, so footage steers the curves.

## Facts
- Hobbs's essay is dated 2020-02-03 ([Hobbs](https://tylerxhobbs.com/words/flow-fields)).
- Fidenza has 999 outputs and was published 2021-06-11 ([Toledo Museum](https://infiniteimages.toledomuseum.org/artwork/fidenza-871); [Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)).
- Fidenza's collision modes are No Overlap, Relaxed and Anything Goes ([Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)).
- Hobbs aimed for acceptable quality in 99% of output while giving the program wide freedom ([Art Blocks interview](https://artblocks.io/article/in-conversation-with-tyler-hobbs-on-fidenza)).
- Perlin noise earned Ken Perlin a 1997 Academy technical achievement award ([Perlin](https://cs.nyu.edu/~perlin/doc/oscar.html)).
- Hobbs says Perlin noise is overdone and recommends building your own distortion ([Hobbs](https://tylerxhobbs.com/words/flow-fields)).

## Visual references
- [Hobbs, Flow Fields essay](https://tylerxhobbs.com/words/flow-fields) — step-by-step images of grids, short and long curves, rounded angles and finished works
- [Hobbs, Fidenza](https://tylerxhobbs.com/fidenza) — the series with scale, turbulence and style variants
- [Fidenza #871, Toledo Museum of Art](https://infiniteimages.toledomuseum.org/artwork/fidenza-871) — a single Fidenza in museum context
- [TouchDesigner flow field particle tutorial](https://derivative.ca/community-post/tutorial/flow-field-particle-system-tops/69679) — a GPU flow-field build (video embedded in the page)

## Lead image
NONE. No free-licence flow-field image could be verified (Commons file pages did not open). Hobbs's works are copyrighted; see Quotation images.

## Quotation images
- Work: Unfenced Existence; artist: Tyler Hobbs; year: 2018; rights holder: Tyler Hobbs; image_url: https://cdn.sanity.io/images/6e7gp05s/production/4a5ade8ad624c193ed742aeaeff912ce40f5d9ab-6000x4500.jpg (use a resized variant, e.g. append `?w=1400`); page_url: https://tylerxhobbs.com/words/flow-fields

## Sources
- [Tyler Hobbs, Flow Fields](https://tylerxhobbs.com/words/flow-fields)
- [Tyler Hobbs, Fidenza](https://tylerxhobbs.com/fidenza)
- [Art Blocks, In conversation with Tyler Hobbs on Fidenza](https://artblocks.io/article/in-conversation-with-tyler-hobbs-on-fidenza)
- [Toledo Museum of Art, Fidenza #871](https://infiniteimages.toledomuseum.org/artwork/fidenza-871)
- [Ken Perlin, Academy award page](https://cs.nyu.edu/~perlin/doc/oscar.html)
- [Derivative, TouchDesigner flow field tutorial](https://derivative.ca/community-post/tutorial/flow-field-particle-system-tops/69679)
- [The Coding Train, Challenge 24](https://TheCodingTrain.com/challenges/24-perlin-noise-flow-field)
