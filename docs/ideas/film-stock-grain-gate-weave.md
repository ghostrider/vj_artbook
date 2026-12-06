---
tags:
  - look
  - film
  - grain
  - retro
  - video
---

# Film Stock Grain, Gate Weave and Halation

> Clean digital pixels get the fingerprint of photochemical film: living grain, a faint wobble, and a red glow around every light.

## The idea

This look is not an art movement. It is the physical fingerprint of photochemical film, which digital tools now copy. Four traits are usually named: colour response, grain, halation and gate weave ([No Film School](https://nofilmschool.com/four-elements-film-emulation)). Digital emulation has become a product category, with plugins such as [ARRI Film Lab](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab) and Dehancer imitating it in grading software ([Newsshooter](https://www.newsshooter.com/2025/12/21/arri-film-lab-review/)).

Grain comes from tiny silver particles or dye clouds that form from silver halide crystals. Bigger crystals are more light-sensitive, so faster stocks are grainier ([Wikipedia: Film grain](https://en.wikipedia.org/wiki/Film_grain)). Halation is light that passes through the emulsion, bounces off the film base and re-exposes it, leaving a reddish-orange glow around highlights ([Wikipedia: Anti-halation backing](https://en.wikipedia.org/wiki/Anti-halation_backing)). Gate weave is the slight mechanical movement of the film in the gate, a small image jitter ([No Film School](https://nofilmschool.com/four-elements-film-emulation)).

On a club screen the effect works because it makes a mixed bag of sources feel like one reel. Fine texture that is different on every frame makes dark areas breathe. Red bloom against black reads clearly from the back of the room. The look suits almost any footage: clean Unreal renders, camera feeds, stock clips and the other chapters of this book. It is strongest on material with dark backgrounds and bright lights, and best when the source is not already sharpened or noisy.

## Origins and references

- *The Holdovers* (2023, dir. Alexander Payne): shot digitally on an ARRI Alexa and given a 1970s film look. The colourists built LUTs for Eastman Color Negative II (5247), added luminance-based grain with LiveGrain, added halation in post, and applied gate-weave data motion-tracked from real 35mm footage ([No Film School](https://nofilmschool.com/four-elements-film-emulation), [PetaPixel](https://petapixel.com/2024/01/30/how-the-holdovers-cinematographer-made-the-film-look-its-made-in-the-1970s)).
- Billie Eilish, "What Was I Made For?" (Barbie soundtrack): shot on Super 16 with an Arriflex 416 and Kodak Vision3 500T, chosen for heavier grain, as a single dolly take under tungsten light. Director Billie Eilish, DP Pat Scola ([ASC](https://theasc.com/article/barbie-what-was-i-made-for/)).
- Sam Fender, "Greasy Spoon", "Millennial", "Start Again", "Leave Fast" (2018): Kodak Super 16 with Vision3 50D, 250D, 200T and 500T. Director Jack Whitefield, DP Jack Johns ([Kodak](https://www.kodak.com/en/motion/blog-post/sam-fender/)).
- Ashe, "Used To It" (2017): Super 16 with Tri-X B&W reversal for grainy performance scenes and Vision3 for colour. Director and DP Stefan Weinberger ([Kodak](https://www.kodak.com/en/motion/blog-post/used-to-it/)).
- Tools as reference: [ARRI Film Lab](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab) offers 50D, 200T and 500T grain character, formats from 8 mm to 65 mm and anamorphic squeeze from 1.25x to 2.0x. It describes these as approximations, not copies of specific stocks.

## Visual language

- Fine, living texture, strongest in mid-tones and shadows, slightly different on every frame, so the picture seems to breathe.
- Soft red-orange bloom around lights and bright windows, most visible against dark backgrounds.
- A barely noticeable wobble of the whole frame. It reads as "real camera, real gate", not as an effect.
- Warm, saturated colour with deep shadows and lower dynamic range, as in early-1970s stock ([No Film School](https://nofilmschool.com/four-elements-film-emulation)).
- Optional print damage: dust specks, hairs, vertical scratches, flicker, burnt frames. This is a design choice of this book, not a property of the stock. Dust is an addition of the scan or the print ([Vimeo showreel](https://vimeo.com/537437672)).

The designer's version: grain steps at 24 film frames per second even inside a 60 fps show, so each film frame holds for two or three render frames. Weave drifts a pixel or two, slowly. Highlights glow #FF5A14 at the edges. The default is subtle. It gets heavy only when the music asks.

## See it

- [Gate Weave and Film Breath Demo (Vimeo)](https://vimeo.com/467794757) — side-by-side Dehancer demo, left with grain, halation, bloom, right adds film breath and gate weave.
- [Film Emulation Showcase, Alexa to Kodak 7219 16mm (Vimeo)](https://vimeo.com/537437672) — showreel of LogC footage graded to a 16mm 500T look, with grain, shadow glow, dust and gate weave.
- [Kodak: Sam Fender videos on Super 16](https://www.kodak.com/en/motion/blog-post/sam-fender/) — Kodak article about music videos shot on Super 16 film.
- [Kodak: Ashe "Used To It"](https://www.kodak.com/en/motion/blog-post/used-to-it/) — Super 16 with Tri-X B&W grain beside Vision3 colour.
- [ASC: Barbie, "What Was I Made For?"](https://theasc.com/article/barbie-what-was-i-made-for/) — article on the Super 16 single-take video.
- [Mixing Light: Emulating Film Halation in DaVinci Resolve](https://mixinglight.com/color-tutorial/emulating-film-halation-in-davinci-resolve) — tutorial on building the red glow.

## Code design

One multi-pass effect, placed last in the chain, so every source ends up on the same film. The order inside it is: film cadence (a 24 fps clock that seeds everything random), gate weave, film tone, halation, grain, flicker, print damage, gate mask and vignette, then a black floor. Nothing sharpens or blurs after the grain.

- **Cadence.** `filmFrame = floor(time * 24)`. Grain seed, weave, dust and flicker are all functions of `filmFrame`, not of the render frame. Grain that changes at 60 fps reads as video noise. A stutter freezes `filmFrame` and a hold buffer, so grain and weave freeze too, as a re-projected frame would.
- **Gate weave.** A slow drift (one swing every 1 to 3 s) plus a per-frame jitter, with more motion vertically than horizontally. At the default this is about 2 px by 3 px on a 1080p frame. An `era` dial adds rare large jumps for the 1930s end, after the era difference reported by [No Film School](https://nofilmschool.com/four-elements-film-emulation).
- **Halation.** After [Mixing Light](https://mixinglight.com/color-tutorial/emulating-film-halation-in-davinci-resolve): key the highlights, blur at two radii at quarter resolution, subtract the core so the colour lands on the dark side of the edge, tint red-orange and blend with Screen.
- **Grain.** Luminance-weighted like LiveGrain, per channel, with cell size set by the film format. It is strongest in mid-tones, with a shadow weighting in the spirit of the [Darkness-Weighted Film Grain](https://godotshaders.com/shader/darkness-weighted-film-grain-effect/) shader. Never use a tiled texture without a per-frame offset.
- **Tone and damage.** Toe and shoulder curve, black lift, warm and teal split-tone. Dust, hairs and scratches ride with the weave offset because they are on the film.
- **Burn-through.** A one-shot hole with white core and orange rim that feeds the halation key, so the hole glows.

=== "Resolume Wire"
    Build as an Effect patch. Chain: Effect Input, GLSL Shader (cadence, weave, tone), Resize to half, GLSL Shader (highlight key), Resize to quarter, two GLSL Shaders (blur horizontal, blur vertical), GLSL Shader (composite of tone, key and blur), Effect Output. A texture feedback or delay node stores the toned frame as the hold buffer, and a Switch or Mux picks live or held when the stutter trigger is active. A Time node and Math nodes give `filmFrame` for all shaders. Envelopes shape the stutter and burn triggers. One float input remaps to format scale, aspect, gate corner radius and weave multiplier. Node names differ between Wire versions, so keep the connection order.

    Exposed inputs: grain, grainSize, weave, era, halation, thr, dirt, format, stutter, burn.

    For Resolume Arena, the designer recommends a custom ISF effect with the same passes, since [Resolume loads ISF effects](https://resolume.com/support/en/isf). As a fallback without ISF, stack Transform (small random LFO on position, scale 101 to 103 %), Vignette, a duplicated layer in Screen at 20 to 40 % for a fake red halation, and a long, pre-rendered 24 fps grain clip on 50 % grey in Overlay at 15 to 30 %. The designer names Bloom and Hue Rotate or Colorize for the glow; these built-in effect names are unconfirmed, so check what your Resolume version offers.
=== "Unreal Engine 5.7"
    Use a Post Process Material in an unbound Post Process Volume. Grain, dust, gate and weave go After Tonemapping. Halation goes in a second material Before Tonemapping, where real HDR highlights drive it (threshold about 1.5 to 4.0 in linear). Weave offsets the UV of the post-process input by a hash of `Floor(Time x 24)`, or offsets the camera at 24 Hz in a Blueprint, which also moves UE's own bloom.

    The built-in Bloom with a red-orange tint on its wider layers gives most of the halation for free. The built-in Film Grain section (texel size 1.0 to 2.5) is a quick start, but it has no cadence control, so replace it with the custom grain for 24 fps steps. Dust can be procedural (a loop of up to 12 specks) or a Flipbook of scanned dust. Put all parameters in a Material Parameter Collection and expose them in a Remote Control Preset with OSC and MIDI bindings. For a true stutter, set Global Time Dilation near 0 or show a captured render target. If Resolume already applies the film effect downstream, keep UE clean to avoid double grain.
=== "GODOT"
    Godot 4: a CanvasLayer with a full-rect ColorRect and a `canvas_item` shader reading `hint_screen_texture`. A single-pass version does tone, grain, dust, flicker and gate, with a cheap 12-tap ring blur for halation. The multi-pass version uses a SubViewport chain: full res for scene and weave, half res for the highlight key, quarter res for the two blur passes, and a final ColorRect for the composite. The hold buffer is a SubViewport with `render_target_clear_mode = Never`, re-armed only when `filmFrame` changes. Feed `film_frame` from GDScript instead of `TIME` for 24 fps grain. MIDI CCs map to uniforms in `_input(InputEventMIDI)`. The [Darkness-Weighted Film Grain Effect](https://godotshaders.com/shader/darkness-weighted-film-grain-effect/) (CC0) is a starting point for the luminance weighting.

Colour anchors: black floor #060606, shadow tint #1E2B2A, highlight tint #FFE0B5, halation #FF5A14 (#FF3A0A for night shows, #14C8FF for the reversed variant), dust #0A0806 and #F2EEE4, burn ramp #FFFFFF, #FF7A1A, #2A0E02. On LED walls, drop the black floor to 0.008 to 0.012, because a 0.025 lift reads as grey haze on a dark stage.

## On stage

**Place in the chain.** Last. Put it on the Composition or a master group, after the mix, so mixed sources become one film. If you want a neutral bloom for the whole show, put it before this effect. No sharpening after it.

**Audio reactivity.**

| band | drives |
|------|--------|
| Kick | grain size x1.25 for 2 film frames, exposure flash +0.15 decaying over 120 ms, one short weave jump of 4 to 8 px |
| Bass | halation threshold falls from 0.80 to 0.55, so only loud passages bloom red |
| Low-mids | grain amount +0 to 0.03, so density follows the body of the mix |
| Hi-hats | dust burst for one film frame, grain re-seed, gated at -35 dB so silence stays clean |
| Silence (over 2 bars) | dirty projector mode: flicker 0.5, scratches on, cadence 18 |

Smooth all continuous mappings. Never let audio drive weave continuously: constant shaking reads as a broken signal, not film.

**MIDI.** KeyStep 37: knob 1 grain amount, knob 2 grain size, knob 3 weave, knob 4 era. BeatStep Pro: a knob for halation, pads 1 to 4 snap the film format (65 mm, 35 mm, Super 16, Super 8), pads 5 to 8 fire stutter (1/4, 1/2, 1 beat) and burn-through, quantised to the beat. A fader on `dirt` sets print age.

**Timing.** Phrase change (8 or 16 bars): switch stock or format, crossfaded over one bar. Use 50D for quiet intros, 500T for the main body and Tri-X for a breakdown. Drop: burn-through on the first downbeat, then cut to the next clip with halation at 1.0. Break: dirty projector mode, then ramp dirt down and halation up over the last 8 bars of the build.

**Tips.**
- Compute grain at output resolution. Grain rendered at 1080p and scaled to a 4K wall turns into soft blobs.
- On pixel-mapped LED with low native resolution, set `grainSize` to 0.8 to 1.0 so one grain is about one LED pixel. With a pitch above 4 mm, raise grain amount x1.3 to 1.5.
- Define halation radii relative to frame height, not in pixels.
- On 50 Hz outputs use cadence 25, since 24 fps gives an uneven 2:2:2:3 pattern.
- Apply the effect on the final output machine, after any compression. NDI, H.264 and AV1 with grain synthesis can blur or strip grain.
- Weave above about 4 px reads as a tracking bug. Double grain (UE plus Resolume) goes muddy.

## Variations

- **Format morph:** a fader crossfades grain size, weave and aspect between 8 mm, 16 mm, 35 mm and 65 mm, keyed to song sections.
- **Reversed halation:** cyan or green glow, or a hue that follows the track key.
- **Burnt-frame transitions:** at a drop, the film melts into a white-hot flash with strong halation, then cuts to the next clip.
- **Era dial:** one control from clean 1970s weave to heavy 1930s jumps.
- **Dirty projector mode:** lamp flicker and scratches that appear only when the bass is silent, so quiet parts feel like old reels.

## Did you know?

- Halation exists in-camera, so a digital sensor cannot produce it. *The Holdovers* added it digitally in post ([No Film School](https://nofilmschool.com/four-elements-film-emulation)).
- Kodak High-Speed Infrared film lacks the anti-halation layer, which causes its glowing look ([Wikipedia: Anti-halation backing](https://en.wikipedia.org/wiki/Anti-halation_backing)).
- The AV1 video codec can strip grain during encoding, store parameters that describe it, and re-synthesise it on playback ([Wikipedia: Film grain](https://en.wikipedia.org/wiki/Film_grain)).
- "What Was I Made For?" was a single take on Super 16, with 500T stock chosen specifically for heavier grain ([ASC](https://theasc.com/article/barbie-what-was-i-made-for/)).

## Sources

- [No Film School: The 4 Elements That Can Make Digital Footage Look Like the 1970s](https://nofilmschool.com/four-elements-film-emulation)
- [ARRI Film Lab](https://www.arri.com/en/learn-help/learn-help-camera-system/tools/arri-film-lab)
- [Newsshooter: ARRI Film Lab review](https://www.newsshooter.com/2025/12/21/arri-film-lab-review/)
- [Wikipedia: Film grain](https://en.wikipedia.org/wiki/Film_grain)
- [Wikipedia: Anti-halation backing](https://en.wikipedia.org/wiki/Anti-halation_backing)
- [Mixing Light: Emulating Film Halation in DaVinci Resolve](https://mixinglight.com/color-tutorial/emulating-film-halation-in-davinci-resolve)
- [PetaPixel: The Holdovers cinematographer](https://petapixel.com/2024/01/30/how-the-holdovers-cinematographer-made-the-film-look-its-made-in-the-1970s)
- [ASC: Barbie, What Was I Made For](https://theasc.com/article/barbie-what-was-i-made-for/)
- [Kodak: Sam Fender](https://www.kodak.com/en/motion/blog-post/sam-fender/)
- [Kodak: Used To It](https://www.kodak.com/en/motion/blog-post/used-to-it/)
- [Vimeo: Film Emulation Showcase](https://vimeo.com/537437672)
- [Vimeo: Gate Weave and Film Breath Demo](https://vimeo.com/467794757)
- [Godot Shaders: Darkness-Weighted Film Grain Effect](https://godotshaders.com/shader/darkness-weighted-film-grain-effect/)
- [Resolume: ISF](https://resolume.com/support/en/isf)
