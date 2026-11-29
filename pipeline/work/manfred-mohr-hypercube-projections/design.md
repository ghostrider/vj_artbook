# Manfred Mohr Hypercube Projections — design

## Look
A black screen with a few thin, bright lines. Together they form a skeleton that almost reads as a letter, a crate seen from an impossible angle, or a circuit glyph. It is the 2D shadow of a 4D to 12D hypercube turning in hyperspace. Only a subset of its edges is drawn. The lines slide past each other, so the figure flips between flat sign and spatial object. On the beat edges appear one at a time and drop out again, as in Mohr's 1973-74 *Cubic Limit* film ([film page](https://www.emohr.com/collab-exp/mohr_film1973-1974.html)). In grid mode a 5x5 field of small cubes sheds edges. In band mode the horizontal lines through each vertex split the screen into stacked colour strips that drift slowly with the rotation, after *Artificiata II* ([algorithm page](https://emohr.com/www_artif2/algor.html)). The mood is cool, exact, slow and monochrome. Tension comes from what is missing, not from effects.

## Layer stack
| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid #000000 | Normal | 100 % | true black, so LED pixels are off |
| 2 | Colour bands (optional) | per-pixel band index from projected vertex y-values, palette lookup | Normal | 0–100 % (fader `bands`) | off by default. Fade in for breaks |
| 3 | Hypercube lines | n-cube vertices, rotated in n-D, projected to 2D. Edge subset drawn as anti-aliased segments | Add | 100 % | the core generator (ISF / Niagara / Godot) |
| 4 | Vertex dots (optional) | small discs at projected vertices, radius 1.5x line width | Add | 0–60 % | sparse accent. Keep it off for the pure Mohr look |
| 5 | Feedback trails (optional) | previous frame x decay | Add (inside feedback) | decay 0.0–0.85 | 0 = purist. 0.6–0.8 for build-ups |
| 6 | Post | Bloom (low), tiny grain | — | — | bloom threshold 0.7, intensity 0.4. No chromatic aberration |
| 7 | Output | Spout / NDI send, or Resolume composition out | — | — | also usable as a luma-key layer over footage |

## Techniques

### 1. n-cube graph (vertices and edges)
1. Dimension `n` (3–12). Vertices: integers v = 0 … 2^n − 1. Coordinate i of v is +1 if bit i is set, else −1.
2. Edges join vertices that differ in exactly one bit. Count = n · 2^(n−1): n=4 → 16 vertices / 32 edges, n=6 → 64 / 192, n=8 → 256 / 1024, n=12 → 4096 / 24576.
3. Edge index e → direction d = floor(e / 2^(n−1)), k = e mod 2^(n−1). Insert a 0 bit at position d into k to get vertex a. Then b = a + 2^d. On GPUs without integer ops (ISF / GLSL ES 1.0), do the bit work with `floor`, `mod` and `exp2`.
4. Why: you never store the graph. Every edge can be decoded from its index, so the system scales by changing `n`.

### 2. Rotation in n-D (Givens planes)
1. There are n(n−1)/2 rotation planes (i, j): 6 for 4D, 15 for 6D, 66 for 12D.
2. Each plane gets an angle θ_ij = phase_ij + t · speed · w_ij. w_ij is a fixed pseudo-random weight in [−1, 1], from a hash of (i, j, seed).
3. Apply the plane rotations in sequence. For each plane: x_i' = x_i·cosθ − x_j·sinθ, x_j' = x_i·sinθ + x_j·cosθ.
4. For a stage-friendly 4D use, keep only the 3 "W" planes XW, YW, ZW on faders, plus a slow XY drift. These planes make the cube turn inside out. Plain 3D planes only spin it.
5. Why: rotating in planes that touch higher axes is what makes edges cross and creates Mohr's unstable signs ([artist statement](https://emohr.com/tx101.html)).

### 3. Projection to 2D
1. Orthographic (default, closest to the plotter look): screen x = Σ x_i · Px_i and y = Σ x_i · Py_i, where Px and Py are two fixed orthonormal n-vectors. Simplest choice: Px = axis 0 and Py = axis 1 after rotation.
2. Optional perspective: for each axis k from n−1 down to 3, divide the remaining coordinates by (D − x_k · p). Use D = 3, with `persp` p in 0–1. p = 0 gives pure orthographic.
3. Normalise: divide by sqrt(n), because the cube's radius grows with sqrt(n). Then fit to the shorter screen side × 0.8.
4. Aspect: work in uv where the shorter axis is −1…1, so the figure stays square on 32:9 or 1:3 LED walls.

