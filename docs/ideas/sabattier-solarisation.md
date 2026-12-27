---
tags:
  - look
  - solarisation
  - photography
  - color
  - surrealism
---

# Sabattier Solarisation

> Switch the darkroom light on halfway through, and faces turn to brushed silver with a bright line around them.

## The idea

The Sabattier effect is a darkroom accident made into a method. A partly developed, not yet fixed image gets a second, even exposure to light and is developed further, so the tones partly reverse ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)). The result is part negative, part positive. Thin contour lines form at strong tone boundaries ([UCL Slade](https://www.ucl.ac.uk/slade/know/894)). There is no generally accepted full explanation of the mechanism ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)).

H. de la Blanchère described it in 1859, and Armand Sabatier described it correctly in 1862 without being able to explain it ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)). Around 1929 in Paris, Lee Miller and Man Ray rediscovered it by accident and turned it into an artistic technique. In Miller's account, one of several versions, a mouse ran over her foot and she switched on the light mid-development ([Wikipedia: Lee Miller](https://en.wikipedia.org/wiki/Lee_Miller), [Lee Miller Archives](https://leemiller.co.uk/?p=440), [The Met](https://www.metmuseum.org/ja/perspectives/man-ray-lee-miller)).

In the digital version, the straight tone curve is folded. Below the fold point, brightness passes through. Above it, brightness runs back down. Move the fold and you decide which tones stay positive and which turn negative. On a club screen the picture can breathe between photograph and negative with the music, and flip hard only on accents.

