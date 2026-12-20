# Anaglyph Red-Cyan 3D — research

## Origin
Anaglyphs are old. W. Rollmann described a colour stereoscope in 1853. In 1858 Joseph-Charles d'Almeida showed 3D lantern slides through red and green filters to the French Académie des sciences. Louis Ducos du Hauron printed the first anaglyph pictures in 1891. William Friese-Green made anaglyph motion pictures, shown publicly in 1893. Anaglyphs reached mass print in 1953, in newspapers, magazines and comics, and *Creature from the Black Lagoon* was reissued in anaglyph in 1954. Later uses include Mars rover imagery and NASA's STEREO solar mission ([HandWiki: Anaglyph 3D](https://handwiki.org/wiki/Anaglyph_3D)).

## Key works and artists
- **Blake Williams**, four anaglyph shorts from 2012 to 2015: *Many a Swan* (2012), *Baby Blue* (2013, 3D built from motion parallax instead of stereo footage), *Red Capriccio* (2014, found footage including an empty rave room) and *Something Horizontal* (2015). All four need red-cyan glasses ([Grasshopper Film](https://store.grasshopperfilm.com/3d-shorts-williams.html)). Cinema Scope notes that the format became part of his subject: *Red Capriccio* deals with the red and blue of anaglyph, and *Baby Blue* with its ghosting. For his feature *Prototype* he moved to polarized 3D ([Cinema Scope](https://cinema-scope.com/cinema-scope-magazine/sightsurf-and-brainwave-blake-williams-prototype/)).
- **Ben Coonley, *Wavelength 3D* (2002)**: a 3D video cover of Michael Snow's 1967 film *Wavelength*, made for red-cyan glasses ([Vimeo](https://vimeo.com/72391732)).
- **Venetian Snares & Eyesberg Live 3D Visual Set** (Razzmatazz, Barcelona): a live VJ set by Pol Marqués with 3D artists from Eyesberg Studio. It shows a biomechanical cell that morphs into an android eye, and the audience watched in anaglyph with glasses. This is the closest match to 1000a's use case ([Vimeo](https://vimeo.com/163786797)).
- **Mariusz Szypura, *êkhos* (2024)**: a "stereoscopic anaglyph audio-video installation" in which the graphics respond to sound. It was shown at Lincoln Center during Unsound Festival NYC 2024 ([Vimeo](https://vimeo.com/1006250732)).
- **[golden], "Shine"** (filmed 2007, director Eric Deren): a music video shot in stereoscopic 3D and released as a red-cyan anaglyph ([Vimeo](https://vimeo.com/1726118)).
- **Ken Jacobs** has used anaglyph glasses among other 3D devices in his work ([MUBI Notebook](https://mubi.com/notebook/posts/3d-in-the-21st-century-becoming-3d)).

## How it works
Each eye gets its own picture through a coloured filter, usually red for one eye and cyan for the other. The filters block the opposite image, and the brain fuses the two into one 3D scene ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)). In practice you take the left view's red channel and the right view's green and blue channels, and add them. For 2D footage you create the second view by shifting pixels horizontally, by a constant or by a depth map. Horizontal offset between the two views is the parallax. Where the red and cyan copies coincide the image sits at screen depth. The more they separate, the further it floats in front of or behind the screen. Williams' *Baby Blue* shows that motion parallax can also supply the second view ([Grasshopper Film](https://store.grasshopperfilm.com/3d-shorts-williams.html)).

Known drawbacks ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)):
- Ghosting, when the filters or the screen leak.
- Poor reproduction of reds and skin tones.
- Retinal rivalry from colour contrast between the eyes.
- Red and cyan light focus differently, so long viewing can be uncomfortable.

## Visual language
Without glasses the image shows as a red and cyan fringe that doubles every edge. It looks like chromatic aberration or a misregistered print, and that look is useful on its own. With glasses, high-contrast, dark-background material with clear foreground and background layers reads best. Line art, particles, wireframes and tunnels work well. Williams treats the format's flaws (red/blue, ghosting) as subject matter ([Cinema Scope](https://cinema-scope.com/cinema-scope-magazine/sightsurf-and-brainwave-blake-williams-prototype/)). The Venetian Snares set used 3D organic and mechanical forms floating out of the screen ([Vimeo](https://vimeo.com/163786797)).

## Live potential
- **Kick:** punch the parallax. Increase the red/cyan offset on each hit and let it relax, so the image jumps toward the viewer and settles back.
- **Bass:** slow modulation of convergence, or of the depth-map scale.
- **Hi-hats:** short bursts of channel jitter or vertical offset, which only reads as a glitch.
- **BPM:** a tempo-synced LFO swings the image from behind the screen to in front of it every bar.
- **MIDI faders:** parallax amount, which eye gets which colour, channel gain per eye, and a dry/wet blend between the 2D and anaglyph versions.
- **Layering:** works as a final effect over a whole mix, but the layers need depth separation to look good. Keep the offset moderate and the background dark, otherwise it just looks blurry.
- **Boring or risky:** a constant offset gets dull quickly. Too much offset hurts the eyes, red flashes ghost badly, and a mostly bright or saturated-red image kills the effect. Without glasses the audience sees only a fringe, so offer glasses or treat the fringe as the look. Note: most Resolume effects can do the channel split. Spout into Unreal gives a real two-camera stereo render, but this was not verified in the sources here.

## Variations
1. Depth-from-audio: drive the per-pixel offset from a luminance or depth map, so loud bands pop forward.
2. Glasses-free mode: use the fringe as an aesthetic, with controlled chromatic split on every kick.
3. Colour pair swap: replace red/cyan with amber/blue or magenta/green for a different palette. Amber/blue is the ColorCode 3-D pairing, which Channel 4 used in 2009 ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
4. Parallax from motion: build the second view from a time delay, as Williams does in *Baby Blue* ([Grasshopper Film](https://store.grasshopperfilm.com/3d-shorts-williams.html)).
5. Two real cameras in UE5 (Niagara particles or a fly-through) with interocular distance on a MIDI knob.

## Facts
- Anaglyphs go back to 1853, and the first anaglyph motion pictures came in 1889 to 1893 ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
- The first 3D comic in 1953 sold over two million copies ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
- Google Street View offered an anaglyph mode on April 1, 2010 ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
- Blake Williams made his first feature in polarized 3D after four anaglyph shorts, leaving the anaglyph behind ([Cinema Scope](https://cinema-scope.com/cinema-scope-magazine/sightsurf-and-brainwave-blake-williams-prototype/)).
- Ben Coonley's *Wavelength 3D* covers Michael Snow's 1967 film in anaglyph ([Vimeo](https://vimeo.com/72391732)).
- Unsound Festival NYC 2024 showed an anaglyph audiovisual installation, *êkhos* ([Vimeo](https://vimeo.com/1006250732)).

## Visual references
- [Venetian Snares & Eyesberg Live 3D Visual Set](https://vimeo.com/163786797) — live VJ set in anaglyph, Razzmatazz Barcelona (Eyesberg Studio on Vimeo)
- [êkhos, Mariusz Szypura](https://vimeo.com/1006250732) — anaglyph audio-video installation, Unsound NYC 2024
- [Wavelength 3D, Ben Coonley](https://vimeo.com/72391732) — red-cyan 3D cover of Snow's Wavelength
- ["Shine", [golden]](https://vimeo.com/1726118) — red-cyan anaglyph music video
- [Four 3D Short Films by Blake Williams](https://store.grasshopperfilm.com/3d-shorts-williams.html) — distributor page for the anaglyph shorts

## Lead image
NONE. The Wikimedia Commons file pages and API could not be opened in this session, so no licence could be verified, and no Unsplash or Pexels photo was checked.

## Quotation images
none

## Sources
- [HandWiki: Anaglyph 3D](https://handwiki.org/wiki/Anaglyph_3D)
- [Grasshopper Film: Four 3D Short Films by Blake Williams](https://store.grasshopperfilm.com/3d-shorts-williams.html)
- [Cinema Scope: Sightsurf and Brainwave](https://cinema-scope.com/cinema-scope-magazine/sightsurf-and-brainwave-blake-williams-prototype/)
- [MUBI Notebook: 3D in the 21st Century. Becoming 3D](https://mubi.com/notebook/posts/3d-in-the-21st-century-becoming-3d)
- [Vimeo: Venetian Snares & Eyesberg](https://vimeo.com/163786797)
- [Vimeo: êkhos](https://vimeo.com/1006250732)
- [Vimeo: Wavelength 3D](https://vimeo.com/72391732)
- [Vimeo: Shine](https://vimeo.com/1726118)
