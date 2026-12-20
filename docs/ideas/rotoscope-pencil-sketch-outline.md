---
tags:
  - look
  - rotoscope
  - line-art
  - music-video
  - animation
---

# Rotoscope Pencil-Sketch Outline

> Live footage redrawn as graphite on warm paper, with lines that never sit still and a photo that can break through the page.

## The idea

Rotoscoping means tracing over live-action film, frame by frame. Max Fleischer filed the patent in December 1915, and US patent 1,242,674 was issued on 9 October 1917 ([Wikipedia](https://en.wikipedia.org/wiki/Rotoscoping), [Fleischer Studios](https://fleischerstudios.com/rotoscope)). No two traces are identical, so the lines tremble from frame to frame. That tremble is the look.

This chapter fakes it live. A shader finds the outlines of the footage, redraws them about 12 times a second, and shifts each redraw a pixel or two off the last. Shadows get loose hatching and midtones a light stipple. Colour is held back, then released as a few off-register washes on the drop. A Sobel pass on luma finds the outlines, and a smooth noise texture offsets the sampling so lines look hand-drawn ([Codrops](https://tympanus.net/codrops/2022/11/29/sketchy-pencil-effect-with-three-js-post-processing/)).

On a club screen it works because it is the opposite of a clean render. It is handmade, intimate and alive, and it gives you a built-in drama: the drawn world against the photographic one. In "Take On Me" the crossing from one to the other is the whole story.

**Suits:** footage with clear silhouettes and mid-tone backgrounds. Faces, dancers and single figures work best. Noisy camera footage and compression blocks create false edges, so pre-blur and add light on the subject.

## Origins and references

- **Out of the Inkwell, Max Fleischer, c. 1918-21.** The original rotoscope. Frames were projected onto the back of a glass panel and traced on paper. The Koko the Clown series used it ([Fleischer Studios](https://fleischerstudios.com/rotoscope)).
- **"Take On Me", a-ha, 1985.** Live action by Steve Barron, pencil animation by Michael Patterson and Candace Reckinger ([Animation Magazine](https://animationmagazine.net/2022/04/take-on-me-revisiting-the-making-of-a-has-trailblazing-animated-music-video)). The singer is pulled into a comic ([Rolling Stone](https://www.rollingstone.com/music/music-news/a-ha-remaster-4k-take-on-me-music-video-931947/)). The animation took about 16 weeks and was shot in camera, with no computers. Reckinger hand-cut over 900 paper windows ([Animation Magazine](https://animationmagazine.net/2022/04/take-on-me-revisiting-the-making-of-a-has-trailblazing-animated-music-video)). It won an MTV VMA for Best Special Effects ([Befores & Afters](https://beforesandafters.com/2020/02/20/a-has-rotoscoped-1985-music-video-for-take-on-me-has-been-watched-a-lot)).
- **Rotoshop, Bob Sabiston, 1997.** The digital version of the look. Artists draw on key frames and the software interpolates across the video ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)).
- **Waking Life, Richard Linklater with Bob Sabiston, 2001.** Digital video shot first, then animated over by a team of artists. The result shimmers and wobbles ([AWN](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)).
- **A Scanner Darkly, Linklater, 2006.** Sabiston was Head of Animation and heavily modified Rotoshop for it ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)).
- **Snack and Drink, Bob Sabiston and Tommy Pallotta, 1999.** A short film now in the MoMA video collection ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)).
- **Disney and Bakshi.** Disney used rotoscoping for the human figures in *Snow White* (1937). Ralph Bakshi used it heavily in *Wizards* (1977) and *The Lord of the Rings* (1978) ([Wikipedia: Rotoscoping](https://en.wikipedia.org/wiki/Rotoscoping)).

## Visual language

- Dark, slightly offset outlines on pale paper. Hatching or stipple only on curved or shaded areas.
- Lines that wobble and boil from frame to frame. The AWN article credits the jitter to the imperfect link between eye, hand and drawing surface ([AWN](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)).
- Flat colour fills that do not quite match the outline, like a cel painted by someone else. Or no colour at all, held back for one moment.
- The liquid feel of Waking Life: facial features sway on separate planes, and the eyes dominate and break the face outline ([AWN](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)).
- Palette from the design: paper `#F2EDE1`, graphite `#2B2622` (never pure black), hatching `#5A534C`, and two accent washes, red-orange `#C9573C` and blue `#3E6C8F`.

## See it

- [Codrops: Sketchy pencil effect](https://tympanus.net/codrops/2022/11/29/sketchy-pencil-effect-with-three-js-post-processing/) — tutorial for a real-time pencil outline shader with wobble and stipple, with images of the result.
- [AWN: Waking Life and Liquid Caricature](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature) — description of the wobbling, shimmering rotoscope look in Waking Life.
- [Open Culture: Waking Life clips](https://www.openculture.com/2014/12/richard-linklaters-waking-life.html) — page embedding several Waking Life clips.
- [Rolling Stone: Take On Me 4K remaster](https://www.rollingstone.com/music/music-news/a-ha-remaster-4k-take-on-me-music-video-931947/) — article on the remastered video, with the official video embedded.

## Code design

The look is a stack of passes over the source. Paper sits at the bottom. Colour fill, hatching, stipple and outline are all Multiply layers over it, so graphite only darkens, as real pencil does. The photo returns through a wipe mask or a crossfade, never a blend mode.

The core is the boil. Time is quantised to a drawing rate (`floor(time * boilFps) / boilFps`, 8-12 fps), and the step is hashed into a seed. Every noise lookup adds that seed, so each drawing is new but constant until the next step. The source can be held on the same steps, so image and lines stay in sync like a traced frame.

The pass order:

1. Hold and pre-blur the source (1-2 px).
2. Wobble the sampling UV with smooth noise (0.002-0.012 UV), then run a 3x3 Sobel on luma and threshold with smoothstep.
3. Dilate for line weight (0-2 px), with low-frequency pressure noise so strokes thin and break.
4. Shade: diagonal hatching gated by luma (below 0.45, and a cross-hatch below 0.25), stipple, and a posterised colour fill offset 4-10 px from the lines.
5. Composite on paper, add 3 % grain and a 15 % vignette. No bloom.

A lines-only variant outputs alpha, so the outlines sit over any generative visual.

=== "Resolume Wire"
    - Inputs: `Texture In`, a BPM/Beat clock node, six exposed floats (boil, jitter, density, weight, fill, reveal) and a `linesOnly` bool.
    - Boil: beat clock, multiply by a division, floor. That is `tStep`. Hash it to a seed with a small math chain, and change-detect it to trigger the hold.
    - Hold: a sample-and-hold or feedback node that only writes on the trigger, then a small Gaussian blur.
    - Lines and shade: shader nodes for wobble plus Sobel, an optional dilate, and one for hatch, stipple and posterise.
    - Composite: Multiply blends of paper, fill, shade and line, then a mix with the source by reveal times a wipe mask from an animated gradient.
    - Audio: FFT low band to an envelope (attack 5 ms, release 200 ms) added to jitter. Mid band drives weight.

    Arena alternative: a quick chain of built-in effects is Blur, Edge Detection, Invert RGB, Threshold or Levels, then Colorize, over a solid `#F2EDE1` layer with the line layer on Multiply. Add a small Displace or wave distortion for wobble, and a stutter-style frame hold or a lowered clip frame rate for the boil. Check these effect names in your version's effects browser, because they are unconfirmed. This chain gives a usable look, but with unstepped jitter and no hatching. The full version is a custom multi-pass ISF effect with a `PERSISTENT` hold buffer ([Resolume: ISF](https://resolume.com/support/en/isf)). The parameters can also be driven from the [Resolume REST API](https://resolume.com/docs/restapi/) or OSC.

=== "Unreal Engine 5.7"
    - A Post Process Material, applied After Tonemapping so the paper hex values stay exact.
    - `SceneTexture:PostProcessInput0` gives colour. Add `WorldNormal` and `SceneDepth` edges for clean object outlines (the Codrops approach, about 0.6 colour weight and 0.3 normal weight).
    - Sobel from 8 `SceneTexture` samples at `ScreenPosition` plus offsets, in a `Custom` node or a Material Function.
    - Wobble with a noise texture sampled at `ScreenPosition * freq + seed`. Boil with `Time`, multiply, `Floor`, divide, hash.
    - Hatching with a `Rotator` at 45 degrees, `Frac`, `Step`, gated by luma.
    - Post Process Volume (Unbound): bloom, lens flares, chromatic aberration and film grain off, exposure fixed to Manual.
    - Remote Control: expose the Material Parameter Collection values Boil, Jitter, Density, Weight, Fill and Reveal to OSC and MIDI CC. Send the BPM from Resolume over OSC so the boil locks.
    - A Niagara scene under the material gets drawn particle by particle. Send the result through Spout to Resolume, lines-only with alpha for overlay, or through NDI.

=== "GODOT"
    - Godot 4: a `CanvasLayer` with a full-screen `ColorRect` and a `canvas_item` shader reading `hint_screen_texture` for 2D or video. For 3D (Forward+), use a full-screen quad that also reads `hint_depth_texture` and `hint_normal_roughness_texture`.
    - Hold buffer: a `SubViewport` with update mode Once, re-armed by a script on each boil step. Its `ViewportTexture` feeds the line shader.
    - Start from Arri's CC0 [Pencil screen space shader](https://godotshaders.com/shader/pencil-screen-space-shader/) for luma-threshold hatching, then add Sobel and wobble. A Godot 4 fix is in its comments.
    - Uniforms: `boil_fps`, `jitter`, `edge_lo`, `line_weight`, `fill`, `reveal`, `hatch_density`, `paper_color`, `line_color`, `lines_only`. Drive them from OSC or `InputEventMIDI`.

## On stage

**Effects chain.** Put it on the source layer, early in the chain, and keep it free of anything that smears. Bloom ruins pencil, so leave it off. For the lines-only version, run it as an overlay over generative layers in Alpha or Multiply mode over a light layer. Invert the line colour and use Add or Screen over a dark layer. Paper and lines then sit above the rest of the mix, so keep any output grading after it.

**Audio.** One rule: audio only changes values on boil steps. Smooth motion between steps breaks the hand-drawn illusion.

| band | drives |
|------|--------|
| Kick, 40-120 Hz | jitter burst (+150 %) and a +0.5 px weight step, applied at the next boil step |
| Snare, 1-3 kHz | triggers the reveal wipe, with a 1-bar lockout |
| Hi-hat, 6-12 kHz | extra hatch re-seed, stipple density +20 %, so shading flickers faster than the outline |
| Overall RMS | density, with edgeLo down 0.05 at full level, slow attack and release |

**MIDI.** Suggested mapping from the design:

| control | parameter |
|---------|-----------|
| BeatStep Pro encoder | boil rate |
| BeatStep Pro pad | BPM-sync toggle |
| KeyStep mod strip | jitter |
| Fader | density, fill, or reveal crossfade |
| Encoder | weight |
| Pad | snap fill to 0.7 on the drop, or trigger the 1-bar wipe |

**Arrangement.**

- Build: lower edgeLo from 0.2 to 0.08 over 8 bars, so the page fills with lines.
- Drop: fill snaps from 0 to 70 % on beat 1, boil goes to 1/8 for 4 bars, and the photo flashes through for 1/16.
- Break: fill 0, hatching off, thin lines, boil slowed to 4 drawings a second. It feels like a sketchbook page.
- A constant uniform wobble on a static shot gets boring on a big screen. Change density, fill or reveal every 8 bars.

**Tips.**

- Do not smooth the 8-12 fps output with frame blending. The stepped hold is the point.
- On LED walls, one-pixel lines vanish. Scale line weight and hatch frequency to the wall resolution, roughly 60-100 hatch lines per wall height.
- Paper is a bright full-screen field, which is hot on LED. Cap it at about 70 % output brightness. For dark clubs, use the inverted variant: chalk `#E8E2D4` lines on a `#1A1816` board.
- On 32:9 strips and columns, compute noise and hatching in aspect-corrected UV, or the angles and the wobble stretch.
- At 4K, run the first two passes at half resolution and upscale the line mask. The lines get a soft pencil edge for free.

## Variations

1. **Reveal wipe.** A drawn hand or mask edge sweeps across the frame on a snare. Sketch on one side, photo on the other, as in the video's world-crossing.
2. **Drifting features.** Scale the jitter by local edge density, so detailed areas like faces slide more than plain walls, in the Waking Life manner.
3. **Colour held back.** Black-and-white line art, with colour released only on the drop.
4. **Paper stack.** Paper grain, pencil smudge and hatching layers, each with its own fader and noise seed.
5. **Source swap.** Run the same look on a UE5 Niagara scene or a TouchDesigner feed over Spout, so generative material looks hand-drawn.

## Did you know?

- Fleischer filmed at 16 frames per second, so each second of animation needed 16 drawings ([Fleischer Studios](https://fleischerstudios.com/rotoscope)).
- Rotoshop was written in 1997 for an MTV animation contest ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)).
- "Take On Me" exists in two versions, a 1984 video and the 1985 video made for the *Hunting High and Low* album. The 4K remaster was made from the original 35mm film ([Rolling Stone](https://www.rollingstone.com/music/music-news/a-ha-remaster-4k-take-on-me-music-video-931947/)).
- Ralph Bakshi turned to rotoscoping on *Wizards* after the studio refused a $50,000 budget increase ([Wikipedia: Rotoscoping](https://en.wikipedia.org/wiki/Rotoscoping)).

## Sources

- [Animation Magazine: Take On Me making-of](https://animationmagazine.net/2022/04/take-on-me-revisiting-the-making-of-a-has-trailblazing-animated-music-video)
- [Befores & Afters: Take On Me](https://beforesandafters.com/2020/02/20/a-has-rotoscoped-1985-music-video-for-take-on-me-has-been-watched-a-lot)
- [Mental Floss: Take On Me video](https://www.mentalfloss.com/article/641682/a-ha-take-on-me-music-video)
- [Rolling Stone: 4K remaster](https://www.rollingstone.com/music/music-news/a-ha-remaster-4k-take-on-me-music-video-931947/)
- [Fleischer Studios: 100 years of rotoscoping](https://fleischerstudios.com/rotoscope)
- [Wikipedia: Rotoscoping](https://en.wikipedia.org/wiki/Rotoscoping)
- [Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)
- [AWN: Waking Life and Liquid Caricature](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)
- [Codrops: Sketchy pencil effect](https://tympanus.net/codrops/2022/11/29/sketchy-pencil-effect-with-three-js-post-processing/)
- [Open Culture: Waking Life](https://www.openculture.com/2014/12/richard-linklaters-waking-life.html)
- [Godot Shaders: Pencil screen space shader](https://godotshaders.com/shader/pencil-screen-space-shader/)
- [Resolume: ISF](https://resolume.com/support/en/isf)
- [Resolume REST API](https://resolume.com/docs/restapi/)
