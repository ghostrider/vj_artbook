# Ben-Day CMYK Halftone Pop — research

## Origin
- The Ben-Day process was developed in 1879 by illustrator and printer Benjamin Henry Day Jr. Artists laid transparent sheets with fine dot patterns over line art, and the photoengraved plate then printed grey or colour tints. True Ben-Day dots are equal in size and evenly spaced. Photographic halftone dots vary in size ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)).
- Halftone printing itself goes back to William Fox Talbot's 1852 patent for photographic "screens or veils". Georg Meisenbach patented a commercially successful "autotype" halftone process in Germany in 1882 ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)).
- Cheap four-colour comics in the mid-20th century used the dots for shading and secondary colours. Widely spaced magenta dots read as pink, and interleaved cyan and yellow dots read as green ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)). MoMA defines the dots as small colored dots, typically cyan, magenta, yellow and black, that combine to create shading and colour ([MoMA](https://www.moma.org/collection/terms/ben-day-dots)).
- Roy Lichtenstein made the dots a trademark in the early 1960s by enlarging and exaggerating them ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)).

## Key works and artists
- **Whaam!, Roy Lichtenstein, 1963.** Magna acrylic and oil on canvas, at Tate Modern. It is based on a panel by Irv Novick from DC Comics' *All-American Men of War* no. 89 (February 1962). Lichtenstein applied the dots with a scrub brush and a handmade metal screen ([Wikipedia: Whaam!](https://en.wikipedia.org/wiki/Whaam!)).
- **Spider-Verse (2018 onwards).** The animated films and series use visible Ben Day dots in their illustration ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)).
- **Realtime tools.** Paper's HalftoneCMYK shader is a WebGL shader for retro print and risograph looks ([Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader)). "CMYK Halftone Dot Filter" by meatwithdreams is a TouchDesigner .tox, posted September 2024 ([Derivative](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288)).
- A caveat on the history: one commentator argues that Lichtenstein painted "Roy Lichtenstein dots", not true giant Ben-Day dots. The dots he copied were comic-book printing dots that everyone then called Ben-Day ([Legion of Andy](https://legionofandy.com/2013/06/03/roy-lichtenstein-the-man-who-didnt-paint-benday-dots/)).

## How it works
- Split the image into cyan, magenta, yellow and black (K) ink amounts. A simple conversion is k = 1 − max(R,G,B), with C, M and Y derived from it ([Ameye](http://ameye.dev/notes/halftone-shader/)).
- Each ink gets its own dot grid. Dot radius grows with that ink's coverage. The four dot layers are composited subtractively on white paper ([Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader)).
- Each grid is rotated by its own angle. Heckel's article puts the four grids at 15°, 75°, 0° and 45° (C, M, Y, K order as listed). Offset angles avoid moiré, and the overlapping dots form small rosettes ([Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/), [Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)).
- In a shader: tile with `fract`, sample the source once per cell with `floor`, turn the dot distance into a mask, and use `smoothstep` or `fwidth` for edges. The same article covers moiré, a staggered grid, and gooey "ink" merging with `smoothmin` ([Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/)).
- Paper's version samples about 36 neighbouring cells per pixel so dots can overlap across cell borders. It offers `dot`, `sharp` and `ink` modes ([Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader)).

## Visual language
- Round, regular dots in saturated primaries on a white or cream paper ground, plus bold black. Colours mix optically, so skin turns pink dots, shadows turn black dots.
- The grid and the screen angles give a calm, mechanical rhythm. Large dots read as comic pop art. Fine dots read as newsprint.
- Plate misregistration (offset between inks) adds the cheap-print charm. Edge noise and paper tint add more of it ([Derivative](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288)).
- Variants of the look include risograph, duotone, newspaper grey and gooey merged ink ([Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader)).

## Live potential
- **Kick:** pump dot size (grid scale) or dot gain, so a hit swells the dots toward a solid colour. Or snap the plate offset outward and let it settle back.
- **Bass:** a slow modulation of the screen angles. Moiré blooms as the angles drift, then clears.
- **Hi-hats:** short bursts of grid noise or edge softness for a flicker.
- **BPM:** step the dot grid between preset sizes (fine, medium, giant) on bar boundaries. Rotate all screens together by a fixed amount per beat.
- **MIDI faders:** dot size, four individual angles, plate offset, ink colours (palette swap), contrast and gain, paper colour, and a dry/wet mix with the source.
- **Layering:** run it as an effect on a whole composition, or on a single layer such as a face or text. Blend modes such as Multiply on top of colour footage keep the paper white. The Derivative tool's parameter list (frequency, balance, angles, offset, dot size, noise) maps well to knobs ([Derivative](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288)).
- **Boring risks:** a static, fully regular dot grid at a fixed size looks like a filter preset. Dark footage prints mostly black dots. Very fine dots turn to mush at projector resolution. Without motion in the parameters it feels flat.

## Variations
1. **Dot-size dolly:** a beat-synced grid scale that jumps from newsprint to giant dots, as if zooming in on a comic page.
2. **Plate drift:** each ink has its own slow LFO for offset, so the print "misregisters" and registers again on the drop.
3. **Ink swap:** replace C, M, Y, K with custom palettes (neon, riso fluo, duotone) triggered per scene.
4. **Shape change:** square, line or ring cells (the "dot adjacent" shapes) or gooey merged ink on the bass ([Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/)).
5. **Dots as geometry:** feed the cell grid into Unreal or Niagara so the dots become real particles in 3D. This one is a design idea, not a sourced technique.

## Facts
- Ben-Day dots are evenly sized. Photographic halftones vary the dot size ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)).
- Whaam! is based on a single comic panel by Irv Novick ([Wikipedia: Whaam!](https://en.wikipedia.org/wiki/Whaam!)).
- Lichtenstein used a hand-made metal screen and a scrub brush for his dots ([Wikipedia: Whaam!](https://en.wikipedia.org/wiki/Whaam!)).
- Rotating the colour screens against each other cuts moiré and forms rosettes ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)).
- Some screen-angle choices can make colours look dimmer ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)).
- Talbot proposed halftone screens in 1852, 27 years before Ben Day ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone), [Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)).

