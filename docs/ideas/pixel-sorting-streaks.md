---
tags:
  - look
  - glitch
  - pixel-sorting
  - video
  - computer-art
---

# Pixel Sorting Streaks

> Bright pixels line up and run, the shadows hold the shape: a picture melts into combed, dripping streaks.

## The idea

Pixel sorting reorders the pixels in an image's rows or columns by a property such as brightness or hue ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)). A threshold mask decides which pixels take part. Inside each eligible run, pixels are lined up from one end of the sort key to the other. Where the mask is off, the picture stays intact. That is why shapes stay readable while their edges smear into streaks.

The look is tied to Kim Asendorf. A 2024 profile dates his first pixel-sorted work to 2010 and says the code went open source in 2012 ([Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)). It differs from the existing chapter [Datamosh Compression Glitch](datamosh-compression-glitch.md). Datamosh breaks the codec and drags old pixels along motion vectors. Pixel sorting breaks nothing in the file. It is a clean, deliberate algorithm on a single frame, with no temporal memory.

On a club screen the streaks give hard, axis-aligned structure that reacts to light. A moving threshold makes the streak boundaries flicker along contours, and a beat can open or close the melting. The look suits footage with strong luminance contrast: camera feeds, Unreal renders, high-contrast clips. Flat footage sorts to mush. A fixed threshold on a static image is only a still filter, so the source and the threshold must move.

## Origins and references