### 4. Edge subset (the "cut")
1. Each edge gets a random rank r_e = hash(e, seed) in [0, 1).
2. Visible if r_e < `density`. Mohr's random yes/no switch becomes a threshold ([artist statement](https://emohr.com/tx101.html)).
3. Build mode: sort by rank implicitly. The edge is visible if r_e < `build` · `density`. Raising `build` in steps of 1/edgeCount adds edges one at a time in random order, as in the film.
4. Kick increments `build` by one edge. A drop resets `seed`, which cuts to a new subset.
5. Path mode: walk the graph from vertex 0. Each step flips one bit, and the bit is chosen from the dimensions not yet used in the current cycle. When all n are used, reset the cycle. This is our reading of Mohr's "each dimension once before repeating" rule ([algorithm page](https://emohr.com/www_artif2/algor.html)). Draw only the walked edges, and let the hi-hat extend the path by one segment.

### 5. Colour bands (Artificiata mode)
1. Take the projected y of every visible vertex. Each one defines a horizontal line across the full width.
2. Per pixel, count how many vertex y-values lie below the pixel's y. That count is the band index.
3. Band colour = palette[(index + paletteOffset) mod paletteSize]. The vertical lines are not drawn, as in Mohr's description ([algorithm page](https://emohr.com/www_artif2/algor.html)).
4. As the cube rotates, the bands swap order and change thickness, which gives slow-motion colour fields.

### 6. Grid breakup
1. uv_cell = fract(uv · G) and cellId = floor(uv · G), with G = 1, 4 or 5.
2. Per cell: seed_cell = hash(cellId, seed). Each cell has its own subset and a phase offset. Lockstep mode sets all offsets to 0.
3. Line width scales by 1/G. Below about 1.5 px it disappears on LED walls, so clamp it.

## Shaders

Render order: Pass A (vertex buffer) → Pass B (lines + bands) → Pass C (feedback, optional) → post.

**Pass A: vertex projection**
- Purpose: rotate and project every vertex once per frame, not once per pixel per edge.
- Inputs: `n`, `time`, `speed`, `seed`, `persp`, four fader angles (XW, YW, ZW, XY).
- Resolution: 2^n × 1 texels (max 4096 × 1), RGBA32F. In ISF this is a `PASSES` entry with its own WIDTH/HEIGHT and `FLOAT: true`.
- Per texel v: decode the coordinates (±1 per bit), apply the Givens rotations (technique 2), project (technique 3), normalise.
- Output: RG = screen xy. B = depth-like value (sum of the higher coordinates, used for subtle brightness). A = 1.

**Pass B: lines and bands**
- Purpose: draw the edge subset as anti-aliased lines, and optionally the colour bands.
- Inputs: Pass A texture, `density`, `build`, `seed`, `width` (px), `grid`, `bands`, `palette` index, `RENDERSIZE`.
- Resolution: output resolution (1080p or wall native).
- Per pixel:
  1. uv = (gl_FragCoord.xy − 0.5·RENDERSIZE) / min(RENDERSIZE). Apply the grid fold if G > 1.
  2. Loop over the edges e (cap 192 for live ISF, i.e. n ≤ 6). Skip an edge if it is not visible (technique 4). Fetch endpoints a and b from Pass A.
  3. Segment distance: h = clamp(dot(p−a, b−a) / dot(b−a, b−a), 0, 1), dist = |p − a − h(b−a)|. Track min dist.
  4. Line alpha = 1 − smoothstep(w − 0.75px, w + 0.75px, minDist).
  5. Bands: if `bands` > 0, loop over the vertices, count y_v < p.y, and look up the palette.
  6. Composite: col = mix(black, bandColour, bands) then add lineColour · lineAlpha.
- Output: RGBA, with lines in alpha too, for luma or alpha keying.
- For n > 6 do not use this per-pixel loop. Rasterise the edges as geometry instead (Niagara sprites, Godot `draw_multiline`, Wire line geometry).

