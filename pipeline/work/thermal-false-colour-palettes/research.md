# Thermal False-Colour Palettes — research

## Origin
The look comes from thermal imaging. A thermal camera stores one temperature reading per pixel, and a palette (a lookup table) decides which colour each reading gets. Switching palettes changes the look but not the data ([FLIR: picking a thermal colour palette](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)). Standard palettes are Ironbow, Rainbow, Rainbow HC, Arctic, Lava, White Hot, Black Hot and Isotherms (same source).

Film and music video borrowed the look early. For *Predator* (1987), the heat-vision POV was made with a real thermal camera, a roughly 250-line image whose sensor lag gave it a smeared, abstract look. It was combined with a film-camera background through a 45-degree beam-splitter rig and filmed off a monitor, because the output could not be recorded to videotape ([Befores & Afters, Joel Hynek interview](https://beforesandafters.com/2022/08/04/predator-vfx-supe-joel-hynek-recalls-the-days-of-optical-compositing-thermal-cameras-and-that-red-suit/)).

## Key works and artists
- **"Hidden Wavelength: Contemporary Scenes in Infrared"**, Márton Mogyorósi, shown at Dutch Design Week, October 2024. Thermal images of Brazilian festivals, friends and nightlife, printed on canvas and also made as heat on a steel board. Copper plates and fans behind the board make the temperature pattern. The board looks like black slate until a FLIR T1020 camera reveals the picture, and viewers can touch it ([FLIR article](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/)).
- **"CREEPIN'"**, The Weeknd with 21 Savage, Diddy and Metro Boomin, directed by Christian Breslauer (FLIR article dated 1 May 2023). Shot on a FLIR A8303 plus a thermal drone. Rain shows as contrast streaks on a face and a car glows from its heat. The footage was exported in several palettes with FLIR Research Studio ([FLIR](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/)).
- **"Your Love (Déjà Vu)"**, Glass Animals, director Jamie Whitby (2020). Each shot was filmed twice, once with a normal camera and once with a thermal camera, using motion control. FLIR lent the camera ([Promonews](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011)).
- **Predator (1987)**, VFX supervisor Joel Hynek, the classic heat-vision POV (see Origin).
- **David Lee (Digitec)**, a tech journalist's casual thermal "art" experiment with a Seek Reveal Pro (320x240). Useful as a look study: low contrast gives noisy, flat images, and very hot objects show little colour variation ([Digitec](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853)).

## How it works
Infrared cameras measure radiated heat, not light. A thermal image is a single-channel scalar field, and the palette maps it to colour. In VJ terms this is a luminance-to-gradient map: take brightness (or a blurred, tweaked version of it), apply a 1D colour ramp, and treat it as "temperature". Palette types behave differently:
- **Ironbow**: hot is light and warm, cold is dark and cool. General purpose.
- **Rainbow / Rainbow HC**: a wide hue range that separates close temperatures, and can look busy.
- **Arctic**: gold for warm, blue for cold, darker shading for small changes.
- **Lava**: similar to Ironbow, good for body heat in low-contrast scenes.
- **White Hot / Black Hot**: grayscale, warm is white or warm is black.
- **Isotherms**: bright colour bands overlay a gray image to flag chosen temperature ranges.

All from [FLIR](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/). Real thermal also has low resolution, lag and smear, which can be imitated with blur and trails.

## Visual language
Soft, low-resolution glowing blobs. Bodies are bright against a cold dark surround, edges bleed, and detail is lost in hot regions. Palettes give very different moods: ironbow is menacing and surveillance-like, rainbow is psychedelic and scientific, white hot is cold and clinical. Hot objects can look flat (a fully hot espresso pot showed little variation, per [Digitec](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853)). The surveillance feel is what "CREEPIN'" aimed for ([FLIR](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/)).

## Live potential
These are design suggestions, not sourced claims.
- **Kick**: add a brightness offset (the "temperature") so the whole image flares toward white-hot, then decays.
- **Bass**: shift the contrast window or gamma, so more of the image enters the hot end.
- **Hi-hats**: flicker or step the palette index, or pulse isotherm bands.
- **BPM**: cycle palettes on the bar, or sweep the palette phase slowly.
- **Faders**: palette select, contrast window low/high, offset, blur/lag amount, isotherm band position.
- **Layering**: works as the last effect on a group or the whole comp. Feed it video, noise or camera input; it is most convincing on footage with clear figure/ground separation (people, smoke, light shapes).
- **Boring on a big screen**: one static palette over flat, evenly lit footage, with no figure/ground contrast. Clipped highlights, and a rainbow ramp at full saturation for a whole set.

## Variations
1. **Cold-to-white-hot drop**: a macro fader slides the offset and palette crossfade from arctic blue to white hot on the drop.
2. **Heat lag**: add a slow feedback/decay so moving bodies leave warm trails that cool, like real thermal smear.
3. **Isotherm strobe**: on hi-hats, bands of a chosen luminance range flash a hard colour over a gray image.
4. **Touch-heat canvas**: reference to Mogyorósi's heated board, where the picture is only visible through the thermal view; show a black surface and reveal the image with a moving "thermal lens" mask.
5. **Custom palettes**: invent ramps in the club's own colours, kept in the ironbow structure (dark, hue, light) so the figure still reads.

## Facts
- A palette only recolours stored temperature data; the underlying data does not change ([FLIR](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)).
- The Predator heat-vision shots could not be recorded to videotape, so the crew filmed a monitor in a blacked-out van ([Befores & Afters](https://beforesandafters.com/2022/08/04/predator-vfx-supe-joel-hynek-recalls-the-days-of-optical-compositing-thermal-cameras-and-that-red-suit/)).
- During Predator tests, around 94°F (about 34°C) a person blended into the background on the thermal display; ice water finally worked to cool the jungle (same source).
- Mogyorósi's heat board looks like black slate to the eye and only shows its image to a thermal camera ([FLIR](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/)).
- Glass Animals shot every scene twice, with a normal and a thermal camera ([Promonews](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011)).
- A thermal-only 320x240 camera costing about CHF 1,000 had no video mode, per [Digitec](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853), which is why a software palette on any footage is the practical route for live work.

## Visual references
- [FLIR: picking a thermal colour palette](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/) — describes each palette; compare the looks of ironbow, rainbow, arctic, lava, white hot.
- [FLIR: "CREEPIN'" in thermal](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/) — music video made in thermal, surveillance mood, several palettes.
- [FLIR: Painting with heat, Márton Mogyorósi](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/) — thermal canvas and heated steel board, nightlife scenes.
- [Digitec: useless thermal images as art](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853) — raw consumer thermal stills with a palette filter.
- [Promonews: Glass Animals "Your Love (Déjà Vu)"](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011) — page for a video that doubles normal and thermal footage.
- [NASA/JPL Spitzer: hands in a bag, visible vs infrared](https://www.spitzer.caltech.edu/image/sig08-004-hands-in-a-bag-color-visible-vs-infrared-light) — side-by-side showing thermal image where a plastic bag vanishes.

## Lead image
NONE. No free-licence thermal image (Commons, CC0, CC BY, CC BY-SA) or free Unsplash/Pexels photo could be confirmed on its page; the one Unsplash candidate found is an Unsplash+ image and does not clearly show the thermal look. The book-editor should search Commons for a thermogram at edit time.

## Quotation images
none

## Sources
- [FLIR: picking a thermal colour palette](https://www.flir.com/discover/industrial/picking-a-thermal-color-palette/)
- [FLIR: Painting with heat](https://www.flir.com/discover/professional-tools/painting-with-heat-artist-uses-flir-cameras-to-make-and-display-his-heated-thermal-canvas/)
- [FLIR: Creepin' in thermal](https://www.flir.com/discover/professional-tools/creepn-with-flir-the-weeknd-diddy-21-savage-and-metro-boomin-in-thermal-for-their-latest-music-video/)
- [Digitec: useless thermal images as art](https://www.digitec.ch/en/page/i-have-made-useless-thermal-images-and-call-it-art-16853)
- [Befores & Afters: Predator VFX, Joel Hynek](https://beforesandafters.com/2022/08/04/predator-vfx-supe-joel-hynek-recalls-the-days-of-optical-compositing-thermal-cameras-and-that-red-suit/)
- [Promonews: Glass Animals video](https://promonews.tv/videos/2020/03/27/glass-animals-your-love-d%C3%A9j%C3%A0-vu-jamie-whitby/64011)
- [NASA/JPL Spitzer image sig08-004](https://www.spitzer.caltech.edu/image/sig08-004-hands-in-a-bag-color-visible-vs-infrared-light)
