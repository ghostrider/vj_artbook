# Pixel Sorting Streaks — research

## Origin
Pixel sorting is a glitch-art technique that reorders the pixels in an image's rows or columns by a property such as brightness or hue ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)). It is tied to the artist Kim Asendorf: a 2024 profile dates the first work made with the technique to 2010 and says the code was made open source in 2012, in the repository ASDFPixelSort ([Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)). The original ran as a script in Processing, the programming environment for visual artists ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)). Later ports followed, for example a C++ port by Tal Hendrickse that was first meant as an audio-reactive composition ([Goldsmiths](https://www.doc.gold.ac.uk/creativeprojects/?p=1935)).

Difference to the existing chapter [Datamosh Compression Glitch](../../../docs/ideas/datamosh-compression-glitch.md): datamosh breaks the codec and drags old pixels along motion vectors. Pixel sorting breaks nothing in the file. It is a clean, deliberate image algorithm that works on a single frame at a time, with no temporal memory and no codec.

## Key works and artists
- Kim Asendorf, the originator of the technique; the first pixel-sorted work is dated 2010 ([Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)). Sessions names his series *Mountain Time* as his best known pixel-sorting work ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)).
- Alex Manthei and Evelyn Siegmund are named by Sessions as notable pixel-sorting artists ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)).
- @pixelsorter, a Twitterbot by Ways Spurr-Chen (Ruby on Rails) with presets, plus an After Effects plugin and a Photoshop action show how the look went mainstream ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)).
- Real-time tools exist: Max/Jitter ships `jit.fx.pixelsorting`, described as real-time pixel sorting on a texture ([Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting)). In TouchDesigner, Bileam Tschepe (elekktronaut) published a tutorial for a pseudo pixel sorting built from TOPs and a feedback loop, 18 March 2020 ([Derivative](https://derivative.ca/community-post/tutorial/pixel-sorting/62656)).

## How it works
Asendorf's script (as shown in a Processing forum copy by another user, Steve Cutler) works in two passes. First every column, then every row. In each line it finds a run: it starts at the first pixel that meets a condition and ends at the first pixel that breaks it. It copies that run, sorts it, and writes it back. Three modes choose the condition: not black, brightness above a threshold (the default, 50 on a 0 to 255 scale), or a white threshold. The sort compares packed colour integers, so for opaque pixels the order is by red, then green, then blue ([Processing forum](https://forum.processing.org/one/topic/attempting-to-modify-kim-asendorf-s-asdfpixelsort)).

In plain words: a threshold mask cuts each row into segments, and inside each segment pixels are lined up from one end of a sort key to the other. Where the mask is off, the picture stays intact. That is why shapes stay readable while their edges smear into streaks.

Real-time version in Jitter: sort axis (horizontal or vertical), direction (ascending or descending), a threshold on the red channel that decides which pixels are eligible, an invert switch and an iteration cap (default 1000) ([Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting)). The Hendrickse tool sorts by brightness, lightness, saturation, or the red, green or blue value, but runs on the CPU and is slow; its author notes that shaders suit real-time graphics better ([Goldsmiths](https://www.doc.gold.ac.uk/creativeprojects/?p=1935)).

## Visual language
Pixels "rain down" in semi-orderly clusters of lines ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)). Bright areas become combed gradients running to one side, edges drip, dark areas hold the shape. The streaks are hard-edged and axis-aligned, so the image looks like a waterfall or a barcode fused to a photo. Sorting by hue gives rainbow stripes, by brightness gives smooth light-to-dark ramps. Rhythm comes from where the threshold cuts: a moving threshold makes streak boundaries flicker along contours.

## Live potential
- **Kick**: pulse the threshold so a wave of sorting opens, then relaxes; or flip the sort direction on each kick.
- **Bass**: drive streak length (segment cap) so low energy stretches the drips.
- **Hi-hats**: toggle horizontal and vertical axis, or step through the sort key (brightness, hue, saturation) per hit.
- **BPM**: sweep a sorted band across the frame once per bar, keeping the rest of the image clean.
- **MIDI faders**: threshold, invert, sort key, axis, direction, mix with the clean source.
- **Layering**: put it over camera or Unreal footage with a mask, or sort only one layer in a Resolume stack. A Spout/NDI feed into TouchDesigner or Jitter-style shader works, since a shader operates on one texture.
- **Boring risk**: a fixed threshold on a static image is a still filter. Needs moving threshold, moving source with strong luminance contrast and resets to the clean image. Horizontal streaks across a whole 1080p frame can turn to flat gradient mush if the threshold is too low.
- **Caution**: a true sort is sequential, so a literal GPU version needs a parallel sort or capped iterations (Jitter exposes an iteration cap); TouchDesigner's well-known approach is a pseudo pixel sort ([Derivative](https://derivative.ca/community-post/tutorial/pixel-sorting/62656), [Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting)).

## Variations
1. **Diagonal and radial sort**: sort along angles or from the centre outward instead of rows and columns.
2. **Kick-gated bands**: only a moving band is sorted; kick resets its position, hats shrink it.
3. **Depth-sorted**: use a depth or edge mask from Unreal (via Spout) as the threshold so only the foreground melts.
4. **Two-key sort**: sort by brightness horizontally, then hue vertically, or cross-fade between keys on a fader.
5. **Frozen streak trails**: feed the sorted output into a feedback loop with slow decay, so streaks accumulate between beats.

## Facts
- The first pixel-sorted artwork is dated 2010; the code went open source in 2012 ([Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)).
- The classic script sorts columns first, then rows, in a single pass each ([Processing forum](https://forum.processing.org/one/topic/attempting-to-modify-kim-asendorf-s-asdfpixelsort)).
- Sorting packed colour integers means the visible order is red-first, not truly by brightness, unless a brightness key is used ([Processing forum](https://forum.processing.org/one/topic/attempting-to-modify-kim-asendorf-s-asdfpixelsort)).
- Jitter's real-time object caps iterations at 1000 by default and thresholds on the red channel ([Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting)).
- A C++ port started as an audio-reactive piece; its author concluded shaders would be the better route for real-time ([Goldsmiths](https://www.doc.gold.ac.uk/creativeprojects/?p=1935)).
- A Twitterbot, an After Effects plugin and a Photoshop action made the look mainstream ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)).

## Visual references
- [Pixel Sorting for Beginners and Intermediate, Derivative](https://derivative.ca/community-post/tutorial/pixel-sorting/62656) — TouchDesigner pseudo pixel sort tutorial by Bileam Tschepe, feedback-loop based.
- [jit.fx.pixelsorting, Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting) — reference page for a real-time pixel-sorting effect with threshold, axis and direction.
- [Kim Asendorf: From Pixel to Paradigm, Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/) — profile with an early pixel-sorted image and the origin story.
- [Goldsmiths creative project: pixel sorting tool](https://www.doc.gold.ac.uk/creativeprojects/?p=1935) — C++ sorter with selectable sort keys, originally audio-reactive.

## Lead image
NONE. No free-licence pixel-sorting image could be verified on a Commons file page (Commons API access was blocked in this run), and no Unsplash/Pexels photo resembles the look.

## Quotation images
none

## Sources
- [Fakewhale, Kim Asendorf: From Pixel to Paradigm](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)
- [Sessions, All about glitch pixel sorting](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)
- [Goldsmiths creative projects](https://www.doc.gold.ac.uk/creativeprojects/?p=1935)
- [Processing forum, ASDFPixelSort modification](https://forum.processing.org/one/topic/attempting-to-modify-kim-asendorf-s-asdfpixelsort)
- [Cycling '74, jit.fx.pixelsorting](https://docs.cycling74.com/reference/jit.fx.pixelsorting)
- [Derivative, Pixel Sorting tutorial](https://derivative.ca/community-post/tutorial/pixel-sorting/62656)
