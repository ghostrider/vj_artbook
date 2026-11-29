---
tags:
  - art-history
  - geometry
  - hypercube
  - wireframe
  - computer-art
---

# Manfred Mohr Hypercube Projections

> A few thin white lines on black: the shadow of a cube from a higher dimension, turning until it almost spells a letter.

## The idea

A hypercube in n dimensions has 2^n corners. Its edges join corners that differ in exactly one coordinate. To see it, you rotate it in n-dimensional space and project it down to 2D. Many edges cross and overlap, so the image reads as an ambiguous, sign-like line structure ([artist statement](https://emohr.com/tx101.html)).

Manfred Mohr (born 1938) turned this into a life's work. From 1972-73 he worked only on fixed structures, first the cube, then from 1977/78 the 4D hypercube, and in 1989 he extended it to 5D and 6D ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)). Each work uses only a subset of the structure ([artist statement](https://emohr.com/tx101.html)).

On a club screen the look is the opposite of noise. The screen is true black with a handful of exact lines. Tension comes from what is missing. Rotation is the steady element, and the structure changes only on events: an edge added on the kick, a new subset on the drop.

## Origins and references

- **Manfred Mohr.** He began as an action painter and jazz musician. In the mid-1960s Max Bense and Pierre Barbaud pushed him toward rule-based work, and in 1969 he decided he needed a computer for complex rule sets ([artist statement](https://emohr.com/tx101.html), [Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)). After May 1968 he had computer access at the experimental university at Vincennes ([Vice](https://www.vice.com/en/article/manfred-mohr-these-digital-artworks-depict-the-impossible-to-visualize-hypercube)).
- **Cubic Limit I/II (1973-1977).** Composition rules applied to the cube's 12 edges: adding, logic operations, rotation, overlap, line-by-line transformation between cubes. Plotter drawings and 16mm films ([emohr.com](https://emohr.com/cubic_limit_1.html), [P-161 Cubic Limit, 1973](https://history.siggraph.org/artwork/manfred-mohr-p-161-cubic-limit/)).
- **Cubic Limit film (1973-74).** A big cube rotates and splits into 25 cubes on a 5x5 grid that lose edges until the screen is blank. Then a 4x4 grid where each cube adds edges one by one up to 12 and removes them in random order. Finally one edge per cube flies into place to form a large dashed cube ([film page](https://www.emohr.com/collab-exp/mohr_film1973-1974.html)).
- **Dimensions I (1978-80).** Based on the 4D hypercube. Its graph is the "generator of signs". Structures come from combinatorial selection of lines or diagonal paths between points ([DAM archive](https://dam.org/archive/mohr/1978.htm)).
- **Laserglyphs (1991).** Diagonal paths through the 6D hypercube, laser-cut from steel plates ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)).
- **Artificiata II (2012-15).** For example P1650_C, P1682, P1680-B: a diagonal path through a hypercube of 11 to 15 dimensions, rotated in hyperspace and projected to 2D ([algorithm page](https://emohr.com/www_artif2/algor.html), [Vimeo P1680-B](https://vimeo.com/145443258)). Works are in the Pompidou and V&A ([Vice](https://www.vice.com/en/article/manfred-mohr-these-digital-artworks-depict-the-impossible-to-visualize-hypercube)).

Colour came in 1998, after more than three decades in black and white ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)).

## Visual language

- **Line.** Thin white lines on black, no fill, sparse. The original plotter work was black on white. The shapes are skeletons that nearly read as glyphs.
- **Ambiguity.** The same line set reads as flat or as spatial. Lines slide past each other as the figure turns in the W planes.
- **Rhythm.** The 1973-74 film grids rotate in unison, then randomly. Edges appear one at a time and vanish in random order ([film page](https://www.emohr.com/collab-exp/mohr_film1973-1974.html)).
- **Colour.** Later works put colour fields between horizontal lines, moving slowly with the structure ([algorithm page](https://emohr.com/www_artif2/algor.html)). In our version the lines stay light grey (#EDEDED), and bands use a hard six-colour ramp with no gradients. The palette is ours, not Mohr's.
- **Mood.** Cool, exact, slow, monochrome. No blur, no chromatic aberration. They destroy the exact line quality.

## See it

- [Cubic Limit film page](https://www.emohr.com/collab-exp/mohr_film1973-1974.html) — artist's page for the 1973-74 film (cube breakup, edge-by-edge build), with embedded video and stills
- [Cubic Limit I and II drawings](https://emohr.com/cubic_limit_1.html) — plotter drawings of cube edge subsets, 1973-77
- [Manfred Mohr "P1680-B," 2015 (Vimeo)](https://vimeo.com/145443258) — Artificiata II work from an 11-15 dimension hypercube diagonal path
- [Artificiata II algorithm](https://emohr.com/www_artif2/algor.html) — artist's explanation of path, projection and colour sets
- [Hypercubes / Measure Polytopes / dimensions 4-8 (Vimeo)](https://vimeo.com/282543243) — rotating n-dimensional hypercube projection made in openFrameworks (not Mohr)

## Code design

The generator has two stages. First, build the n-cube graph without storing it: edge index e decodes into direction d and two vertices by bit insertion, so the system scales by changing `n`. An n-cube has n · 2^(n−1) edges (4D: 32, 6D: 192, 8D: 1024, 12D: 24576). Second, rotate all vertices in the n(n−1)/2 Givens planes with fixed pseudo-random weights, then project orthographically to 2D and fit to the shorter screen side. For stage use, keep only the XW, YW, ZW planes on faders plus a slow XY drift. These make the cube turn inside out.

The "cut" is a threshold. Each edge gets a hash rank, and it is visible if the rank is below `density` (the build mode scales it by `build`). This is Mohr's random yes/no switch ([artist statement](https://emohr.com/tx101.html)). The kick raises `build` by one edge, and a new `seed` cuts to a new subset. Path mode walks the graph, flipping a dimension not yet used in the current cycle, our reading of Mohr's rule ([algorithm page](https://emohr.com/www_artif2/algor.html)). Band mode counts projected vertex y-values below each pixel and looks up a palette. Grid mode folds the screen into G x G cells, each with its own subset.

Layer stack: black background, optional colour bands, hypercube lines (Add), optional vertex dots, optional feedback trails (decay 0 is purist), low Bloom (threshold 0.7, intensity 0.4), output via Spout or NDI.

=== "Resolume Wire"
    - Host the same ISF/GLSL shader in Wire's shader node. For n > 6 build line geometry instead. Node names differ between Wire versions, so check the node browser.
    - Logic: BPM input gives beat and bar counters. A counter on the kick (MIDI note in) gives edges shown, divided by edge count gives `build`. A random node seeded on a pad press gives `seed`. A phrase counter every 16 bars steps `dimension` 4, 5, 6, 4.
    - Time × `rotate` drives the XW, YW, ZW angles with phase offsets 0, 0.33, 0.66. Shader output goes to Bloom, then the patch output.
    - Expose `dimension`, `rotate`, `density`, `build`, `width`, `bands` as patch parameters so they appear in Arena for MIDI mapping.
    - In Arena: a black Solid Color layer, the ISF source above it in Add, with low Bloom. Map faders on a Dashboard so they survive clip switches. A white Solid Color layer in Difference mode, triggered as a clip, inverts to black lines on white for a break.
=== "Unreal Engine 5.7"
    - Niagara GPU emitter, one particle per edge, drawn as a stretched sprite, with an orthographic camera. Spawn count is `User.EdgeCount`, and the system resets when `dimension` changes.
    - A Scratch Pad module decodes each edge into vertices a and b, rotates them with the user angles, projects to 2D, and writes position (midpoint), sprite size and alignment (b − a). Visibility scales to 0 when the edge's hash is above `density` · `build`.
    - Sprite Renderer with custom alignment, unlit additive material, emissive #EDEDED. Post Process Volume: Bloom 0.3, threshold 0.7, auto exposure off, no motion blur, vignette or grain.
    - Bands mode is heavier: write projected vertex y-values into a 1D Render Target and count per pixel in a material. Keep n ≤ 8.
    - Remote Control: wrap the parameters in a Blueprint actor, add them to a Remote Control Preset, and bind OSC addresses (e.g. /mohr/density) and MIDI CCs. Send a render target with black background out via Spout or NDI so Resolume can use Add.
=== "GODOT"
    - Simplest path for any n: a Node2D computes vertices on the CPU each frame and calls `draw_multiline` with antialiasing in `_draw()`, plus `queue_redraw()`. 1024 edges (n = 8) is fine. For n = 12 use a MultiMesh with a thin quad per edge.
    - Shader path for n ≤ 6: a ColorRect with a `canvas_item` shader that draws the lines, with projected vertices passed as a uniform array from the script. Bands count `verts[i].y < UV.y` and look up a palette uniform.
    - Feedback: a SubViewport shown through a decay shader using `max(current, prev * decay)`. Post: WorldEnvironment Glow (threshold 0.7, intensity 0.4) with HDR 2D.
    - Drive the exported variables from MIDI with `InputEventMIDI`.

## On stage

**Audio reactivity.** Keep it sparse. The look dies when everything wobbles.

| band | drives | rule |
|------|--------|------|
| Kick | `build` +1 edge, optional flash of the new edge in red for one beat | onset above 1.4 × 1 s average, 120 ms refractory |
| Bass | `rotate` offset up to +0.25 turns/bar on the W planes | attack 50 ms, release 400 ms |
| Low-mids | `density` up to +0.2, slow breathing | attack 100 ms, release 800 ms |
| Hi-hats | path mode: +1 segment. Edge mode: toggle a random edge for 1/16 | onset above 1.6 × average, 60 ms refractory |
| Long RMS | `bands` fade in on quiet passages | RMS below 0.15 for 4 bars gives bands 0.6 |

**MIDI.** Faders or encoders on KeyStep 37 / BeatStep Pro:

| parameter | range | mapping |
|-----------|-------|---------|
| `dimension` | 3–12 (ISF 3–6) | BeatStep Pro encoder, or step on phrase |
| `rotate` | 0–1 turns per bar, default 0.125 | KeyStep mod strip or fader, smoothed 200 ms |
| `density` | 0–1, default 0.6 | fader |
| `build` | 0–1 | kick note adds one edge, a pad resets to 0 |
| `width` | 1–6 px, default 2 | encoder |
| `bands` | 0–1, default 0 | fader, automate to 1 on breaks |

A pad sets a new `seed`, which cuts to a new random subset.

**Timing.** Base rotation is one turn per 8 bars on the W planes, about 15 s per turn at 128 BPM. Rotation is linear and continuous. Plane switches crossfade over one beat. Every 16 bars, climb the dimension (4, 5, 6 in ISF, up to 8–12 in geometry renderers) with the camera static, so only the structure changes.

**Break and drop.** In a break, freeze rotation over 2 bars, fade bands in, and drop `density` to 0.2–0.3 for a sparse glyph. On the drop, cut to grid 1, density 1, full cube, new seed, speed ×2 for one bar. Or let the 5x5 grid reassemble into one large cube over one beat.

**Layering.** Lines on black work as an Add layer over footage or Niagara particles, or as a luma key or mask. Reset feedback to 0 on the drop for a hard, clean cut.

**Performance.**

- Pixel-loop line drawing costs pixels × visible edges. It is fine up to 192 edges (6D), too slow at 1024. Switch to geometry above that, and skip invisible edges early.
- Compute vertices once per frame, not per pixel.
- On LED walls, lines under about 2 px vanish at distance. Set the width relative to output resolution. Keep blacks at true 0, lines at 90–93 % and bands at 70 % brightness.
- On odd aspect ratios (32:9, vertical totems), fit the figure to the shorter axis and use non-square grids.
- Shimmer on thin moving lines is obvious, and so is a frame drop. Lock to wall refresh. Use 16-bit feedback buffers to avoid grey ghosts.

## Variations

1. **Grid breakup.** Copy the 1973-74 film structure live: a 5x5 grid of cubes sheds edges on the kick, then reassembles into one big cube on the drop.
2. **Dimension climb.** Every 16 bars step from 3D to 4D up to 8D, with a static camera so only the projection changes.
3. **Path mode.** Draw a single diagonal path instead of all edges. Each hi-hat extends it by one segment.
4. **Colour-band mode.** From Artificiata: horizontal bands between vertex y-values filled with colour sets, with a fader-switchable palette. A phrase boundary can swap to a 3-colour subset.
5. **Feedback or trails.** Decay trails in Resolume, or edge vertices spawning Niagara particles in UE.

## Did you know?

- Mohr won the Ars Electronica Golden Nica in 1990 and the ACM SIGGRAPH Lifetime Achievement award in 2013 ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)).
- His 1971 show at ARC in Paris is described as the first museum solo show of works entirely computed and drawn by a computer ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)).
- Some projections take months to calculate, and recent work reaches up to 100 dimensions ([Vice](https://www.vice.com/en/article/manfred-mohr-these-digital-artworks-depict-the-impossible-to-visualize-hypercube)).
- His Projections and Dimensions work cycles through 2D to 13D, using each dimension once before repeating, like 12-tone rules ([algorithm page](https://emohr.com/www_artif2/algor.html)).

## Sources

- [Vice, Manfred Mohr hypercube](https://www.vice.com/en/article/manfred-mohr-these-digital-artworks-depict-the-impossible-to-visualize-hypercube)
- [Wikipedia, Manfred Mohr](https://en.wikipedia.org/wiki/Manfred_Mohr)
- [Mohr, artist statement](https://emohr.com/tx101.html)
- [Mohr, Cubic Limit I/II](https://emohr.com/cubic_limit_1.html)
- [Mohr, Cubic Limit film](https://www.emohr.com/collab-exp/mohr_film1973-1974.html)
- [Mohr, Artificiata II algorithm](https://emohr.com/www_artif2/algor.html)
- [Digital Art Museum, Dimensions I](https://dam.org/archive/mohr/1978.htm)
- [SIGGRAPH history, P-161](https://history.siggraph.org/artwork/manfred-mohr-p-161-cubic-limit/)
- [Vimeo P1680-B](https://vimeo.com/145443258)
- [Vimeo hypercube polytopes](https://vimeo.com/282543243)
