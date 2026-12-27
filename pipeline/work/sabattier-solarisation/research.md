# Sabattier Solarisation — research

## Origin

- A darkroom effect: a partly developed, not yet fixed image gets a second, even exposure to light and is then developed further, so tones partly reverse ([Wikipedia: Sabattier effect](https://en.wikipedia.org/wiki/Sabattier_effect)).
- H. de la Blanchère described it in 1859 and others in 1860; Armand Sabatier described it correctly in 1862 without being able to explain it. The double "t" in the effect's name comes from a misspelling of his name ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)).
- In Paris, around 1929, Lee Miller and Man Ray rediscovered it by accident and turned it into an artistic technique. Miller's account, one of several versions, is that a mouse ran over her foot and she switched on the light mid-development ([Wikipedia: Lee Miller](https://en.wikipedia.org/wiki/Lee_Miller); [Lee Miller Archives FAQ](https://leemiller.co.uk/?p=440); [The Met](https://www.metmuseum.org/ja/perspectives/man-ray-lee-miller)).
- Surrealist context: Man Ray used it often on female nudes, where the halo-like outlines and partly reversed tones stress the contours of the body ([Tate](https://tate.org.uk/art/art-terms/s/solarisation)).
- 1967: Brian Epstein commissioned Richard Avedon to portray the Beatles; Avedon combined solarised prints with Day-Glo colours and symbols for psychedelic posters ([MoMA](https://www.moma.org/collection/works/5324)).

## Key works and artists

- **Man Ray, *Sleeping Woman*, 1929**: solarised gelatin silver print ([MoMA](https://www.moma.org/collection/works/46870)).
- **Man Ray, *Jean-Louis Barrault*, 1930–1933**: solarised portrait with partly reversed tones ([The Met](https://www.metmuseum.org/art/collection/search/265344)).
- **Lee Miller, *Corsetry, Solarised photograph*, Vogue studio London, 1942**: she carried the technique into fashion work ([Lee Miller Archives](https://leemiller.co.uk/?p=68)).
- **Ilse Bing, *Hats (Solarized), Paris***: the technique applied to a fashion still life ([Cleveland Museum of Art](https://www.clevelandart.org/print/art/2020.293)).
- **Richard Avedon, Beatles portraits, 1967**: four solarised colour posters, for example [John Lennon](https://www.moma.org/collection/works/5324), [Paul McCartney](https://www.moma.org/collection/works/8741) and [George Harrison](https://www.moma.org/collection/works/8742).

## How it works

- **Chemistry:** the first exposure and development build up silver where light hit. The second, even exposure mostly affects what is still undeveloped, so the next development darkens areas that should have stayed light. The result is part negative, part positive. There is no generally accepted full explanation of the mechanism ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)).
- **The outlines:** at strong tone boundaries a thin contour line forms ([UCL Slade](https://www.ucl.ac.uk/slade/know/894)). A related development border effect, the Mackie line, comes from fresh developer diffusing across the boundary between low and high density ([Wikipedia: Mackie line](https://en.wikipedia.org/wiki/Mackie_line)).
- **Variables:** the result depends on the stage of development, the light level and the exposure time ([Luminous-Lint](https://luminous-lint.com/phoenix/virtual_exhibits/single/_THEME_Abstraction_solarization_01/introduction/)).
- **Digital version:** replace the straight tone curve with a folded one. Below the fold point, brightness passes through; above it, brightness runs back down (a V or inverted-V curve). Moving the fold decides which tones are positive and which negative. Add edge detection around the fold value to draw the contour line.

## Visual language

- Skin turns into something like brushed metal: smooth grey or colour ramps that reverse in the middle of a surface.
- Contours appear as drawn lines around faces, hands and objects.
- Halo-like outlines and partial reversal emphasise body shapes ([Tate](https://tate.org.uk/art/art-terms/s/solarisation)).
- It works best with bold subjects: clear blocks of tone or strong graphic lines ([UCL Slade](https://www.ucl.ac.uk/slade/know/894)). Flat, low-contrast footage gives mud.
- Colour route: the Avedon posters pair the reversed tones with Day-Glo colour ([MoMA](https://www.moma.org/collection/works/5324)).

## Live potential

- **Fold point** (main fader): sweep from plain positive through solarised to near negative.
- **Kick:** short jump of the fold point with a fast decay, like the lab's light flash.
- **Snare / hi-hats:** contour line brightness and width; hats add fine grain.
- **Bass:** slow drift of the fold, so the metallic bands crawl across faces.
- **BPM:** change the curve shape (one fold, two folds, more) every 4 or 8 bars.
- **Faders:** fold, curve softness, edge gain, colour map amount, dry/wet.
- **Layering:** apply to camera feeds, dancers and portraits; feed the contour lines alone into feedback or additive layers; use the reversed areas as a luma mask for a second clip.
- **Tools:** TouchDesigner ships a [Solarize palette component](https://docs.derivative.ca/Palette:solarize) with light and dark thresholds, softness for each and a dry/wet mix.
- **What makes it boring:** a static fold left on for minutes, noisy or flat input (edges break into speckle), applying it to already abstract graphics where there is no face or form to "misread", and full-frame strobing inversion, which is also hard on the audience.

## Variations

1. **Chemical clock:** each kick "flashes the darkroom": the current frame is latched as the first exposure, and the reversal develops over one beat before clearing.
2. **Depth-selective flash:** solarise only the performer or only the background, using a mask or Unreal depth, so one stays photographic and the other turns to metal.
3. **Contour-only duotone:** keep the Mackie-style lines in one hot colour over a near-black, low-contrast image.
4. **Uneven tray:** the fold point varies across the frame with a slow noise field, mimicking uneven light in a print tray.
5. **Band-split solarisation:** separate fold points for R, G and B driven by low, mid and high bands.

## Facts

- The name honours Armand Sabatier but is spelled with two t's by mistake ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)).
- Strictly, it is "pseudo-solarisation". True solarisation is reversal from extreme overexposure, which John William Draper named and Herschel observed in 1840 ([Wikipedia: Solarization](https://en.wikipedia.org/wiki/Solarization_(photography))).
- The contour effect had a technical career: Agfa sold Agfacontour film from 1970 for equidensitometry, mapping lines of equal density ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)).
- Edmund Teske developed "duotone solarisation", with black-and-white and brown-and-white effects in one image ([Luminous-Lint](https://luminous-lint.com/phoenix/virtual_exhibits/single/_THEME_Abstraction_solarization_01/introduction/)).
- Avedon photographed the Beatles for this series in London on 11 August 1967, in colour; the portraits first appeared in *Look* in January 1968 ([Phillips](https://www.phillips.com/article/107858977/richard-avedons-iconic-beatles-portfolio)).
- Darkroom results are hard to repeat consistently ([Wikipedia](https://en.wikipedia.org/wiki/Sabattier_effect)); a digital fold curve is fully repeatable.

## Visual references

- [MoMA: Avedon, Paul McCartney, 1967](https://www.moma.org/collection/works/8741) — solarised colour poster portrait from the Beatles set.
- [V&A: Man Ray, solarised portrait of Meret Oppenheim, 1933](https://collections.vam.ac.uk/item/O143951/solarised-portrait-of-meret-oppenheim-photograph-man-ray/) — black-and-white solarised profile.
- [Cleveland Museum of Art: Ilse Bing, Hats (Solarized), Paris](https://www.clevelandart.org/print/art/2020.293) — partly reversed still life.
- [35mmc: Séverine Chauveau, Sabatier effect on colour paper](https://www.35mmc.com/?p=49417) — black-and-white negatives turned into strongly coloured solarised prints.
- [Video: Darkroom photography process, solarization](https://www.youtube.com/watch?v=5JOs4nQE5Us) — darkroom demonstration, channel Shoot Film Like a Boss.
- [Video: Solarization 2, enlarger prints onto silver gelatin](https://www.youtube.com/watch?v=7qef7kJf4q8) — printer Bob Carnie's channel, the technique on fibre prints.

## Lead image

NONE. No solarised image with a confirmed free licence and confirmed look was found: the works by Man Ray, Avedon, Bing and others are under copyright, the Flickr darkroom examples checked are CC BY-NC-ND or all rights reserved, Wikimedia Commons file pages could not be opened to check licences, and no truly similar Unsplash or Pexels photo could be confirmed.

## Quotation images

1. - work: *Sleeping Woman*
   - artist: Man Ray
   - year: 1929
   - rights holder: Man Ray Trust / Artists Rights Society (ARS), New York / ADAGP, Paris
   - image_url: https://www.moma.org/media/W1siZiIsIjIxMDQ1MCJdLFsicCIsImNvbnZlcnQiLCItcXVhbGl0eSA5MCAtcmVzaXplIDIwMDB4MjAwMFx1MDAzZSJdXQ.jpg?sha=5975d608a13a0d4c
   - page_url: https://www.moma.org/collection/works/46870
2. - work: *John Lennon* (poster)
   - artist: Richard Avedon
   - year: 1967
   - rights holder: The Richard Avedon Foundation
   - image_url: https://www.moma.org/media/W1siZiIsIjUyNzA1NiJdLFsicCIsImNvbnZlcnQiLCItcXVhbGl0eSA5MCAtcmVzaXplIDUxMng1MTJcdTAwM2UiXV0.jpg?sha=d04a7fa0aa79d9ff
   - page_url: https://www.moma.org/collection/works/5324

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
- [TouchDesigner: Palette solarize](https://docs.derivative.ca/Palette:solarize)
