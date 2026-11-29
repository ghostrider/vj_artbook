# Ferrofluid Spike Fields — research

## Origin
Ferrofluid was invented at NASA by Steve Papell in 1963, as a rocket fuel a magnetic field could pull toward a pump in weightlessness. R. E. Rosensweig and colleagues later named it, improved the process and explained its physics ([Wikipedia: Ferrofluid](https://en.wikipedia.org/wiki/Ferrofluid)). The spiky surface is the Rosensweig (normal-field) instability. Past a critical field strength, a flat pool breaks into a regular pattern of peaks and valleys, because the field concentrates in the peaks and lowers the magnetic energy ([same source](https://en.wikipedia.org/wiki/Ferrofluid)). As art material it was taken up by physicist-turned-artist Sachiko Kodama, whose first ferrofluid work *Protrude, Flow* dates from 2000 ([Wikipedia: Sachiko Kodama](https://en.wikipedia.org/wiki/Sachiko_Kodama)).

## Key works and artists
- **Protrude, Flow (2000), Sachiko Kodama with Minako Takeno.** A ceiling microphone picks up room sound. A computer turns it into voltages that set the magnetic field strength, and the fluid reshapes in sync. A camera films the fluid and projects it large. It reads as black, shifting between pointed mountains and flowing particle streams ([SIGGRAPH Digital Art Archive](https://digitalartarchive.siggraph.org/?p=15187)).
- **Morpho Tower series (2006), Kodama.** A spiral structure wraps an electromagnet with an enlarged iron core. Changing the magnet strength moves the fluid up the spiral. The series grew out of *Protrude, Flow*, which Ars Electronica Center showed 2003-2006 ([Ars Electronica archive](https://webarchive.ars.electronica.art/festival/2009/humannature/en/index.html%3Fp=450.html)).
- **Morpho Tower / Two Standing Spirals (2007), Kodama with Yasushi Miyajima.** Spikes rise and rotate around the spiral edge as the music starts. Beat, chord and melody metadata embedded in the music drive the magnet power, with no motors. When the music stops, the fluid drips back into the plate ([Digital Art Archive](https://digitalartarchive.at/database/work/2230)).
- **Ferrofluid drum synth, Love Hultén (2023).** A ferrofluid display that moves to the beat. It was inspired by a Bluetooth speaker by Dakd Jung that uses an MSGEQ7 equalizer chip to pick audio frequencies that drive an electromagnet coil ([Hackaday](https://hackaday.com/2023/06/15/ferrofluid-drum-synth-dances-to-the-beat)).
- **Ferrofluid simulation, Huang, Hädrich, Michels (SIGGRAPH 2019, KAUST).** Magnetic forces were added to an SPH fluid solver with surface tension. Spikes emerge from the physics and merge and split. The authors say it is expensive and still less impressive than real ferrofluid ([80.lv](https://80.lv/articles/accurate-large-scale-simulation-of-ferrofluids-002sgr/)).

## How it works
Ferrofluid is magnetite particles of about 10 nm in a carrier liquid. A surfactant (for example oleic acid in oil-based fluids) keeps the particles from clumping ([UW MRSEC](https://education.mrsec.wisc.edu/ferrofluids-background/)). Under a magnet, the surface rises into an array of spikes that follow the field lines. Gravity and surface tension resist, so spikes appear only above a critical field ([Wikipedia](https://en.wikipedia.org/wiki/Ferrofluid)). A thin layer squeezed between two plates with a field across it does something else. It branches into maze-like labyrinth stripes, and the final shape depends heavily on initial conditions ([Harrison, Cambridge 2010](https://arxiv.org/pdf/1209.1746)).

Fake version: treat the pool as a height field. The ferrofluid-shader on shadcn.io puts a cone on every cell of a hexagonal lattice and scales it by a bell-shaped field around a magnet. It adds a low mound underneath, ray-traces only the crown, and shades the rest as a near-black mirror with Fresnel reflection and softboxes ([shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)).

## Visual language
- Near-black liquid, almost no diffuse colour. The look is all reflection: sharp highlights from softboxes along spike flanks and a coloured rim light (the reference shader uses violet).
- Regular, crystal-like lattices of cones (hexagonal), which break into sculptural clusters, crowns and spirals near magnets.
- Motion: spikes surge up, lean toward a moving magnet, merge, split, and slump back into a glossy puddle.
- Contrast between rigid order (the lattice) and organic behaviour (the fluid collapse) is the striking part. UV light on dark fluid with a mirror base gives a cosmic variant ([Flow Visualization course, "Cosmic Spikes"](https://www.flowvis.org/2024/10/27/cosmic-spikes-dhairya-agnihotry/)).

## Live potential
- **Kick:** a short field-strength spike (envelope with fast attack, slow release). Spikes shoot up, then slump. Kodama's works use the same sound-to-field-strength mapping ([SIGGRAPH archive](https://digitalartarchive.siggraph.org/?p=15187)).
- **Bass:** sustained field strength / spike height. A low-pass-filtered level gives a breathing crown.
- **Hi-hats:** high-frequency jitter, a small ripple on spike tips, or a rim-light flicker.
- **BPM / MIDI:** magnet positions on LFOs or sequencer steps (BeatStep Pro), density (spike count), reach, and colour of rim light on faders. The shadcn shader exposes `intensity`, `density`, `reach`, `speed` and colours, a ready parameter list ([shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)).
- **Layering:** the near-black base works as a mask or multiply layer under other footage, and bright highlights work with Add or Screen blends. Reflections can pick up other layers as an environment map.
- **Boring on a big screen:** a static lattice at constant height, a single centred magnet, and no scale change. Vary scale, add multiple magnets, and use quiet moments with a flat mirror pool.

## Variations
- Multiple moving magnets, each tied to a different band (kick, bass, hats), so crowns travel across the screen.
- Labyrinth mode: cross-fade from spikes to maze stripes (a thin-layer look) on a drop.
- Colour the reflection with live video as the environment map, so the black fluid mirrors the other layers.
- Spiral tower mode after Morpho Tower: a rotating spiral that the fluid climbs on beat.
- Non-hexagonal lattices (square, polar rings) to leave the physical look, with a slider that morphs between them.

## Facts
- Ferrofluid originated as a NASA rocket-fuel idea in 1963 ([Wikipedia](https://en.wikipedia.org/wiki/Ferrofluid)).
- The spike pattern only appears above a critical field strength, which a small bar magnet can reach ([Wikipedia](https://en.wikipedia.org/wiki/Ferrofluid)).
- Kodama graduated in physics from Hokkaido University in 1993, then earned a PhD in art ([Wikipedia](https://en.wikipedia.org/wiki/Sachiko_Kodama)).
- *Morpho Tower / Two Standing Spirals* synchronizes the fluid with music through beat, chord and melody metadata, not just live audio ([Digital Art Archive](https://digitalartarchive.at/database/work/2230)).
- The 2019 simulation paper says earlier particle methods with procedural modeling gave bulges rather than spikes ([80.lv](https://80.lv/articles/accurate-large-scale-simulation-of-ferrofluids-002sgr/)).
- The shadcn shader renders in about 3.3 ms per frame at 1280x720 on an M2 Max, so the height-field trick is cheap ([shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)).
- Labyrinth patterns in thin ferrofluid layers typically form at roughly 20-40 mT ([Harrison, Cambridge 2010](https://arxiv.org/pdf/1209.1746)).

## Visual references
- [Ferrofluid Shader (shadcn.io)](https://www.shadcn.io/shaders/ferrofluid-shader) — live WebGPU height-field fake with hex-lattice spikes and a drifting magnet.
- [Protrude, Flow, Kodama (SIGGRAPH Digital Art Archive)](https://digitalartarchive.siggraph.org/?p=15187) — documentation page of the sound-driven ferrofluid installation.
- [Morpho Tower series, Ars Electronica archive](https://webarchive.ars.electronica.art/festival/2009/humannature/en/index.html%3Fp=450.html) — ferrofluid climbing an electromagnet spiral.
- [Cosmic Spikes, Dhairya Agnihotry (flowvis.org)](https://www.flowvis.org/2024/10/27/cosmic-spikes-dhairya-agnihotry/) — photo of black spikes under UV light on a reflective surface.
- [Accurate large-scale simulation of ferrofluids (80.lv)](https://80.lv/articles/accurate-large-scale-simulation-of-ferrofluids-002sgr/) — article on the SIGGRAPH 2019 simulated spikes.

## Lead image
- kind: free
- image_url: https://commons.wikimedia.org/wiki/Special:FilePath/Ferrofluid_in_magnetic_field.jpg?width=1400
- page_url: https://commons.wikimedia.org/wiki/File:Ferrofluid_in_magnetic_field.jpg
- shows: ferrofluid in a dish over a neodymium magnet, spiked surface (original 1398 x 960 px)
- author: Steve Jurvetson (originally posted to Flickr)
- license: CC BY 2.0, https://creativecommons.org/licenses/by/2.0/

## Quotation images
none

## Sources
- [Wikipedia: Ferrofluid](https://en.wikipedia.org/wiki/Ferrofluid)
- [Wikipedia: Sachiko Kodama](https://en.wikipedia.org/wiki/Sachiko_Kodama)
- [SIGGRAPH Digital Art Archive: Protrude, Flow](https://digitalartarchive.siggraph.org/?p=15187)
- [Ars Electronica archive: Morpho Tower series](https://webarchive.ars.electronica.art/festival/2009/humannature/en/index.html%3Fp=450.html)
- [Digital Art Archive: Morpho Tower / Two Standing Spirals](https://digitalartarchive.at/database/work/2230)
- [Hackaday: ferrofluid drum synth](https://hackaday.com/2023/06/15/ferrofluid-drum-synth-dances-to-the-beat)
- [80.lv: ferrofluid simulation](https://80.lv/articles/accurate-large-scale-simulation-of-ferrofluids-002sgr/)
- [shadcn.io Ferrofluid Shader](https://www.shadcn.io/shaders/ferrofluid-shader)
- [UW MRSEC: Ferrofluids background](https://education.mrsec.wisc.edu/ferrofluids-background/)
- [Harrison, Instability and Pattern Formation in Ferrofluids](https://arxiv.org/pdf/1209.1746)
- [flowvis.org: Cosmic Spikes](https://www.flowvis.org/2024/10/27/cosmic-spikes-dhairya-agnihotry/)
- [Commons file page (via mirror): Ferrofluid in magnetic field.jpg](https://c.enwp.org/wiki/File:Ferrofluid_in_magnetic_field.jpg)