## Visual references
- [Shades of Halftone, Maxime Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/) — step-by-step interactive halftone demos, including CMYK at four angles, moiré and gooey ink.
- [HalftoneCMYK shader, Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader) — retro print, riso and pop-art presets with live controls.
- [Comic book (halftone) shader, Alexander Ameye](http://ameye.dev/notes/halftone-shader/) — Unity shader graph breakdown of CMYK dots with rotation.
- [CMYK Halftone Dot Filter, TouchDesigner asset](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288) — .tox with angle, offset and noise controls.
- [Whaam!, Wikipedia](https://en.wikipedia.org/wiki/Whaam!) — the reference painting and its comic source.
- [Roy Lichtenstein, Allan's Canvas (YouTube)](https://www.youtube.com/watch?v=eYlJ7OOzW8Q) — overview of Lichtenstein's comic-based work (channel Allan's Canvas, title confirmed via oEmbed).

## Lead image
NONE. Wikimedia Commons could not be reached from this environment, so no free licence image could be checked on a file page, and no Unsplash or Pexels photo was opened.

## Quotation images
none

## Sources
- [Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)
- [Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)
- [Wikipedia: Whaam!](https://en.wikipedia.org/wiki/Whaam!)
- [MoMA: Ben-Day dots](https://www.moma.org/collection/terms/ben-day-dots)
- [Legion of Andy](https://legionofandy.com/2013/06/03/roy-lichtenstein-the-man-who-didnt-paint-benday-dots/)
- [Ameye: halftone shader](http://ameye.dev/notes/halftone-shader/)
- [Heckel: Shades of Halftone](https://blog.maximeheckel.com/posts/shades-of-halftone/)
- [Paper: HalftoneCMYK](https://paper.design/blog/retro-print-cmyk-halftone-shader)
- [Derivative: CMYK Halftone Dot Filter](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288)
- [YouTube: Allan's Canvas](https://www.youtube.com/watch?v=eYlJ7OOzW8Q)
