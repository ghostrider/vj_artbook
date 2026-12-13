# Fractal Flames and Electric Sheep — research

## Origin
Fractal flames are a kind of iterated function system (IFS) fractal created by Scott Draves in 1992. He released the code as open source, and it was later ported to Adobe After Effects and the Apophysis editor ([Wikipedia: Fractal flame](https://en.wikipedia.org/wiki/Fractal_flame)). Electric Sheep followed in 1999. Draves named it after Philip K. Dick's novel *Do Androids Dream of Electric Sheep?*. It renders flames on idle computers around the world and evolves them by audience vote ([Wikipedia: Electric Sheep](https://en.wikipedia.org/wiki/Electric_Sheep)). The formal paper is Draves and Reckase, *The Fractal Flame Algorithm* ([flam3.com PDF](https://flam3.com/flame_draves.pdf)).

## Key works and artists
- **Electric Sheep**, Scott Draves (founder), 1999 to today. A collaborative artwork run by thousands of volunteers. Sleeping computers share the work of rendering morphing "sheep", and viewers vote with the keyboard ([electricsheep.org](https://electricsheep.org)). It has been shown at MoMA, LACMA, ZKM Karlsruhe and the Museum of the Moving Image, and won an Honorable Mention at Prix Ars Electronica ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)).
- **Dreams in High Fidelity**, Scott Draves, from 2005. A 24" x 42" "painting that evolves": a small computer drives a large HD display with non-repeating morphing animation. Edition of four. The artist picked favourite sheep and re-rendered them at high fidelity ([SIGGRAPH History Archive](https://history.siggraph.org/?p=9933)).
- **Apophysis**: open-source flame editor, plus the GIMP and After Effects ports, which made flames a popular still-image art form ([Wikipedia: Fractal flame](https://en.wikipedia.org/wiki/Fractal_flame)).
- **cuburn**, Steven Robertson: CUDA flame renderer built for animation, with spline-based parameter animation and a claimed speed-up of up to 100x over CPU ([GitHub](https://github.com/stevenrobertson/cuburn)).
- **GPU nonlinear IFS**, Orion Lawlor, 2011: renders animated nonlinear fractals in real time, with open-source code and a WebGL port called "Ablaze" ([project page](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/)).

## How it works
- Start at a random point. Repeatedly pick one of several functions by weight and apply it. Each function is an affine transform followed by a nonlinear "variation" (sinusoidal, spherical and so on). Every visited point goes into a histogram ([Wikipedia](https://en.wikipedia.org/wiki/Fractal_flame)).
- Each function has a colour index. Colour is blended along the path the point took, rather than set by density ([Wikipedia](https://en.wikipedia.org/wiki/Fractal_flame)).
- Display uses log-density tone mapping: brightness follows the logarithm of the hit count, so sparse wisps stay visible next to dense cores. Gamma is typically about 2.2 and can go up to 4 ([paper](https://flam3.com/flame_draves.pdf)).
- Density estimation blurs sparsely sampled regions and leaves well-sampled ones sharp ([Wikipedia](https://en.wikipedia.org/wiki/Fractal_flame)).
- The paper documents 49 variations, 93 parameters per function including post transform, and a final transform that acts like a nonlinear camera outside the iteration loop. Symmetry (rotation, mirror, snowflake) comes from extra weighted functions ([paper](https://flam3.com/flame_draves.pdf)).
- Electric Sheep treats the parameters as a genome and breeds popular animations by crossover and mutation. The server drops sheep with negative or no votes ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)).

## Visual language
Glowing, feathery, smoke-like filaments on black. Spiral and vortex structures, mirrored or radial symmetry, and soft gradients where colour paths mix. The log tone map gives deep contrast between a bright core and faint halo. Slow continuous morphing between forms reads as organic, "alive" and dreamlike. Viewer ratings peak at intermediate fractal dimension, so neither the sparsest nor the busiest flames are liked best ([Sprott et al.](https://sprott.physics.wisc.edu/pubs/paper303.htm)).

## Live potential
- **Kick**: pulse the weight of one function, or a scale or rotation of its affine transform, for a punch and decay.
- **Bass**: drive a variation amount (for example spherical or swirl) or the final transform's scale for a breathing form.
- **Hi-hats**: brightness/gamma flicker, or palette index offset steps.
- **BPM**: loop a continuous rotation of the affine matrices over 1, 2 or 4 bars. Snap a genome jump to the downbeat, with a crossfade of parameters across 1 to 2 beats.
- **MIDI faders (KeyStep/BeatStep)**: variation weights, symmetry order, palette, zoom, histogram decay for trails.
- **Layering**: flames sit on black, so use Add or Screen over footage, or use them as luma matte or displacement source for other layers. Feed via Spout/NDI to Resolume.
- **Rendering**: classic flame rendering needs many samples, and Electric Sheep frames take about one CPU-hour each ([SIGGRAPH](https://history.siggraph.org/?p=9933)). Live use needs a GPU or point-cloud approach, as in Lawlor's and cuburn's work ([Lawlor](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/), [cuburn](https://github.com/stevenrobertson/cuburn)). In Unreal, a Niagara particle system (millions of GPU particles run through the chaos game) is a natural fit, which is a design idea rather than a sourced fact.
- **Boring when**: parameters morph at one slow speed, one palette and no hard changes. The remedy is the BPM-synced jump plus fast and slow layers.

## Variations
1. **Pre-rendered flock as clips**: render a library of sheep or custom genomes to loops (DXV/HAP) and trigger them in Resolume.
2. **Live GPU flame in Unreal/TouchDesigner**: transform parameters on MIDI, output via Spout.
3. **Genome jump on the beat**: crossfade between two stored genomes on every bar, using a BeatStep Pro pattern as the "gene" step.
4. **Flame as modulation source**: use it as displacement or matte on live footage so footage gets feathered, smoky edges.
5. **Audience vote**: let the crowd vote on sheep for the next set, as Electric Sheep itself does.

## Facts
- Electric Sheep's genome is about 130 parameters according to Wikipedia ([source](https://en.wikipedia.org/wiki/Electric_Sheep)) and about 240 floating-point numbers according to the SIGGRAPH archive ([source](https://history.siggraph.org/?p=9933)).
- The Dreams in High Fidelity library holds about 55 GB of 1280x720 video in 1,000 thirty-second clips, sequenced in real time ([SIGGRAPH](https://history.siggraph.org/?p=9933)).
- Electric Sheep grew to over 500,000 active monthly users and runs on Linux, macOS, Windows, Android and iOS ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)).
- Computer-generated sheep are CC-BY-NC and hand-made parameters are CC-BY ([Wikipedia](https://en.wikipedia.org/wiki/Electric_Sheep)). Check the [licence page](https://electricsheep.org/license/) before using sheep clips in a show.
- Flames are the same algorithm as the open-source flam3 renderer. A GIMP plugin exists ([Wikipedia](https://en.wikipedia.org/wiki/Fractal_flame)).
- The flame paper's Figure 4 used 9.2 million samples on a 900x900 grid ([paper](https://flam3.com/flame_draves.pdf)).

## Visual references
- [Electric Sheep](https://electricsheep.org) — official project page with downloads and the idea of the evolving flock.
- [Dreams in High Fidelity, SIGGRAPH archive](https://history.siggraph.org/?p=9933) — description of the "evolving painting" built on flames.
- [Lawlor, real-time GPU nonlinear IFS](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/) — real-time animating fractals with code and a WebGL port.

## Lead image
NONE. The Wikimedia Commons file pages and API could not be opened in this session, so no licence could be verified.

## Quotation images
none

## Sources
- [Wikipedia: Fractal flame](https://en.wikipedia.org/wiki/Fractal_flame)
- [Wikipedia: Electric Sheep](https://en.wikipedia.org/wiki/Electric_Sheep)
- [Draves and Reckase, The Fractal Flame Algorithm](https://flam3.com/flame_draves.pdf)
- [electricsheep.org](https://electricsheep.org)
- [SIGGRAPH History Archive, Dreams in High Fidelity](https://history.siggraph.org/?p=9933)
- [Sprott et al., aesthetics and fractal dimension of Electric Sheep](https://sprott.physics.wisc.edu/pubs/paper303.htm)
- [Lawlor, GPU nonlinear IFS](https://www.cs.uaf.edu/%7Eolawlor/2011/gpuifs/)
- [cuburn](https://github.com/stevenrobertson/cuburn)
