---
tags:
  - astronomy
  - physics
  - relativity
  - raymarching
  - shader
---

# Black Hole Gravitational Lensing

> A black circle that folds the light around it: stars become rings, and the disc behind it climbs over the top.

![Simulated black hole with its accretion disc warped over and under the shadow](https://svs.gsfc.nasa.gov/vis/a010000/a013300/a013326/BH_Accretion_Disk_Sim_360_4k_Prores.00001_print.jpg)
*Simulated black hole with its accretion disc warped over and under the shadow. Image: [NASA's Goddard Space Flight Center / Jeremy Schnittman](https://svs.gsfc.nasa.gov/13326/), [public domain (NASA media, credit NASA)](https://www.nasa.gov/nasa-brand-center/images-and-media/).*

## The idea

Gravity bends light. A black hole therefore warps the picture of everything behind and around it ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)). A shader can play this backwards: follow one ray from the camera for every pixel. It ends in the hole and stays black, hits the glowing disc, or escapes to the sky in a new direction.

The result is one of the clearest shapes a screen can hold. A hard black circle. A thin bright ring. A band of gas crossing in front, and the far side of the same band arched over the top. The far side appears above and below the shadow because rays wrap around the hole ([NASA SVS 14619](https://svs.gsfc.nasa.gov/14619)).

On a club screen it reads from the back of the room. It is slow and heavy, made for intros, breakdowns and ambient sets. The sky does not have to be stars. Feed it live footage, and faces and type wrap into rings.

## Origins and references

- **Bardeen, then Cunningham and Bardeen.** Bardeen analysed light paths around a spinning black hole in 1973. Cunningham and Bardeen published the first picture of the primary and secondary images of a source orbiting one ([Luminet, history of black hole imaging](https://www.arxiv.org/pdf/1902.11196)).
- **Jean-Pierre Luminet, 1979.** He computed the look of a black hole with a thin disc on an IBM 7040, then made the picture by hand: ink dots, denser where the numbers gave more light, photographed as a negative ([Luminet](https://www.arxiv.org/pdf/1902.11196)). The image shows a black centre inside a lopsided bright disc. See it at [CNRS](https://cnrs.fr/en/node/3764).
- **Jean-Alain Marck** made coloured disc views in 1989 and a moving-observer animation in 1991 ([Luminet](https://www.arxiv.org/pdf/1902.11196)).
- **Double Negative (DNEG) with Kip Thorne, *Interstellar* (2014).** Their renderer for the spinning black hole Gargantua traces bundles of rays for smooth, flicker-free IMAX frames ([James et al. 2015](https://arxiv.org/abs/1502.03808), [DNEG](https://www.dneg.com/news/gravitational-lensing-by-spinning-black-holes)).
- **Jeremy Schnittman, NASA Goddard, 2019.** Orbiting views of the warped disc with Doppler brightening and thin photon rings ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
- **Eric Bruneton, 2020.** A real-time WebGL 2 shader of a non-rotating black hole with disc and stars ([project page](https://ebruneton.github.io/black_hole_shader/), [paper](https://arxiv.org/abs/2010.08735), [BSD-licensed code](https://github.com/ebruneton/black_hole_shader)).
- **fuse\*, *Sál* (2025).** A 56-minute live media opera with two dancers. Its visuals use black hole lensing and plasma simulations developed with researchers from KU Leuven and the University of Toronto ([fuse\*](https://www.fuseworks.it/live-performance/sal)).

## Visual language

- **Shape:** one black circle, a hair-thin ring hugging it, a flat band in front, an arc bent over the top and curling under the bottom.
- **Sky:** stars stretch into arcs and rings and appear twice, on opposite sides of the hole ([Bruneton gallery](https://ebruneton.github.io/black_hole_shader/)).
- **Imbalance:** the side of the disc coming toward you burns brighter, the receding side fades. Seen face-on, the asymmetry disappears ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
- **Motion:** the inner disc spins fast, the outer disc slowly, and knots form and fade ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)). The shear streaks the gas into fine curved strands.
- **Camera:** near edge-on gives the band and arc. A top view turns them into concentric rings.
- **Color:** true black plus one narrow ramp, from ember `#3A0D02` through orange `#C2410C` and amber `#FF8A2A` to warm white `#FFF6EC`. A blue-white `#CFE0FF` only at extreme Doppler. Stars stay cool and dim.
- **Rhythm:** slow. A kick sends a bright ring from the inner edge outward. The shadow never pulses.

## See it

- [Bruneton black hole shader, gallery](https://ebruneton.github.io/black_hole_shader/) — stills of Einstein rings, double star images and a Doppler-shifted disc.
- [Bruneton interactive demo](https://ebruneton.github.io/black_hole_shader/demo/demo.html) — live WebGL view with orbit, disc and lensing controls.
- [NASA SVS: Black Hole Accretion Disk Visualization](https://svs.gsfc.nasa.gov/13326/) — movies and stills of the warped disc from all angles, with a labelled diagram.
- [NASA SVS: Black Hole with Accretion Disk Visualization](https://svs.gsfc.nasa.gov/14619) — approach, orbit and grid versions (JPL-Caltech, simplified optical model).
- [Starfield under the influence of gravitational lensing 1](https://www.youtube.com/watch?v=CbW2jKXq3gE) — video by the Double Negative channel: a star field sliding around a spinning black hole.
- [DNEG's black hole imagery](https://www.youtube.com/watch?v=fKSa5aq_ae0) — video by DNEG on the *Interstellar* images.
- [NASA Simulation's Plunge Into a Black Hole: Explained](https://www.youtube.com/watch?v=chhcwk4-esM) — video by NASA Goddard, a camera flight into a black hole.

## Code design

One ray per pixel, traced backwards around a non-spinning (Schwarzschild) hole. That simpler case already gives the recognisable shape ([NASA SVS 14619](https://svs.gsfc.nasa.gov/14619)). Each ray is moved like a particle under a central pull, a trick from rantonels' [starless](https://rantonels.github.io/starless/). Where it crosses the disc plane, the disc is shaded and the ray carries on. Up to three crossings give the near disc, the lifted far side and the thin photon ring.

The disc gets a radial temperature falloff, two crossfaded layers of streaked noise, Keplerian rotation, and Doppler and gravitational shift. Doppler defaults to 0.45, because full physics is very lopsided. Four passes: lens and disc, temporal smoothing, bloom, then tone map with a matte that forces the shadow back to black.

=== "Resolume Wire"
    - Effect patch: `Texture In` (the sky), an ISF/GLSL shader node for lens and disc, a smoothing shader fed back through a frame-delay node, bloom, a final shader (tone map, matte clamp, grain), `Texture Out`.
    - A transport node drives the phases: `spinPhase = beat / 4 mod 1`, `azimuth = beat / 128 mod 1`. A kick (MIDI note or audio analysis) resets the ripple age.
    - Expose lens, tilt, heat, doppler, pulse, distance, sky mode and smoothing. Send the matte to a second `Texture Out` for a Multiply cut.
    - Arena shortcut: one ISF effect "BH Lens" with a persistent buffer on the sky layer. Animate the phases with BPM Sync instead of ISF `TIME`.

=== "Unreal Engine 5.7"
    - Post-process material, Blendable Location Before Tonemapping, on an unbound Post Process Volume. The ray loop sits in a Custom (HLSL) node. The sky is a cubemap or a 2D texture.
    - Live sky: a `SceneCaptureComponentCube` at the hole (1024 per face) turns the whole level into lensed sky, including a video plane fed by Spout.
    - Niagara only for far debris inside the capture (spawn radius 80–150, vortex around Y, a little curl noise). The disc stays in the material, or it would not be lensed.
    - Manual exposure, bloom 1.0–1.5 with threshold about 1.0, motion blur off, film grain 0.02.
    - A Blueprint `BP_BlackHole` writes exposed variables into a Dynamic Material Instance. Bind them in a Remote Control Preset to OSC (`/bh/lens`) and MIDI CCs. Send out by Spout or NDI.

=== "GODOT"
    - A `SubViewport` with a full-rect `ColorRect` runs the lens and smoothing shader. A second one with `render_target_clear_mode = Never` holds the previous frame. A final `ColorRect` does bloom and tone map.
    - `sky` uses `filter_linear_mipmap` and `repeat_enable`. Feed it a star map, a `VideoStreamPlayer` or a `CameraTexture`.
    - GDScript sets the beat phase from BPM. `AudioEffectSpectrumAnalyzer` gives band energies, `InputEventMIDI` brings in the controllers.

**Cost.** The ray march is the expensive part: up to 200 steps per pixel. Run it at full resolution up to 1080p, and at 50–75 % above that. Bruneton's precomputed tables give constant cost per pixel: about 150 fps at 1080p on a GTX 960, against about 45 fps for comparable ray marching ([paper](https://arxiv.org/abs/2010.08735)).

## On stage

**Audio**

| band | drives | feel |
|------|--------|------|
| Kick (40–120 Hz onset) | ripple from the inner edge, +0.3 EV exposure | instant attack, 250 ms release |
| Bass (40–150 Hz RMS) | heat up to +2000 K, more disc contrast | slow, 500 ms release |
| Low mids (200–800 Hz) | disc thickness, breaks only | very slow |
| Highs (6–12 kHz onset) | hot knot near the inner edge | 1.5-beat fade |
| Air (10–16 kHz) | star twinkle, ±20 % | never the disc |

Never drive lens, distance or shadow size from audio. A pumping shadow reads as a cheap zoom.

**MIDI (KeyStep 37 / BeatStep Pro)**

| control | parameter | range (default) |
|---------|-----------|-----------------|
| KeyStep knob 1 | lens: bending and shadow size | 0–1.5 (1.0) |
| KeyStep knob 2 | tilt: edge-on to top view (add a 16-bar sine LFO in software) | 0–90° (8°) |
| KeyStep knob 3 | heat | 3000–12000 K (6500 K) |
| KeyStep knob 4 | Doppler | 0–1.5 (0.45) |
| Knob 5 | kick ripple depth | 0–2 (0.8) |
| Knob 6 | camera distance, ramp it over 32 bars on builds | 6–60 (16) |
| BeatStep Pro drum track, note 36 | kick trigger | |
| Pads | lens off, top view, sky mode (stars, grid, footage), quality preset | |

**Arrangement**

- Lock the disc to the bar: one inner-edge turn per bar. One camera orbit per 32 bars.
- Every 16 bars, glide the hole to a new third of the frame. Centred and slow for a whole track looks like a screensaver or a film quote.
- **Drop:** tilt snaps to 3°, heat jumps to 9000 K for 4 bars, orbit speed doubles, sky switches to grid or crowd camera.
- **Break:** lensing off for one bar, so the disc lies flat. Ease it back over two bars and it folds over the hole.

**Layering**

- Replace the star map with a Spout or NDI feed, a camera or your Resolume composition.
- Put type or clips over it in Screen or Add at 30–80 %. Multiply the shadow matte on top, and they fall into the hole.

**Performance tips**

- A star-only sky hides the lensing when the camera is still. Use structured backgrounds: grids, type, footage.
- Single-pixel stars and thin rings shimmer when downscaled. Blur the sky by mip level, keep stars at 1.5 px or more, keep the photon ring at least 2 px, and test at the real output resolution.
- On very wide walls, push the hole to one third and widen the disc. On portrait walls, raise tilt to 25–40°.
- Wrap time phases with `mod` so long sets do not make the strands jitter.
- On the LED wall, keep the shadow at exactly 0 and check that the dark ember does not turn muddy.

## Variations

1. **Footage horizon.** The live camera or crowd feed is the sky. Faces smear into Einstein rings.
2. **Grid gravity.** A 1-bit line grid or test card as sky and disc. The bending becomes graphic design. NASA also made grid versions ([SVS 14619](https://svs.gsfc.nasa.gov/14619)).
3. **Spectrum disc.** The disc radius is a live spectrum: bass inside, highs outside, all of it lensed.
4. **Ink dots.** Black stipple on paper white after Luminet's hand-drawn plot, dot density driven by audio.
5. **Cheating physics.** Negative mass, two or three holes played from the KeyStep, Doppler colour far past plausible. Call it art, not simulation.

## Did you know?

- Luminet's 1979 picture was plotted by hand, dot by dot, from mainframe output ([Luminet](https://www.arxiv.org/pdf/1902.11196)).
- For *Interstellar*, the version with Doppler and brightness shifts was judged too lopsided, with the shadow barely visible. The film leaves that out, and the spin was lowered to 0.6 of maximum for the images ([James et al.](https://arxiv.org/pdf/1502.03808)).
- The dark region inside the photon ring is about twice the size of the event horizon ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
- A black hole ten times heavier, seen from ten times farther away, looks the same ([NASA SVS 14619](https://svs.gsfc.nasa.gov/14619)). A plain "mass" knob mostly reads as zoom.

## Sources

- [NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)
- [NASA SVS 14619](https://svs.gsfc.nasa.gov/14619)
- [NASA images and media guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/)
- [Luminet, history of black hole imaging (arXiv 1902.11196)](https://www.arxiv.org/pdf/1902.11196)
- [CNRS: black hole simulated as early as 1979](https://cnrs.fr/en/node/3764)
- [James, von Tunzelmann, Franklin, Thorne (arXiv 1502.03808)](https://arxiv.org/abs/1502.03808)
- [DNEG: Gravitational Lensing by Spinning Black Holes](https://www.dneg.com/news/gravitational-lensing-by-spinning-black-holes)
- [Bruneton project page](https://ebruneton.github.io/black_hole_shader/)
- [Bruneton demo](https://ebruneton.github.io/black_hole_shader/demo/demo.html)
- [Bruneton paper (arXiv 2010.08735)](https://arxiv.org/abs/2010.08735)
- [Bruneton source code](https://github.com/ebruneton/black_hole_shader)
- [rantonels, Raytracing a Black Hole (starless)](https://rantonels.github.io/starless/)
- [fuse\* Sál](https://www.fuseworks.it/live-performance/sal)
