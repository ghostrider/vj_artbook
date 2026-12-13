# Karl Sims Genetic Images — research

## Origin
Karl Sims, then at Thinking Machines Corporation, published "Artificial Evolution for Computer Graphics" in *Computer Graphics* vol. 25 no. 4 (SIGGRAPH '91, July 1991). Each image is a Lisp expression that computes a colour per pixel; the user picks favourites from a grid, and the system mutates and mates them ([paper](https://www.karlsims.com/papers/SimsSiggraph91.pdf)). The 1991 animation *Primordial Dance* was made the same way, with the artist selecting and movement coming from interpolating between images ([Sims](https://www.karlsims.com/primordial-dance.html)). In 1993 this became the installation *Genetic Images*, shown at the Centre Pompidou (Paris), Ars Electronica (Linz) and the Interactive Media Festival (Los Angeles) ([Sims](https://karlsims.com/genetic-images.html)). A follow-up paper, "Interactive Evolution of Equations for Procedural Models" (the 1993 text on his site), covers textures, 3D shapes and dynamical systems ([PDF](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).

## Key works and artists
- **Genetic Images (1993)**: 16 screens on an arc; visitors stand on floor sensors in front of the images they like, and the rest are replaced by mutated offspring of the chosen ones ([Sims](https://karlsims.com/genetic-images.html), [Ars Electronica 1993 catalogue](https://webarchive.ars.electronica.art/en/archives/festival_archive/festival_catalogs/festival_artikel.asp%3FiProjectID=8824.html)). It ran on a Connection Machine with 32,768 processors, with software in Starlisp. The computer remembers popular images and can resume from them.
- **Primordial Dance (1991, 1:35)**: abstract animation evolved with human selection ([Sims](https://www.karlsims.com/primordial-dance.html)).
- **Panspermia (1990)**: Connection Machine particle-system video, later used in *Beyond the Mind's Eye* ([Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)). The 1991 paper uses evolved 3D plant structures for it.
- **Evolved Virtual Creatures (1994)**: the same evolutionary idea applied to bodies and brains ([Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)).
- Hobby descendant: a small Android app that builds random math expression trees, inspired by Sims' paper, with eight example images in its README ([GitHub](https://github.com/OleksiyAlsaadi/Evolving_Math_Artwork)).

## How it works
A genotype is a tree of functions, e.g. arithmetic, min/max, sin/cos, `if`, noise, blur, gradient, warp, colour conversion. Leaves are constants, vectors or the variables X and Y. Evaluate the tree for every pixel and you get a picture ([paper](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).

- **Mutation** walks the tree; each node may be replaced by a new random expression, have a constant nudged, change function, be wrapped in a new function, be unwrapped, or be replaced by a copy of another node in the same tree. Shrinking is slightly favoured over growing, and the rate drops for long parents.
- **Mating** is crossover: a random subtree from one parent is swapped into the other. A "genetic cross dissolve" blends two trees with a `dissolve` node whose parameter can be animated.
- **Animation**: add a `Time` input to the expression and vary it smoothly, or cross-dissolve between static textures; "genetic splines" smooth across several genotypes.
- Typical populations are 4 to 20, with one or two picks per generation; images need roughly 10 to 40 generations ([1991 paper](https://www.karlsims.com/papers/SimsSiggraph91.pdf)). Expressions estimated to be too slow are discarded before display.

## Visual language
Abstract, dense, never repeating: warped gradients, folds, marble-like noise, hard colour bands, symmetric ripples, and the odd spiral or fractal when complex numbers are used ([paper](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)). Thumbnails on the artist's page show ice, metal, fire and water textures, grids and pyramids, and black-and-white folds ([Sims](https://karlsims.com/genetic-images.html)). The motion in *Primordial Dance* is a smooth morph between different expressions, not a camera move. The look is a "family": offspring share traits with the parent, so a set of related but different pictures appears together.

## Live potential
This section is the author's design reasoning, not sourced claims.
- **Kick**: trigger a mutation step, so the image jumps to a sibling of the current one. Crossfade over a few frames to avoid hard cuts.
- **Bass / amplitude**: drive a continuous constant inside the tree (a warp amount, a frequency) so the image breathes without changing structure.
- **Hi-hats**: nudge the Time input or the colour-conversion stage.
- **BPM**: one generation per bar; the dissolve parameter ramps over a beat count.
- **MIDI faders**: mutation rate, function-set mask (e.g. only trig and noise), seed, population size, a "pick" button on a KeyStep key to choose which of four candidates survives. A BeatStep Pro pad could mean "revert to the parent".
- **Layering**: use as a displacement or luma-key source over footage; feed the output through feedback or kaleidoscope.
- **Boring risk**: random trees often give flat or noisy images, so filter them (contrast and variance check) before display. Without a selection step the effect drifts into generic noise; keep a lineage so the set can return to a favourite.
- Technically a shader-based tree needs to be compiled per individual; a fixed shader with a small interpreter or a pre-built set of node types picked by uniforms avoids recompiling live.

## Variations
- **Beat-bred lineage**: every bar spawns four children, the next bar plays the one chosen by a key press or by random; a ring buffer keeps the last 16 ancestors.
- **Audio-as-gene**: bands from an FFT become constants inside the tree, so the music itself is part of the genotype.
- **Sims wall**: a 4x4 grid like the original 16 screens, mapped to a multi-screen setup or a Resolume composition, each cell a sibling.
- **Genetic cross dissolve as transition**: use the dissolve node between two scenes instead of a plain crossfade.
- **Colour-locked evolution**: keep the structure free but pin the palette to the set's palette, so the evolved images fit the rest of the show.

## Facts
- Genetic Images ran on a Connection Machine with 32,768 processors ([Ars Electronica 1993 catalogue](https://webarchive.ars.electronica.art/en/archives/festival_archive/festival_catalogs/festival_artikel.asp%3FiProjectID=8824.html)).
- Sims won two Golden Nicas at Ars Electronica, in 1991 and 1992 ([Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)).
- In 1991 Sims wrote that equations can be evolved from scratch in a matter of minutes ([paper](https://www.karlsims.com/papers/SimsSiggraph91.pdf)).
- Animation needs no separate timeline: add Time as a variable of the expression ([paper](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).
- Sims founded GenArts in 1996, which made film and video effects plugins ([Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)).
- The paper lists exact expressions for its figures in an appendix, so looks can be reproduced ([paper](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).

## Visual references
- [Genetic Images, Karl Sims, 1993](https://karlsims.com/genetic-images.html) — header image and ten evolved still thumbnails from the installation.
- [Primordial Dance (1991) on YouTube](https://www.youtube.com/watch?v=tT1CIQIfses) — the evolved animation in motion; channel karlsims (official).
- [Primordial Dance page](https://www.karlsims.com/primordial-dance.html) — the artist's page for the animation.
- [Evolving_Math_Artwork on GitHub](https://github.com/OleksiyAlsaadi/Evolving_Math_Artwork) — screenshots of expression-tree art made with the same principle.
- [Ars Electronica 1993 catalogue entry](https://webarchive.ars.electronica.art/en/archives/festival_archive/festival_catalogs/festival_artikel.asp%3FiProjectID=8824.html) — official description of the installation.

## Lead image
NONE. Wikimedia Commons could not be reached from this environment, so no free-licensed file page was checked, and no Unsplash/Pexels photo resembles the look.

## Quotation images
- Work: *Genetic Images*; artist: Karl Sims; year: 1993; rights holder: Karl Sims (© 1993, all rights reserved; the page has no stated ban on reproduction)
- image_url: https://karlsims.com/genetic-images.jpg
- page_url: https://karlsims.com/genetic-images.html

## Sources
- [Karl Sims, Genetic Images](https://karlsims.com/genetic-images.html)
- [Sims, Interactive Evolution of Equations (1993 text)](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)
- [Sims, Artificial Evolution for Computer Graphics (SIGGRAPH '91)](https://www.karlsims.com/papers/SimsSiggraph91.pdf)
- [Primordial Dance](https://www.karlsims.com/primordial-dance.html)
- [Ars Electronica 1993 catalogue](https://webarchive.ars.electronica.art/en/archives/festival_archive/festival_catalogs/festival_artikel.asp%3FiProjectID=8824.html)
- [Karl Sims, Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)
- [Evolving_Math_Artwork](https://github.com/OleksiyAlsaadi/Evolving_Math_Artwork)
