# ASCII Character Rendering — research

## Origin
Picture-making from text characters is older than computers. Typewriter pictures were already made in the 19th century, and text images were sent over teleprinters from the 1920s, with frequent radioteletype pictures in the 1960s and 70s ([Wikipedia: ASCII art](https://en.wikipedia.org/wiki/ASCII_art)). The computer-rendered ancestor of the look is the Bell Labs mosaic. Leon Harmon suggested the idea and Kenneth Knowlton programmed it: a photo is digitised, each grey level is replaced by a small symbol image (11x11 or 15x15 grids of circuit elements), and the picture only resolves from a distance ([ETHW: Early Digital Art at Bell Labs](https://ethw.org/First-Hand:Early_Digital_Art_At_Bell_Telephone_Laboratories%2C_Inc)). Strictly these are symbol mosaics, not ASCII text.

ASCII animation ("ASCIImation") began around 1970 with VT100 terminal tricks, and was revived by JavaScript and Java in the browser ([Wikipedia: ASCII art](https://en.wikipedia.org/wiki/ASCII_art)). Roy/SAC's ASCIImation primer notes that most ASCIImations are made by software that converts video frames to text, or renders effects in real time ([roysac.com](https://roysac.com/asciimation.html)). On the GPU, the technique is one pixel shader: sample the image per cell, pick a glyph from a font atlas by brightness ([Ian Parberry](https://ianparberry.com/art/ascii/shader/)).

## Key works and artists
- **Studies in Perception I ("The Nude")**, Leon Harmon and Kenneth Knowlton, Bell Labs, 1966-67. A photo of dancer Deborah Hay as a grey-scale symbol mosaic, about 12 ft long. Reproduced in the New York Times in October 1967, shown at MoMA (1968) and at "Cybernetic Serendipity" in London (1968) ([ETHW](https://ethw.org/First-Hand%3AHarmon-Knowlton%27s_%22The_Nude%22_Overshadows_All)).
- **Star Wars ASCIImation**, Simon Jansen (New Zealand), from about 1997 to 2015. Over 16,000 frames at 15 fps, about 18 minutes, covering almost 40 percent of *A New Hope*. It is viewable at asciimation.co.nz ([Neatorama](https://www.neatorama.com/2018/06/22/Simon-Jansens-ASCIImation-Version-of-Star-Wars)).
- **ASCII movies**, Yoshi Sodeoka (New York artist and musician, records as C505). Popular video footage recycled into numbers-and-letters imagery, for example *The Who: My Generation* (2004). Rhizome published it on 5 October 2005 ([Rhizome](https://old.rhizome.org/editorial/2005/oct/05/yoshi-sodeoka-ascii-movies)).
- **Beck, "Black Tambourine"** music video. Per Roy/SAC, almost the whole video is ASCIImation ([roysac.com](https://roysac.com/asciimation.html), [Roy/SAC blog](https://www.roysac.com/blog/?p=216)). The pages do not name the maker.
- **Real-time tools**: [p5js-edge-detection-ascii-renderer](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer) (MIT licence, GLSL, runtime controls for font size, character set and colours, inspired by an Acerola video; its README says the successor is the library p5.asciify). [libcaca / AAlib](https://en.wikipedia.org/wiki/ASCII_art) render video as coloured text, and VLC has a libcaca module.

## How it works
1. Divide the frame into a grid of cells (for example 8x8 pixels).
2. Sample the source once per cell and reduce it to one brightness value. Parberry averages RGB and quantises it to a grey level ([Parberry](https://ianparberry.com/art/ascii/shader/)).
3. Use that level to pick a glyph from a font atlas, a strip of characters sorted from dark to light by how much ink each one has.
4. In the shader, each pixel finds its position inside its cell and reads the matching texel of that glyph. Parberry's version uses 8x8 cells, eight characters, and 256 cells across a 2048 px texture ([Parberry](https://ianparberry.com/art/ascii/shader/)).
5. Colour comes from the sampled cell colour, or is a fixed phosphor tint.
6. Upgrade: the p5 renderer adds edge detection, so characters follow the outlines (such as `| - / \`) as well as brightness ([GitHub](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer)).

Higher cell counts (256 or 512 characters across) make the picture much easier to recognise ([Parberry](https://ianparberry.com/art/ascii/shader/)).

## Visual language
A coarse, strictly gridded mosaic of monospaced glyphs. Dark areas become sparse dots and spaces, bright areas become dense symbols such as `@` and `#`. The look is retro terminal, hacker, BBS and demoscene. Common colour modes are mono green or amber on black, white on black, or per-cell colour from the source. The image reads from a distance and dissolves into text up close, the same effect as the 1960s mosaics. Cell size is the main dial for how much detail survives.

## Live potential
- **Kick**: cell size pulses coarser then settles, or the grid snaps one step to a different size. Brightness threshold or gain jumps.
- **Bass**: character ramp offset or contrast rides the low-frequency level. Colour mode crossfades from mono to source colour.
- **Hi-hats**: random cells swap to random glyphs, scramble or "glitch" a few percent of the grid per hit, or a scanline of noise sweeps through.
- **BPM**: scroll or flicker the glyph set every beat division, or step through character ramps (blocks, letters, binary) per bar.
- **MIDI faders**: cell size, ramp choice, contrast, colour mix, font, scramble amount, edge-versus-brightness blend.
- **Layering**: works as a treatment on any layer. Put it on a camera, a render from Unreal, or a generative layer, then blend it Add or Screen over the clean source. A mask lets text appear only in the shadows or only at edges.
- **Boring when**: one fixed cell size with a fixed character ramp over a low-contrast image, which reads as a flat gimmick. Very coarse grids lose the image entirely. Fixes: modulate cell size, mix with the clean image, and feed it high-contrast, big-shape material.

## Variations
1. **Words as pixels**: use a lyric, a venue name, or a word list sorted by visual density as the ramp, so the image is "written" in meaningful text.
2. **Edge-glyph mode**: lines drawn with `| - / \` along edges plus a fill ramp inside (the p5 renderer already shows this works).
3. **Depth-driven cells**: take cell size or glyph from the Unreal depth buffer so near objects are fine and far ones coarse.
4. **Terminal glitch**: whole rows scroll, columns "rain" in from the top, cursor block blinks on the beat, with CRT scanlines and phosphor trails.
5. **Beat-synced character sets**: kick selects the ramp (digits, blocks, katakana-style), snare freezes a frame as a hard-quantised cell grid.

## Facts
- The Bell Labs mosaic "The Nude" was removed from the office of Bell Labs' Edward David, who disliked it, before it was reproduced in the New York Times in October 1967 ([ETHW](https://ethw.org/First-Hand%3AHarmon-Knowlton%27s_%22The_Nude%22_Overshadows_All)).
- Knowlton's mosaics used 11x11 or 15x15 grids of circuit symbols per grey level, drawn on a microfilm plotter in small frames pasted together ([ETHW](https://ethw.org/First-Hand:Early_Digital_Art_At_Bell_Telephone_Laboratories%2C_Inc)).
- Simon Jansen's Star Wars ASCIImation took 18 years and runs 16,000+ frames ([Neatorama](https://www.neatorama.com/2018/06/22/Simon-Jansens-ASCIImation-Version-of-Star-Wars)).
- In the 1970s, US malls offered photo-to-ASCII printed t-shirts from kiosks ([Wikipedia](https://en.wikipedia.org/wiki/ASCII_art)).
- Roy/SAC lists tiny JavaScript ASCIImations (a mandelbrot zoom in 270 bytes) by Skylined, showing the effect needs very little code ([roysac.com](https://roysac.com/asciimation.html)).
- VLC can play video as coloured ASCII through its libcaca module ([Wikipedia](https://en.wikipedia.org/wiki/ASCII_art)).

## Visual references
- [Ian Parberry: ASCII pixel shader](https://ianparberry.com/art/ascii/shader/) — explanation of the font-atlas shader with example output.
- [Roy/SAC: ASCIImation 101](https://roysac.com/asciimation.html) — gallery of ASCII animations and music-video examples.
- [Neatorama: Simon Jansen's Star Wars ASCIImation](https://www.neatorama.com/2018/06/22/Simon-Jansens-ASCIImation-Version-of-Star-Wars) — the classic ASCII film.
- [Rhizome: Yoshi Sodeoka ASCII Movies](https://old.rhizome.org/editorial/2005/oct/05/yoshi-sodeoka-ascii-movies) — art-world ASCII video work.
- [p5js edge-detection ASCII renderer](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer) — real-time GLSL ASCII with edge glyphs and runtime controls.

## Lead image
- kind: similar
- image_url: https://images.unsplash.com/photo-1608742213509-815b97c30b36?w=1400
- page_url: https://unsplash.com/photos/green-computer-code-on-screen-MPKQiDpMyqU
- shows: green text scrolling on a dark terminal screen (the terminal-hacker palette)
- author: Jake Walker
- license: Unsplash License, https://unsplash.com/license

## Quotation images
none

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
- [Unsplash: Jake Walker photo](https://unsplash.com/photos/green-computer-code-on-screen-MPKQiDpMyqU)
