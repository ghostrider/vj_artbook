---
tags:
  - look
  - ascii
  - text
  - pixel
  - retro
---

# ASCII Character Rendering

> Rebuild the live image from a grid of text, so the room sees a picture and the front row reads a terminal.

![Green text on a dark terminal screen](https://images.unsplash.com/photo-1608742213509-815b97c30b36?w=1400)
*Similar look, not the original work. Photo: [Jake Walker](https://unsplash.com/photos/green-computer-code-on-screen-MPKQiDpMyqU) on [Unsplash](https://unsplash.com/license).*

## The idea

The frame is divided into a strict grid of cells. Each cell is reduced to one brightness value and replaced by one glyph from a ramp sorted by ink: sparse dots in the shadows, dense `#` and `@` in the highlights. In a pixel shader this is a single lookup into a font atlas ([Ian Parberry](https://ianparberry.com/art/ascii/shader/)).

Picture-making from text is older than computers. Typewriter pictures date from the 19th century, and text images travelled over teleprinters from the 1920s ([Wikipedia: ASCII art](https://en.wikipedia.org/wiki/ASCII_art)). ASCII animation began around 1970 with VT100 terminal tricks and was revived later in the browser ([Wikipedia](https://en.wikipedia.org/wiki/ASCII_art)).

On a club screen it works like the 1960s mosaics: the image resolves from a distance and dissolves into text up close. It suits high-contrast footage with big shapes: a camera on a performer, a render from Unreal, a bold generative clip. Low-contrast, busy footage turns into mush.

## Origins and references

- **Studies in Perception I ("The Nude")**, Leon Harmon and Kenneth Knowlton, Bell Labs, 1966-67. A photo of dancer Deborah Hay as a grey-scale symbol mosaic, about 12 ft long. It ran in the New York Times in October 1967 and was shown at MoMA and at "Cybernetic Serendipity" in 1968 ([ETHW](https://ethw.org/First-Hand%3AHarmon-Knowlton%27s_%22The_Nude%22_Overshadows_All)). Strictly it is a symbol mosaic, not ASCII text ([ETHW: Early Digital Art at Bell Labs](https://ethw.org/First-Hand:Early_Digital_Art_At_Bell_Telephone_Laboratories%2C_Inc)).
- **Star Wars ASCIImation**, Simon Jansen, about 1997 to 2015. Over 16,000 frames at 15 fps, about 18 minutes, covering almost 40 percent of *A New Hope* ([Neatorama](https://www.neatorama.com/2018/06/22/Simon-Jansens-ASCIImation-Version-of-Star-Wars)).
- **ASCII movies**, Yoshi Sodeoka. Popular video footage recycled into numbers-and-letters imagery, for example *The Who: My Generation* (2004) ([Rhizome](https://old.rhizome.org/editorial/2005/oct/05/yoshi-sodeoka-ascii-movies)).
- **Beck, "Black Tambourine"**. Per Roy/SAC, almost the whole video is ASCIImation ([Roy/SAC](https://roysac.com/asciimation.html), [Roy/SAC blog](https://www.roysac.com/blog/?p=216)).
- **Real-time tools**: the [p5js edge-detection ASCII renderer](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer) (MIT, GLSL, runtime controls for font size, character set and colours) and libcaca / AAlib, which render video as coloured text ([Wikipedia](https://en.wikipedia.org/wiki/ASCII_art)).

## Visual language

A coarse, gridded mosaic of monospaced glyphs on true black. Shadows are spaces and dots, mid-tones are `:-=+`, highlights are `#%@`. Outlines can be drawn with `| - / \`, so silhouettes survive even when the cells are coarse.

Colour is phosphor green by default, with amber, paper white or per-cell source colour as alternatives. The grid does not drift. The motion comes from the source, and the text reacts: on the beat the cells snap coarser and settle back, and hi-hats scramble a few percent of the glyphs. A thin glow and faint scanlines carry the CRT mood without blurring the letters. Cell size is the main dial for how much detail survives.

| role | hex | use |
|------|-----|-----|
| background | `#000000` | true black |
| primary, phosphor green | `#33FF66` | default mono tint |
| highlight | `#CCFFDD` | brightest glyphs |
| shadow glyph | `#0F5A26` | the dimmest dots |
| alt amber | `#FFB000` | amber terminal mode |
| alt white | `#E8E8E8` | paper white, kept below full white |
| accent | `#FF2E88` | scrambled cells only |

## See it

- [Ian Parberry: ASCII pixel shader](https://ianparberry.com/art/ascii/shader/) — explanation of the font-atlas shader with example output.
- [Roy/SAC: ASCIImation 101](https://roysac.com/asciimation.html) — gallery of ASCII animations and music-video examples.
- [Neatorama: Simon Jansen's Star Wars ASCIImation](https://www.neatorama.com/2018/06/22/Simon-Jansens-ASCIImation-Version-of-Star-Wars) — the classic ASCII film.
- [Rhizome: Yoshi Sodeoka ASCII Movies](https://old.rhizome.org/editorial/2005/oct/05/yoshi-sodeoka-ascii-movies) — art-world ASCII video work.
- [p5js edge-detection ASCII renderer](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer) — real-time GLSL ASCII with edge glyphs and runtime controls.

## Code design

Two passes plus a post chain. Pass A analyses the source at cell resolution: shaped luma, plus Sobel edge direction and magnitude. Pass B draws one glyph per cell from a nearest-filtered atlas with several ramp rows (ASCII, blocks, binary, words). Edge cells override the fill glyph. A per-cell hash scrambles a few percent of the glyphs. Colour is a mix of mono tint and averaged cell colour. Bloom and scanlines follow. The atlas lookup follows [Parberry](https://ianparberry.com/art/ascii/shader/), the edge glyphs follow the [p5 renderer](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer), and the 10-level ramp follows the [Godot reference shader](https://godotshaders.com/shader/ascii-shader/).

Key parameters: `density` (cell size, 6-48 px, default 12), `ramp` (0-3), `edges` (0-1), `scramble` (0-0.3), `colour` (0-1) and `ghost` (source opacity, 0-40 %).

=== "Resolume Wire"
    Build the effect in Wire and export it as an FFGL effect for Arena. Stock Arena has no ASCII effect.

    - **Texture In** into a Resize node at `cols x rows`, computed as `width / density` and `height / (density * aspectGlyph)`, both floored.
    - Shader node A: shaped luma, edge bin and magnitude.
    - Image node: the glyph atlas PNG (for example 10 glyphs by 4 rows at 32 px), filtering set to nearest.
    - Shader node B: glyph composition at input resolution.
    - Exposed parameters: `density`, `ramp` (integer), `edges`, `scramble`, `colour`, `tint`.
    - Time and BPM nodes: an envelope on `density` triggered on the beat (attack 0, release a quarter beat) and the scramble hash seed.
    - In Arena: black layer, source layer at `ghost` opacity with Levels, then the ASCII layer in Add, then Bloom. The [Resolume REST API](https://resolume.com/docs/restapi/) can step `ramp` per phrase.

=== "Unreal Engine 5.7"
    - A Post Process Material, Blendable Location After Tonemapping. Sample `SceneTexture:PostProcessInput0` at the cell centre, take luma with a Dot node, shape it with Power.
    - Edges from extra samples at plus or minus one cell, or from scene depth and world normal differences, which are cleaner in 3D scenes.
    - Atlas Texture Sample with Filter Nearest and no mips. Lerp between tint and cell colour on `colourMix`.
    - A Material Parameter Collection `MPC_ASCII` holds `CellSize`, `Ramp`, `EdgeMix`, `Scramble`, `ColourMix` and `Tint`. Expose it through a Remote Control Preset with OSC routes such as `/ascii/density` and `/ascii/ramp`, plus MIDI bindings.
    - Depth-driven cells: `cellSize = lerp(minCell, maxCell, saturate(SceneDepth / farDist))`, quantised to 3-4 steps.
    - Send out by Spout or NDI to Resolume, or send the clean render and apply the look in Resolume so one implementation serves every source.

=== "GODOT"
    - Godot 4.x: a full-screen ColorRect in a CanvasLayer with a `canvas_item` shader reading `hint_screen_texture`, or a SubViewport passed in as `src`.
    - A second SubViewport at `cols x rows` renders the luma and edge pre-pass, point-sampled by the main shader.
    - Uniforms: `cell_size`, `char_count`, `ramp`, `edge_mix`, `scramble`, `colour_mix`, `tint`, and `atlas` with `filter_nearest`.
    - Start from the [Godot 4.3 ASCII shader by Daniel Bologna](https://godotshaders.com/shader/ascii-shader/) (8 px cells, 10 levels, MIT) and add the edge row and the scramble hash.
    - Audio: an AudioEffectSpectrumAnalyzer on the music bus feeds band levels into the uniforms.

## On stage

The look sits last in the effects chain, after any colour work, so the glyphs stay hard. Order: black background, source at 0-40 % ("ghost"), ASCII layer in Add, optional mask, Bloom (threshold 0.6), scanlines in Multiply at 30 %. Skip blur and chromatic aberration on the glyphs, they destroy legibility.

**Audio reactivity**

| band | drives | smoothing |
|------|--------|-----------|
| Kick, 40-120 Hz | `density` +50 % pulse | attack 0 ms, release 150-250 ms |
| Bass, 60-250 Hz | luma gain 1.0-1.4 | attack 30 ms, release 400 ms |
| Snare, 1.5-4 kHz | freeze cell data for one beat | trigger only |
| Hi-hats, 6-12 kHz | `scramble` 0.02 to 0.12 | attack 5 ms, release 120 ms |
| Overall RMS | Bloom intensity 0.5-1.0 | release 800 ms |

**MIDI**

- KeyStep 37 mod strip or BeatStep Pro knob 1: `density`.
- Knob 2: `edges`. Knob 3: `colour`. Knob 4: `ghost`.
- BeatStep Pro pads 1-4: `ramp`. A held pad can push `scramble` to 0.3.
- Use the BeatStep Pro clock for bar and phrase steps (ramp, colour mode) rather than audio, because beat-counted changes feel deliberate.

**Moves**

- Kick: the cell grows by 1.5 times and eases back over a quarter beat.
- Bar: step `ramp` on beat 1 of every bar or every four bars.
- Break: cells very coarse (32-48 px), `edges` at 0.8, mono, ghost at 30 %. The image becomes line drawing.
- Build: ramp the cell from 32 down to 6 px over 8-16 bars so the picture resolves as tension rises.
- Drop: hard cut to cell 10, `colour` at 1, scramble burst of 0.3 for one beat, then 0.02.
- Switch colour mode per phrase (16 or 32 bars), not per beat.

**Masks**: a luma key (inverted) puts text only in the shadows. An Unreal depth matte puts it only on the near object.

**Performance and walls**

- Cost is small: pass A runs at about 1/144 of the pixels at cell 12. Bloom costs more than the ASCII.
- Pick cell sizes that divide the output exactly. For 1920x1080 use 8, 10, 12, 15, 20, 24, 30 or 40 px. Quantise `density` to integers so the grid does not shimmer.
- LED walls: background exactly 0, luma below 0.06 maps to the space glyph, one glyph needs at least 6x6 LEDs. On very low-res walls use 4x4 or 5x7 pixel fonts and switch off scanlines and bloom.
- Noisy source: add a 2-3 frame temporal average to pass A, or glyphs flip every frame.
- Boring when one fixed cell size and ramp sit over a low-contrast image. Modulate the cell size, mix in the clean image, feed it big shapes.

## Variations

1. **Words as pixels**: a lyric, a venue name or a word list sorted by density as the ramp.
2. **Edge-glyph mode**: lines drawn with `| - / \` along edges plus a fill ramp inside.
3. **Depth-driven cells**: near objects fine, far ones coarse, from the Unreal depth buffer.
4. **Terminal glitch**: rows scroll, columns rain from the top, a cursor block blinks on the beat, with scanlines and phosphor trails. Keep the colour sample fixed while the glyph choice falls.
5. **Beat-synced character sets**: the kick selects the ramp (digits, blocks, katakana-style), the snare freezes a hard-quantised grid.

## Did you know?

- The Bell Labs mosaic "The Nude" was taken off the office wall of Bell Labs' Edward David, who disliked it, before it ran in the New York Times in October 1967 ([ETHW](https://ethw.org/First-Hand%3AHarmon-Knowlton%27s_%22The_Nude%22_Overshadows_All)).
- Knowlton's mosaics used 11x11 or 15x15 grids of circuit symbols per grey level, drawn on a microfilm plotter in small frames pasted together ([ETHW](https://ethw.org/First-Hand:Early_Digital_Art_At_Bell_Telephone_Laboratories%2C_Inc)).
- In the 1970s, US malls offered photo-to-ASCII printed t-shirts from kiosks ([Wikipedia](https://en.wikipedia.org/wiki/ASCII_art)).
- Roy/SAC lists tiny JavaScript ASCIImations by Skylined, including a mandelbrot zoom in 270 bytes ([Roy/SAC](https://roysac.com/asciimation.html)).

## Sources

- [Wikipedia: ASCII art](https://en.wikipedia.org/wiki/ASCII_art)
- [ETHW: The Nude Overshadows All](https://ethw.org/First-Hand%3AHarmon-Knowlton%27s_%22The_Nude%22_Overshadows_All)
- [ETHW: Early Digital Art at Bell Labs](https://ethw.org/First-Hand:Early_Digital_Art_At_Bell_Telephone_Laboratories%2C_Inc)
- [Ian Parberry: ASCII shader](https://ianparberry.com/art/ascii/shader/)
- [Roy/SAC: ASCIImation](https://roysac.com/asciimation.html)
- [Roy/SAC blog: Beck ASCIImation](https://www.roysac.com/blog/?p=216)
- [Neatorama: Simon Jansen](https://www.neatorama.com/2018/06/22/Simon-Jansens-ASCIImation-Version-of-Star-Wars)
- [Rhizome: Yoshi Sodeoka](https://old.rhizome.org/editorial/2005/oct/05/yoshi-sodeoka-ascii-movies)
- [GitHub: p5js edge-detection ASCII renderer](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer)
- [Godot Shaders: ASCII shader (Daniel Bologna)](https://godotshaders.com/shader/ascii-shader/)
- [Resolume REST API](https://resolume.com/docs/restapi/)
- [Unsplash: Jake Walker photo](https://unsplash.com/photos/green-computer-code-on-screen-MPKQiDpMyqU)