**Suits:** camera feeds, dancers and portraits with clear blocks of tone or strong graphic lines ([UCL Slade](https://www.ucl.ac.uk/slade/know/894)). Flat, low-contrast footage turns to mud. Noisy input breaks into speckle. Abstract graphics offer no face or form to misread.

## Origins and references

- **Man Ray, *Sleeping Woman*, 1929**: a solarised gelatin silver print ([MoMA](https://www.moma.org/collection/works/46870)). He often used the technique on female nudes, where halo-like outlines and partly reversed tones stress the contours of the body ([Tate](https://tate.org.uk/art/art-terms/s/solarisation)).

![Sleeping Woman, solarised print by Man Ray](https://www.moma.org/media/W1siZiIsIjIxMDQ1MCJdLFsicCIsImNvbnZlcnQiLCItcXVhbGl0eSA5MCAtcmVzaXplIDIwMDB4MjAwMFx1MDAzZSJdXQ.jpg?sha=5975d608a13a0d4c)
*Sleeping Woman, Man Ray, 1929. © Man Ray Trust / Artists Rights Society (ARS), New York / ADAGP, Paris. Shown as a quotation for reference; source: [MoMA](https://www.moma.org/collection/works/46870).*

- **Man Ray, *Jean-Louis Barrault*, 1930–1933**: a solarised portrait with partly reversed tones ([The Met](https://www.metmuseum.org/art/collection/search/265344)).
- **Lee Miller, *Corsetry, Solarised photograph*, 1942**: made in the Vogue studio in London, carrying the technique into fashion work ([Lee Miller Archives](https://leemiller.co.uk/?p=68)).
- **Ilse Bing, *Hats (Solarized), Paris***: the effect on a fashion still life ([Cleveland Museum of Art](https://www.clevelandart.org/print/art/2020.293)).
- **Richard Avedon, Beatles portraits, 1967**: Brian Epstein commissioned them. Avedon combined solarised prints with Day-Glo colours and symbols for psychedelic posters ([MoMA](https://www.moma.org/collection/works/5324)). The set includes [John Lennon](https://www.moma.org/collection/works/5324), [Paul McCartney](https://www.moma.org/collection/works/8741) and [George Harrison](https://www.moma.org/collection/works/8742).

![John Lennon, solarised colour poster by Richard Avedon](https://www.moma.org/media/W1siZiIsIjUyNzA1NiJdLFsicCIsImNvbnZlcnQiLCItcXVhbGl0eSA5MCAtcmVzaXplIDUxMng1MTJcdTAwM2UiXV0.jpg?sha=d04a7fa0aa79d9ff)
*John Lennon (poster), Richard Avedon, 1967. © The Richard Avedon Foundation. Shown as a quotation for reference; source: [MoMA](https://www.moma.org/collection/works/5324).*

## Visual language

- **Metal skin.** Cheeks, shoulders and hands become smooth grey ramps that reverse in the middle of a surface. Shadows and midtones stay photographic.
- **Drawn edges.** Thin bright lines trace faces, hands and objects, like a Mackie line. That line is a related border effect, caused by fresh developer diffusing between areas of low and high density ([Wikipedia: Mackie line](https://en.wikipedia.org/wiki/Mackie_line)).
- **Silver print** is the default: near-black `#050506`, greys `#3A3C40` and `#8C9096`, highlight `#E6E4DE`, white lines.
- **Selenium brown:** `#1E120C`, `#5A3A28`, `#B08A68`, `#F1E4CF`.
- **Day-Glo**, after Avedon: magenta `#FF2E88`, orange `#FF6A00`, yellow `#FFE600`, cyan lines `#00E5FF`, over `#07040A`. Index the gradient by the folded value, not the original brightness, so reversed highlights land on the same colours as the shadows.
- **Rhythm:** a slow drift with the bass, a short flash on the kick, a new curve on the phrase.

## See it

- [MoMA: Avedon, Paul McCartney, 1967](https://www.moma.org/collection/works/8741) — solarised colour poster portrait from the Beatles set
- [V&A: Man Ray, solarised portrait of Meret Oppenheim, 1933](https://collections.vam.ac.uk/item/O143951/solarised-portrait-of-meret-oppenheim-photograph-man-ray/) — black-and-white solarised profile
- [Cleveland Museum of Art: Ilse Bing, Hats (Solarized), Paris](https://www.clevelandart.org/print/art/2020.293) — partly reversed still life
- [35mmc: Séverine Chauveau, Sabatier effect on colour paper](https://www.35mmc.com/?p=49417) — black-and-white negatives turned into strongly coloured solarised prints
- [Darkroom photography process, solarization](https://www.youtube.com/watch?v=5JOs4nQE5Us) — darkroom demonstration, channel Shoot Film Like a Boss
- [Solarization 2, enlarger prints onto silver gelatin](https://www.youtube.com/watch?v=7qef7kJf4q8) — the technique on fibre prints, Bob Carnie's channel

## Code design

Three passes after a Levels stretch (black 0.04, white 0.96, gamma 1.0–1.2).

1. **Fold.** Compute luma `L`. Below the fold point `f`, output `L`. Above it, output `f * (1 - L) / (1 - f)`, so white maps to black (keep `f` just under 1 in the formula). Soften the knee with a `smoothstep` blend between the straight and folded curves. For metallic banding, swap in a triangle wave with 1–4 folds.
2. **Contour.** Sobel on a slightly blurred luma, gated to pixels close to `f`, then thickened by one dilate step. Without the Sobel gate you get equal-brightness contour lines across smooth gradients too.
3. **Colour and composite.** Gradient map by the folded value, mixed by `tint`. Lines go on top in Add.

Fold luma and rescale the RGB to keep hue. Fold each channel separately for colour shifts and fringes. A noise field on `f` imitates uneven light in a print tray (aspect-correct its UVs). Run at 60–85 % wet: a photographic trace reads more like a print. Bloom the lines only, then add 3–6 % grain.

=== "Resolume Wire"
    Texture In, Levels, a GLSL shader node for the fold, a second for the contour (half size via a resize node), a third to composite with a 256x1 gradient, Texture Out. A beat clock drives an envelope (attack 0, decay 0.6 beat), scaled by `flash` and subtracted from `fold`. A bar counter modulo 4 selects `folds`. Publish `fold`, `flash`, `folds`, `contour`, `tint`, `tray` and dry/wet to Arena. Node names vary between versions, so check the node browser.

    **Arena without Wire.** Put the source over a solid `#050506` layer, raise contrast, then run a custom multi-pass ISF effect "Sabattier Fold" ([ISF documentation](https://docs.isf.video/)) and a high-threshold Bloom. Test that your Arena version loads the ISF. For a rough single fold with built-in effects, duplicate the source, isolate the highlights with a threshold or luma key, invert them and blend the copy back over the original. Add an edge-detection copy in Add for lines. Effect names such as Invert RGB, Threshold, Edge Detection and Levels are not confirmed for every version, so check your effects browser. The same goes for a background removal effect if you want to solarise only performer or room. `fold` and `tint` can also be driven over OSC or the [Resolume REST API](https://resolume.com/docs/restapi/).

=== "Unreal Engine 5.7"
    A post-process material (After Tonemapping) on an unbound Post Process Volume, so the fold acts on display-referred values. Read `SceneTexture:PostProcessInput0`, take luma, build the fold with `If`, `SmoothStep`, `Abs` and `Frac`. For the contour, sample eight neighbours using `SceneTexelSize` offsets and gate the Sobel result by fold proximity. Use a 256x1 ramp texture (sRGB off) for colour.

    For a depth-selective flash, mask with `SceneDepth` (for example 300–600 cm) or Custom Stencil on the performer. Keep parameters in a Material Parameter Collection `MPC_Sabattier` and expose them in a Remote Control Preset. Bind `Fold` and `Tint` to KeyStep 37 CCs and `Flash` to the BeatStep Pro kick note, with interpolation off for `Flash`. Bring footage in through a Media Texture or a Spout receiver, and send the result back by Spout or NDI.

=== "GODOT"
    A `Control` scene with the source in a `TextureRect` or video player, and a full-screen `ColorRect` above it with a [CanvasItem shader](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/canvas_item_shader.html) reading `hint_screen_texture`. Use a half-size `SubViewport` for the contour, and a second one in *Update Mode Once*, re-triggered on each kick, as a hold frame. `AudioEffectSpectrumAnalyzer` feeds the audio uniforms, `InputEventMIDI` the faders.

For the fold and softness controls, TouchDesigner's [Solarize palette component](https://docs.derivative.ca/Palette:solarize) is a good model: light and dark thresholds, a softness for each, and dry/wet.

## On stage

**Chain position.** Late, usually last, after the pre-grade. Only Bloom on the lines, grain, vignette and a final Levels clamp follow.

**Audio.**

| Band | Drives | Attack / release |
|------|--------|------------------|
| Kick, 40–120 Hz | flash pulls the fold down | 0 ms / 0.6 beat |
| Bass, 60–250 Hz | fold drifts ±0.05 | 400 / 900 ms |
| Snare, 1–4 kHz | lines +40 % opacity, wider | 5 / 150 ms |
| Hats, 6–12 kHz | grain +3 %, ramp nudge | 2 / 80 ms |

A MIDI kick note from the BeatStep Pro is a cleaner trigger than audio onset on bass-heavy tracks.

**Controls.**

| Parameter | Range (default) | MIDI |
|-----------|-----------------|------|
| `fold` | 0.2–1.0 (0.6); 1.0 is positive, 0.2 near negative | KeyStep 37 mod strip |
| `flash` | 0–0.4 (0.2) | BeatStep Pro kick gate, knob for depth |
| `folds` | 1–4 (1) | BeatStep Pro step every 4 or 8 bars, or pads |
| `contour` | 0–1 (0.5) | knob |
| `tint` | 0–1 (0), silver to Day-Glo | knob |
| `tray` | 0–0.3 (0.05) | knob |

Smooth faders over 80–150 ms. Keep hard cuts for bar lines.

**Set shape.** Build-up: sweep the fold from 0.95 to 0.35 over 4–8 bars. Break: `tint` 0, fold 0.9, lines only breathing, a slow tray crawl. Drop: on the downbeat, fold 0.35, two folds, full Day-Glo and flash depth 0.35 for 8 bars, then back to 0.2.

**Layering.** Route the contour lines alone into feedback (zoom 1.01, amount 0.85, Add). Never feed back the folded image; it turns to grey mush. The reversed areas also work as a luma mask for a second clip.

**Photosensitivity.** Full-frame positive/negative flips are a seizure risk. Stay well under 3 per second, keep flash depth at 0.4 or less and wet below 100 % during kick flashes, and never put the fold on a 1/16 LFO.

**Performance tips.**

- Run the contour pass at half resolution at 4K and above. It is the costly one.
- Blur or lightly denoise the luma before Sobel, or camera noise and LED moiré become speckle.
- On coarse LED walls (P4 and up), widen the lines so they do not vanish or alias.
- For LED, cap silver white near 90 % and scale Day-Glo to about 85 % value.
- With 3–4 folds, use a 16-bit float target or dither against banding.
- Do not leave a static fold on for minutes.

## Variations

1. **Chemical clock.** Each kick latches the current frame as the "first exposure". The reversed ghost develops over one beat and clears.
2. **Depth-selective flash.** Solarise only the performer or only the background. One stays a photograph, the other turns to metal.
3. **Contour-only duotone.** Hot `#FF3B1F` lines over a near-black, low-contrast image.
4. **Uneven tray.** The fold varies across the frame with slow noise.
5. **Band-split.** Separate fold points for R, G and B, driven by low, mid and high bands. Use sparingly.

## Did you know?

- The double "t" in "Sabattier effect" comes from a misspelling of Sabatier's name ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)).
- Strictly, this is "pseudo-solarisation". True solarisation is reversal from extreme overexposure; John William Draper named it, and Herschel observed it in 1840 ([Wikipedia: Solarization](https://en.wikipedia.org/wiki/Solarization_(photography))).
- The contour effect had a technical career: from 1970 Agfa sold Agfacontour film for mapping lines of equal density ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)).
- Avedon photographed the Beatles in London on 11 August 1967, in colour. The portraits first appeared in *Look* in January 1968 ([Phillips](https://www.phillips.com/article/107858977/richard-avedons-iconic-beatles-portfolio)).

## Sources

- [Wikipedia: Sabattier effect](https://en.wikipedia.org/wiki/Sabattier_effect)
- [Wikipedia: Solarization (photography)](https://en.wikipedia.org/wiki/Solarization_(photography))
- [Wikipedia: Mackie line](https://en.wikipedia.org/wiki/Mackie_line)
- [Wikipedia: Lee Miller](https://en.wikipedia.org/wiki/Lee_Miller)
- [Tate: Solarisation](https://tate.org.uk/art/art-terms/s/solarisation)
- [The Met: Man Ray and Lee Miller](https://www.metmuseum.org/ja/perspectives/man-ray-lee-miller)
- [The Met: Jean-Louis Barrault](https://www.metmuseum.org/art/collection/search/265344)
- [Lee Miller Archives: FAQ](https://leemiller.co.uk/?p=440)
- [Lee Miller Archives: works page](https://leemiller.co.uk/?p=68)
- [UCL Slade: Sabattier effect](https://www.ucl.ac.uk/slade/know/894)
- [Luminous-Lint: solarisation](https://luminous-lint.com/phoenix/virtual_exhibits/single/_THEME_Abstraction_solarization_01/introduction/)
- [MoMA: Sleeping Woman](https://www.moma.org/collection/works/46870)
- [MoMA: John Lennon](https://www.moma.org/collection/works/5324)
- [MoMA: Paul McCartney](https://www.moma.org/collection/works/8741)
- [MoMA: George Harrison](https://www.moma.org/collection/works/8742)
- [Cleveland Museum of Art: Hats (Solarized)](https://www.clevelandart.org/print/art/2020.293)
- [Phillips: Avedon's Beatles portfolio](https://www.phillips.com/article/107858977/richard-avedons-iconic-beatles-portfolio)
- [V&A: solarised portrait of Meret Oppenheim](https://collections.vam.ac.uk/item/O143951/solarised-portrait-of-meret-oppenheim-photograph-man-ray/)
- [35mmc: Sabatier effect on colour paper](https://www.35mmc.com/?p=49417)
- [Video: Darkroom photography process, solarization](https://www.youtube.com/watch?v=5JOs4nQE5Us)
- [Video: Solarization 2](https://www.youtube.com/watch?v=7qef7kJf4q8)
- [TouchDesigner: Palette solarize](https://docs.derivative.ca/Palette:solarize)
- [ISF documentation](https://docs.isf.video/)
- [Godot: CanvasItem shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/canvas_item_shader.html)
- [Resolume REST API](https://resolume.com/docs/restapi/)
