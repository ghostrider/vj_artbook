---
tags:
  - physics
  - fluids
  - magnetism
  - shader
  - 3d
---

# Ferrofluid Spike Fields

> A black liquid mirror that bristles into crystal thorns on the kick and melts back into a puddle before the next one.

## The idea

Ferrofluid is a liquid that reacts to magnets. Under a strong enough field a flat pool breaks into a regular pattern of peaks and valleys. This is the Rosensweig instability: the field concentrates in the peaks and lowers the magnetic energy ([Wikipedia: Ferrofluid](https://en.wikipedia.org/wiki/Ferrofluid)). In this chapter the pool is a height field, and the magnets are invisible points you move with LFOs, a sequencer or your hands.

The look is almost all reflection. The liquid is near-black, with sharp highlights along the spike flanks and a coloured rim light on the tips. The striking part is the clash between rigid order (a hexagonal lattice of cones) and organic behaviour (the collapse back into a glossy puddle). It is cold, sculptural and slightly menacing.

On a club screen it works because it has a built-in rhythm. Spikes shoot up on the kick and slump over a fraction of a second. The black body also leaves plenty of room: it can sit under footage as a mask, or send only its highlights over other layers.

## Origins and references

- **Ferrofluid.** NASA's Steve Papell invented it in 1963 as a rocket fuel that a magnetic field could pull toward a pump in weightlessness. R. E. Rosensweig and colleagues later named it and explained its physics ([Wikipedia: Ferrofluid](https://en.wikipedia.org/wiki/Ferrofluid)). It is magnetite particles of about 10 nm in a carrier liquid, kept apart by a surfactant ([UW MRSEC](https://education.mrsec.wisc.edu/ferrofluids-background/)).
- **Sachiko Kodama.** The physicist-turned-artist made her first ferrofluid work, *Protrude, Flow*, in 2000 ([Wikipedia: Sachiko Kodama](https://en.wikipedia.org/wiki/Sachiko_Kodama)).
- ***Protrude, Flow* (2000), Kodama with Minako Takeno.** A ceiling microphone picks up room sound. A computer turns it into voltages that set the field strength, and the fluid reshapes in sync. A camera films it and projects it large. It reads as black, shifting between pointed mountains and flowing particle streams ([SIGGRAPH Digital Art Archive](https://digitalartarchive.siggraph.org/?p=15187)).
- **Morpho Tower series (2006), Kodama.** A spiral wraps an electromagnet with an enlarged iron core. Changing the magnet strength moves the fluid up the spiral ([Ars Electronica archive](https://webarchive.ars.electronica.art/festival/2009/humannature/en/index.html%3Fp=450.html)).
- ***Morpho Tower / Two Standing Spirals* (2007), Kodama with Yasushi Miyajima.** Spikes rise and rotate around the spiral as the music starts. Beat, chord and melody metadata in the music drive the magnet power. When the music stops, the fluid drips back into the plate ([Digital Art Archive](https://digitalartarchive.at/database/work/2230)).
- **Ferrofluid drum synth, Love Hultén (2023).** A ferrofluid display that moves to the beat. It was inspired by a speaker that uses an MSGEQ7 equalizer chip to split audio into bands that drive an electromagnet coil ([Hackaday](https://hackaday.com/2023/06/15/ferrofluid-drum-synth-dances-to-the-beat)).
- **Ferrofluid simulation, Huang, Hädrich, Michels (SIGGRAPH 2019, KAUST).** Magnetic forces added to an SPH fluid solver with surface tension. Spikes emerge from the physics, merge and split. The authors say it is expensive and still less impressive than the real thing ([80.lv](https://80.lv/articles/accurate-large-scale-simulation-of-ferrofluids-002sgr/)).
- **The cheap fake.** The ferrofluid shader on shadcn.io puts a cone on every cell of a hexagonal lattice, scales it by a bell-shaped field around a magnet, adds a low mound underneath, and shades the rest as a near-black mirror ([shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)). This chapter builds on it.

## Visual language

- **Surface.** Near-black liquid with almost no diffuse colour. You see the dim studio it reflects and two long white softbox highlights sliding across it.
- **Shape.** A regular hexagonal lattice of sharp cones, about 1.6 times taller than wide, with concave flanks. They are tallest under each magnet and shrink to nothing at the edge of its reach, leaving a clean mirror border around every crown.
- **Light.** Thin white streaks on the flanks where they turn grazing. A violet rim light from behind outlines every tip. Faces that point at the camera stay black.
- **Motion.** Spikes surge in a few frames, lean toward a moving magnet, then melt: they round off and widen before they vanish, instead of just scaling down.
- **Labyrinth.** On a drop the lattice cross-fades into maze-like ridges, the way a thin layer between plates branches ([Harrison, Cambridge 2010](https://arxiv.org/pdf/1209.1746)).
- **Cosmic variant.** UV light on dark fluid over a mirror base ([Cosmic Spikes, flowvis.org](https://www.flowvis.org/2024/10/27/cosmic-spikes-dhairya-agnihotry/)). Swap the violet rim for blue to cyan.
- **Rhythm.** Quiet passages are a flat mirror. Crowns appear, travel and collapse in time with the music.

## See it

- [Ferrofluid Shader (shadcn.io)](https://www.shadcn.io/shaders/ferrofluid-shader) — live WebGPU height-field fake with hex-lattice spikes and a drifting magnet.
- [Protrude, Flow, Kodama (SIGGRAPH Digital Art Archive)](https://digitalartarchive.siggraph.org/?p=15187) — documentation page of the sound-driven ferrofluid installation.
- [Morpho Tower series, Ars Electronica archive](https://webarchive.ars.electronica.art/festival/2009/humannature/en/index.html%3Fp=450.html) — ferrofluid climbing an electromagnet spiral.
- [Cosmic Spikes, Dhairya Agnihotry (flowvis.org)](https://www.flowvis.org/2024/10/27/cosmic-spikes-dhairya-agnihotry/) — photo of black spikes under UV light on a reflective surface.
- [Accurate large-scale simulation of ferrofluids (80.lv)](https://80.lv/articles/accurate-large-scale-simulation-of-ferrofluids-002sgr/) — article on the SIGGRAPH 2019 simulated spikes.

## Code design

The pool is a height field computed in passes. P0 builds the target height. For each pixel it finds the nearest hex-cell centre ([Red Blob Games](https://www.redblobgames.com/grids/hexagons/)), sums a Gaussian field from up to three magnets, and applies a critical threshold so spikes appear only above a minimum field, as in real ferrofluid ([Wikipedia: Ferrofluid](https://en.wikipedia.org/wiki/Ferrofluid)). Then it draws a cone with a slight lean toward the strongest magnet, a low mound under each magnet, and a labyrinth ridge layer made from the zero lines of smooth noise. P1 is a persistent buffer that rises fast (15–40 ms) and falls slowly (150–800 ms), blurring slightly while it falls so the tips melt. P2 raymarches the height field ([Inigo Quilez](https://iquilezles.org/articles/terrainmarching)) and shades it as a black mirror with Fresnel reflection, two softboxes and a violet rim. P3 adds bloom and grain.

Colours: fluid #0A0A0D, backdrop #16151B, floor #050507, softbox #F4F4FF, rim #7C5CFF. Defaults come from the shadcn.io shader.

=== "Resolume Wire"

    A Solid Color layer (#050507) sits below the Wire patch. Any clip you want the pool to reflect goes into the patch as `envIn`. Resolume documents ISF only inside Wire, through the ISF node ([Resolume: ISF](https://resolume.com/support/en/isf)). So one multipass ISF file `Ferro` holds P0, a PERSISTENT FLOAT pass for P1, and P2 ([ISF multipass reference](https://docs.isf.video/ref_multipass.html)). A second node does the post, or you use Arena's own Bloom.

    Wire handles the control side. The low band goes through a threshold and an attack/release envelope (5 ms and 300 ms) to give `kick`. The high band, smoothed, gives `hat`. Two sine LFOs per magnet run at 1/8 and 1/12 bars. Publish field, density, reach, slump, maze, rim hue and gain, and the three magnet weights to the clip panel.

    Caveat: Resolume's ISF page says Wire does not support vertex shaders and does not cover multipass or persistent buffers. Test the PERSISTENT pass first. If it does not hold state, drop P1 and do the envelope release in Wire. The spikes will then shrink instead of melt. An optional second layer with only the highlights, set to Add at about 40 %, lights other footage.

=== "Unreal Engine 5.7"

    Use real geometry and let Lumen do the mirror. A Blueprint calls Draw Material to Render Target to render `M_FerroField` (P0) into a 1024 × 1024 RG16f target. A second target pair swaps each frame for the slump (P1). A dense plane mesh (about 512 × 512 quads) uses World Position Offset from the height texture, with a Default Lit material: base colour #0A0A0D, roughness 0.06–0.1.

    Two Rect Lights act as softboxes, and a violet light sits behind the pool as the rim. Set exposure manually so it does not pump, and use TSR to calm specular flicker on thin tips. All stage parameters live in a Material Parameter Collection and are exposed through a Remote Control Preset, bound to OSC and MIDI. Audio Synesthesia or Audio Capture feeds the envelopes. Niagara can add a few splash droplets on big slumps. Send the result to Resolume by Spout on the same machine or NDI from another one.

=== "GODOT"

    A `SubViewport` runs the field pass (P0) with a CanvasItem shader. Two more viewports with Clear Mode Never ping-pong for the slump (P1). For the surface, either a full-screen CanvasItem raymarch (cheaper, 2.5D) or a subdivided `PlaneMesh` whose spatial shader displaces vertices by the height texture, with albedo #0A0A0D, metallic 0 and roughness about 0.07.

    Two lights act as softboxes and one violet light as rim. WorldEnvironment provides Glow and fixed exposure. Expose density, intensity, reach, maze, slump and rise times, magnets (xy plus weight), rim colour and gain, and camera pitch and yaw as uniforms. `AudioEffectSpectrumAnalyzer` on the input bus supplies the band levels. For Resolume, check which Spout or NDI addon fits your Godot version.

## On stage

**Audio reactivity**

| band | drives | notes |
|------|--------|-------|
| Kick, 40–100 Hz | field pulse and magnet 1 weight | attack 5 ms, release 250–400 ms; trigger at 0.55 of the band's running max, 80 ms lockout |
| Bass, 60–200 Hz | magnet 2 weight, a breathing crown | attack 60 ms, release 600 ms; gate so silence gives a flat mirror |
| Mids, 400 Hz–2 kHz | magnet 3 weight and drift speed | subtle, avoid jitter |
| Hats, 6–12 kHz | tip ripple and rim flicker | clamp rim gain at 1.6 |
| Loudness, slow | lowers the threshold by up to 0.08 | builds the crown over a buildup |

Sound sets field strength here, as in Kodama's works ([SIGGRAPH Digital Art Archive](https://digitalartarchive.siggraph.org/?p=15187)). The per-band idea echoes the EQ chip in the drum synth ([Hackaday](https://hackaday.com/2023/06/15/ferrofluid-drum-synth-dances-to-the-beat)).

**MIDI mapping (KeyStep 37 / BeatStep Pro)**

| control | range | suggested mapping |
|---------|-------|-------------------|
| field | 0–2 | KeyStep mod strip or a fader |
| density | 6–24 | BeatStep Pro knob, changed on phrase boundaries |
| reach | 0.1–0.8 | knob |
| slump | 0.15–0.8 s | knob; about 0.7 × beat length |
| maze | 0–1 | pad, momentary, 1-beat ramp |
| rim hue and gain | 0–360°, 0–2 | KeyStep note picks a palette slot, velocity sets gain |

BeatStep Pro CC lanes can move magnet 1 in x and y, one step per bar.

**Timing**

- At 120 BPM set the fall time near 0.35 s, so each kick recovers before the next.
- Magnets glide on slow LFOs, one cycle per 8–16 bars, or jump each bar with a 1-beat ease.
- Build: raise intensity and lower the threshold over 8–16 bars.
- Drop: all magnets at full weight, `maze` 0 to 1 in one beat, camera 10° lower. After 2 bars, maze back to 0.
- Break: magnet weights to 0 over 2 bars. The pool returns to a flat mirror while the softboxes keep sliding.

**Layering**

- Normal over a #050507 floor: opaque pool.
- Multiply over footage: the black body cuts holes, the highlights keep it lit.
- Highlights only, on Add or Screen at 30–60 %: bright streaks without the black.
- Bloom, then grain at 1–2 %. Skip sharpening, because it puts halos on the streaks.

**Tips**

- Change density only on phrase boundaries. A sudden jump reads as a glitch.
- The reference shader runs in about 3.3 ms per frame at 1280 × 720 on an M2 Max ([shadcn.io](https://www.shadcn.io/shaders/ferrofluid-shader)). Most of the cost is the raymarch. At 4K, render it at 0.75× or use 48 steps.
- On LED walls, keep the floor black and let the highlights reach 100 %. The contrast is the effect. If the wall handles low levels badly, lift the backdrop to #1C1B22, not the floor.
- Keep cells at least 12 output pixels wide to avoid moiré. On a wide strip, raise density to 18–24.
- Thin bright streaks sparkle on thin tips. Soften the softbox edges, round the tips slightly, and let bloom spread the highlights.
- Avoid a static lattice at constant height with one centred magnet. Vary scale, add magnets, and use quiet moments.

## Variations

- Multiple moving magnets, each tied to a different band, so crowns travel across the screen.
- Labyrinth mode: cross-fade from spikes to maze stripes on a drop ([Harrison, Cambridge 2010](https://arxiv.org/pdf/1209.1746)).
- Live video as the environment map, so the black fluid mirrors the other layers.
- Spiral tower after *Morpho Tower*: a rotating spiral the fluid climbs on the beat ([Digital Art Archive](https://digitalartarchive.at/database/work/2230)).
- Non-hexagonal lattices (square, polar rings) with a slider that morphs between them, to leave the physical look.
- Cosmic and heat rims: blue to cyan for the UV look, #FF5A1F for red-lit sets.

## Did you know?

- Ferrofluid started in 1963 as a NASA rocket-fuel idea ([Wikipedia: Ferrofluid](https://en.wikipedia.org/wiki/Ferrofluid)).
- The spike pattern appears only above a critical field strength, which a small bar magnet can reach ([Wikipedia: Ferrofluid](https://en.wikipedia.org/wiki/Ferrofluid)).
- Kodama graduated in physics from Hokkaido University in 1993, then earned a PhD in art ([Wikipedia: Sachiko Kodama](https://en.wikipedia.org/wiki/Sachiko_Kodama)).
- The 2019 simulation paper says earlier particle methods with procedural modelling gave bulges rather than spikes ([80.lv](https://80.lv/articles/accurate-large-scale-simulation-of-ferrofluids-002sgr/)).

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
- [Red Blob Games: Hexagonal Grids](https://www.redblobgames.com/grids/hexagons/)
- [Inigo Quilez: Terrain raymarching](https://iquilezles.org/articles/terrainmarching)
- [Resolume: ISF in Wire](https://resolume.com/support/en/isf)
- [ISF multipass reference](https://docs.isf.video/ref_multipass.html)
