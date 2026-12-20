---
tags:
  - look
  - anaglyph
  - stereo
  - 3d
  - color
---

# Anaglyph Red-Cyan 3D

> Split the image into a red ghost and a cyan ghost, and a flat wall floats toward the room.

## The idea

Anaglyph 3D gives each eye its own picture through a coloured filter, usually red for one eye and cyan for the other. The filters block the opposite image, and the brain fuses the two into one 3D scene ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)). In practice you take the left view's red channel, the right view's green and blue channels, and add them. For 2D footage you make the second view by shifting pixels horizontally, by a constant or by a depth map. That horizontal offset is the parallax. Where the red and cyan copies coincide, the image sits at screen depth. The more they separate, the further it floats in front of or behind the screen.

The technique is old. W. Rollmann described a colour stereoscope in 1853, Louis Ducos du Hauron printed the first anaglyph pictures in 1891, and anaglyphs reached mass print in 1953 in newspapers, magazines and comics ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)). On a club screen it hits twice. With cheap paper glasses, a kick can throw the image toward the audience. Without glasses, every edge doubles into a red and cyan fringe, like a misregistered print or a hard chromatic split. That flat graphic look works on its own.

**Suits:** dark, high-contrast material with clear foreground and background layers. Line art, particles, wireframes, tunnels, and footage cut out against black read best. A mostly bright or saturated-red image kills the effect.

## Origins and references

