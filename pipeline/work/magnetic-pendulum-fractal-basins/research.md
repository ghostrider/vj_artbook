# Magnetic Pendulum Fractal Basins — research

## Origin
The magnetic pendulum is a classic demonstration of chaos in dynamical systems: an iron or magnetic bob swings over several fixed magnets and, because of friction, finally rests above one of them. Which one depends so sensitively on the start point that the colour map of "start point to final magnet" is a fractal ([Yale fractals lab](https://gauss.math.yale.edu/fractals/Labs/MagPendulumLab/MagPendulumLab.html), [Yale background page](https://gauss.math.yale.edu/public_html/People/frame/Fractals/MandelSet/ComplexNewton/Basins/MagBasinBdry/MagBasinBdry.html)). The Yale page points to H.-O. Peitgen's videotape *Fractals: an Animated Discussion* for an instructive animation. Computing such images used to be slow: a 512x512 image took about 3 hours on a fast computer of that era, and zoom sequences reach about 10 million times magnification ([R. Taylor, TRU](https://faculty.tru.ca/rtaylor/pendmag/index.html)). Today it runs per pixel in a GPU shader ([Reusser, 2024](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum)).

## Key works and artists
- [Fractal Basins of Attraction in a Magnetic Pendulum](https://faculty.tru.ca/rtaylor/pendmag/index.html) (Thompson Rivers University faculty site): gallery of basin images, trajectory image and two deep zoom sequences.
- [Chaotic Magnetic Pendulum](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum) by Ricky Reusser (Aug 2024): interactive notebook, draggable magnets, GLSL fragment shader with adaptive RK4(5) integration, plus a WebGPU version.
- [Magnet Pendulum shader](https://quasarbright.github.io/p5js/shaders) (quasarbright, p5.js): three magnets moving radially, pan and zoom, pixels darkened by how long the pendulum took to settle.
- [Chalkdust, "The magnetic pendulum"](https://chalkdustmagazine.com/features/the-magnetic-pendulum/) by James Christian and Holly Middleton-Spencer (2018): the model and damping series in figures.
- [Basins of Attraction: A Dynamical Zoo](https://arxiv.org/pdf/2504.01580), Alexandre Wagemakers (2025): places the magnetic pendulum in a catalogue of basin types.

## How it works
A bob hangs over a plane with magnets (typically three at the corners of an equilateral triangle). Forces: a spring-like pull to the centre (gravity on a pendulum), linear friction, and attraction to each magnet. The Chalkdust model is x'' + b x' + x = sum over magnets of (X_n - x) / (|X_n - x|^2 + h^2)^(5/2). The softening term h relates to the bob's height above the plane and keeps the force finite near a magnet. The bob starts at rest at point x0 and the system is integrated until it settles; the pixel takes the colour of the winning magnet ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)). Friction makes the bob settle, but it can circle between magnets many times first, and tiny start differences decide which one it finally lands on. In a shader, each pixel runs its own simulation; the main difficulty is the time step, since the bob turns quickly but can take long to settle, so adaptive Runge-Kutta is used ([Reusser](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum)).

## Visual language
Near the centre, large smooth single-colour lobes with three-fold symmetry. Further out the three colours interleave into thin spiral arms and filaments that persist under zoom ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)). Colouring by magnet gives flat, graphic areas; darkening by settling time (as in the [quasarbright shader](https://quasarbright.github.io/p5js/shaders)) adds depth and glow along the boundaries. Higher damping gives fewer, simpler arms; lower damping gives dense chaotic noise. Reusser spreads palette colours with a quasirandom sequence so neighbouring magnets get clearly different hues.

## Live potential
- Kick: pulse magnet positions or strength, so arms snap and swirl for a beat. Bass level: friction (lower damping on loud passages gives denser filaments).
- Hi-hats: rotate the whole map or flash the boundary lines (e.g. via settling-time brightness).
- BPM: orbit the magnets on a circle in sync with a bar; the pattern rotates and re-forms with three-fold symmetry preserved.
- MIDI faders: friction b, height h, magnet count, magnet radius, zoom, palette.
- Layering: use the basin map as a mask or displacement for footage; boundary-only edge render works well over video with additive blending.
- Boring risk: static, flat three colours and a slow zoom. Needs motion in parameters and a strong palette. Cost matters: every pixel integrates a trajectory, so cap iterations and render at reduced resolution then upscale (the quasarbright page itself warns it is GPU-heavy).

## Variations
- Magnets as audio-reactive objects: 3 to 7 magnets, count switched on song sections.
- Settling-time shading as the main image (glowing ridges) instead of flat basin colours.
- Slow infinite zoom into a boundary point, with friction drifting on a long LFO.
- Feed the basin map into a displacement or feedback layer over live camera or clips.
- Add driving force (a shaken table) timed to BPM so the map breathes.

## Facts
- Basin boundaries of the three-magnet pendulum have the Wada property: every boundary point touches all three basins ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/), [Yale](https://gauss.math.yale.edu/public_html/People/frame/Fractals/MandelSet/ComplexNewton/Basins/MagBasinBdry/MagBasinBdry.html)).
- Measured uncertainty dimension is about 1.32 at friction b = 0.1 and about 1.16 at b = 0.2: lighter damping, more fractal ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)).
- Stable rest positions are not exactly at the magnets, but slightly inside the magnet circle (radius a bit under 1) ([Chalkdust](https://chalkdustmagazine.com/features/the-magnetic-pendulum/)).
- A 2025 survey classifies the boundary as a "slim fractal": it looks fractal but is smooth at very small scales, a "doubly transient" chaos ([Wagemakers](https://arxiv.org/pdf/2504.01580)).
- Early computation took about 3 hours for 512x512 pixels ([R. Taylor](https://faculty.tru.ca/rtaylor/pendmag/index.html)); now an interactive shader.

## Visual references
- [Fractal Basins of Attraction in a Magnetic Pendulum](https://faculty.tru.ca/rtaylor/pendmag/index.html) — gallery of basin images, trajectory and zoom sequences
- [Chaotic Magnetic Pendulum (Reusser)](https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum) — interactive basin map with draggable magnets, rainbow palette
- [Magnet Pendulum shader (quasarbright)](https://quasarbright.github.io/p5js/shaders) — live GPU shader, magnets moving radially, settling-time darkening
- [Harvey Mudd demo (Jacobsen)](https://math.hmc.edu/jacobsen/?p=145) — three-magnet basin plot in green, blue, red plus a sample run movie
- [Chalkdust article](https://chalkdustmagazine.com/features/the-magnetic-pendulum/) — basin figures at several damping values

## Lead image
NONE. Wikimedia Commons candidates (File:Magnetic_Pendulum_8K_20200425.png, File:MagneticPendulum.jpg) appeared in search but their file pages could not be opened, so licence and author are unverified.

## Quotation images
none

## Sources
- https://gauss.math.yale.edu/fractals/Labs/MagPendulumLab/MagPendulumLab.html
- https://gauss.math.yale.edu/public_html/People/frame/Fractals/MandelSet/ComplexNewton/Basins/MagBasinBdry/MagBasinBdry.html
- https://faculty.tru.ca/rtaylor/pendmag/index.html
- https://rreusser.github.io/notebooks/chaotic-magnetic-pendulum
- https://chalkdustmagazine.com/features/the-magnetic-pendulum/
- https://arxiv.org/pdf/2504.01580
- https://quasarbright.github.io/p5js/shaders
- https://math.hmc.edu/jacobsen/?p=145