**Pass C: feedback (optional, persistent ping-pong)**
- Inputs: Pass B and the previous Pass C (`PERSISTENT: true`).
- Per pixel: out = max(passB, prev · decay). Use max, not add, so lines do not burn to white. Optional 1.002 zoom toward the centre for a slow tunnel smear.
- Resolution: same as output, 16-bit float if available, to avoid banding in the trails.

## Color scheme
| role | hex | use |
|------|-----|-----|
| base | #000000 | background, LED off |
| line | #EDEDED | default line colour. Not pure white, to keep LED current and bloom in check |
| line dim | #6E6E6E | edges with low depth (B channel) in the 2-tone depth option |
| shadow band | #111418 | darkest band in band mode |
| accent 1 | #D7263D | red band / kick flash |
| accent 2 | #F2B705 | yellow band |
| accent 3 | #1B998B | teal band |
| accent 4 | #2E86DE | blue band |
| accent 5 | #F46036 | orange band |
| accent 6 | #5B4B8A | violet band |

- Mapping: lines are monochrome. Bands use a discrete 6-colour ramp indexed by band count, so there are no gradients and the edges stay hard, like colour sets. These hexes are our palette, not Mohr's.
- Over time: `paletteOffset` steps by 1 per bar in band mode. A phrase boundary can swap to a 3-colour subset (red, yellow, blue) for a stricter look.
- Music: no hue drift on the lines. A kick may flash the newest added edge in accent 1 for 1 beat, then decay to the line colour.
- LED walls: black at true 0. Lines at 90–93 % brightness. Limit bands to 70 % brightness (multiply by 0.7), because large colour fields on LED are much brighter than thin lines. Contrast stays maximal. Do not lift the blacks.

## Blending and compositing
- Lines over bands use Add (or Screen), so lines stay readable on any band colour.
- Over footage: put the hypercube layer on top in Add for glowing lines. To cut footage through the lines, use the line alpha as a mask: the footage layer above, with Resolume's mask feature or a Luma Key on the hypercube layer.
- Difference with a white solid inverts to black lines on white, the original plotter look. Good for a break.
- Feedback: decay 0 by default. 0.6–0.8 on build-ups. Reset to 0 on the drop for a hard, clean cut.
- Post chain in order: feedback → Bloom (threshold 0.7, intensity 0.3–0.5, small radius) → grain 2–3 % (optional, only for print-like softness) → output. No blur, no chromatic aberration: they destroy the exact line quality that defines the look.

## Motion and timing
- Rotation: base speed is 1 full turn per 8 bars on the W planes (at 128 BPM about 15 s per turn). Range 0 (frozen) to 1 turn per bar.
- Easing: rotation is linear and continuous. Plane switches crossfade the angle weights over 1 beat with ease-in-out.
- Beat: kick → `build` +1 edge (or −1 in dissolve mode). Hi-hat → in path mode extend 1 segment; otherwise toggle one random edge for 1/16 note.
- Bar: in grid mode, every 4 bars switch between lockstep and random phase per cell.
- Phrase (16 bars): dimension climb 4 → 5 → 6 (ISF) or up to 8–12 (geometry renderers). The camera and projection stay static, so only the structure changes.
- Break: freeze rotation (speed → 0 over 2 bars), fade bands in, drop density to 0.2–0.3 for a sparse glyph.
- Drop: cut to grid 1, density 1, build 1 (full cube), new seed, speed ×2 for 1 bar, then back. Alternatively the 5x5 grid reassembles into one large cube, crossfading the grid from 5 to 1 over 1 beat.

## Parameters
| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|-----------------------|----------------------------|
| `dimension` | 3–12 (int; ISF 3–6) | 4 | sets the cube's dimension, so complexity jumps | BeatStep Pro encoder, or step on phrase |
| `rotate` | 0–1 (turns per bar) | 0.125 | speed of the hyperspace rotation | KeyStep mod strip or fader, smoothed 200 ms |
| `density` | 0–1 | 0.6 | fraction of edges in the subset: sparse glyph ↔ full cube | fader. Bass envelope can add up to +0.2 |
| `build` | 0–1 | 1 | how many of the subset's edges are drawn. Steps for edge-by-edge build | kick +1/edgeCount; pad = reset to 0 |
| `width` | 1–6 px | 2 | line weight. Thicker for far audiences or sparse LED pitch | encoder |
| `bands` | 0–1 | 0 | crossfade to the Artificiata colour-band field | fader; automate to 1 on breaks |

