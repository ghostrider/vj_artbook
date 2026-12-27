# McLaren Stroboscopic Echo — research

Scope: a look that adds whole, discrete, delayed copies of a figure on black. It is not the existing chapter `time-displacement-slit-scan`, where each pixel or line of one image reads from a different moment and the body bends. Here every copy stays undistorted.

## Origin
- [Pas de deux](https://en.wikipedia.org/wiki/Pas_de_deux_(film)) (1968, 13 minutes, National Film Board of Canada) was directed by Norman McLaren, with dancers Margaret Mercier and Vincent Warren, photography by Jacques Fogel and choreography by Ludmilla Chiriaeff.
- The dancers, in white costumes, were filmed in a black-walled, black-floored studio and lit from the side, so mainly their outlines show ([NFB collection](https://collection.nfb.ca/film/pas_de_deux_en)).
- The multiples were made afterwards: high-contrast stock and step-and-repeat printing on an optical printer ([Socks Studio](https://socks-studio.com/?p=3982)).
- An older root is chronophotography: Étienne-Jules Marey's [man on a bicycle](https://www.nga.gov/collection/art-object-page.125658.html) (c. 1885–1890) repeats one rider across a dark ground in successive positions.

## Key works and artists
- Norman McLaren, *Pas de deux*, 1968: [full film on the NFB YouTube channel](https://www.youtube.com/watch?v=WopqmACy5XI). The reference for this look.
- Étienne-Jules Marey, [Chronophotograph of a Man on a Bicycle](https://www.nga.gov/collection/art-object-page.125658.html), c. 1885–1890, National Gallery of Art. Multiple exposures side by side on dark.
- Etienne-Jules Marey with Charles Fremont, [Chronophotograph](https://www.metmuseum.org/art/collection/search/265094), 1894, The Met. Blacksmiths at the anvil; the overlapping arcs of the strikes trace the effort of the work.
- Harold Edgerton, [multiflash photograph of a golfer's swing](https://collection.sciencemuseumgroup.org.uk/objects/co8246825/multiflash-photograph-of-a-golfers-swing), Science Museum Group. The same idea made with a strobe, at 120 flashes per second.

## How it works
- One shot is printed onto itself several times, each pass starting a few frames later than the one before ([Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)).
- Black adds no light, so only the bright figure builds up. A moving body lands in a different place in each pass and reads as a chain. A still body lands on itself and reads as one.
- Spacing on screen is speed times delay: fast limbs spread wide, slow hips stay bunched.
- Digital form: keep a ring buffer of frames and combine `frame(t - k*d)` for `k = 0..N-1` with Lighten, Screen or Add, each weighted by `decay^k`. Lighten keeps levels stable; Add clips to white where copies overlap.
- At 60 fps and 128 BPM a 1/16 note is about 7 frames, so 10 copies need roughly 64 frames of history.
- TouchDesigner route: frame delays and trails built with the Cache TOP rather than a feedback loop ([Derivative tutorial](https://derivative.ca/community-post/tutorial/trails-frame-delays-touchdesigner-tutorial/64075)). A feedback loop smears and fades; a cache gives separate, countable copies.

## Visual language
- White or rim-lit figures on pure black; no set, no horizon.
- Fans, arcs and accordion chains: a raised arm becomes a wing, a walk becomes a frieze.
- Rhythm comes from unfolding and folding. Stillness is the rest, and the chain closing into one body is the payoff.
- In the film the overlays build up in steps, from double and triple to six, nine and eleven ([Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)). The effect is a phrase with an arc, not a constant filter.
- Monochrome and slow. Contour does the work, not texture.

## Live potential
- **Kick:** open the fan (delay jumps from 0 to the set value) and let it close before the next beat.
- **Snare/clap:** freeze the current chain as a still layer for one beat.
- **Hi-hats:** flicker only the oldest copies, or add one copy per hit.
- **BPM:** quantise delay to 1/32, 1/16 or 1/8 so the copies land on the grid.
- **Faders:** copy count, delay, decay, black level (key threshold), rim contrast, hue spread across copies.
- **Pads:** fold (all delays to zero), reverse order, mirror.
- **Source:** a live camera against black cloth with side light, keyed or depth-masked footage, or a UE mannequin or Niagara figure rendered on black and sent over Spout.
- **Layering:** Add or Screen over a dark, slow background. Keep the background out of the buffer so it does not echo.
- **What makes it boring or bad:** busy or bright footage (copies turn to grey mush), a locked constant delay for minutes, a figure that barely moves, a figure filling the frame so copies cannot separate, and camera cuts that leave two shots in the buffer.

## Variations
1. **Drum-written delays:** each copy gets its own delay from a BeatStep Pro pattern, so the spacing of the chain shows the rhythm.
2. **Keyboard chronophony:** each held KeyStep key is one copy, with the interval setting its delay; a chord is a fan.
3. **Tempo colour:** the live body stays white, older copies take a two- or three-colour ramp that shifts per bar.
4. **Depth echo in UE:** place the delayed silhouettes on planes receding in Z and orbit the camera, so the chain becomes a corridor.
5. **Predictive fold:** with recorded clips, show copies from future frames too, so the chain opens ahead of the dancer and collapses into the body on the drop.

## Facts
- Sources give the maximum number of multiples as [ten](https://en.wikipedia.org/wiki/Pas_de_deux_(film)) or [eleven](https://miff.com.au/festival-archive/films/16157/pas-de-deux); either way, about ten copies is enough.
- The film was shot on black-and-white 35mm Kodak stock at half speed ([Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)).
- The music is reworked from a panpipe recording of "Song of the River Olt" by Constantin Dobre and the United Folk Orchestra of Romania ([Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)).
- It won a BAFTA in 1969 and was nominated for an Academy Award for live action short, under the title *Duo* ([Wikipedia](https://en.wikipedia.org/wiki/Pas_de_deux_(film))).
- Marey's 1882 chronophotographic gun took twelve successive photographs ([Wikipedia: Chronophotography](https://en.wikipedia.org/wiki/Chronophotography)).

## Visual references
- [Pas de deux, full film](https://www.youtube.com/watch?v=WopqmACy5XI) — YouTube, channel NFB; the unfolding and folding in motion.
- [Pas de deux on Vimeo](https://vimeo.com/40184263) — the same film, credited to the National Film Board of Canada.
- [NFB collection page](https://collection.nfb.ca/film/pas_de_deux_en) — official film page with key art.
- [Marey, man on a bicycle](https://www.nga.gov/collection/art-object-page.125658.html) — a chain of repeated figures on a dark ground.
- [Trails & Frame Delays: TouchDesigner Tutorial 041](https://www.youtube.com/watch?v=6Kj8HFEBcTA) — YouTube, channel The Interactive & Immersive HQ; how to build the delayed copies.

## Lead image
- kind: free
- image_url: https://api.nga.gov/iiif/203975e3-9668-4898-9294-157266a70fa7/full/!800,800/0/default.jpg
- page_url: https://www.nga.gov/collection/art-object-page.125658.html
- shows: a cyclist repeated across a dark background in successive pedalling positions (a chronophotographic precursor, not McLaren's film; caption it as such)
- author: Étienne-Jules Marey, *Chronophotograph of a Man on a Bicycle*, c. 1885–1890; courtesy National Gallery of Art, Washington
- license: CC0 ([NGA terms](https://www.nga.gov/terms-and-notices))
- license_url: https://creativecommons.org/publicdomain/zero/1.0/

## Quotation images
none. The [NFB terms](https://help.nfb.ca/terms/) forbid reproducing or displaying its images without written permission, so *Pas de deux* is linked only.

## Sources
- https://en.wikipedia.org/wiki/Pas_de_deux_(film)
- https://collection.nfb.ca/film/pas_de_deux_en
- https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968
- https://socks-studio.com/?p=3982
- https://miff.com.au/festival-archive/films/16157/pas-de-deux
- https://vimeo.com/40184263
- https://www.youtube.com/watch?v=WopqmACy5XI
- https://www.nga.gov/collection/art-object-page.125658.html
- https://www.nga.gov/terms-and-notices
- https://www.metmuseum.org/art/collection/search/265094
- https://collection.sciencemuseumgroup.org.uk/objects/co8246825/multiflash-photograph-of-a-golfers-swing
- https://en.wikipedia.org/wiki/Chronophotography
- https://derivative.ca/community-post/tutorial/trails-frame-delays-touchdesigner-tutorial/64075
- https://www.youtube.com/watch?v=6Kj8HFEBcTA
- https://help.nfb.ca/terms/