- **Early history.** d'Almeida showed 3D lantern slides through red and green filters in 1858. William Friese-Green made anaglyph motion pictures, shown publicly in 1893. *Creature from the Black Lagoon* was reissued in anaglyph in 1954. Later uses include Mars rover imagery and NASA's STEREO solar mission ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
- **Blake Williams**, four anaglyph shorts, 2012 to 2015: *Many a Swan*, *Baby Blue* (3D built from motion parallax instead of stereo footage), *Red Capriccio* (found footage including an empty rave room) and *Something Horizontal*. All need red-cyan glasses ([Grasshopper Film](https://store.grasshopperfilm.com/3d-shorts-williams.html)). Cinema Scope notes that the format became part of his subject: *Red Capriccio* deals with the red and blue of anaglyph, *Baby Blue* with its ghosting ([Cinema Scope](https://cinema-scope.com/cinema-scope-magazine/sightsurf-and-brainwave-blake-williams-prototype/)).
- **Ben Coonley, *Wavelength 3D* (2002)**: a 3D video cover of Michael Snow's 1967 film *Wavelength*, made for red-cyan glasses ([Vimeo](https://vimeo.com/72391732)).
- **Venetian Snares & Eyesberg Live 3D Visual Set** (Razzmatazz, Barcelona): a live VJ set by Pol Marqués with 3D artists from Eyesberg Studio. A biomechanical cell morphs into an android eye, and the audience watched in anaglyph with glasses. The closest match to stage use ([Vimeo](https://vimeo.com/163786797)).
- **Mariusz Szypura, *êkhos* (2024)**: a stereoscopic anaglyph audio-video installation whose graphics respond to sound, shown at Unsound Festival NYC 2024 ([Vimeo](https://vimeo.com/1006250732)).
- **[golden], "Shine"** (director Eric Deren): a music video shot in stereoscopic 3D and released as a red-cyan anaglyph ([Vimeo](https://vimeo.com/1726118)).
- **Ken Jacobs** has used anaglyph glasses among other 3D devices ([MUBI Notebook](https://mubi.com/notebook/posts/3d-in-the-21st-century-becoming-3d)).

## Visual language

A dark stage. Sharp shapes, each edge doubled: red on one side, cyan on the other. Where the two copies coincide, the image is white or neutral. Near objects float in front of the wall, the background sinks behind it. On every kick the image jumps toward the viewer and settles back over half a beat.

Colour comes only from the channel split. Pure red (#FF0000) for the left eye, pure cyan (#00FFFF) for the right, on at least 70 % black. Faint dark fringes (#3A0000 / #003A3A) from the blurred depth map read as depth cues. The mood is retro-futurist: 1953 3D comic meets organic and mechanical forms leaving the screen. As in Williams' shorts, the format's flaws (red/blue, ghosting) can be part of the subject.

Known drawbacks ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)): ghosting when filters or screen leak, poor reds and skin tones, retinal rivalry from colour contrast between the eyes, and red and cyan light focusing differently, which tires long viewing.

## See it

- [Venetian Snares & Eyesberg Live 3D Visual Set](https://vimeo.com/163786797) — live VJ set in anaglyph, Razzmatazz Barcelona (Eyesberg Studio on Vimeo)
- [êkhos, Mariusz Szypura](https://vimeo.com/1006250732) — anaglyph audio-video installation, Unsound NYC 2024
- [Wavelength 3D, Ben Coonley](https://vimeo.com/72391732) — red-cyan 3D cover of Snow's *Wavelength*
- ["Shine", [golden]](https://vimeo.com/1726118) — red-cyan anaglyph music video
- [Four 3D Short Films by Blake Williams](https://store.grasshopperfilm.com/3d-shorts-williams.html) — distributor page for the anaglyph shorts

## Code design

Run three passes at output resolution. Pass A grades the source (desaturate to 0 to 60 %, pull reds down, lift contrast) and builds a blurred depth map from luminance, or from a real depth pass sent over Spout. Pass B builds the left and right views by shifting pixels horizontally by `(depth - convergence) * amount`, adds a kick-driven punch, and combines the channels. Pass C crossfades dry and wet. Combine with Add, never Screen. No bloom, no chromatic aberration, no sharpen after the combine.

Combine modes: colour (`R = L.r`, `G = R.g`, `B = R.b`), half-colour (red from the left view's luma, green and blue from the right; the stage default), grey (least ghosting), and optionally Eric Dubois' least-squares projection ([Dubois](https://www.site.uottawa.ca/~edubois/anaglyph)). The Dubois matrix values are deliberately not given here. Take them from the paper or from an implementation such as [p5.anaglyph](https://www.github.com/jdeboi/p5.anaglyph), not by eye.

=== "Resolume Wire"
    The node names below are descriptive. Check the exact names in Wire's node browser, as they differ between versions.

    1. Effect input texture into a shader node for pass A (pre-grade, luma depth in alpha). Wire can load ISF shaders, so passes A to C can be written as ISF.
    2. A copy goes through a Gaussian blur node for the depth.
    3. A, the blurred depth and an audio envelope (kick band, release about 200 ms) feed shader node B, which builds the views and combines them.
    4. For time-delay mode, A also goes through a frame-buffer or delay node holding 8 frames into B, with a switch node selecting by mode.
    5. B and A go into a mix node (`wet`), then the effect output.
    6. Publish depth, convergence, punch, colour, mode, wet, swap and LFO depth. A BPM-synced sine LFO (one bar) feeds convergence through an add node.

    Without custom code, a layer-only build in Arena does constant parallax only. Duplicate the source into two groups with opposite Transform Position X offsets of ±p/2. Multiply a solid #FF0000 over one and a solid #00FFFF over the other. Set the second group to Add over the first, on black. Resolume parameters can also be driven over the [REST API](https://resolume.com/docs/restapi/).
=== "Unreal Engine 5.7"
    A true two-camera stereo render.

    1. A Blueprint rig with the main CineCamera and two SceneCaptureComponent2D children at local Y = ±IOD/2, same FOV, each writing to its own RGBA8 Texture Render Target 2D.
    2. A composite material samples both targets, shifted by ±convergence in UV. Take the red channel from the left, green and blue from the right, and join them with AppendVector. A Desaturation node handles colour and a Lerp handles wet.
    3. Converge by shifting the images in the composite, not by toeing the cameras in, which causes vertical disparity at the corners.
    4. Keep the parameters in a Material Parameter Collection, written from the Blueprint on Tick. Expose them in a Remote Control Preset and bind them to MIDI CCs and OSC addresses.
    5. Niagara fits well: a GPU particle cloud spread in depth with Curl Noise Force on a black sky.
    6. Send the result to Resolume through Spout or NDI. Or send the two eyes as two Spout senders and combine in Resolume, so the depth knobs stay there.

    Cost is about twice the scene render, as there are two extra captures. Lower the capture resolution if needed.
=== "GODOT"
    1. 2D treatment: a full-rect ColorRect with a CanvasItem shader reading the screen texture does passes A to C in one shader. A mipmapped `textureLod` sample gives a cheap depth blur.
    2. True stereo: two SubViewports, each with a Camera3D sharing one World3D, offset ±IOD/2 on local X, read as ViewportTexture uniforms in the composite shader.
    3. Time delay: copy frames into a ring of ImageTextures from script, or skip this mode. Eight SubViewports are too heavy.
    4. Expose depth, convergence, punch, kick, colour, mode, wet and swap. Drive kick from an AudioEffectSpectrumAnalyzer (40 to 120 Hz) and the knobs from `InputEventMIDI`.

## On stage

**Chain position.** Last effect on the composition. The source layers need depth separation, a dark background and moderate offset, otherwise the result is just blurry.

**Audio.**

| band | drives | smoothing |
|------|--------|-----------|
| kick, 40 to 120 Hz | `punch` envelope, the forward pop | attack 0 ms, release 150 to 250 ms |
| sub and bass, 30 to 80 Hz | slow convergence offset of ±0.1 on top of the LFO | attack 300 ms, release 800 ms |
| low mids, 200 to 800 Hz | depth-map gain, clamped to +50 % | attack 100 ms, release 400 ms |
| hats, 6 to 12 kHz | one-frame vertical jitter of 1 to 3 px on one eye | glitch toggle only |

Never drive parallax from fast, noisy bands without smoothing. Flickering disparity cannot be fused. With the BeatStep Pro, a kick note from the drum sequencer is more reliable than audio detection.

**MIDI.**

| control | parameter | range |
|---------|-----------|-------|
| KeyStep 37 knob 1 | depth | 0 to 40 px, default 12 |
| knob 2 | convergence | 0 to 1, default 0.5 |
| knob 3 | LFO depth on convergence | |
| knob 4 | punch amount | 0 to 20 px, default 10 |
| knob 5 | colour (saturation before the split) | 0 to 1, default 0.3 |
| pads or notes C2 to E2 | mode, as radio buttons | colour, half, grey, delay, pair swap |
| fader or mod strip | wet, 2D to 3D | 0 to 1 |
| BeatStep Pro drum track | kick note triggers the punch envelope | |

**Arrangement.**

- Base depth 8 to 16 px at 1080p, constant within a section.
- Bar LFO: convergence swings 0.3 to 0.7 once per bar (two bars below 110 BPM).
- Build-up: ramp depth from 8 to 24 px over the last 8 bars and lower saturation toward 0.
- Drop: hard cut to full depth-map mode with punch at maximum, then hold convergence at 0.5 for 4 bars so eyes can fuse.
- Break: `wet` to 0.3 to 0.5, or go glasses-free with an amber/blue pair and a 20 to 30 px constant split.
- Do not flip the parallax sign faster than about 2 Hz. Fast swings make people take the glasses off.

**Safety and venue.**

- Behind-screen disparity must not exceed eye distance on the physical surface, about 65 mm. That is roughly 16 px at a 3.9 mm pitch, about 25 px at 2.6 mm, and about 15 px for 1920 px across 8 m. Set depth per venue. Keep crossed disparity under about 3 % of image width and test from the front row.
- Disparity must stay horizontal in the audience's view. Rotated or split LED sections and ceilings turn it vertical, which cannot be fused. Apply the effect after mapping, or disable it there.
- Keep true black. Raised blacks become a red or cyan haze. A warm white balance tints the cyan.
- Cap peak luma of source objects at 0.8 to 0.9 and avoid large saturated reds. Red flashes ghost badly.
- Test with the glasses you hand out (red on the left eye) and include a glasses-free section in every set.

## Variations

1. **Depth from audio.** Drive the per-pixel offset from a luminance or depth map so loud bands pop forward.
2. **Glasses-free mode.** Use the fringe as the look, with a controlled chromatic split on every kick. A 20 to 40 % feedback with a slight zoom is fine here.
3. **Colour pair swap.** Amber/blue, the ColorCode 3-D pairing that Channel 4 used in 2009 ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)), or green/magenta. Switch on phrase boundaries (16 bars).
4. **Parallax from motion.** Build the second view from a time delay of 1 to 6 frames, as Williams does in *Baby Blue* ([Grasshopper Film](https://store.grasshopperfilm.com/3d-shorts-williams.html)). It needs sideways-moving content. On static content it becomes a colour trail.
5. **Two real cameras in UE5.** Niagara particles or a fly-through, with interocular distance on a MIDI knob.

## Did you know?

- Anaglyphs go back to 1853, and the first anaglyph motion pictures came between 1889 and 1893 ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
- The first 3D comic, in 1953, sold over two million copies ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
- Google Street View offered an anaglyph mode on April 1, 2010 ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
- Blake Williams made his first feature in polarized 3D after four anaglyph shorts ([Cinema Scope](https://cinema-scope.com/cinema-scope-magazine/sightsurf-and-brainwave-blake-williams-prototype/)).

## Sources

- [HandWiki: Anaglyph 3D](https://handwiki.org/wiki/Anaglyph_3D)
- [Grasshopper Film: Four 3D Short Films by Blake Williams](https://store.grasshopperfilm.com/3d-shorts-williams.html)
- [Cinema Scope: Sightsurf and Brainwave](https://cinema-scope.com/cinema-scope-magazine/sightsurf-and-brainwave-blake-williams-prototype/)
- [MUBI Notebook: 3D in the 21st Century. Becoming 3D](https://mubi.com/notebook/posts/3d-in-the-21st-century-becoming-3d)
- [Vimeo: Venetian Snares & Eyesberg](https://vimeo.com/163786797)
- [Vimeo: êkhos](https://vimeo.com/1006250732)
- [Vimeo: Wavelength 3D](https://vimeo.com/72391732)
- [Vimeo: Shine](https://vimeo.com/1726118)
- [Eric Dubois: anaglyph resources](https://www.site.uottawa.ca/~edubois/anaglyph)
- [p5.anaglyph by Jenna deBoisblanc (GitHub)](https://www.github.com/jdeboi/p5.anaglyph)
- [Resolume REST API](https://resolume.com/docs/restapi/)
