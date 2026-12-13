---
tags:
  - art-history
  - evolution
  - generative
  - shader
  - computer-art
---

# Karl Sims Genetic Images

> A picture that breeds: every bar the image has a child, and the child melts in as a sibling you have never seen.

## The idea

Every image is a formula. A tree of small functions (arithmetic, sine, noise, hard bands, colour conversion) is evaluated for each pixel, and the result is a colour. Nobody draws the picture. The tree is the picture's genome ([Sims, 1993 text](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).

Karl Sims, then at Thinking Machines Corporation, published the method at SIGGRAPH '91. The user picks favourites from a grid, and the system mutates and mates them ([Sims, SIGGRAPH '91](https://www.karlsims.com/papers/SimsSiggraph91.pdf)). Offspring share traits with their parent, so related but different pictures appear together. Sims wrote that equations can be evolved from scratch in a matter of minutes.

On a club screen this gives a look that never repeats yet always feels like one family. A kick or a bar line triggers a mutation. The wall then morphs into the sibling instead of cutting. Over a set the audience watches a lineage drift from icy folds to molten marble. The motion idea comes from *Primordial Dance*: change by morphing between expressions, not by moving a camera ([Sims](https://www.karlsims.com/primordial-dance.html)).

## Origins and references

- **Artificial Evolution for Computer Graphics (1991)**: Sims' SIGGRAPH paper. Lisp expressions compute a colour per pixel; populations of 4 to 20 images, one or two picks per generation, roughly 10 to 40 generations ([paper](https://www.karlsims.com/papers/SimsSiggraph91.pdf)).
- **Primordial Dance (1991, 1:35)**: abstract animation evolved with human selection ([Sims](https://www.karlsims.com/primordial-dance.html)).
- **Genetic Images (1993)**: an installation of 16 screens on an arc. Visitors stand on floor sensors in front of the images they like, and the rest are replaced by mutated offspring of the chosen ones. Shown at the Centre Pompidou (Paris), Ars Electronica (Linz) and the Interactive Media Festival (Los Angeles) ([Sims](https://karlsims.com/genetic-images.html), [Ars Electronica 1993 catalogue](https://webarchive.ars.electronica.art/en/archives/festival_archive/festival_catalogs/festival_artikel.asp%3FiProjectID=8824.html)). It ran on a Connection Machine with 32,768 processors.

![Evolved still images from the Genetic Images installation](https://karlsims.com/genetic-images.jpg)
*Genetic Images, Karl Sims, 1993. © Karl Sims. Shown as a quotation for reference; source: [karlsims.com](https://karlsims.com/genetic-images.html).*

- **Interactive Evolution of Equations for Procedural Models (1993)**: the follow-up covering textures, 3D shapes and dynamical systems, with the full function list and an appendix of expressions for reproducing the figures ([PDF](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).
- **Panspermia (1990) and Evolved Virtual Creatures (1994)**: the same evolutionary idea applied to particle systems, then to bodies and brains ([Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)).
- **Picbreeder**: a later web-based descendant, with lineages bred by many users ([Huizinga, Stanley, Clune](https://arxiv.org/abs/1704.05143)).
- **Evolving_Math_Artwork**: a small open-source random expression-tree generator inspired by Sims, useful for seeing what raw random trees look like ([GitHub](https://github.com/OleksiyAlsaadi/Evolving_Math_Artwork)).

## Visual language

Abstract, dense, never repeating. Warped gradients, folds, marble-like noise, hard colour bands, symmetric ripples, and the odd spiral or fractal when complex numbers are used ([Sims, 1993 text](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)). The thumbnails on the artist's page show ice, metal, fire and water textures, grids and pyramids, and black-and-white folds ([Sims](https://karlsims.com/genetic-images.html)).

Motion is a slow breath plus a periodic jump. Between jumps the image drifts: a looping time term, a gentle domain warp, a turning light on a bump-mapped relief. At each mutation the fold stays, the bands double, a noise field creeps in from one side, all inside a smooth morph. The design locks the structure to a show palette (deep blue #12305C, teal #2C9C9A, amber #E2A33C, bone #F4EEDC on lifted black #050407), with thin vermilion seams where the bands break. A black-and-white ramp serves for breaks.

Two modes: **Single**, one evolving image on the wall, and **Wall**, a 4x4 grid of siblings in homage to the 16 screens of 1993, where the performer picks the survivor on a key. The mood is lab meets gallery: cool, mathematical, early-90s computer art, rendered clean.

## See it

- [Genetic Images, Karl Sims, 1993](https://karlsims.com/genetic-images.html) — header image and ten evolved still thumbnails from the installation.
- [Primordial Dance (1991) on YouTube](https://www.youtube.com/watch?v=tT1CIQIfses) — the evolved animation in motion; official channel karlsims.
- [Primordial Dance page](https://www.karlsims.com/primordial-dance.html) — the artist's page for the animation.
- [Evolving_Math_Artwork on GitHub](https://github.com/OleksiyAlsaadi/Evolving_Math_Artwork) — screenshots of expression-tree art made with the same principle.
- [Ars Electronica 1993 catalogue entry](https://webarchive.ars.electronica.art/en/archives/festival_archive/festival_catalogs/festival_artikel.asp%3FiProjectID=8824.html) — official description of the installation.

## Code design

Sims' trees have any shape and are compiled per image. Live, you cannot recompile a shader every bar. So the design fixes the topology: a complete binary tree of depth 4 with 15 function nodes and 16 leaves, each node one RGBA32F texel (opcode seed plus three constants). One shader interprets the tree for every pixel. A PASS opcode lets a tree act smaller, which stands in for variable size and favours shrinking slightly, as Sims did.

Sixteen opcodes cover Sims' list: arithmetic, mod, min/max, sin/cos/atan, `if`, noise, BANDS (his `round`) and HSV. A function mask turns groups on or off, which changes the "species" without a reseed. Mutation follows his seven types as texel edits (new subtree, nudged constant, swapped function, wrap, unwrap, copy node, mating). The morph is a **genetic cross dissolve**: where parent A and child B differ at a node, both are computed and mixed, so the morph flows up the tree ([Sims, 1993 text](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).

Without selection the image drifts into generic noise, so every child passes a **fitness probe**: B is rendered at 16x16 and rejected if flat, white-noise or blank, with up to 8 re-rolls. A 16-genome ancestor ring and a favourite slot let the set "come home". The pass order is State, Probe, Score, Evolve (or Wall), Relief, Post.

=== "Resolume Wire"
    Wire is the home for this build, because it has state and CPU-side math, and the shader then only interprets. Note: the design planned an ISF multi-pass source in Arena. ISF support in Arena could not be verified from Resolume's own documentation here, so treat ISF as a Wire recipe and test Arena separately.

    - **Clock**: BPM/transport, then a bar trigger, then a selector (1 beat / 1 bar / 2 bars / 4 bars), then a Mutate event.
    - **Genome store**: a 31x4 float array each for A and B, plus a 16-slot ancestor list. Mutation: per node, Random against the rate, then a weighted random choice of mutation type, then write.
    - **Shader**: the P3 interpreter as an ISF shader inside Wire. ISF supports multi-pass with persistent float buffers ([ISF spec](https://docs.isf.video/ref_json.html)). Pack A and B into a 32x20 float texture, or pass one row of 31 vec4 per genome as shader inputs.
    - **Fitness**: render the probe at 16x16, read back luma, compute mean, deviation and neighbour energy, and loop to re-mutate on failure (cap 8).
    - **Morph**: on accept store t_mutate, compute `d = smoothstep(0,1,(t - t_mutate)/(morphBeats*60/BPM))`, and feed it to the shader. At d = 1, A takes B and is pushed to the ring.
    - **Audio**: FFT to three band averages with smoothing (attack 10 ms, release 250 ms) feeds `audioBass/Mid/High`. In kick mode a low-band threshold with a 1-beat holdoff triggers Mutate.
    - **Exposed parameters** for the Arena dashboard: Mutate, Rate, Complexity, Morph, Warp, Colour lock, Revert, Favourite store/recall, Wall, Pick, Func mask.
    - Post in the host: soft bloom (threshold about 0.75), light grain, then levels for a 0.02 / 0.92 output range. Node names differ between Wire versions; search the browser by keyword (BPM, Random, Array, FFT, Smooth, Shader).
=== "Unreal Engine 5.7"
    - **Genome logic**: an actor `BP_GeneticImages` holds A, B, the ancestor ring and the favourite as arrays of `FLinearColor`, with functions Mutate, Revert, Pick, StoreFavourite and RecallFavourite. Each frame it writes A and B into a 32x20 RGBA32f render target. Parameters go through a Material Parameter Collection.
    - **Material**: an Unlit material drawn into a render target at output resolution. UV, aspect and zoom, kaleidoscope fold, warp, then a **Custom** node with the 31-step interpreter loop reading the genome texture by point sampling. The root colour goes through a 5-stop palette ramp, lerped from free colour by ColourLock.
    - **Relief**: a second material sampling the image with plus/minus 1 texel offsets for the bump light.
    - **Fitness**: draw B into a 16x16 render target and use `Read Render Target Raw` on a trigger only, at most 8 times.
    - **Post**: unbound Post Process Volume, bloom intensity about 0.4, film grain 0.03, manual exposure so auto-exposure does not pump on band-heavy children.
    - **Remote Control**: a preset exposing the parameters and functions; bind KeyStep CCs, BeatStep pads and KeyStep notes (for Pick), and OSC from Resolume or Wire so the host BPM clock triggers Mutate.
    - **Audio**: Audio Synesthesia or Audio Capture into the MPC, or band values received from Resolume over OSC.
    - **Output**: Spout sender to Resolume, or NDI. Render at the LED-wall raster. Niagara is not needed.
=== "GODOT"
    - **Display**: a full-rect `ColorRect` with a canvas_item `ShaderMaterial` running the interpreter. Uniforms include the nearest-filtered 32x20 genome texture, dissolve, zoom, warp, kaleidoscope, colour lock, relief, audio vec3 and a 256x1 `GradientTexture1D` palette.
    - **Genome**: a GDScript node keeps A, B, the ring and the favourite as `PackedFloat32Array`, rebuilds an RGBAF `Image` on each mutation and calls `ImageTexture.update()`.
    - **Fitness**: a 16x16 `SubViewport` updated once per trigger with the shader on B only, then `get_image()` and the statistics in GDScript, up to 8 retries.
    - **Relief and echo**: render the main shader into a `SubViewport`; a second `ColorRect` samples it for relief and post. Echo uses a ping-pong pair of SubViewports.
    - **Bloom**: `WorldEnvironment` glow with HDR 2D, intensity 0.6, threshold 0.75.
    - **Control**: MIDI via `InputEventMIDI`, OSC through a GDScript UDP listener, audio through `AudioEffectSpectrumAnalyzer`.

## On stage

**Audio.** Gate all audio drive below -45 dBFS, so silence leaves the last image still.

| Band | Drives |
|------|--------|
| Kick (40-120 Hz) | Mutate trigger in kick mode: onset above 1.4x running mean, then a 1-beat holdoff (2 beats if morph is 2 or more) |
| Bass (40-200 Hz) | Warp +0 to 0.25: the image breathes without changing structure |
| Mids (300-2000 Hz) | Time-leaf speed, slow drift |
| Highs (4-12 kHz) | Palette jitter and relief specular: hats sparkle on the seams |
| Long RMS | Complexity +0 to 0.2: busier sections grow denser trees |

The AUDIO leaf appears only if the genome picks it ("audio-as-gene"). Some species dance to the music, others ignore it, and selection decides. Use smoothed bands, never raw FFT bins, for IF and BANDS constants, or whole regions flip per frame.

**MIDI.**

- KeyStep knobs 1-4 (CC): mutation rate (0.02-0.6, default 0.18), complexity, morph length in beats (quantised 0.5 to 16), warp offset.
- A fader for colour lock. Keep it at 1 for most of the set.
- BeatStep Pro pads 1-4: revert, favourite store, favourite recall, Wall toggle.
- KeyStep keys C3 to D#4: pick tile 1 to 16 in Wall mode.

**Timing.** One mutation per bar by default (options: every beat, 2 bars, 4 bars, manual). Morph default 2 beats, always clamped to 90 % of the generation interval. On a phrase (8 or 16 bars) double the mutation rate for one generation and shift the palette. On a **drop**: complexity +0.3, rate 0.45, morph 0.5 beats, echo 15 %, a mutation every beat for 4 bars, then back to every bar. On a **break**: freeze triggers, morph 16 beats, black-and-white ramp, relief 60 %, or switch to Wall and pick live so the audience sees the selection. At the end of a build, **revert** to the favourite over 4 beats.

**Layering.** The evolved image can be a luma key or displacement source over footage; BANDS-heavy species make the best mattes. Feed it through feedback or a kaleidoscope. Do not blend Wall with Single: half-visible grids look like a mistake.

**Performance tips.**

- Keep a safe bank at show start: the favourite plus three pre-bred lineages saved as small files. Evolution from random takes 10 to 40 generations ([SIGGRAPH '91](https://www.karlsims.com/papers/SimsSiggraph91.pdf)), too slow to do cold on stage.
- Use 32-bit float for the genome, or nudge mutations quantise away. Use a sine-free hash, because `fract(sin(x)*43758)` differs between GPU vendors and the same seed would grow a different species on the show machine.
- On 4K or very wide walls render at 0.75x and upscale; do not go below 0.5x. For ultra-wide walls use zoom 0.8 or an 8x2 Wall.
- Cap NOISE nodes at 6 per tree, the worst case for cost.
- LED walls: black level 0.02, clip highs at 0.92, avoid large areas of saturated vermilion.

## Variations

- **Beat-bred lineage**: every bar spawns four children; the next bar plays the one chosen by a key press or at random; a ring buffer keeps the last 16 ancestors.
- **Audio-as-gene**: FFT bands become constants inside the tree, so the music is part of the genotype.
- **Sims wall**: a 4x4 grid like the original 16 screens, mapped to a multi-screen setup or a Resolume composition, each cell a sibling.
- **Genetic cross dissolve as transition**: use the dissolve node between two scenes instead of a plain crossfade.
- **Colour-locked evolution**: structure free, palette pinned to the show's palette.

## Did you know?

- *Genetic Images* ran on a Connection Machine with 32,768 processors ([Ars Electronica 1993 catalogue](https://webarchive.ars.electronica.art/en/archives/festival_archive/festival_catalogs/festival_artikel.asp%3FiProjectID=8824.html)).
- Sims won two Golden Nicas at Ars Electronica, in 1991 and 1992 ([Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)).
- Animation needs no separate timeline: add Time as a variable of the expression ([Sims, 1993 text](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)).
- Sims founded GenArts in 1996, which made film and video effects plugins ([Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)).

## Sources

- [Karl Sims, Genetic Images](https://karlsims.com/genetic-images.html)
- [Sims, Interactive Evolution of Equations (1993 text)](https://www.karlsims.com/papers/InteractiveEvolutionVisualComputer93.pdf)
- [Sims, Artificial Evolution for Computer Graphics (SIGGRAPH '91)](https://www.karlsims.com/papers/SimsSiggraph91.pdf)
- [Primordial Dance](https://www.karlsims.com/primordial-dance.html)
- [Primordial Dance on YouTube](https://www.youtube.com/watch?v=tT1CIQIfses)
- [Ars Electronica 1993 catalogue](https://webarchive.ars.electronica.art/en/archives/festival_archive/festival_catalogs/festival_artikel.asp%3FiProjectID=8824.html)
- [Karl Sims, Wikipedia](https://en.wikipedia.org/wiki/Karl_Sims)
- [Evolving_Math_Artwork](https://github.com/OleksiyAlsaadi/Evolving_Math_Artwork)
- [Huizinga, Stanley, Clune: Picbreeder](https://arxiv.org/abs/1704.05143)
- [ISF reference](https://docs.isf.video/ref_json.html)
