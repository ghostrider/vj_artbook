# ASCII Character Rendering — design

## Look
The live image (a camera, an Unreal render or a generative clip) is rebuilt as a strict grid of monospaced glyphs on true black. Shadows are spaces and dots, mid-tones are `:-=+`, and highlights are dense `#%@`. Outlines are drawn with `| - / \` so shapes stay readable even when the cells are coarse. Default colour is phosphor green on black. A fader crossfades to per-cell source colour, and a second mode turns it into amber or white terminal text. From the back of the room it reads as a picture, from the front it falls apart into text, the same distance effect as the Bell Labs mosaics ([ETHW](https://ethw.org/First-Hand:Early_Digital_Art_At_Bell_Telephone_Laboratories%2C_Inc)). On the beat the grid snaps coarser and settles back. Hi-hats scramble a few percent of the cells into random glyphs, and a thin glow plus faint scanlines sell the CRT mood without blurring the letters.

## Layer stack
| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|------------|---------|-------|
| 1 | Background | solid `#000000` | Normal | 100 % | true black, LED pixels off |
| 2 | Source | camera / Spout from UE / clip, Levels for contrast | Normal | 0–40 % ("ghost") | the clean image behind the text, default 0 % |
| 3 | Pre-pass | luminance + Sobel edges at cell resolution (pass A) | — (internal) | — | feeds layer 4 only |
| 4 | ASCII | glyph atlas lookup per cell, edge glyphs, scramble (pass B) | Add (over 2) | 100 % | the main look |
| 5 | Mask (optional) | luma key or Unreal depth matte | Mask / Alpha | — | text only in shadows, or only on near objects |
| 6 | Post: glow | Bloom, threshold 0.6, intensity 0.8, small radius | in-chain | 100 % | glow around strokes, keep the glyph cores sharp |
| 7 | Post: scanlines | 1 dark line every 3 output px, multiply 0.85 | Multiply | 30 % | turn off on low-res LED walls |

## Techniques
**1. Cell quantisation (grid)**
1. Choose a cell size in output pixels, `cell` (6–48 px, default 12). Columns = `floor(width / cell)`, rows = `floor(height / (cell * aspectGlyph))`, with `aspectGlyph` = 1.0 for square glyphs or 2.0 for classic terminal 8x16 cells.
2. Cell index `ci = floor(fragCoord / cellSize)`, local coordinate `lc = fract(fragCoord / cellSize)` (0–1 inside the cell).
3. Sample the source once per cell, at the cell centre `(ci + 0.5) * cellSize`. Better: render pass A at cell resolution with a box-filtered downsample (mip level or a Resolution node), so each cell gets the average of its pixels rather than a single aliased texel.
4. Why: one decision per cell gives the hard mosaic, and averaging removes shimmer when the camera moves.

