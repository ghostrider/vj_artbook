# Black Hole Gravitational Lensing — research

## Origin
- It comes from general relativity: gravity bends light, so a black hole warps the image of everything behind and around it ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
- Early ray work: Bardeen analysed light paths around a spinning (Kerr) black hole in 1973, and Cunningham and Bardeen published the first picture of the primary and secondary images of a source orbiting one ([Luminet, history of black hole imaging](https://www.arxiv.org/pdf/1902.11196)).
- In 1979 Jean-Pierre Luminet computed the look of a black hole with a thin disc on an IBM 7040 at Paris-Meudon, then made the picture by hand, placing ink dots more densely where the numbers gave more light, and photographed the negative ([Luminet](https://www.arxiv.org/pdf/1902.11196)).
- Jean-Alain Marck made coloured disc views in 1989 and a moving-observer animation in 1991 ([Luminet](https://www.arxiv.org/pdf/1902.11196)).
- The image reached cinema with *Interstellar*: Double Negative and Kip Thorne built a renderer for a spinning black hole ([James et al. 2015](https://arxiv.org/abs/1502.03808), [DNEG](https://www.dneg.com/news/gravitational-lensing-by-spinning-black-holes)).

## Key works and artists
- **Jean-Pierre Luminet, simulated black hole image (1979):** black central disc inside a lopsided bright accretion disc ([CNRS](https://cnrs.fr/en/node/3764)).
- **Double Negative (DNEG) with Kip Thorne, *Interstellar* black hole Gargantua (2014 film, paper 2015):** the DNGR renderer traces ray bundles for smooth, flicker-free IMAX frames ([James et al.](https://arxiv.org/abs/1502.03808), [DNEG videos](https://www.dneg.com/news/gravitational-lensing-by-spinning-black-holes)).
- **Jeremy Schnittman, NASA Goddard, accretion disk visualization (2019):** orbiting views with warped disc, Doppler brightening and thin photon rings ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
- **Eric Bruneton, real-time black hole shader (2020):** WebGL 2 demo of a non-rotating black hole with disc and stars ([project page](https://ebruneton.github.io/black_hole_shader/), [paper](https://arxiv.org/abs/2010.08735), [code, BSD licence](https://github.com/ebruneton/black_hole_shader)).
- **fuse\*, *Sál* (2025):** a 56-minute live media opera with two dancers, whose visuals use black hole lensing and plasma simulations developed with researchers from KU Leuven and the University of Toronto ([fuse\*](https://www.fuseworks.it/live-performance/sal)).

## How it works
- For every pixel, follow the light backwards from the camera. Near the hole the path curves. It ends in the hole (black), hits the disc (glow), or escapes to the sky (sample the star map at the new, bent direction).
- Because rays wrap around the hole, the far side of the flat disc shows up above and below the shadow ([NASA SVS 14619](https://svs.gsfc.nasa.gov/14619)). Rays that loop once or more form thin nested photon rings ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
- Disc gas orbits faster further in. The side coming toward you looks brighter, the receding side dimmer; seen face-on the asymmetry disappears ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
- Two ways to compute it:
    - Ray marching: step each ray through the bending field. Easy to write; cost grows with step count.
    - Precomputed tables: Bruneton stores the ray solutions in small textures, so each pixel costs constant time, and filters the star field over each beam to avoid flicker ([paper](https://arxiv.org/abs/2010.08735)).
- A spinning (Kerr) hole adds further asymmetry; the simpler non-spinning (Schwarzschild) case already gives the recognisable shape ([NASA SVS 14619](https://svs.gsfc.nasa.gov/14619)).

## Visual language
- One hard black circle, a thin bright ring hugging it, a band crossing in front and an arc bent over the top.
- Strong left/right imbalance from Doppler beaming: one hot side, one dim side.
- Stars stretch into arcs and rings and appear twice, on opposite sides of the hole ([Bruneton gallery](https://ebruneton.github.io/black_hole_shader/)).
- Motion: inner disc spins fast, outer disc slowly; knots form and fade in the disc ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)). The camera orbit swings the arc from a flat line (edge-on) to concentric rings (top view).
- Colour: black plus a narrow temperature ramp (deep orange to white-blue). Restraint is what makes it read on LED walls.
- Rhythm is slow and heavy, so it suits intros, breakdowns and ambient sets.

## Live potential
- **Kick:** a ring-shaped ripple starts at the inner edge and travels outward through the disc; a short exposure or bloom lift. Keep the shadow size steady.
- **Bass:** disc thickness, turbulence or temperature.
- **Hi-hats:** sparks or hot knots orbiting near the inner edge; star twinkle.
- **BPM:** lock disc rotation and camera orbit to bars (one orbit per 16 or 32 bars).
- **Faders and knobs:** mass, camera distance, inclination, disc temperature, disc density and opacity, Doppler amount, exposure, bloom. Bruneton's [demo](https://ebruneton.github.io/black_hole_shader/demo/demo.html) exposes most of these, plus lensing and Doppler toggles, so it works as a control sketch.
- **Pads:** lensing on/off (a flat disc snaps into the warped one), grid sky, jump between edge-on and top view.
- **Layering:** replace the star map with any live texture (Spout or NDI feed, camera, Resolume composition) so footage wraps into rings. Treat the disc as an emissive layer for Add or Screen; keep the shadow as a matte that cuts into other layers.
- **What gets boring:** a centred hole on a slow orbit for a whole track looks like a screensaver or a film quote. A star-only sky hides the lensing when the camera is still. Change inclination and distance, move the hole off-centre, and feed structured backgrounds (grids, type) that show the bending.
- **Risks:** single-pixel stars and thin rings shimmer when downscaled; prefilter the sky. Test fill rate at the output resolution.

## Variations
1. **Footage horizon:** the live camera or crowd feed is the sky, so faces smear into Einstein rings.
2. **Grid gravity:** a 1-bit line grid or test card as sky and disc, showing the bending as graphic design. NASA also made grid versions ([SVS 14619](https://svs.gsfc.nasa.gov/14619)).
3. **Spectrum disc:** the disc's radius is a live spectrum, bass at the inner edge, highs outside, all of it lensed.
4. **Ink dots:** a stippled black-on-white mode after Luminet's hand-drawn plot, with dot density driven by audio.
5. **Cheating physics:** faders for negative mass, two or three holes played from the KeyStep, or Doppler colour pushed far past plausible. Label it as art, not simulation.

## Facts
- Luminet's 1979 picture was plotted by hand, dot by dot, from mainframe output ([Luminet](https://www.arxiv.org/pdf/1902.11196)).
- For *Interstellar*, the version with Doppler and brightness shifts was judged too lopsided, with the shadow barely visible, so the film's look leaves that realism out; the spin was also lowered to 0.6 of maximum for the images ([James et al.](https://arxiv.org/pdf/1502.03808)).
- The film's lens flare was made with a point spread function measured from the lenses used on the shoot, to match the live-action footage ([James et al.](https://arxiv.org/pdf/1502.03808)).
- The dark region inside the photon ring is about twice the size of the event horizon ([NASA SVS 13326](https://svs.gsfc.nasa.gov/13326/)).
- A black hole ten times heavier seen from ten times farther away looks the same ([NASA SVS 14619](https://svs.gsfc.nasa.gov/14619)). A "mass" knob therefore reads mostly as zoom unless the camera or stars stay fixed.
- Bruneton reports about 150 fps at 1920x1080 on a GeForce GTX 960, against about 45 fps for ray marching at comparable precision ([paper](https://arxiv.org/abs/2010.08735)).

## Visual references
- [Bruneton black hole shader, gallery](https://ebruneton.github.io/black_hole_shader/) — stills of Einstein rings, double star images and a Doppler-shifted disc.
- [Bruneton interactive demo](https://ebruneton.github.io/black_hole_shader/demo/demo.html) — live WebGL view with orbit, disc and lensing controls.
- [NASA SVS: Black Hole Accretion Disk Visualization](https://svs.gsfc.nasa.gov/13326/) — movies and stills of the warped disc from all angles, with a labelled diagram.
- [NASA SVS: Black Hole with Accretion Disk Visualization](https://svs.gsfc.nasa.gov/14619) — approach, orbit and grid versions (JPL-Caltech, simplified optical model).
- [Starfield under the influence of gravitational lensing 1](https://www.youtube.com/watch?v=CbW2jKXq3gE) — video by the Double Negative channel: a star field sliding around a spinning black hole.
- [DNEG's black hole imagery](https://www.youtube.com/watch?v=fKSa5aq_ae0) — video by DNEG on the *Interstellar* images.
- [NASA Simulation's Plunge Into a Black Hole: Explained](https://www.youtube.com/watch?v=chhcwk4-esM) — video by NASA Goddard, a camera flight into a black hole.

## Lead image
- kind: free
- image_url: https://svs.gsfc.nasa.gov/vis/a010000/a013300/a013326/BH_Accretion_Disk_Sim_360_4k_Prores.00001_print.jpg
- page_url: https://svs.gsfc.nasa.gov/13326/
- shows: simulated black hole with its accretion disc warped over and under the shadow (1024x1024 still)
- author: NASA's Goddard Space Flight Center / Jeremy Schnittman
- license: public domain (NASA media, generally not subject to copyright in the United States; credit NASA)
- license_url: https://www.nasa.gov/nasa-brand-center/images-and-media/

## Quotation images
- work: simulated image of a black hole with accretion disc
    - artist: Jean-Pierre Luminet
    - year: 1979
    - rights holder: Jean-Pierre Luminet / CNRS Photothèque
    - image_url: https://www.cnrs.fr/sites/default/files/inline-images/cnrs_19990001_0046_web_0.jpg
    - page_url: https://cnrs.fr/en/node/3764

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
- [fuse* Sál](https://www.fuseworks.it/live-performance/sal)
