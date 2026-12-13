# CRT Shadow Mask and Phosphor Glow — research

## Origin
The look comes from the colour cathode-ray tube. The shadow-mask idea was patented by Werner Flechsig in 1938; RCA built the first working colour tubes in 1950 and every colour TV sold until 1968 used the RCA shadow-mask concept ([Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)). Sony's Trinitron (aperture grille instead of round holes) arrived in spring 1968 (same page). As a software look, it was revived by emulation shaders; crt-royale by TroggleMonkey models shadow mask, aperture grille and slot mask, phosphor bloom, halation, convergence offsets, curvature and interlacing ([libretro docs](https://docs.libretro.com/shader/crt_royale/)).

In art, the CRT was a material long before it was a filter: from 1963 Nam June Paik bent and broke TV sets to change what the beam draws ([Tate Papers](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)).

## Key works and artists
- **Nam June Paik, Magnet TV (1965)**: a 17-inch black-and-white set with an industrial magnet on top. The field warps the broadcast image into abstract forms that change as the magnet moves ([Whitney](https://whitney.org/collection/works/6139)).
- **Nam June Paik, Zen for TV (1963, this version 1976)**: a set that arrived broken and showed the signal as a single line of light; Paik kept the fault as the work ([Smithsonian American Art Museum](https://americanart.si.edu/artwork/zen-tv-76252)).
- **Nam June Paik, Kuba TV (1963) and Participation TV (1966)**: in Kuba TV a tape recorder's sound expanded or contracted the picture; in Participation TV (1966) audiences spoke into microphones to alter a colour set's image ([Tate Papers](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)). Another Participation TV version let visitors see themselves transformed in multiple colours in real time ([EAI](https://www.eai.org/supporting-documents/690)). This is the closest historical match to an audio-reactive CRT.
- **Paik's Wobbulator (Raster Manipulation Unit)**: a CRT TV with extra circuitry so external signals distort the display, producing abstract and geometric patterns ([Make: article](https://makezine.com/2010/11/16/nam-june-paiks-wobbulator/)).
- **STRANDKØNZERT music video wall (Spiegelbilder Studio, 2018)**: a wall of 29 old CRT TVs driven by 24 Raspberry Pis showing one continuous image behind a band ([Raspberry Pi blog](https://www.raspberrypi.com/news/crt-video-walls/)).

## How it works
An electron beam sweeps the screen line by line and excites phosphors. In a colour tube, three guns fire beams through a punched metal plate (the shadow mask). Because the guns sit at different angles, each beam hits only its own colour of red, green or blue dots, usually in triangular triads. Slot masks use rectangular holes for more brightness ([Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)). Keeping the three beams aligned across the screen needs extra electronics, especially in the corners (same page); when they miss, you see colour fringes (convergence error). A magnetised mask shifts colours, which automatic demagnetising normally fixes (same page).

An emulation shader reproduces this in layers: scanline beam profile, phosphor mask pattern at a chosen triad size, bloom/halation, curvature and tilt, and per-channel convergence offsets ([libretro docs](https://docs.libretro.com/shader/crt_royale/)). The same page notes that a true shadow mask needs high resolution (1440p and up) to look right, because the triads must be much smaller than output pixels.

## Visual language
Horizontal scanlines, a fine RGB dot or stripe grid that only shows up close, glowing bright areas that bleed into neighbours, a bulged screen with dark corners, and slightly mismatched colour channels at the edges. It reads instantly as "screen" and "retro". It can be used as a finishing layer on any footage or generative image.

## Live potential
- Faders: scanline weight, mask triad size, bloom amount, curvature, convergence offset, brightness (mask darkens the image, so compensate).
- Kick: degauss-style wobble (a short rapid distortion with colour shift that decays); bass: brief bloom swell; hi-hats: scanline flicker or a rolling hum bar; BPM: a slow vertical-sync roll once per bar.
- Paik's practice (sound expanding and contracting the picture, magnets warping the image) is a good model: audio drives deflection, not only brightness.
- Layers: put it last in the Resolume chain as a group effect or Spout/NDI pass. It works over video, text, 3D from Unreal and feedback.
- Risks on a big screen: the mask pattern aliases (moire) when the projector or LED wall pixel grid clashes with the triad size, and constant scanlines become wallpaper. Keep the effect modulated, and test triad size on the real output resolution.

## Variations
1. Magnet mode: a moving virtual magnet (MIDI or OSC controlled) bends scanlines and mask locally, after Magnet TV.
2. Zen line collapse: on a drop, the picture squashes to one horizontal line of light and blooms back, after Zen for TV.
3. Per-band convergence: bass shifts red, mids green, highs blue, so the spectrum becomes colour fringing.
4. Wall of tubes: split one image over a grid of small curved CRT bezels, each with its own mask phase, like the STRANDKØNZERT wall.
5. Mask scale as a zoom: sweep triad size from huge (visible RGB dots) to invisible, so the image appears out of the grid.

## Facts
- Every colour TV sold until 1968 used RCA's shadow-mask concept ([Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)).
- The Trinitron's first sets appeared in spring 1968 (same page).
- Paik modified about a dozen TV sets for his 1963 Wuppertal show, *Exposition of Music – Electronic Television* ([Tate Papers](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)).
- crt-royale offers spherical, alternative spherical and cylindrical (Trinitron-style) curvature, and ships a full-bloom and a cheaper "fake bloom" preset ([libretro docs](https://docs.libretro.com/shader/crt_royale/)).
- The shader docs say a real shadow mask is not practical until displays reach 1440p and up ([libretro docs](https://docs.libretro.com/shader/crt_royale/)).
- The STRANDKØNZERT wall used 29 CRT screens and 24 Raspberry Pis ([Raspberry Pi blog](https://www.raspberrypi.com/news/crt-video-walls/)).

## Visual references
- [Whitney: Magnet TV, 1965](https://whitney.org/collection/works/6139) — museum page for Paik's magnet-warped TV.
- [Magnet TV, 1965 (Whitney, video)](https://www.youtube.com/watch?v=44DJOtaU-b8) — video of the work, YouTube channel Art Data.
- [Zen for TV (Smithsonian American Art Museum)](https://americanart.si.edu/artwork/zen-tv-76252) — the single line of light on a broken set.
- [Participation TV (EAI)](https://www.eai.org/supporting-documents/690) — documentation of the colour, real-time transformed image.
- [CRT video walls, Raspberry Pi](https://www.raspberrypi.com/news/crt-video-walls/) — wall of old CRTs behind a band.
- [crt-royale docs](https://docs.libretro.com/shader/crt_royale/) — the shader's feature list and parameters.

## Lead image
NONE. The Wikimedia Commons file pages and API for the CRT close-ups could not be opened in this session, so no free licence could be confirmed.

## Quotation images
none

## Sources
- [Wikipedia: Shadow mask](https://en.wikipedia.org/wiki/Shadow_mask)
- [libretro docs: crt-royale](https://docs.libretro.com/shader/crt_royale/)
- [Whitney: Magnet TV](https://whitney.org/collection/works/6139)
- [Smithsonian American Art Museum: Zen for TV](https://americanart.si.edu/artwork/zen-tv-76252)
- [Tate Papers: Video Commune, Nam June Paik](https://www.tate.org.uk/research/tate-papers/32/video-commune-nam-june-paik)
- [EAI: Participation TV](https://www.eai.org/supporting-documents/690)
- [Make: Nam June Paik's Wobbulator](https://makezine.com/2010/11/16/nam-june-paiks-wobbulator/)
- [Raspberry Pi: CRT video walls](https://www.raspberrypi.com/news/crt-video-walls/)
