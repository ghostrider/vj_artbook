# Wilfred Lumia Light Compositions — research

## Origin
- Thomas Wilfred (born 1889 in Næstved, Denmark, died 1968 in Nyack, New York) studied in Paris and performed as a lute player before turning to light ([Wikipedia: Thomas Wilfred](https://en.wikipedia.org/wiki/Thomas_Wilfred)).
- He called the art of light "lumia" and wanted it to be a silent art. He built the first Clavilux ("light played by key") in 1919 and gave the first public recital in New York in 1922, with Leopold Stokowski in the audience ([Wikipedia: Thomas Wilfred](https://en.wikipedia.org/wiki/Thomas_Wilfred)). He disliked the term "color organ" ([same](https://en.wikipedia.org/wiki/Thomas_Wilfred)).
- Before him: Louis-Bertrand Castel proposed an ocular harpsichord in 1725, and Alexander Wallace Rimington patented a colour organ in the 1890s ([Wikipedia: Color organ](https://en.wikipedia.org/wiki/Color_organ)).
- From home instruments (from 1928) to self-running compositions, the work moved from live performance to long automatic cycles ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf), [Smithsonian Magazine](https://www.smithsonianmag.com/smithsonian-institution/artist-painted-light-admiring-astronomer-helped-make-him-star-180967384/)).

## Key works and artists
- **Lumia Suite, Op. 158** (1963–64), commissioned by MoMA. Three movements in 12-minute cycles: horizontal, vertical, elliptical ([Yale News](https://news.yale.edu/2017/03/10/installation-once-enchanted-moma-guests-resurrected-yale-s-lumia-exhibit)). MoMA's 1964 label: large soft forms drift left to right with colour along their edges; then a deep ultramarine field with two rising forms, one white and asymmetrical, one symmetrical and coloured from the centre; then expanding, interlacing ellipses around a shifting core ([MoMA press release](https://www.moma.org/momaorg/shared/pdfs/docs/press_archives/3282/releases/MOMA_1964_0069_1964-07-13.pdf)).
- **Unit #50, Elliptical Prelude and Chalice** (1928): looks like a table until switched on; light passes two rotating hand-painted discs and dimpled reflective cones onto the ceiling ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)).
- **Unit #86** (1930), a Clavilux Junior home cabinet ([SAAM video page](https://americanart.si.edu/videos/thomas-wilfreds-lumia-unit-86-154416)). Its sister **Unit #167** is at the Cleveland Museum of Art; knobs change the projection ([Cleveland Museum of Art](https://www.clevelandart.org/art/2000.129)).
- **Untitled, Op. 161** (1965): three sets of aluminium reflectors concentrate light at the centre, two turning at slightly different speeds, plus a painted colour record ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)). Excerpts appear in Terrence Malick's *The Tree of Life* (2011) ([Wikipedia](https://en.wikipedia.org/wiki/Thomas_Wilfred)).
- **Legacy:** James Turrell cited Wilfred's influence and wrote the foreword to the 2017 exhibition catalogue ([SAAM](https://americanart.si.edu/exhibitions/archive/2017/lumia)).

## How it works
- **Performance Clavilux:** incandescent light went through revolving colour-coated glass wheels, bounced off rotating reflectors and landed on a large screen. Sliding controls varied it ([Smithsonian Magazine](https://www.smithsonianmag.com/smithsonian-institution/artist-painted-light-admiring-astronomer-helped-make-him-star-180967384/)).
- **Three groups of keys:** *form* (lenses shape a white beam), *motion* (the forms move rhythmically), *colour* (colours are introduced). Pieces were written in a notation book and could be repeated ([Collopy, Leonardo 2000](https://rhythmiclight.com/1998/articles/ColorFormMotion.pdf)).
- **Home Clavilux Junior:** a bulb, swappable hand-painted round Pyrex discs and a reflective cone, each on its own orbital cycle, behind a glass screen. Knobs set tempo and intensity ([Smithsonian Magazine](https://www.smithsonianmag.com/smithsonian-institution/artist-painted-light-admiring-astronomer-helped-make-him-star-180967384/)). The screen is concave and produces a flame-like parabola ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)).
- **Lumia Suite hardware:** a horizontal projector with a record of coloured glass pieces, a vertical projector with a colour rotor, a two-tier tower of 18 aluminium reflector sheets and an elliptical converter ([Yale News](https://news.yale.edu/2017/03/10/installation-once-enchanted-moma-guests-resurrected-yale-s-lumia-exhibit)).
- **Long repeat:** parts turning on separate cycles only return to the same combined state after a very long time. Lumia Suite takes about 9 years, 127 days and 18 hours ([Yale News](https://news.yale.edu/2017/03/10/installation-once-enchanted-moma-guests-resurrected-yale-s-lumia-exhibit)).
- **Rebuild principle (our reading):** source → painted colour mask → moving curved mirror → screen. In a shader, treat the mirror as a slowly rotating warp of UV space and let brightness rise where the warp compresses (folds).

## Visual language
- Soft, translucent forms on darkness, colour running along their edges ([MoMA](https://www.moma.org/momaorg/shared/pdfs/docs/press_archives/3282/releases/MOMA_1964_0069_1964-07-13.pdf)). Wilfred described his art as "radiant form in dark infinite space" and compared watching one work to watching clouds ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)).
- Form and motion mattered more to him than colour ([Wikipedia: Lumia art](https://en.wikipedia.org/wiki/Lumia_art)). This is the key design rule: not a hue-cycling gradient, but bodies with volume that turn.
- Composition has movements: sideways drift, vertical rise, elliptical whirl ([MoMA](https://www.moma.org/momaorg/shared/pdfs/docs/press_archives/3282/releases/MOMA_1964_0069_1964-07-13.pdf)).
- Difference from [aurora-curtain-simulation](../../../docs/ideas/aurora-curtain-simulation.md): aurora is a landscape with a hem, rays, height-coded emission colours and kick flashes. Lumia is non-representational studio optics: forms folding in depth around a centre, any palette from painted discs, no horizon, no sky, no rays, no flashes.

## Live potential
- **Faders (BeatStep Pro):** reflector speed 1 and 2 (slightly detuned), disc rotation, fold depth, form scale, screen curvature, edge colour spread, master light.
- **Keys (KeyStep 37):** pick the colour record (palette disc) per key, with a slow crossfade. Three octave zones for form, motion, colour, after Wilfred's three key groups.
- **Audio:** pads or sustained level swell the lamp and fold depth with attack and release of several seconds. Bass gently widens forms. Kick and hats stay unmapped by default; at most a 1–2 % breathing on the kick.
- **BPM:** reflector periods as long bar ratios (for example 32 against 33 bars) so the image drifts and does not loop audibly. Movement changes (horizontal, vertical, elliptical) on phrase boundaries.
- **Layering:** black background makes it an Add or Screen layer under silhouettes, type or line work, or a light source for a displacement or luma-mask on footage.
- **What would make it boring:** plain fbm smoke with a gradient ramp; uniform brightness across the frame; a single rotation speed that reads as a screensaver; a visible short loop. Keep large black areas and at least two forms at different depths.

## Variations
- **Junior cabinet:** frame the projection in a flame-shaped parabolic window with knob-like on-screen control, after the home units.
- **Record changer:** VJ-drawn or camera-fed images become the "painted disc", so live footage or a logo is smeared into light.
- **Nine-year set:** irrational speed ratios plus a small on-screen counter showing the time until repeat.
- **Stereo lumia:** the same reflector state rendered on two screens or projectors with a phase offset.
- **Real hardware hybrid:** a rotating mylar or aluminium sculpture and a theatre gel disc in front of a camera, fed into Resolume, with the digital version as a second layer.

## Facts
- Lumia Suite repeats only after about 9 years, 127 days and 18 hours ([Yale News](https://news.yale.edu/2017/03/10/installation-once-enchanted-moma-guests-resurrected-yale-s-lumia-exhibit)). *Nocturne, Op. 148* has a listed duration of 5 years, 359 days and more, while *Tranquil Study, Op. 92* lasts 5 minutes 15 seconds ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)).
- Wilfred's work hung in MoMA's 1952 *15 Americans* with Pollock, Rothko and Still ([SAAM](https://americanart.si.edu/exhibitions/archive/2017/lumia)).
- Keyboard notation was written white on black so it could be read in a dark theatre ([SAAM wall text](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)).
- A radio astronomer, Eugene Epstein, saw a lumia work at MoMA in 1960 and became its major collector; Carl Sagan asked him how it was done ([Smithsonian Magazine](https://www.smithsonianmag.com/smithsonian-institution/artist-painted-light-admiring-astronomer-helped-make-him-star-180967384/)).
- Two full-size machines, Model E (1924) and Model G (1936), were rescued in 2003 ([Wikipedia: Clavilux](https://en.wikipedia.org/wiki/Clavilux)).
- The 1,000 W bulb in Lumia Suite is no longer made, so replicas were built by hand for the restoration ([Yale News](https://news.yale.edu/2017/03/10/installation-once-enchanted-moma-guests-resurrected-yale-s-lumia-exhibit), [Getty](https://www.getty.edu/publications/keepitmoving/case-studies/4-snow/)).

## Visual references
- [Thomas Wilfred, "Lumia Suite, Op. 158"](https://www.youtube.com/watch?v=LZkmYS5eG5s) — the MoMA composition in motion (YouTube, Yale University Art Gallery).
- [Thomas Wilfred, "Unit #86"](https://youtu.be/qmsPCngjkZs) — Clavilux Junior home unit (YouTube, Yale University Art Gallery).
- [What Is a Lumia Instrument?](https://www.youtube.com/watch?v=BvOH5GKx9Rk) — explainer on the instrument (YouTube, Getty Museum).
- [SAAM exhibition page](https://americanart.si.edu/exhibitions/archive/2017/lumia) — online gallery of 12 images: compositions, Model E photo, drawings.
- [Cleveland Museum of Art, Unit #167](https://www.clevelandart.org/art/2000.129) — the home cabinet and its projected image.
- [Getty, Conserving Lumia Suite](https://www.getty.edu/publications/keepitmoving/case-studies/4-snow/) — figures of the projectors, reflector tower and section drawing.

## Lead image
NONE. No free-licensed image of a lumia work or Clavilux was found, and no stock photo could be confirmed as a close match for the look.

## Quotation images
1. Work: *Untitled, Op. 161*; artist: Thomas Wilfred; year: 1965; rights holder: not named on the page (work in the Carol and Eugene Epstein Collection); image_url: https://d3ec1vt3scx7rr.cloudfront.net/files/styles/ui_large/public/images/2017-09/Untitled_Opus%20161_COMP%205.jpg?itok=OYMzaqGH ; page_url: https://americanart.si.edu/exhibitions/archive/2017/lumia
2. Work: *Unit #86*, from the Clavilux Junior series; artist: Thomas Wilfred; year: 1930; rights holder: not named on the page (Carol and Eugene Epstein Collection); image_url: https://d3ec1vt3scx7rr.cloudfront.net/files/styles/ui_large/public/images/2017-07/exhibitions_lumia_8_wilfred_unit-86_clavilux-junior.jpg?itok=jkhoo7Y2 ; page_url: https://americanart.si.edu/exhibitions/archive/2017/lumia

Usage basis: [Smithsonian Terms of Use](https://www.si.edu/termsofuse) allow non-commercial educational use consistent with fair use, with source cited and linked.

## Sources
- [Wikipedia: Thomas Wilfred](https://en.wikipedia.org/wiki/Thomas_Wilfred)
- [Wikipedia: Clavilux](https://en.wikipedia.org/wiki/Clavilux)
- [Wikipedia: Lumia art](https://en.wikipedia.org/wiki/Lumia_art)
- [Wikipedia: Color organ](https://en.wikipedia.org/wiki/Color_organ)
- [SAAM: Lumia exhibition](https://americanart.si.edu/exhibitions/archive/2017/lumia)
- [SAAM: Unit #86 video page](https://americanart.si.edu/videos/thomas-wilfreds-lumia-unit-86-154416)
- [SAAM wall text (PDF)](https://s3.amazonaws.com/assets.saam.media/files/documents/2017-10/lumia_wall_text_0.pdf)
- [Smithsonian Magazine](https://www.smithsonianmag.com/smithsonian-institution/artist-painted-light-admiring-astronomer-helped-make-him-star-180967384/)
- [Yale News](https://news.yale.edu/2017/03/10/installation-once-enchanted-moma-guests-resurrected-yale-s-lumia-exhibit)
- [Getty: Keep It Moving, chapter 4](https://www.getty.edu/publications/keepitmoving/case-studies/4-snow/)
- [MoMA press release, 1964](https://www.moma.org/momaorg/shared/pdfs/docs/press_archives/3282/releases/MOMA_1964_0069_1964-07-13.pdf)
- [Fred Collopy, Color, Form, and Motion (PDF)](https://rhythmiclight.com/1998/articles/ColorFormMotion.pdf)
- [Cleveland Museum of Art](https://www.clevelandart.org/art/2000.129)
- [Smithsonian Terms of Use](https://www.si.edu/termsofuse)
