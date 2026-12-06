# Film Stock Grain, Gate Weave and Halation — research

## Origin
This look is not an art movement but the physical fingerprint of photochemical film, which digital tools now copy. Four traits are usually named: colour response, grain, halation and gate weave ([No Film School](https://nofilmschool.com/four-elements-film-emulation)).

- Grain: film grain is an optical effect of tiny metallic silver particles or dye clouds that form from silver halide crystals that received enough light. Bigger crystals are more light-sensitive, so faster stocks are grainier ([Wikipedia: Film grain](https://en.wikipedia.org/wiki/Film_grain)).
- Halation: light passes through the emulsion, bounces off the film base and re-exposes the emulsion, which gives a reddish-orange glow around highlights. An anti-halation backing absorbs most of it, but very strong light still scatters back into the red layer and leaves a faint red halo ([Wikipedia: Anti-halation backing](https://en.wikipedia.org/wiki/Anti-halation_backing), [No Film School](https://nofilmschool.com/four-elements-film-emulation)).
- Gate weave: the slight mechanical movement of film in the gate gives a small image jitter. Per FX Elements, as reported by No Film School, 1930s films show large jumps and 1970s films much subtler movement ([No Film School](https://nofilmschool.com/four-elements-film-emulation)).

Digital emulation became a product category: plugins such as ARRI Film Lab (grain, halation, gate weave, film formats from 8 mm to 65 mm) and Dehancer imitate it in grading software ([ARRI](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab), [Newsshooter](https://www.newsshooter.com/2025/12/21/arri-film-lab-review/)).

## Key works and artists
- *The Holdovers* (2023, dir. Alexander Payne): shot digitally on an ARRI Alexa and given a 1970s film look. The colourists built LUTs for Eastman Color Negative II (5247), added luminance-based grain with LiveGrain, added halation in post, and applied gate-weave data motion-tracked from real 35mm footage ([No Film School](https://nofilmschool.com/four-elements-film-emulation), [PetaPixel](https://petapixel.com/2024/01/30/how-the-holdovers-cinematographer-made-the-film-look-its-made-in-the-1970s)).
- Billie Eilish, "What Was I Made For?" (Barbie soundtrack video): shot on Super 16 with an Arriflex 416 and Kodak Vision3 500T, chosen for heavier grain, as a single dolly take under tungsten light. Director Billie Eilish, DP Pat Scola ([ASC](https://theasc.com/article/barbie-what-was-i-made-for/)).
- Sam Fender videos "Greasy Spoon", "Millennial", "Start Again", "Leave Fast" (2018): shot on Kodak Super 16 with Vision3 50D, 250D, 200T and 500T. Director Jack Whitefield, DP Jack Johns ([Kodak](https://www.kodak.com/en/motion/blog-post/sam-fender/)).
- Ashe, "Used To It" (2017): Super 16 with Tri-X B&W reversal for grainy performance scenes and Vision3 for colour. Director and DP Stefan Weinberger ([Kodak](https://www.kodak.com/en/motion/blog-post/used-to-it/)).

## How it works
- Grain: a stock-dependent noise texture that is new on every frame (unlike a static overlay), with size set by the stock speed. In emulation it is generated from each frame's luminance and chrominance, as LiveGrain does ([No Film School](https://nofilmschool.com/four-elements-film-emulation)). ARRI Film Lab offers 50D, 200T and 500T grain character with adjustable size, and notes these are approximations of grain structure, not copies of specific stocks ([ARRI](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab), [Newsshooter](https://www.newsshooter.com/2025/12/21/arri-film-lab-review/)).
- Halation, in practice: isolate highlights with a threshold curve, blur the red and green channels, and recombine them with the picture. A second method builds a matte from edge detection and a grown luma key, so the glow hugs bright edges ([Mixing Light](https://mixinglight.com/color-tutorial/emulating-film-halation-in-davinci-resolve)).
- Gate weave: a small, slow, per-frame offset of position (and some rotation) of the whole frame. The emulated amount differs by era, see above.
- Anamorphic: ARRI Film Lab stretches grain and halation horizontally at squeeze ratios from 1.25x to 2.0x ([ARRI](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab)).
- Dust and scratches are additions of the scan or the print, not of the stock itself. A film-emulation showreel lists "dust from scanning" as a separate step ([Vimeo](https://vimeo.com/537437672)).

## Visual language
- Fine, living texture that is strongest in mid-tones and shadows, with each frame slightly different, so the picture seems to breathe.
- Soft red-orange bloom around lights and bright windows, most visible against dark backgrounds.
- A barely noticeable wobble of the whole frame, which reads as "real camera, real gate" rather than as an effect.
- Warm, saturated colour with deep shadows and a lower dynamic range, as in early-1970s stock ([No Film School](https://nofilmschool.com/four-elements-film-emulation)).
- Imperfections of print or scan: dust specks, hairs, vertical scratches, flicker, burnt frames. This is a design choice of 1000a's brief, not of the stock itself.

## Live potential
- Mapping ideas, all realisable as a single shader or Resolume effect chain:
  - Kick: a one-frame exposure flash or a burnt-frame white-out; a short gate-weave jump; a grain size pulse.
  - Bass level: halation threshold lowered, so only the loudest moments bloom red.
  - Hi-hats: dust and scratch bursts, grain re-seed on every hit.
  - BPM: projector stutter (frame hold every n beats), flicker period locked to the bar.
  - MIDI faders: grain size, grain amount, weave amount, flicker, halation radius and tint, film-format preset (8 mm to 35 mm).
- Layering: works as the last effect on top of any other chapter, so it unifies mixed sources into one "film". Put it after the mix in Resolume (as a group or master effect), or in TouchDesigner or Unreal as a post-process.
- Boring on a big screen when: grain is a static tiled overlay (it repeats and looks like a texture), the amounts stay constant, or everything is simply blurred. On a large screen grain must be dense enough to read at screen resolution, and weave must stay subtle or it reads as a stability bug.
- Cost: cheap per-pixel work, so it is a good candidate for real-time (ARRI Film Lab itself runs real-time 4K RGB processing according to [Newsshooter](https://www.newsshooter.com/2025/12/21/arri-film-lab-review/)).

## Variations
- Format morph: fader crossfades the look between 8 mm, 16 mm, 35 mm and 65 mm (grain size, weave, aspect), keyed to song sections.
- Reversed halation: cyan or green glow, or a hue that follows the track key.
- Burnt-frame transitions: the film "melts" at a drop, replacing a clip by a white hot flash with strong halation.
- Era dial: a single control from clean 1970s weave to heavy 1930s jumps, using the era difference of gate weave.
- Dirty projector mode: add a lamp-flicker and a scratch layer that only appears when the bass is silent, so quiet parts feel like old reels.

## Facts
- Halation exists in-camera, so a digital sensor cannot produce it; The Holdovers added it digitally in post ([No Film School](https://nofilmschool.com/four-elements-film-emulation)).
- Kodak High-Speed Infrared film lacks the anti-halation layer, which causes its glowing look ([Wikipedia: Anti-halation backing](https://en.wikipedia.org/wiki/Anti-halation_backing)).
- The AV1 video codec can strip grain during encoding, store parameters that describe it, and re-synthesise the grain on playback ([Wikipedia: Film grain](https://en.wikipedia.org/wiki/Film_grain)).
- The Holdovers crew shot digitally at ISO 1280, two-thirds of a stop above the Alexa's native rating, to behave more like film ([No Film School](https://nofilmschool.com/four-elements-film-emulation)).
- Billie Eilish's "What Was I Made For?" was a single take on Super 16 with the 500T stock chosen specifically for heavier grain ([ASC](https://theasc.com/article/barbie-what-was-i-made-for/)).
- ARRI Film Lab presets cover 8 mm, 16 mm, 35 mm and 65 mm ([ARRI](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab)).

## Visual references
- [Gate Weave and Film Breath Demo (Vimeo)](https://vimeo.com/467794757) — side-by-side Dehancer demo, left with grain, halation, bloom, right adds film breath and gate weave.
- [Film Emulation Showcase, Alexa to Kodak 7219 16mm (Vimeo)](https://vimeo.com/537437672) — showreel of LogC footage graded to 16mm 500T look, with grain, shadow glow, dust and gate weave.
- [Kodak: Sam Fender videos on Super 16](https://www.kodak.com/en/motion/blog-post/sam-fender/) — Kodak article about music videos shot on Super 16 film.
- [Kodak: Ashe "Used To It"](https://www.kodak.com/en/motion/blog-post/used-to-it/) — Super 16 with Tri-X B&W grain beside Vision3 colour.
- [ASC: Barbie, "What Was I Made For?"](https://theasc.com/article/barbie-what-was-i-made-for/) — article on the Super 16 single take video.
- [Mixing Light: Emulating Film Halation in DaVinci Resolve](https://mixinglight.com/color-tutorial/emulating-film-halation-in-davinci-resolve) — tutorial on building the red glow.

## Lead image
NONE. No Wikimedia Commons file page could be opened in this session (all returned errors), and the Unsplash film strip photos could not be confirmed to show grain, scratches or halation. Image still needed: a free image with visible grain, dust and red halation, to be found by the book-editor or in a later run.

## Quotation images
none

## Sources
- [No Film School: The 4 Elements That Can Make Digital Footage Look Like the 1970s](https://nofilmschool.com/four-elements-film-emulation)
- [ARRI Film Lab](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab)
- [Newsshooter: ARRI Film Lab review](https://www.newsshooter.com/2025/12/21/arri-film-lab-review/)
- [Wikipedia: Film grain](https://en.wikipedia.org/wiki/Film_grain)
- [Wikipedia: Anti-halation backing](https://en.wikipedia.org/wiki/Anti-halation_backing)
- [Mixing Light: Emulating Film Halation in DaVinci Resolve](https://mixinglight.com/color-tutorial/emulating-film-halation-in-davinci-resolve)
- [PetaPixel: The Holdovers cinematographer](https://petapixel.com/2024/01/30/how-the-holdovers-cinematographer-made-the-film-look-its-made-in-the-1970s)
- [ASC: Barbie, What Was I Made For](https://theasc.com/article/barbie-what-was-i-made-for/)
- [Kodak: Sam Fender](https://www.kodak.com/en/motion/blog-post/sam-fender/)
- [Kodak: Used To It](https://www.kodak.com/en/motion/blog-post/used-to-it/)
- [Vimeo: Film Emulation Showcase](https://vimeo.com/537437672)
- [Vimeo: Gate Weave and Film Breath Demo](https://vimeo.com/467794757)
