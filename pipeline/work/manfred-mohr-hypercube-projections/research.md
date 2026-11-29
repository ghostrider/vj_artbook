# Manfred Mohr Hypercube Projections — research

## Origin
Manfred Mohr (born 1938, Pforzheim) began as an action painter and jazz musician. In the mid-1960s the philosopher Max Bense and the composer Pierre Barbaud pushed him toward systematic, rule-based work, and in 1969 he decided he needed a computer to handle complex rule sets ([artist statement](https://emohr.com/tx101.html), [Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)). After May 1968 he got computer access at the experimental university at Vincennes, where he co-ran a seminar on art and information ([Vice](https://www.vice.com/en/article/manfred-mohr-these-digital-artworks-depict-the-impossible-to-visualize-hypercube)).

From 1972-73 he worked only on fixed structures, first the cube ("Cubic Limit"), then from 1977/78 the 4D hypercube and graph theory. He extended it to 5D and 6D in 1989 ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr), [artist statement](https://emohr.com/tx101.html)). Colour came in 1998, after more than three decades in black and white ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)).

## Key works and artists
- **Cubic Limit I/II (1973-1977)**: rules of composition applied to the cube's 12 edges: adding, logic operations, rotation, overlap, line-by-line transformation between cubes. Plotter drawings plus 16mm films ([emohr.com](https://emohr.com/cubic_limit_1.html), e.g. [P-161 Cubic Limit, 1973](https://history.siggraph.org/artwork/manfred-mohr-p-161-cubic-limit/)).
- **Cubic Limit film (1973-74)**: a big cube rotates and splits into 25 cubes on a 5x5 grid that lose edges until the screen is blank. Then a 4x4 grid where each cube adds edges one by one up to 12 and removes them in random order. Finally one edge per cube flies into place to form a large dashed cube ([emohr.com film page](https://www.emohr.com/collab-exp/mohr_film1973-1974.html)).
- **Dimensions I (1978-80)**: based on the 4D hypercube. Its graph is the "generator of signs". Structures are built by combinatorial selection of lines or by diagonal paths between points ([DAM archive](https://dam.org/archive/mohr/1978.htm)).
- **Laserglyphs (1991)**: diagonal paths through the 6D hypercube, laser-cut from steel plates ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)).
- **Artificiata II (2012-15)**, e.g. P1650_C, P1682, P1680-B: a diagonal path through a hypercube of 11 to 15 dimensions, rotated in hyperspace and projected to 2D ([algorithm page](https://emohr.com/www_artif2/algor.html), [Vimeo P1680-B](https://vimeo.com/145443258)). Works are in the Pompidou and V&A ([Vice](https://www.vice.com/en/article/manfred-mohr-these-digital-artworks-depict-the-impossible-to-visualize-hypercube)).

## How it works
A hypercube in n dimensions has 2^n corners. Its edges connect corners that differ in exactly one coordinate. To see it, you rotate it in n-dimensional space and project it down to 2D. Many edges end up crossing and overlapping, which is why the images read as ambiguous sign-like line structures. Mohr calls them "unstable" signs, and he uses the cube as an "alphabet" ([artist statement](https://emohr.com/tx101.html)).

His recent algorithm: pick a hypercube with random dimension 11 to 15, trace a "diagonal path" (every change of direction passes through one dimension), rotate it in hyperspace, project to 2D. Each vertex y gives a horizontal line. Vertical lines are not drawn but their colour sets are kept ([algorithm page](https://emohr.com/www_artif2/algor.html)). Random decisions act as neutral switching points: yes/no, choice among equal options, or a statistical spread ([artist statement](https://emohr.com/tx101.html)).

Each work uses only a subset of the structure, which is what "cutting into edge subsets" means in practice ([artist statement](https://emohr.com/tx101.html)).

## Visual language
- Thin white (originally black on white, plotter) lines on black, no fill, sparse; skeleton-like shapes that nearly read as letters or glyphs.
- Visual ambiguity: the same line set can read as flat or spatial.
- The 1973-74 film shows strong rhythm: grids of cubes rotating in unison then randomly, edges appearing one at a time, then vanishing in random order ([film page](https://www.emohr.com/collab-exp/mohr_film1973-1974.html)).
- Later works use colour fields between horizontal lines, moving in slow motion with the structure ([algorithm page](https://emohr.com/www_artif2/algor.html)).

## Live potential
These are design ideas, not claims about Mohr's work.
- **Kick**: step the edge count (add one edge per hit, as in his film) or snap to a new rotation plane.
- **Bass**: drive rotation speed or angle in one 4D plane (XW, YW, ZW) smoothly.
- **Hi-hats**: flash or dash single edges, or pick a random edge to drop (his "random yes/no" switch).
- **BPM**: lock a full rotation to 4 or 8 bars; switch dimension 4, 5, 6 ... on phrase boundaries.
- **MIDI faders (KeyStep/BeatStep)**: dimension count, edge subset density, six rotation-plane speeds, line width, perspective strength, number of cube copies on a grid.
- **Layering**: white lines on black make an ideal luma-key or additive layer over footage or Niagara particles. Send via Spout into Resolume.
- **Boring when**: constant uniform rotation, always the full edge set, no change of structure. The strength is in the sparse subset and its cuts.

## Variations
1. **Grid breakup**: copy the 1973-74 film structure live: 5x5 grid of cubes shedding edges on the kick, then reassembling into one big cube on the drop.
2. **Dimension climb**: each 16 bars step from 3D to 4D to ... 8D, keeping the camera static so only the projection changes.
3. **Path mode**: draw a single diagonal path, not all edges, and let a hi-hat extend it by one segment per hit.
4. **Colour-band mode**: from Artificiata, horizontal bands between vertex y-values filled with colour sets, a MIDI-fader switchable palette.
5. **Feedback or trails**: Mohr's lines but with decay trails in Resolume, or edge vertices spawning Niagara particles in UE.

## Facts
- Mohr won the Ars Electronica Golden Nica in 1990 and the ACM SIGGRAPH Lifetime Achievement award in 2013 ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)).
- His 1971 show at ARC in Paris is described as the first museum solo show of works entirely computed and drawn by a computer ([Wikipedia](https://en.wikipedia.org/wiki/Manfred_Mohr)).
- Some of his hypercube projections can take months to calculate, and recent work reaches up to 100 dimensions ([Vice](https://www.vice.com/en/article/manfred-mohr-these-digital-artworks-depict-the-impossible-to-visualize-hypercube)).
- His 1970 title font for the Cubic Limit film was a font he created and programmed himself ([film page](https://www.emohr.com/collab-exp/mohr_film1973-1974.html)).
- The Projections and Dimensions work cycles through 2D to 13D, using each dimension once before repeating, like 12-tone rules ([algorithm page](https://emohr.com/www_artif2/algor.html)).
- Early reception was hostile; he says people threw eggs at him ([Vice](https://www.vice.com/en/article/manfred-mohr-these-digital-artworks-depict-the-impossible-to-visualize-hypercube)).

## Visual references
- [Cubic Limit film page](https://www.emohr.com/collab-exp/mohr_film1973-1974.html) — artist's page for the 1973-74 film (cube breakup, edge-by-edge build), with embedded video and stills
- [Cubic Limit I and II drawings](https://emohr.com/cubic_limit_1.html) — plotter drawings of cube edge subsets, 1973-77
- [Manfred Mohr "P1680-B," 2015 (Vimeo)](https://vimeo.com/145443258) — Artificiata II work from a 11-15 dimension hypercube diagonal path (page showed only a verification gate, title and description confirmed)
- [Artificiata II algorithm](https://emohr.com/www_artif2/algor.html) — artist's explanation of path, projection and colour sets
- [Hypercubes / Measure Polytopes / dimensions 4-8 (Vimeo)](https://vimeo.com/282543243) — rotating n-dimensional hypercube projection made in openFrameworks (not Mohr; page gated, description confirmed)

## Lead image
NONE. Wikimedia Commons could not be opened in this session, so no free licence could be checked. Mohr's own work is under copyright.

## Quotation images
none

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