Extra (non-performance): `seed` (pad = new random subset), `grid` (1/4/5), `persp` (0–1), `decay` (0–0.85), `mode` (edges / path).

## Build recipes

### Resolume Arena
- Layer 1: Solid Color source, #000000.
- Layer 2: custom ISF source "Hypercube" containing passes A, B and C above. Publish inputs `dimension` (long, 3–6), `rotate`, `density`, `build`, `width`, `bands`, `seed`, `grid`, `persp`, `decay`. Blend mode Add.
- Effects on layer 2: Bloom (threshold about 0.7, low intensity). If you skip the ISF feedback pass, add Resolume's Feedback effect at a low setting instead.
- BPM: set `rotate` via Arena's BPM-synced parameter animation (Timeline mode synced to beats). Map `build` to a MIDI note from the BeatStep Pro drum track (kick note) with "increment" style mapping, or drive it from the ISF's own `TIME`/beat logic.
- MIDI: Shortcuts → MIDI map faders to the published ISF inputs. Put them on a Dashboard so they survive clip switches.
- Footage variant: hypercube layer above a video layer, blend Add. Or put a Luma Key on the hypercube layer and use it as a mask for the footage.
- Inversion variant: a white Solid Color layer on top in Difference mode, triggered as a clip for breaks.

### Resolume Wire
- Core: host the same ISF/GLSL shader in Wire's shader node, or for n > 6 build line geometry. Node names differ between Wire versions, so check the node browser.
- Logic outline:
  1. BPM / transport input → beat and bar counters.
  2. Counter on kick (MIDI note in) → integer edges shown → divide by edgeCount → `build`.
  3. Random node seeded on pad press → `seed`.
  4. Phrase counter (every 16 bars) → step `dimension` 4→5→6→4.
  5. LFO / time × `rotate` → angle inputs for the XW, YW, ZW planes. Use a phase offset per plane: 0, 0.33, 0.66.
  6. Shader output → Bloom → patch output.
- Expose as patch parameters: `dimension`, `rotate`, `density`, `build`, `width`, `bands`. They then appear as normal effect or source parameters in Arena for MIDI mapping.

### Unreal Engine 5.7
- Approach: Niagara GPU emitter, one particle per edge, drawn as a stretched sprite. Orthographic camera.
- Emitter setup:
  - Spawn Burst Instantaneous, count = User.EdgeCount (n · 2^(n−1)). Re-spawn when `dimension` changes (Reset System from Blueprint).
  - Scratch Pad module "Hypercube Edge" (Particle Update):
    1. From Exec Index, decode the edge into vertices a and b (technique 1).
    2. Rotate both with the User angle params. For n up to 6, expose 15 plane angles, or compute θ_ij from time × weight hash.
    3. Project to 2D (technique 3).
    4. Write Position = midpoint, SpriteSize = (width, length), SpriteAlignment = normalised (b − a).
    5. Write Visibility: scale to 0 when hash(e, seed) ≥ density · build.
  - Sprite Renderer: Alignment = Custom Alignment, Facing = Face Camera Plane. Unlit additive material, emissive #EDEDED × 1.0–2.0.
- Grid mode: a second dimension in the spawn count (cells × edges), offset Position by the cell centre.
- Bands mode: a Post Process Material, or a full-screen plane material fed by a Render Target. Simplest is to write projected vertex y-values into a 1D Render Target via Niagara Grid2D or a Blueprint, then do per-pixel counting in the material. This is the heavier option, so keep n ≤ 8.
- Camera: CineCamera or plain Camera, projection Orthographic. Post Process Volume: Bloom intensity 0.3, threshold 0.7. Disable Auto Exposure (min/max EV the same). Disable motion blur and Vignette, Film Grain 0.
- Remote Control: wrap the User params in a Blueprint actor with exposed float/int properties (`Dimension`, `Rotate`, `Density`, `Build`, `Width`, `Bands`, `Seed`). Add them to a Remote Control Preset and bind OSC addresses (e.g. /mohr/density) and MIDI CCs from the KeyStep / BeatStep Pro.
- Output: Spout via a Spout plugin for UE (e.g. Off World Live toolkit), or NDI via the NDI SDK for Unreal Engine. Send a render target at output resolution with a black background, so Resolume can use Add.
- Extra: spawn a Niagara sparkle burst at vertex positions on the kick (variation 5 in research).

