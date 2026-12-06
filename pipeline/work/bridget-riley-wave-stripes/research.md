# Bridget Riley Wave Stripes — research

## Origin
Bridget Riley (born 1931) is a British painter who became a leading figure of Op art. From 1960 she made black-and-white paintings of repeated lines or dots that suggest depth, movement and vibration, for example *Movement in Squares* (1961) ([Art UK](https://artuk.org/discover/stories/bridget-riley-top-of-the-ops)). Her 1965 inclusion in MoMA's *The Responsive Eye* and a sold-out New York solo show the same year made her name; she won the International Prize for Painting at the 1968 Venice Biennale ([Art UK](https://artuk.org/discover/stories/bridget-riley-top-of-the-ops), [Tate Britain display](https://www.tate.org.uk/visit/tate-britain/display/modern-and-contemporary-british-art/bridget-riley)).

From the mid-1960s she paired colours, often complementary ones, with wave forms, as in *Cataract 3* (1967). Pure stripes followed in the late 1960s and early 1970s ([Art UK](https://artuk.org/discover/stories/bridget-riley-top-of-the-ops)). *Late Morning* (1967-8) is cited as an early colour work ([Tate etc.](https://www.tate.org.uk/tate-etc/issue-66-summer-2025/true-stripes-bridget-riley)). She says she took method, not technique, from Seurat ([Tate etc.](https://www.tate.org.uk/tate-etc/issue-66-summer-2025/true-stripes-bridget-riley)).

Overlap check: the book already has [Moire Interference Layers](../../../docs/ideas/moire-interference-layers.md) (two gratings overlaid) and Albers Color Interaction. Riley's wave stripes are one field of lines whose spacing and phase change step by step, with no layer stacking. Different mechanism, but the chapter should cross-link both.

## Key works and artists
- **Fall** (1963, Tate T00616): a hand-drawn curve was turned into a hardboard template; repeated lines sit about 5-6 mm apart, judged by eye. The curves are broad at the top and tighten toward the bottom ([Tate Papers](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate)).
- **Current** (1964, MoMA): undulating black and white lines that seem to vibrate and form depressions in the surface. It was on the cover of the 1965 *Responsive Eye* catalogue ([MoMA](https://www.moma.org/collection/works/79998), [Yale catalogue raisonne](https://bridget-riley.publications.britishart.yale.edu/catalogue/10/)).
- **Hesitate** (1964, Tate T04132): circles become ellipses and back to circles, built from 13 numbered grey tones; construction used templates, compass pinholes and a ruling pen ([Tate Papers](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate)).
- **Cataract 3** (1967, British Council Collection): curves carry colour sequences grouped in clusters that blend into each other; saturated greens, reds and turquoises edged with grey build to an intense red in the middle ([Yale catalogue raisonne](https://bridget-riley.publications.britishart.yale.edu/catalogue/32/)).
- **Concerto 1 and 2** (2024, 2025): vertical stripes, each made of three bands (two of one colour framing one of another); *Concerto 2* adds sudden jumps to a new set of three colours ([Tate etc.](https://www.tate.org.uk/tate-etc/issue-66-summer-2025/true-stripes-bridget-riley)).

## How it works
Each painting is a rule applied row by row: a base curve (or stripe unit), then small, regular changes of width, curvature or phase from one line to the next. The eye sees the changes as a field, not as lines.

- Close, high-contrast lines make the picture seem to flicker and shimmer. A study of "riloid" wavy-stripe patterns based on Riley's work found that waviness predicts how strong the illusion is, that microsaccades (tiny eye jitters) probably contribute, and that the wavy stimuli were rated more uncomfortable than straight lines ([Frontiers/PMC study](https://pmc.ncbi.nlm.nih.gov/articles/PMC4589386)). The same study found that fine stripes (about 9 cycles per degree) were the most comfortable.
- With colour, complementary pairs (vermilion and turquoise) produce extra colours at their edges ([The Art Story](https://www.theartstory.org/artist/riley-bridget/artworks/)). Warm colours seem to advance, cool ones recede, and colour shifts leave after-images ([Tate etc.](https://www.tate.org.uk/tate-etc/issue-66-summer-2025/true-stripes-bridget-riley)).
- Light colours next to white or grey seem to mix in the eye, while black bands intensify them ([The Art Story](https://www.theartstory.org/artist/riley-bridget/artworks/)).

Shader sketch in plain words: for each stripe index i, offset the stripe edge by A*sin(k*y + phase + i*delta); fill alternate stripes with colour A and B. Narrowing the stripe width toward a line (as in *Movement in Squares*) makes a bulge.

## Visual language
- Black and white wave fields: parallel undulating lines, spaced evenly, the swell reading as a ridge or valley that seems to move.
- Colour pairs on curves: vermilion/turquoise, with grey edges, rising to one hot centre (*Cataract 3*).
- Straight vertical stripes in triples with sudden colour-set jumps (*Concerto*), "chords" and a metrical beat in Tate's description.
- Striking because the picture never settles: figure and ground swap, the surface seems to push forward and back ([MoMA](https://www.moma.org/collection/works/79998), [Tate etc.](https://www.tate.org.uk/tate-etc/issue-66-summer-2025/true-stripes-bridget-riley)).

## Live potential
Ideas, not claims about the sources:
- **Kick:** pulse wave amplitude, so the bulge swells and relaxes. **Bass:** frequency or the lens-like swell strength. **Hi-hats:** small phase steps or a one-frame flip of the colour pair. **Snare:** jump to a new three-colour set, like the *Concerto 2* switch.
- **BPM:** lock the travelling-wave phase to bars (one wave crest per beat or per bar) for a seamless loop.
- **MIDI faders:** amplitude, frequency, phase offset per row (delta), stripe width, colour pair A/B, contrast (grey between the pair).
- **Layering:** works as a luma matte or blend (Multiply/Difference) over footage; stacked with Moire Interference Layers it gets busy, so use one at a time.
- **Boring on a big screen:** a wave that moves at constant speed with fixed amplitude; very thin lines that alias on projectors or camera feeds; flat colour pairs without contrast change.
- **Safety:** the riloid study found wavy stripes uncomfortable and did not test seizure risk ([Frontiers/PMC study](https://pmc.ncbi.nlm.nih.gov/articles/PMC4589386)). Keep strobe-like flips off, give a speed/contrast limiter fader.

## Variations
1. **Beat-stepped phase:** instead of smooth travel, advance the phase delta one step per hi-hat, like Riley's row-by-row shifts.
2. **Concerto triples:** three-band stripe units with a snare-triggered palette jump.
3. **Cataract bloom:** colour sequence along the curves with the saturation peak following a kick envelope.
4. **Footage-driven waves:** use luma of live video as the amplitude map, so the wave field "draws" the image.
5. **UE5 / Spout:** render on a curved mesh in Unreal, let the stripes follow the geometry, send over Spout to Resolume.

## Facts
- *Fall* was painted in June-July 1963 and Tate bought it in October 1963, about three months later ([Tate Papers](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate)).
- *Fall* was made with a hand-drawn curve turned into a template, with Peter Sedgley's help ([Tate Papers](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate)).
- *Current* is 148.1 x 149.3 cm and was not on view at MoMA at time of checking ([MoMA](https://www.moma.org/collection/works/79998)).
- Seitz wrote that in *Current* the eyes seem "bombarded with pure energy" ([Yale catalogue raisonne](https://bridget-riley.publications.britishart.yale.edu/catalogue/10/)).
- After a 1979 trip to Egypt Riley used colours drawn from ancient Egyptian wall paintings ([Art UK](https://artuk.org/discover/stories/bridget-riley-top-of-the-ops)).
- An existing web generator already recreates the look: about fifty wavy lines under a lens, 7.5-second seamless loop, with density, distortion and motion controls ([UX Pilot](https://uxpilot.ai/labs/op-art-generator/riley-current)).

## Visual references
- [MoMA: Current, 1964](https://www.moma.org/collection/works/79998) — museum page of the undulating black-and-white painting with gallery text.
- [Yale catalogue raisonne: Current](https://bridget-riley.publications.britishart.yale.edu/catalogue/10/) — catalogue entry for the same work.
- [Yale catalogue raisonne: Cataract 3](https://bridget-riley.publications.britishart.yale.edu/catalogue/32/) — colour curves building to a red centre.
- [Tate Papers: Fall and Hesitate](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate) — technical study of two early wave/ellipse paintings.
- [Tate etc.: True Stripes](https://www.tate.org.uk/tate-etc/issue-66-summer-2025/true-stripes-bridget-riley) — essay on the stripe works, Elongated Triangles and Concerto.
- [UX Pilot: Riley Current generator](https://uxpilot.ai/labs/op-art-generator/riley-current) — interactive animated homage with wavy lines and a lens bulge.

## Lead image
- kind: similar
- image_url: https://images.unsplash.com/photo-1768280511074-3b3effe7a139?w=1400
- page_url: https://unsplash.com/photos/abstract-black-and-white-wavy-lines-pattern-xP6ngsgxck0
- shows: abstract black and white wavy lines pattern (per page title/alt text)
- author: Resource Database (https://unsplash.com/@resourcedatabase)
- license: Unsplash License, https://unsplash.com/license

## Quotation images
none (Riley's works are shown by museums and the estate; no page with a clearly reusable image URL was confirmed).

## Sources
- [Art UK, Bridget Riley: top of the ops](https://artuk.org/discover/stories/bridget-riley-top-of-the-ops)
- [Tate etc., True Stripes](https://www.tate.org.uk/tate-etc/issue-66-summer-2025/true-stripes-bridget-riley)
- [Tate Britain display: Bridget Riley](https://www.tate.org.uk/visit/tate-britain/display/modern-and-contemporary-british-art/bridget-riley)
- [Tate Papers 39: Fall and Hesitate](https://www.tate.org.uk/research/tate-papers/39/a-technical-study-into-bridget-rileys-paintings-fall-and-hesitate)
- [MoMA: Current](https://www.moma.org/collection/works/79998)
- [Yale catalogue raisonne: Current](https://bridget-riley.publications.britishart.yale.edu/catalogue/10/)
- [Yale catalogue raisonne: Cataract 3](https://bridget-riley.publications.britishart.yale.edu/catalogue/32/)
- [The Art Story: Riley artworks](https://www.theartstory.org/artist/riley-bridget/artworks/)
- [Riloid study, Frontiers in Human Neuroscience via PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4589386)
- [UX Pilot Riley Current generator](https://uxpilot.ai/labs/op-art-generator/riley-current)
- [Unsplash photo page](https://unsplash.com/photos/abstract-black-and-white-wavy-lines-pattern-xP6ngsgxck0)
