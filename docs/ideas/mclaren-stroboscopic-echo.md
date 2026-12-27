---
tags:
  - look
  - echo
  - film
  - dance
  - silhouette
---

# McLaren Stroboscopic Echo

> One dancer becomes a chain of glowing bodies, and stillness makes her one again.

![A cyclist repeated across a dark background in successive pedalling positions](https://api.nga.gov/iiif/203975e3-9668-4898-9294-157266a70fa7/full/!800,800/0/default.jpg)
*A precursor, not McLaren's film: one cyclist repeated across a dark ground in successive pedalling positions, Chronophotograph of a Man on a Bicycle, c. 1885–1890, courtesy National Gallery of Art, Washington. Image: [Étienne-Jules Marey](https://www.nga.gov/collection/art-object-page.125658.html), [CC0](https://creativecommons.org/publicdomain/zero/1.0/).*

## The idea

A white figure stands on pure black. It moves, and splits into whole copies of itself, each a fixed slice of time behind the last. A raised arm becomes a wing. A walk becomes a frieze. When the figure stops, the copies slide back onto it. No pixel bends. That sets this look apart from [slit-scan](time-displacement-slit-scan.md).

The reference is Norman McLaren's [*Pas de deux*](https://en.wikipedia.org/wiki/Pas_de_deux_(film)) (1968). Its white-costumed dancers were filmed in a black studio and lit from the side, so mainly their outlines show ([NFB collection](https://collection.nfb.ca/film/pas_de_deux_en)). The multiples came later, from high-contrast stock and step-and-repeat printing on an optical printer ([Socks Studio](https://socks-studio.com/?p=3982)). The same shot was printed onto itself several times, each pass starting a few frames later ([Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)).

On a club screen, black stays dark and only the body builds up. Use footage with one clear figure on black: a live camera against black cloth with side light, keyed or depth-masked video, or a rendered figure. Bright or busy footage turns the copies to grey mush. So does a figure that fills the frame.

## Origins and references

- Norman McLaren, *Pas de deux*, 1968, National Film Board of Canada, 13 minutes. Dancers Margaret Mercier and Vincent Warren, photography by Jacques Fogel, choreography by Ludmilla Chiriaeff ([Wikipedia](https://en.wikipedia.org/wiki/Pas_de_deux_(film))). [Full film on the NFB YouTube channel](https://www.youtube.com/watch?v=WopqmACy5XI).
- Étienne-Jules Marey, [*Chronophotograph of a Man on a Bicycle*](https://www.nga.gov/collection/art-object-page.125658.html), c. 1885–1890, National Gallery of Art. An older root: one rider in successive positions.
- Étienne-Jules Marey with Charles Fremont, [*Chronophotograph*](https://www.metmuseum.org/art/collection/search/265094), 1894, The Met. Blacksmiths at the anvil; overlapping arcs trace the effort of the strikes.
- Harold Edgerton, [multiflash photograph of a golfer's swing](https://collection.sciencemuseumgroup.org.uk/objects/co8246825/multiflash-photograph-of-a-golfers-swing), Science Museum Group. The idea made with a strobe, at 120 flashes per second.

## Visual language

- **Shape:** white or rim-lit figures on black. No set, no horizon. Fans, arcs and accordion chains.
- **Color:** monochrome by default. The live copy is pure white. Older copies only dim. Contour does the work, not texture.
- **Motion:** spacing on screen is speed times delay. Fast limbs spread wide. Slow hips stay bunched.
- **Rhythm:** unfolding and folding. Stillness is the rest. The chain closing into one body is the payoff.
- **Arc:** in the film the overlays build in steps, from double and triple to six, nine and eleven ([Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)). Play it as a phrase, not a constant filter.

## See it

- [Pas de deux, full film](https://www.youtube.com/watch?v=WopqmACy5XI) — the unfolding and folding in motion (YouTube, NFB).
- [Pas de deux on Vimeo](https://vimeo.com/40184263) — the same film, credited to the National Film Board of Canada.
- [NFB collection page](https://collection.nfb.ca/film/pas_de_deux_en) — official film page with key art.
- [Marey, man on a bicycle](https://www.nga.gov/collection/art-object-page.125658.html) — a chain of repeated figures on a dark ground.
- [Trails & Frame Delays: TouchDesigner Tutorial 041](https://www.youtube.com/watch?v=6Kj8HFEBcTA) — how to build the delayed copies (The Interactive & Immersive HQ).

## Code design

Key the figure to white on true black. Write each frame into a ring buffer. Read N taps back from it, `k · delay · open` frames old, weight each by `decay^k`, and combine them.

- **Buffer, not feedback.** Feedback smears and fades. A buffer gives separate, countable copies, like the Cache TOP route in TouchDesigner ([Derivative](https://derivative.ca/community-post/tutorial/trails-frame-delays-touchdesigner-tutorial/64075)).
- **Delay in frames:** `fps · (60 / BPM) · 4 · note`. At 60 fps and 128 BPM a 1/16 note is about 7 frames.
- **Open:** a 0 to 1 control that scales every delay. At 0 all copies sit on the live frame. At 1 the fan is fully open.
- **Combine:** Lighten (max) is calm and never clips. Add, with a soft clip, flares where copies overlap.
- **Crisp taps:** round each tap to a whole frame. Blended frames make mushy doubles.
- **Key:** `smoothstep(black, black + knee, luma)`, then a gamma of 1.0 to 2.2 to thin the body fill and keep the lit edge.

=== "Resolume Wire"
    - Run the key (luma, smoothstep, gamma) in a Shader/ISF node, then feed a **Ring Buffer** node (96 frames at 960×540).
    - Add one **Read** node per copy, `k · delay · open` frames back. A **Sequence** or **Split** also works for a stepped delay ([Resolume forum](https://resolume.com/forum/viewtopic.php?p=88114)).
    - Multiply each read by `decay^k` and its colour. Combine with Lighten blends, or **Merge** in add mode.
    - Build all 12 branches and set unused ones to opacity 0.
    - Do not rely on buffered ISF passes for the history; a [forum thread](https://resolume.com/forum/viewtopic.php?p=104973) reports them unreliable in Wire.
    - In Arena, put the effect on the source layer, blend Add, over black. Bloom and grain stay on the master.
    - No patch, recorded clips only: stack one clip on 4–8 layers, offset each by the delay, set the upper ones to Lighten at `decay^k` opacity, and luma-key each. `open` cannot be animated this way.

=== "Unreal Engine 5.7"
    - Source: a mannequin in an empty level with a black unlit backdrop and one rim light, or a Spout/NDI camera feed on a plane. A **SceneCaptureComponent2D** writes it to a 960×540 render target.
    - History: 96 render targets or a 12×8 atlas. Each tick a Blueprint draws the capture into the next slot with **Draw Material to Render Target**.
    - Composite material: up to 12 samples, each times `decay^k` and a ramp colour, joined by **Max** or **Add** with a soft clip. The first copy stays pure white.
    - Post-process: modest bloom and manual exposure, so black stays black.
    - Expose copies, delay, open, decay, black, hue spread and mode in a Remote Control preset. Send the output to Resolume by Spout or NDI and blend it with Add.

=== "GODOT"
    - A **SubViewport** runs the key as a CanvasItem shader on the camera or video.
    - Keep the history on the GPU: copy each keyed frame into one layer of a **Texture2DArray** (RenderingDevice copy or compute pass). Avoid CPU readback and long chains of SubViewports.
    - A full-screen CanvasItem shader samples the array from a `head` uniform, loops up to 12 copies and max-combines them.
    - Add WorldEnvironment glow. Output to Resolume through a Spout addon where the platform has one, or run it as the final output.

## On stage

**Place in the chain:** this look works on the keyed figure, so key first and echo before any master effect. Then add it over a dark, slow ground. Keep that ground out of the buffer, or it echoes too. Master order comes last: bloom, grain, black clamp. Skip chromatic aberration; it breaks the contour.

**Audio**

- **Kick:** open jumps to the set value and closes again with a 250–450 ms release.
- **Snare or clap:** freeze the chain as a still layer for one beat.
- **Hi-hats:** flicker only the two oldest copies. Keep full-frame flashes under 3 per second.
- **Loudness:** raise the resting open value through a build. Drop it in the break.
- **Delay:** take it from the beat clock, not from audio analysis, so copies stay on the grid.

**MIDI**

| Control | Range (default) | Mapping |
|---|---|---|
| Copies | 1–12 (6) | KeyStep 37 knob |
| Delay | 1/32 to 1/4 note (1/16) | BeatStep Pro encoder, stepped |
| Open | 0–1 (rest 0.25) | Kick gate from a BeatStep Pro drum track |
| Decay | 0.5–0.95 (0.78) | KeyStep 37 mod strip or knob |
| Black level | 0–0.4 (0.12) | Knob, set at soundcheck |
| Hue spread | 0–1 (0) | Knob |
| Fold, reverse, mirror, freeze, Lighten/Add | on/off | Pads |

**Phrase and transitions**

- Over 32 bars, go from 2 copies to 3–4, then 6, then 9–11.
- In the break, use 1–2 copies, a 1/8 delay and a 2–4 s release.
- On the drop, open fully, set 11 copies and switch to Add for one bar.
- Or hold the fan open through the riser and snap `open` to 0 on the downbeat. The chain collapses into one body.

**Performance tips**

- 96 single-channel frames at 960×540 take about 50 MB. RGBA8 takes about 200 MB.
- 96 frames hold 12 copies at 1/16 and 120 BPM. For 1/8 or 1/4 delays, use fewer copies or a longer buffer.
- Lock source and output to the same frame rate. Dropped frames make copies jitter.
- Flush the buffer on every camera cut, so two shots never mix.
- Keep the figure under about 30 % of the frame width. On wide LED strips, crop around it first.
- On LED walls, keep black truly off and the oldest copy above about 12 % brightness.
- Black cloth, side light and light clothing matter more than GPU power.

## Variations

- **Drum-written delays:** each copy takes its delay from a BeatStep Pro pattern, so the spacing shows the rhythm.
- **Keyboard chronophony:** each held KeyStep key is one copy. The interval sets its delay. A chord is a fan.
- **Tempo colour:** the live body stays white. Older copies run from ice cyan `#7FD6FF` to deep blue `#3B4CFF`, or amber `#FFB36B` to red `#FF3D6E`, changing per bar.
- **Depth echo:** put each delayed silhouette on its own plane, 40–80 cm behind the last, and orbit the camera. The chain becomes a corridor.
- **Predictive fold:** with recorded clips, show future frames too. The chain opens ahead of the dancer and collapses on the drop.
- **Mirror duet:** flip the odd copies.

## Did you know?

- Sources give the largest number of multiples as [ten](https://en.wikipedia.org/wiki/Pas_de_deux_(film)) or [eleven](https://miff.com.au/festival-archive/films/16157/pas-de-deux).
- The music reworks a panpipe recording of "Song of the River Olt" by Constantin Dobre and the United Folk Orchestra of Romania ([Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)).
- The film won a BAFTA in 1969 and was nominated for an Academy Award for live action short, under the title *Duo* ([Wikipedia](https://en.wikipedia.org/wiki/Pas_de_deux_(film))).
- Marey's 1882 chronophotographic gun took twelve successive photographs ([Wikipedia](https://en.wikipedia.org/wiki/Chronophotography)).

## Sources

- [Pas de deux (film), Wikipedia](https://en.wikipedia.org/wiki/Pas_de_deux_(film))
- [Pas de deux, NFB collection](https://collection.nfb.ca/film/pas_de_deux_en)
- [Pas de deux, Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)
- [Socks Studio](https://socks-studio.com/?p=3982)
- [Pas de deux, MIFF archive](https://miff.com.au/festival-archive/films/16157/pas-de-deux)
- [Pas de deux on Vimeo](https://vimeo.com/40184263)
- [Pas de deux, NFB on YouTube](https://www.youtube.com/watch?v=WopqmACy5XI)
- [Marey, Man on a Bicycle, NGA](https://www.nga.gov/collection/art-object-page.125658.html)
- [NGA terms and notices](https://www.nga.gov/terms-and-notices)
- [Marey and Fremont, The Met](https://www.metmuseum.org/art/collection/search/265094)
- [Edgerton, Science Museum Group](https://collection.sciencemuseumgroup.org.uk/objects/co8246825/multiflash-photograph-of-a-golfers-swing)
- [Chronophotography, Wikipedia](https://en.wikipedia.org/wiki/Chronophotography)
- [Trails & Frame Delays, Derivative](https://derivative.ca/community-post/tutorial/trails-frame-delays-touchdesigner-tutorial/64075)
- [TouchDesigner Tutorial 041, YouTube](https://www.youtube.com/watch?v=6Kj8HFEBcTA)
- [Wire variable step delay, Resolume forum](https://resolume.com/forum/viewtopic.php?p=88114)
- [ISF buffers in Wire, Resolume forum](https://resolume.com/forum/viewtopic.php?p=104973)
- [NFB terms of use](https://help.nfb.ca/terms/)