**2. Brightness to glyph (character ramp)**
1. Luma `L = dot(rgb, (0.2126, 0.7152, 0.0722))`, then shape it: `L = clamp((L - black) * gain, 0, 1) ^ gamma` (gamma 0.7–1.5).
2. Quantise: `idx = floor(L * (N - 0.001))` for N glyphs in the ramp (default N = 10, as in the Godot reference shader ([godotshaders.com](https://godotshaders.com/shader/ascii-shader/))).
3. The atlas is one horizontal strip of N glyphs sorted by ink coverage, for example ` .:-=+*#%@`. Atlas UV = `((idx + lc.x) / N, lc.y)`. Parberry describes the same font-atlas lookup ([Parberry](https://ianparberry.com/art/ascii/shader/)).
4. Keep several ramps stacked as rows of one atlas texture (row 0 ASCII, row 1 blocks `░▒▓█`, row 2 binary `01`, row 3 a word or venue name sorted by density). A `ramp` uniform picks the row, so changing sets per bar is one integer.
5. Sample the atlas with **nearest** filtering, no mips, so the strokes stay crisp.

**3. Edge glyphs**
1. In pass A, run a Sobel filter on the luma at cell resolution: `gx`, `gy`, magnitude `m = length(gx, gy)`.
2. If `m > edgeThreshold` (0.15–0.6), the cell becomes an edge cell. The angle `a = atan2(gy, gx)` is folded to 0–180° and binned into 4 directions: `-` (around 0°), `/` (45°), `|` (90°), `\` (135°). Take care with sign: the glyph runs along the edge, at 90° to the gradient.
3. Edge glyphs live in their own atlas row and override the fill glyph. An `edgeMix` uniform (0–1) scales the threshold, so 0 gives pure brightness ASCII and 1 gives mostly line drawing.
4. Why: brightness alone loses silhouettes at coarse cells. Outlines keep faces and bodies readable. The approach follows the p5 edge-detection ASCII renderer ([GitHub](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer)).
5. Optional: put a 3x3 blur on the luma before Sobel, so camera noise does not light up random edge glyphs.

**4. Scramble / glitch**
1. Per-cell hash `h = hash(ci, floor(time * scrambleRate))`. When `h < scramble` (0–0.3), replace `idx` with a random glyph `floor(hash2 * N)` from any ramp row.
2. A `rowShift` offset moves whole rows sideways by an integer number of cells, picked by a hash of the row index and the beat counter. This is the terminal-tear effect.
3. For column rain, offset `ci.y` by `floor(time * speed + hash(ci.x) * rows)` only for the glyph choice, never for the colour sample, so the image stays in place while the text falls.

**5. Colour modes**
1. Mono: `out = glyphMask * tint * glyphGain`.
2. Source: `out = glyphMask * cellRGB * satBoost`, where cellRGB is the averaged cell colour from pass A.
3. `colourMix` (0–1) is a lerp between the two. Background inside the cell stays black, or optionally `cellRGB * bgFill` (0–0.15) for a dim block behind each glyph.

## Shaders
Render order: source → **Pass A** (cell resolution) → **Pass B** (output resolution) → post (Bloom, scanlines). No feedback or ping-pong is needed. An optional persistence buffer is described under Blending.

**Pass A — cell analysis**
- Purpose: one RGBA texel per cell, with the averaged colour plus edge data.
- Inputs: `srcTex`; uniforms `cellSize`, `black`, `gain`, `gamma`, `edgeThreshold`.
- Resolution: `cols x rows` (for example 160x90 at cell 12 on 1920x1080). Use linear-filtered downsampling of the source, or mip level `log2(cell)`.
- Per texel: (1) read the average source colour; (2) compute shaped luma L; (3) Sobel on the neighbouring cell lumas, which needs a second tiny pass or reading the 3x3 neighbourhood of the downsampled source; (4) write `R = L`, `G = edge direction bin / 4 + 0.125` (0 when there is no edge), `B` = edge magnitude. Store the average RGB in a second target, or pack it if MRT is not available.
- Output: `cellData` (RGBA16F) and `cellColour` (RGBA8).

**Pass B — glyph composition**
- Purpose: draw the glyph per cell.
- Inputs: `cellData`, `cellColour` (both **point**-sampled), `atlasTex` (point-sampled, N columns x R rows of glyphs, each glyph 16x16 or 32x32 px); uniforms `cellSize`, `N`, `ramp`, `edgeMix`, `scramble`, `scrambleRate`, `beatPhase`, `colourMix`, `tint`, `glyphGain`, `bgFill`, `time`.
- Per pixel: (1) `ci`, `lc` from fragCoord; (2) fetch the cell texel; (3) `idx` from L, or the edge glyph if `edge > threshold * (1 - edgeMix)`; (4) apply scramble and the row-shift hash; (5) atlas UV from `idx`, `ramp row` and `lc`; leave a 1 px gutter by scaling `lc` to 0.06–0.94 so neighbouring glyphs do not touch; (6) `mask` = atlas red channel, with `step(0.5, mask)` for hard pixel fonts; (7) colour by mode; (8) add `bgFill`.
- Output: RGBA8 at output resolution. Alpha = mask, so the layer can sit over the source with Normal or Add.

**Pass C — post (built-in effects, not custom)**: Bloom, then optional scanlines/CRT.

## Color scheme
| role | hex | use |
|------|-----|-----|
| base / background | `#000000` | cell background, true black |
| primary (phosphor green) | `#33FF66` | mono tint, default |
| highlight | `#CCFFDD` | brightest ramp glyphs (`@`, `█`), set via `L > 0.9` → lerp tint to highlight |
| shadow glyph | `#0F5A26` | lowest non-space glyphs (`.`), keeps dots from glaring |
| alt amber | `#FFB000` | mode 2 (amber terminal) |
| alt white | `#E8E8E8` | mode 3 (paper white, slightly below full white to save the LED wall) |
| accent (glitch) | `#FF2E88` | scrambled cells only, 10–20 % of scrambled glyphs |

- Mapping: the per-glyph colour is a 3-stop ramp shadow → primary → highlight driven by L, so brightness is carried by both glyph density and colour. In source mode the colour comes from `cellColour` with saturation ×1.3.
- Over time: mode switches happen per phrase (16 or 32 bars), not per beat. Constant colour switching cheapens it. The accent appears only with scramble.
- LED walls: background must be exactly 0. Clamp `black` so luma below 0.06 maps to the space glyph. That keeps noise floor dots off the wall. Peak glyph output at about 90 % to avoid harsh white clipping. Contrast comes from the glyph/space ratio, not from gain.

## Blending and compositing
- ASCII over source in **Add**, source at 0–40 %. Add keeps black as black and lets the "ghost" image show through between glyphs. Use Normal with alpha when you need text on top of a bright source.
- Mask variants: (a) luma key from the source, inverted, so text replaces only the shadows while highlights stay photographic; (b) Unreal custom depth or scene depth threshold as a matte, so text appears only on the performer or the near object.
- Optional persistence (phosphor trail): a ping-pong buffer at output resolution, `out = max(current, previous * 0.85)`. Decay 0.75–0.92. Keep it off by default because it smears the letters when the grid changes size.
- Post chain, in order: Bloom (threshold 0.6, intensity 0.6–1.0, radius small) → scanlines (Multiply 30 %) → no blur, no chromatic aberration on the glyphs (it destroys legibility). Grain is unnecessary: the grid is the texture.

## Motion and timing
- The grid itself does not drift. The motion comes from the source, and the text reacts.
- **Kick**: `cell` jumps ×1.5 (for example 12 → 18 px) and eases back over 1/4 beat with ease-out (exponential). Snap the cell size to integer pixels, or to values that divide the output height, to avoid partial cells at the edges.
- **Snare / clap**: freeze pass A for 1 beat (sample-and-hold the cell data) while scramble continues. That gives a stuttering terminal.
- **Hi-hat**: scramble spike to 0.08–0.15, release 120 ms. `scrambleRate` 8–30 Hz.
- **Bar**: on beat 1 of every bar or every 4 bars, step `ramp` (ASCII → blocks → binary → words).
- **Break**: cell goes very coarse (32–48 px), edgeMix up to 0.8, colour mono. The image becomes line drawing, and you can bring the source ghost to 30 %.
- **Build**: ramp cell from 32 down to 6 px over 8–16 bars, so the picture resolves as the tension rises.
- **Drop**: hard cut to cell 10, colourMix 1 (full source colour), scramble burst 0.3 for 1 beat, then 0.02.

## Parameters
| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|-----------------------|----------------------------|
| `density` (cell size) | 6–48 px | 12 | coarse = abstract text, fine = readable picture | KeyStep 37 mod strip or BeatStep Pro knob 1; kick envelope adds +50 % |
| `ramp` | 0–3 (int) | 0 | character set: ASCII / blocks / binary / words | BeatStep Pro pads 1–4; or step on every 4th bar |
| `edges` (edgeMix) | 0–1 | 0.4 | brightness text ↔ outline drawing | knob 2 |
| `scramble` | 0–0.3 | 0.02 | random glyph glitch | hi-hat envelope; pad held = 0.3 |
| `colour` (colourMix) | 0–1 | 0 | phosphor mono ↔ source colour | knob 3; jump to 1 on drop |
| `ghost` | 0–40 % | 0 | clean source under the text | Resolume layer opacity on fader / knob 4 |

## Build recipes
### Resolume Arena
- Layer 1: Solid Color `#000000`, or leave the composition background black.
- Layer 2: the source clip (camera, Spout receiver from UE, NDI from a collaborator). Effects: **Levels** (input black 0.06, gamma 0.9) for contrast. Layer opacity = `ghost`.
- Layer 3: the same source (use a Layer Router / duplicate the clip, or a Spout input twice) with the custom ASCII effect, built in Wire and exported as an FFGL effect (see below). Blend mode **Add**. After it: **Bloom** (threshold about 0.6, a low amount), then optionally a CRT/scanline effect at low strength if your Arena version has one, or a scanline PNG clip on layer 4 in Multiply.
- Composition dashboard: map the five exposed effect parameters plus the layer 2 opacity. Use Arena's audio FFT on `scramble` (high band) and BPM sync on `ramp` (in Arena's parameter animation, set to step through values on the beat).
- Quick fallback with built-ins only (no custom effect): there is no stock ASCII effect, so simulate the cell grid with a pixelate-style effect and multiply a pre-rendered glyph-grid clip over it. It is a rough approximation and not brightness-mapped. The custom effect is the real build.
- REST API ([Resolume REST API](https://resolume.com/docs/restapi/)): the effect parameters are reachable under the layer's video effects, so a sequencer script can step `ramp` per phrase.

### Resolume Wire
Patch outline (export as FFGL effect for Arena):
- **Input**: the effect's texture input (`Texture In`) → **Resolution / Resize** node to `cols x rows` (computed from `density`: `width / density`, `height / (density * aspectGlyph)`, both floored with **Floor** math nodes).
- **Shader node (pass A)**: GLSL fragment that outputs shaped luma, edge bin and magnitude. Its input is the downsized texture. Uniforms `black`, `gain`, `gamma`, `edgeThreshold`.
- **Image / File texture node**: the glyph atlas PNG (for example 10 glyphs × 4 rows at 32 px = 320×128), filtering set to nearest.
- **Shader node (pass B)**: inputs pass A output, downsized colour, atlas. Output size = input resolution.
- **Parameter / Float nodes** exposed as effect parameters: `density`, `ramp` (Integer 0–3), `edges`, `scramble`, `colour`, `tint` (Color).
- **Time / BPM nodes**: the beat phase drives the kick envelope on `density` (an ADSR or **Envelope** node triggered on the beat, attack 0, release 1/4 beat), and the hash seed for scramble.
- **Output**: `Texture Out`. If your Wire build can import ISF, the two passes can also be a single ISF file with `PASSES`. Check your version before relying on it.

### Unreal Engine 5.7
- **Post Process Material** (Material Domain: Post Process, Blendable Location: After Tonemapping, so glyphs are not tonemapped):
  - `SceneTexture:PostProcessInput0` sampled at the cell centre: compute `ci = floor(ScreenPosition(pixel) / cellSize)`, sample UV = `(ci + 0.5) * cellSize / ViewSize`.
  - Luma via a **Dot** node with (0.2126, 0.7152, 0.0722), then **Power** for gamma.
  - Edge: four extra PostProcessInput0 samples at ±1 cell offset to approximate Sobel, or use `SceneTexture:SceneDepth` and `WorldNormal` differences, which are cleaner than colour edges in 3D scenes.
  - Glyph: **Texture Sample** of the atlas (Texture Group UI or set Filter: Nearest, no mips, sRGB on), UV built with **Frac** on the in-cell coordinate and **Floor** on the index.
  - **Lerp** tint ↔ cell colour on `colourMix`.
  - A **Material Parameter Collection** `MPC_ASCII` holds `CellSize`, `Ramp`, `EdgeMix`, `Scramble`, `ColourMix`, `Tint`.
- **Depth-driven cells (variation)**: `cellSize = lerp(minCell, maxCell, saturate(SceneDepth / farDist))`, quantised to 3–4 steps to avoid different-sized cells overlapping in one column. Snap per band.
- **Remote Control**: a Remote Control Preset that exposes the MPC scalars (or a Blueprint actor with setter functions). Bind the OSC routes `/ascii/density`, `/ascii/ramp`, `/ascii/edges`, `/ascii/scramble`, `/ascii/colour`, and add MIDI bindings for the BeatStep Pro knobs and pads.
- **Output**: Spout (via the Off World Live or a Spout plugin) or NDI to Resolume. Alternatively, send the clean render out and apply the ASCII in Resolume, which keeps one implementation for all sources.

### Godot
- Godot 4.x: a full-screen **ColorRect** inside a CanvasLayer with a **canvas_item** shader that reads `hint_screen_texture` (filter_linear_mipmap for the averaged cell sample), or put the source in a **SubViewport** and pass its ViewportTexture as `src`.
- For the edge pre-pass, render a second SubViewport at `cols x rows` with a shader that outputs luma and edge, then point-sample it in the main shader.
- Uniforms: `cell_size` (float), `char_count` (int), `ramp` (int), `edge_mix`, `scramble`, `colour_mix`, `tint` (source_color), `atlas` (sampler2D, `filter_nearest`).
- Reference: the Godot 4.3 ASCII shader by Daniel Bologna uses 8 px cells, 10 levels and a fill atlas, MIT ([godotshaders.com](https://godotshaders.com/shader/ascii-shader/)). Extend it with the edge row and the scramble hash.
- Audio: an **AudioEffectSpectrumAnalyzer** on the music bus; feed band magnitudes into the uniforms from a script every frame.

## Audio reactivity
| band | range | drives | smoothing | threshold |
|------|-------|--------|-----------|-----------|
| Sub/kick | 40–120 Hz | `density` +50 % pulse | attack 0 ms, release 150–250 ms | onset > 1.4 × running average |
| Bass | 60–250 Hz | luma `gain` 1.0–1.4 (more dense glyphs) | attack 30 ms, release 400 ms | continuous |
| Snare | 1.5–4 kHz | freeze cell data 1 beat | trigger only | onset detect |
| Hi-hats | 6–12 kHz | `scramble` 0.02 → 0.12 | attack 5 ms, release 120 ms | above 0.5 normalised |
| Overall RMS | full | Bloom intensity 0.5–1.0 | release 800 ms | — |

Use the BeatStep Pro clock for bar/phrase steps (`ramp`, colour mode) rather than audio, because beat-counted changes feel deliberate.

## Performance tips
- Cheap: pass A runs at about 1/144 of the pixels (cell 12), and pass B is one atlas read per pixel. Total well under 1 ms at 1080p on any discrete GPU. Bloom costs more than the ASCII itself.
- Choose cell sizes that divide the output exactly: for 1920×1080 use 8, 10, 12, 15, 20, 24, 30, 40 px. With other values you get a half cell at the right/bottom edge.
- LED walls: one glyph needs at least 6×6 physical LEDs to read. On a 3.9 mm wall at 1920×1080 mapped to the processor, keep `density` ≥ 10. For very low-res walls (e.g. 384×216), use 4×4 or 5×7 pixel fonts and switch off scanlines and bloom.
- Odd aspect ratios (ultra-wide strips, columns): compute cell size from the shorter side and keep cells square in **physical** pixels. If the pixel map stretches, correct with a per-axis scale or glyphs turn into bars.
- Keep the atlas on nearest filtering, and render it at an integer multiple of the cell size (or use a 2× atlas with a hard step). Bilinear atlas sampling at non-integer scales produces mushy letters, and 8-bit LED processors amplify the fringing.
- Avoid temporal flicker: when the source is noisy, add a 2–3 frame temporal average to pass A (or a small blur before it), else glyphs flip between neighbours every frame.
- Moving the grid in sub-pixel steps (when `density` is animated smoothly) shimmers. Always quantise `density` to integers before it reaches the shader.

## Further references
- [Ian Parberry: ASCII pixel shader](https://ianparberry.com/art/ascii/shader/) — the font-atlas lookup explained, with cell and texture sizes.
- [humanbydefinition: p5js edge-detection ASCII renderer](https://github.com/humanbydefinition/p5js-edge-detection-ascii-renderer) — GLSL pipeline with Sobel-driven edge glyphs and runtime controls (MIT).
- [Godot Shaders: ASCII shader (Daniel Bologna)](https://godotshaders.com/shader/ascii-shader/) — compact Godot 4.3 implementation, 8 px cells, 10 levels, MIT.
- [Roy/SAC: ASCIImation 101](https://roysac.com/asciimation.html) — history and examples of text animation for mood references.