### Godot
- Simplest path (any n): a Node2D with a script that computes vertices on the CPU each frame. It calls `draw_multiline(points, color, width, antialiased = true)` in `_draw()` and calls `queue_redraw()` each frame. 1024 edges (n = 8) is fine on CPU. For n = 12 (24k edges) use a MultiMesh with a thin quad per edge.
- Shader path (n ≤ 6): a ColorRect, full rect, with a `canvas_item` shader that implements pass B. Pass the projected vertices as `uniform vec2 verts[64]` from the script, so pass A runs on CPU.
- Bands: in the same canvas_item shader, count `verts[i].y < UV.y`, then a palette `uniform vec3 palette[6]`.
- Feedback: a SubViewport (clear mode Never, or ping-pong two SubViewports) whose texture is shown with a decay shader. Use `max(current, prev * decay)`.
- Post: a WorldEnvironment with Glow enabled (threshold 0.7, intensity 0.4) on a 2D project with HDR 2D enabled.
- Exposed uniforms / exported vars: `dimension`, `rotate`, `density`, `build`, `width`, `bands`, `seed`, `grid`, `persp`, `decay`. Drive them from MIDI with Godot's `InputEventMIDI` (OS.open_midi_inputs).

## Audio reactivity
| band | drives | smoothing | threshold / rule |
|------|--------|-----------|------------------|
| Kick (40–120 Hz onset) | `build` +1 edge; optional flash of the new edge | none (stepped) | onset when energy > 1.4 × 1 s average; 120 ms refractory |
| Bass (60–200 Hz envelope) | `rotate` offset of +0 to +0.25 turns/bar on the W planes | attack 50 ms, release 400 ms | below 0.2 normalised = ignore |
| Low-mids (200–800 Hz) | `density` +0 to +0.2 | attack 100 ms, release 800 ms | gives slow breathing of the subset |
| Hi-hats (6–12 kHz onset) | path mode: +1 segment; edge mode: toggle a random edge for 1/16 | none | onset > 1.6 × average; 60 ms refractory |
| Overall RMS (long) | `bands` auto-fade on quiet passages | attack 2 s, release 4 s | RMS < 0.15 for 4 bars → bands to 0.6 |

Keep the reactivity sparse. The look dies when everything wobbles. Rotation should be the steady element, and structure (edges, dimension) should change only on events.

## Performance tips
- ISF pass B costs pixels × visible edges. At 1080p with 32 edges it is trivial. At 192 edges (6D) it is still fine on a mid GPU. At 1024 edges it is too slow, so switch to geometry. Skip invisible edges early with `continue`, so `density` saves GPU time.
- Pass A is tiny (≤ 4096 texels). Pass the vertex count as a uniform. Do not recompute rotations per pixel.
- Band mode costs pixels × vertices. Fine for n ≤ 6 (64 vertices). In UE or Godot, precompute sorted y-values on the CPU, then use a binary search per pixel.
- Line width in wall pixels: on a 3.9 mm pitch wall, 1 px lines vanish at distance. Use ≥ 2 px at native wall resolution, and set the width relative to the output resolution, not uv.
- Odd aspect ratios (32:9, vertical totems): fit the figure to the shorter axis. In grid mode, use non-square grids, e.g. G = (9, 2) for 32:9, so the cells stay square.
- Thin bright lines on black alias and shimmer when they move. Keep the 1.5 px smoothstep AA, and avoid frame-rate drops (rotation stutter is very visible). Lock to the wall refresh, 50/60 Hz.
- Feedback in 8-bit leaves grey ghosts that never reach black. Use a 16-bit buffer, or subtract 1/255 per frame.

## Further references
- [Manfred Mohr, Artificiata II algorithm](https://emohr.com/www_artif2/algor.html): the artist's own description of diagonal path, projection and colour sets (basis for path and band modes).
- [Manfred Mohr, Cubic Limit film 1973-74](https://www.emohr.com/collab-exp/mohr_film1973-1974.html): the edge-by-edge build and grid breakup structure used for the beat logic.
- [Manfred Mohr, artist statement](https://emohr.com/tx101.html): the cube as alphabet, random decisions as neutral switches (basis for the density threshold).
- [Hypercubes / Measure Polytopes, dimensions 4-8 (Vimeo)](https://vimeo.com/282543243): an openFrameworks rendering of rotating n-cube projections (not Mohr), a useful motion reference for higher dimensions.