- **Kim Asendorf** is the originator of the technique. His first pixel-sorted work is dated 2010 ([Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)). Sessions names his series *Mountain Time* as his best known pixel-sorting work ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)).
- **Alex Manthei and Evelyn Siegmund** are named by Sessions as notable pixel-sorting artists ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)).
- **ASDFPixelSort** is the original script, written in Processing. It works in two passes, first every column, then every row. In each line it finds a run that starts at the first pixel meeting a condition and ends at the first pixel breaking it, then sorts that run and writes it back. The default condition is brightness above a threshold of 50 on a 0 to 255 scale ([Processing forum](https://forum.processing.org/one/topic/attempting-to-modify-kim-asendorf-s-asdfpixelsort)).
- **Mainstream tools**: the Twitterbot @pixelsorter by Ways Spurr-Chen, an After Effects plugin and a Photoshop action ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)).
- **Real-time versions**: Max/Jitter ships `jit.fx.pixelsorting`, real-time pixel sorting on a texture ([Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting)). Bileam Tschepe (elekktronaut) published a TouchDesigner tutorial for a pseudo pixel sort built from TOPs and a feedback loop on 18 March 2020 ([Derivative](https://derivative.ca/community-post/tutorial/pixel-sorting/62656)).
- **Tal Hendrickse** made a C++ port, first meant as an audio-reactive composition. It runs on the CPU and is slow, and its author notes that shaders suit real-time graphics better ([Goldsmiths](https://www.doc.gold.ac.uk/creativeprojects/?p=1935)).

## Visual language

Pixels "rain down" in semi-orderly clusters of lines ([Sessions](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)). Bright areas become combed gradients running to one side, edges drip, dark areas hold the shape. The streaks are hard-edged and axis-aligned, so the image looks like a waterfall or a barcode fused to a photo. Every stripe is one pixel wide, with crisp ends where the threshold cuts. Nothing is blurred.

Sorting by brightness gives smooth light-to-dark ramps. Sorting by hue gives rainbow stripes. Angle 90 degrees is vertical rain, 0 degrees a horizontal smear, 30 to 60 degrees a diagonal tear.

The default mood is cold and technical, close to the Asendorf stills. The palette comes from the footage: a near-black floor `#050507`, cool shadows `#1B1F3B`, sodium orange `#FF6A13`, magenta `#FF2E88` for hue-sort peaks, cyan `#19E3FF` as counter-colour, warm white `#F4F1EA` for streak ends. Rhythm comes from where the threshold cuts. Streaks grow while the music builds and snap back to the clean image on a kick or a bar.

## See it

- [Pixel Sorting for Beginners and Intermediate, Derivative](https://derivative.ca/community-post/tutorial/pixel-sorting/62656) — TouchDesigner pseudo pixel sort tutorial by Bileam Tschepe, feedback-loop based.
- [jit.fx.pixelsorting, Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting) — reference page for a real-time pixel-sorting effect with threshold, axis and direction.
- [Kim Asendorf: From Pixel to Paradigm, Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/) — profile with an early pixel-sorted image and the origin story.
- [Goldsmiths creative project: pixel sorting tool](https://www.doc.gold.ac.uk/creativeprojects/?p=1935) — C++ sorter with selectable sort keys, originally audio-reactive.

## Code design

A true sort is sequential, so the GPU version uses an odd-even transposition sort, a parallel bubble sort ([Zucconi](https://www.alanzucconi.com/2017/12/13/gpu-sorting-1/)). Three passes run per frame.

- **Pass A, key and mask.** It computes a sort key (luma by default, or hue, saturation, one channel) and an eligibility flag from a threshold (`lo = 0.20`, matching Asendorf's 50/255 default). A band window and an optional Unreal depth matte multiply into the flag.
- **Pass B, sort engine.** Each pixel pairs with one neighbour along the sort axis, and the pairing alternates every step. The left member keeps the smaller key, the right the larger. Pixels that are not eligible never move, which reproduces the run boundaries of the original. K steps (8 to 64) run per frame in a persistent ping-pong buffer, so streaks visibly grow over time.
- **Pass C, unrotate and upscale.** For angled sorts the source is rotated into an oversized buffer, sorted horizontally and rotated back, with nearest sampling both ways.

Fresh source is mixed into the buffer by a `refresh` value. At 1.0 the sort follows motion tightly. At 0.02 to 0.15 streaks accumulate and motion leaves sorted trails ([ISF Sorting Smear](https://docs.rs/crate/isf/latest/source/test_files/Sorting%20Smear.fs) uses a similar persistent idea). A cheap "drip" engine replaces the true sort with a feedback loop where bright pixels travel downstream, after the TouchDesigner approach ([Derivative](https://derivative.ca/community-post/tutorial/pixel-sorting/62656)).

The sorted output sits over the background in Normal blend, not Add, since sorting is a re-ordering and not light. A clean copy of the source sits beneath, with a `mix` fader as the reset tool. Post: Bloom (threshold 0.75, intensity 0.6), optional RGB split along the sort axis. No grain, no sharpen.

=== "Resolume Wire"
    No stock Arena effect does a true sort, so the core is built in Wire. Resolume supports ISF through Wire ([Resolume ISF](https://resolume.com/support/en/isf)).

    - Effect Input goes to an ISF node "PS_Seed" (pass A, reads source and the persistent sort buffer).
    - "PS_Sort" holds a PASSES list of about 16 entries ping-ponging between two persistent targets. Parity comes from `PASSINDEX + frameStep`, and an `activeSteps` uniform turns passes beyond `flow` into copy-through. ISF passes are fixed in the JSON header, so flow above 16 needs a second chained node.
    - A third ISF node unrotates, samples nearest and mixes with the source.
    - Expose Float threshold, Int flow, Float trail, Float angle, Float band, Float bandPos, Int key, Bool invert, Bool direction and Event reset.
    - Wire users have reported odd behaviour with ISF persistent buffers ([Resolume forum](https://resolume.com/forum/viewtopic.php?p=104941)). The sort only copies 8-bit colours with nearest lookups, so it is not sensitive to this, but test reset and the trail mix early.
    - Cheap fallback: the drip engine as one ISF node with one persistent pass.

=== "Unreal Engine 5.7"
    - Render targets `RT_SortA`, `RT_SortB` (RGBA8, 960x540, Nearest) and `RT_Seed`.
    - Materials `M_PS_Seed` (luma via dot product, hue math, threshold, rotator) and `M_PS_Step` (parity from the pixel coordinate, two texture samples at plus and minus one texel, Lerp to pick the partner), drawn with Draw Material to Render Target.
    - A Blueprint on Tick draws the seed, then loops Flow times, alternating between A and B and setting a `Step` scalar on a dynamic material instance. The final target feeds a plane or post-process material that unrotates and mixes.
    - Alternative: a Niagara Grid2D Collection with a Simulation Stage (Num Iterations = flow) doing the same neighbour compare, useful if the sort should later drive particles.
    - Depth-only melt: feed SceneDepth into the seed material and require depth below a near cut.
    - A Remote Control preset exposes Threshold, Flow, Trail, Angle, BandWidth, BandPos, KeyMode, Direction, Reset and Mix, mapped to the KeyStep knobs via OSC and MIDI. Output goes to Resolume via Spout, or via NDI to the FOH machine.

=== "GODOT"
    - Three SubViewports (`Seed`, `SortA`, `SortB`), each with a full-rect ColorRect running a `canvas_item` shader. Nearest filtering, Update Mode Always, Clear Mode Never on the sort viewports.
    - Each viewport renders once per frame, so two sort viewports give only 2 steps per frame. For more, chain N viewports, or use a compute shader through RenderingDevice with a loop of dispatches.
    - Uniforms cover `lo`, `hi`, `invert`, `key_mode`, `step`, `direction`, `angle`, `refresh`, `band_pos`, `band_width` and `mix_clean`.
    - The Fragmented project ships a Godot pixel-sort shader include based on odd-even sort ([Fragmented](https://remotebranch.eu/ChaoticByte/Fragmented/src/branch/main/shaderlib/pixelsort.gdshaderinc)).
    - Output via Spout or NDI through a GDExtension, or capture the window.

## On stage

**Chain position.** Put the sort last in the effects chain, after the pre-grade (Levels, contrast +15 to 25 percent so the threshold has clean edges to bite on), followed only by Bloom and the optional RGB split.

**Audio reactivity.**

| band | drives | smoothing |
|------|--------|-----------|
| Kick (40-120 Hz onset) | threshold dips by 0.15, optional reset | attack 10-40 ms, release 250-400 ms |
| Bass energy (40-200 Hz) | flow, up to +32 steps | attack 80 ms, release 600 ms |
| Snare / clap (1-4 kHz onset) | direction flip | instant, 120 ms lockout |
| Hats (8-12 kHz onset) | band width -20 percent | attack 5 ms, release 150 ms |
| Overall loudness | trail down during risers | 2 s average |

Keep the threshold release slow. A threshold that flickers every frame makes the run boundaries buzz along contours, which reads as noise, not rhythm.

**MIDI.** KeyStep 37 knobs: 1 threshold, 2 flow, 3 trail, 4 angle (in 90 degree detents), 5 band. A fader sets `mix` for the crossfade to the clean source. BeatStep Pro pads: key (luma, hue, saturation), invert, direction, a 0/90 angle toggle, and reset, which sends `mix` to 100 percent for one beat.

**Arrangement.**

- Verse: luma key, `lo` drifting between 0.15 and 0.45 over 8 to 16 bars.
- Build: `refresh` falls from 1.0 to 0.05 over the riser, so streaks get longer and stickier.
- Drop: reset on beat 1, K to 64, `lo` to 0.1, hue key for one bar, then back to luma.
- Break: `mix` at 60 to 80 percent clean, K = 4, refresh 1.0. Only the band sorts.
- Band sweep: `bandPos` follows the bar phase, 0 to 1 over one bar, with a band width of 0.1 to 0.4 of frame height.

**Tips.**

- Layer it over camera or Unreal footage with a mask, or sort only one layer in a Resolume stack. A Spout or NDI feed works, since the shader operates on one texture.
- Sort at half or quarter of output resolution with nearest upscale. It is 4 to 16 times cheaper and the chunky streaks read better on LED walls. Match the sort resolution to the LED processor's real pixel map.
- Pre-grade so black sits at 2 to 4 percent and cap the white streak ends near 90 percent. Long full-white streaks make hot areas on an LED wall.
- Keep `lo` above about 0.12 on a full-frame horizontal sort, or the screen turns to flat gradient mush.
- On wide strips such as 3840x540, prefer vertical sorting, since horizontal runs get very long.
- Take parity from a global step counter, not the per-frame pass index, or odd K values stall the sort. Never use linear filtering in the chain.

## Variations

1. **Diagonal and radial sort**: sort along angles or from the centre outward instead of rows and columns.
2. **Kick-gated bands**: only a moving band is sorted. Kick resets its position, hats shrink it.
3. **Depth-sorted**: use a depth or edge mask from Unreal (via Spout) as the threshold, so only the foreground melts.
4. **Two-key sort**: brightness horizontally, then hue vertically, or cross-fade between keys on a fader.
5. **Frozen streak trails**: feed the sorted output into a feedback loop with slow decay, so streaks accumulate between beats.

## Did you know?

- The first pixel-sorted artwork is dated 2010, and the code went open source in 2012 ([Fakewhale](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)).
- The classic script sorts packed colour integers, so for opaque pixels the visible order is red first, then green, then blue. It is not truly by brightness unless a brightness key is used ([Processing forum](https://forum.processing.org/one/topic/attempting-to-modify-kim-asendorf-s-asdfpixelsort)).
- Jitter's real-time object caps iterations at 1000 by default and thresholds on the red channel ([Cycling '74](https://docs.cycling74.com/reference/jit.fx.pixelsorting)).
- A C++ port started as an audio-reactive piece, and its author concluded that shaders would be the better route for real time ([Goldsmiths](https://www.doc.gold.ac.uk/creativeprojects/?p=1935)).

## Sources

- [Fakewhale, Kim Asendorf: From Pixel to Paradigm](https://log.fakewhale.xyz/kim-asendorf-from-pixel-to-paradigm/)
- [Sessions, All about glitch pixel sorting](https://www.sessions.edu/notes-on-design/all-about-glitch-pixelsorting/)
- [Goldsmiths creative projects](https://www.doc.gold.ac.uk/creativeprojects/?p=1935)
- [Processing forum, ASDFPixelSort modification](https://forum.processing.org/one/topic/attempting-to-modify-kim-asendorf-s-asdfpixelsort)
- [Cycling '74, jit.fx.pixelsorting](https://docs.cycling74.com/reference/jit.fx.pixelsorting)
- [Derivative, Pixel Sorting tutorial](https://derivative.ca/community-post/tutorial/pixel-sorting/62656)
- [Alan Zucconi, GPU Sorting](https://www.alanzucconi.com/2017/12/13/gpu-sorting-1/)
- [Fragmented, pixelsort.gdshaderinc](https://remotebranch.eu/ChaoticByte/Fragmented/src/branch/main/shaderlib/pixelsort.gdshaderinc)
- [VIDVOX ISF, Sorting Smear](https://docs.rs/crate/isf/latest/source/test_files/Sorting%20Smear.fs)
- [Resolume, ISF](https://resolume.com/support/en/isf)
- [Resolume forum, ISF persistent buffers](https://resolume.com/forum/viewtopic.php?p=104941)
