# McLaren Stroboscopic Echo — design

## Look

A single white figure on pure black, lit from the side so mostly the contour glows. When it moves, it splits into a chain of whole, undistorted copies of itself, each one a fixed slice of time behind the last and a little dimmer: a raised arm becomes a wing of eight arms, a step becomes a frieze of walkers, a spin becomes a fan. When the figure stops, the copies slide back onto it and it is one body again. That is the image of Norman McLaren's *Pas de deux* (1968), where dancers in white were shot against black and step-printed onto themselves on an optical printer ([Socks Studio](https://socks-studio.com/?p=3982), [NFB](https://collection.nfb.ca/film/pas_de_deux_en)), and of Marey's chronophotographs, where one cyclist repeats across a dark ground ([NGA](https://www.nga.gov/collection/art-object-page.125658.html)). The mood is calm, monochrome and graceful. The rhythm is opening and closing, so the effect plays as a phrase that builds from two copies to about ten ([Canadian art histories](https://ecampusontario.pressbooks.pub/canadarthistories/chapter/pas-de-deux-1968)), not as a filter left on. Unlike the slit-scan chapter (`time-displacement-slit-scan`), no pixel bends. Every copy is a complete earlier frame.

## Layer stack

| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid #000000, optional very slow dark gradient (#000000 to #05070A) | Normal | 100 % | kept out of the buffer so it never echoes |
| 2 | Ground (optional) | slow, dark texture: soft noise or a faint floor reflection at 5–10 % luma | Normal | 0–40 % | must stay below black level of the key so copies stand out |
| 3 | Figure source | live camera on black cloth with side light, keyed or depth-masked footage, NDI feed, or UE mannequin over Spout | not visible directly | — | feeds pass P0 only |
| 4 | Key / prep (P0) | luma key with soft knee, rim contrast curve, output monochrome figure + alpha | — | — | this is what gets written into the history |
| 5 | Frame history | ring buffer of L frames (default L = 96 at 60 fps, 1.6 s) | — (not visible) | — | one write per output frame |
| 6 | Echo composite (P1) | N taps at `head - k·d·open`, each weighted `decay^k`, coloured by age, combined by Lighten (max) or Add | Add over layer 2 | 100 % | the main look |
| 7 | Freeze layer | snapshot of P1 held for one beat on snare | Lighten over 6 | 0–60 % | a "printed" still behind the moving chain |
| 8 | Post (P2) | small bloom, film grain, black clamp | on master | — | keeps black at true 0 on LED |

## Techniques

**1. Frame history (ring buffer)**
1. Allocate L slots, each one frame of the keyed figure. L must cover `(Nmax - 1) · dmax` frames: 12 copies at 1/16 note at 120 BPM and 60 fps needs `11 · 7.5 ≈ 83`, so L = 96.
2. Every output frame, write P0 into slot `head`, then `head = (head + 1) mod L`.
3. Store only what the look needs: the figure is monochrome, so one channel (R8 or R16F) plus a matte is enough. This cuts memory to a quarter of RGBA8.
4. Why a buffer and not feedback: feedback smears and fades exponentially; a buffer gives separate, countable copies, like the Cache TOP route in TouchDesigner ([Derivative](https://derivative.ca/community-post/tutorial/trails-frame-delays-touchdesigner-tutorial/64075)).

**2. Step-and-repeat composite**
1. For each copy `k = 0..N-1`, read slot `(head - 1 - round(k · d · open)) mod L`. `k = 0` is now.
2. Weight it with `w_k = decay^k`. With decay 0.78 and 8 copies, the oldest is at about 18 % brightness.
3. Combine by max (Lighten) for the calm McLaren look: overlaps stay at the brightest copy, never clip. Combine by sum (Add) with a soft clip `1 - exp(-x · 1.2)` for a hotter look where overlaps flare to white.
4. Round the tap index: fractional taps blend two frames and create mushy doubles. Crisp, whole copies are the point.

**3. BPM-locked delay**
1. Delay in frames: `d = fps · (60 / BPM) · 4 · note`, where note = 1/32, 1/16, 1/8 or 1/4.
2. At 60 fps and 128 BPM: 1/32 ≈ 3.5, 1/16 ≈ 7.0, 1/8 ≈ 14.1 frames.
3. The copies then sit one sixteenth apart in time, so their spacing on screen is the figure's speed times one sixteenth. Fast hands fan, slow hips stay bunched.

**4. Open / fold envelope**
1. `open` (0..1) scales every tap delay. 0 = all copies on the live frame (one body), 1 = full fan.
2. On kick: `open` jumps to the set value (attack 0 ms) and decays back towards a rest value with release 250–450 ms, so the fan opens and closes once per beat.
3. Because the taps are rounded, as `open` falls the copies step back into the body one frame at a time, which reads like the film's printer passes.
4. Copy count ramps on a phrase: 2 → 3 → 6 → 9 → 11 across 16 or 32 bars, after the build-up in *Pas de deux*.

**5. Key and rim contrast**
1. `luma = dot(rgb, (0.2126, 0.7152, 0.0722))`.
2. Matte: `a = smoothstep(black, black + knee, luma)`, black 0.08–0.25, knee 0.05–0.15.
3. Rim contrast: `y = pow(luma · a, gamma)` with gamma 1.0–2.2; higher gamma kills the flat body fill and leaves the side-lit edge.
4. Anything under black becomes exactly 0, so the background never builds up in the copies.

## Shaders

Render order per frame: P0 → write to buffer → P1 → (freeze capture) → P2.

**P0 Key / prep** (960×540 for the buffer, or native for small walls)
- Inputs: source texture, `black`, `knee`, `gamma`, `contrast`, optional external matte (depth or chroma key).
- Per pixel: read source, compute luma; matte from smoothstep (or multiply with external matte); apply gamma; optional unsharp edge boost `y + 0.5 · (y - blur3(y))` for a stronger contour; clamp to 0..1.
- Output: single-channel figure (R8/R16F), written into ring buffer slot `head`.

**P1 Echo composite** (output resolution, reading the 960×540 buffer with bilinear filtering)
- Inputs: ring buffer (texture array, atlas or N separate textures), `head`, `copies` N (1–12), `d` frames, `open`, `decay`, `mode` (Lighten / Add), `hueSpread`, palette ramp, `reverse` flag, `mirror` flag.
- Per pixel:
  1. `acc = 0`.
  2. Loop k = 0..N-1: `tap = (head - 1 - round(k · d · open)) mod L`; if `reverse`, weight the oldest strongest (`w = decay^(N-1-k)`).
  3. `y = buffer[tap](uv)`; if `mirror`, take odd k from `uv.x → 1 - uv.x` (mirror pairs, as in the duet).
  4. Colour: `c = y · w · ramp(k / (N-1) · hueSpread)`; k = 0 always pure white.
  5. Lighten: `acc = max(acc, c)` per channel. Add: `acc += c`, then `acc = 1 - exp(-acc · 1.2)`.
- Output: RGB echo image with alpha = max luma, composited Add over the ground.

**P1b Freeze capture** (same resolution, one extra texture)
- On snare trigger, copy P1 output into a hold texture; show it for one beat with opacity falling from 0.6 to 0 (linear over 1 beat), Lighten under the live echo.

**P2 Post** (output resolution)
- Bloom: threshold 0.7, intensity 0.6, radius about 1.5 % of frame height. Keep it small; big bloom fills the gaps between copies.
- Grain: monochrome, 3–5 % amplitude, re-seeded each frame, for the 35 mm feel.
- Black clamp: `out = max(out - 0.01, 0) / 0.99` so the LED floor is really off.

## Color scheme

| role | hex | use |
|---|---|---|
| base | #000000 | background, everything under the key |
| highlight | #FFFFFF | live copy (k = 0), always |
| near copies | #EDEBE3 | warm paper white, k = 1–3 in monochrome mode |
| accent A | #7FD6FF | ice cyan, middle copies in tempo-colour mode |
| accent B | #3B4CFF | deep blue, oldest copies in tempo-colour mode |
| shadow | #0B0E14 | ground layer tint, never brighter |

- Default is monochrome: every copy white, dimmed only by `decay^k`. This is the McLaren look.
- Tempo colour (variation 3): `hueSpread` > 0 maps copy age through a 3-stop ramp white → accent A → accent B. Per bar, rotate the ramp to a second set (white → #FFB36B amber → #FF3D6E red) or back; crossfade over 1 beat.
- LED walls: true black, so set black level high enough that the cloth reads 0. Keep the live copy at 100 % and the oldest copy no lower than about 12 % or it vanishes in the LED's low-bit range. Avoid full-white overlaps at large sizes (Lighten mode does this for free).

## Blending and compositing

- Inside the echo: Lighten (max) by default, because it is how step printing looks in a calm shot and it never clips. Add for the drop, where overlaps should flare. Screen sits between the two and is a good compromise for coloured copies.
- Echo over ground: Add. Black copies add nothing, so the ground shows only where there is no figure.
- Freeze layer: Lighten, 0–60 %.
- The ground and any other visuals must not be in the buffer. Only the keyed figure goes in.
- No feedback loop. If a softer tail is wanted, add one Trails/feedback stage after P1 with mix ≤ 0.3, never before the buffer.
- Post order on master: bloom → grain → black clamp. No chromatic aberration (it breaks the clean contour).

## Motion and timing

- Base delay: 1/16 note. Switch to 1/32 on fast passages (tight, almost continuous fan), 1/8 on slow passages (wide, clearly separate bodies).
- Open envelope per kick: attack 0 ms, release 250–450 ms, ease-out (exponential). Rest value 0.15–0.3 so a little echo stays between beats.
- Phrase arc over 32 bars: bars 1–8 copies 2, bars 9–16 copies 3–4, bars 17–24 copies 6, bars 25–32 copies 9–11, open rest value rising from 0.1 to 0.6.
- Break: release becomes long (2–4 s), copies drop to 1–2, delay to 1/8; the figure moves slowly and barely echoes. Stillness is the rest.
- Drop: on the first downbeat, open = 1, copies = 11, mode = Add for 1 bar, then back to Lighten. Or the fold-in: hold everything open during the riser and slam `open` to 0 on the downbeat so the whole chain collapses into one body.
- Hi-hats: each hit flickers the oldest two copies (opacity 100 → 40 % for 1 frame) for a stroboscopic shimmer, like Edgerton's multiflash ([Science Museum Group](https://collection.sciencemuseumgroup.org.uk/objects/co8246825/multiflash-photograph-of-a-golfers-swing)).
- Camera cuts: on every cut, flush the buffer (or set open = 0 for L frames) so two shots never mix.

## Parameters

| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|---|---|---|---|---|
| copies | 1–12 | 6 | how many bodies in the chain | KeyStep fader / encoder; phrase automation over 32 bars |
| delay | 1/32, 1/16, 1/8, 1/4 note | 1/16 | spacing in time between copies; locked to BPM | BeatStep Pro encoder, stepped; Resolume BPM sync |
| open | 0–1 | 0.25 rest, 1.0 on kick | fan open vs folded into one body | kick envelope (BeatStep Pro drum track gate); pad "fold" sets 0 |
| decay | 0.5–0.95 | 0.78 | how fast older copies fade | KeyStep mod strip or knob |
| black | 0.0–0.4 | 0.12 | key threshold; cleans cloth and spill | knob, set at soundcheck |
| hue spread | 0–1 | 0 | white chain vs coloured age ramp | knob; per-bar palette rotation by BPM |

Pads: fold (open = 0), reverse (oldest brightest), mirror (odd copies flipped), freeze (snare snapshot), mode toggle Lighten/Add.

## Build recipes

### Resolume Arena
- **Live source:** put the camera (or NDI/Spout input) on layer 2. Add a Wire effect "Stroboscopic Echo" (see below) as its only effect. Layer 2 blend mode Add, opacity 100 %. Layer 1: solid black or a dark slow clip, Normal.
- **Recorded clips, no custom effect:** copy the same clip to 4–8 layers. Start them with a BPM-synced offset (for example trigger each layer one 1/16 later, or move each clip's in point by k · d frames). Set each upper layer to Lighten, opacity `decay^k` (100, 78, 61, 47, 37, 29 %). Add a luma key effect on each so black is 0. This is the literal step-and-repeat printing, but `open` cannot be animated.
- Effect chain on the master: Bloom (threshold ~0.7, small radius), then a light grain, then Levels with black output 0 and input black 0.01.
- Dashboard: map copies, delay, open, decay, black and hue spread to the KeyStep / BeatStep Pro via MIDI shortcuts; tie open to a BPM-synced envelope or to an audio-analysis band (kick).
- An ISF effect could do P1 if it had a frame history, but buffered ISF passes are unreliable in Wire according to the Resolume forum ([thread](https://resolume.com/forum/viewtopic.php?p=104973)); build the buffer in Wire.

### Resolume Wire
- Input texture → P0 as a Shader/ISF node (luma, smoothstep key, gamma) → **Ring Buffer** node (size L = 96, 960×540).
- From the Ring Buffer, read frames with **Read** nodes, one per copy, index `k · d · open` frames back (compute d from the BPM input: `fps · 60 / BPM · 4 · note`). A **Sequence** of indices or a **Split** of the collection also works, as described for a variable step delay on the Resolume forum ([thread](https://resolume.com/forum/viewtopic.php?p=88114)).
- Each Read → **Multiply** by `decay^k` (and by the ramp colour) → combine with a chain of Lighten blends (or **Merge** in add mode for the hot look).
- Output → bloom/grain stays in Arena.
- Expose: copies, delay (enum), open, decay, black, knee, gamma, hue spread, mode, reverse, mirror, fold.
- Limit: build all 12 Read branches and gate unused ones with opacity 0 rather than rebuilding the patch.

### Unreal Engine 5.7
- **Source:** a mannequin (Control Rig or mocap) in an empty level with a black unlit backdrop and one rim light, or a Spout/NDI camera feed on a plane. A **SceneCaptureComponent2D** writes the figure into a render target (960×540, RTF R16f or RGBA8), capture source "Final Color (LDR)".
- **History:** an array of 96 render targets (or one atlas, 12×8 tiles). Each tick a Blueprint copies the capture into slot `head` with **Draw Material to Render Target**, then advances head.
- **Composite material** (post-process or UI material): 12 **TextureSampleParameter2D** inputs (set per tick by Blueprint to the right slot) or one atlas sample with computed UVs; each sample × `decay^k` × ramp colour; combine with **Max** nodes (Lighten) or **Add** plus a soft clip. k = 0 pure white.
- **Depth echo (variation 4):** instead of a flat composite, put each delayed slot on its own translucent, additive plane 40–80 cm behind the previous one and orbit a CineCamera, so the chain becomes a corridor.
- Post-process volume: Bloom intensity 0.5, threshold 1.0; exposure fixed (Manual), so the black stays black.
- Remote Control preset: expose copies, delay note, open, decay, black, hue spread, mode; map open to MIDI CC from the BeatStep Pro and/or OSC from Resolume.
- Output: Spout (or NDI) sender of the final viewport into Resolume, layer in Add mode.

### Godot
- **SubViewport A** runs P0 (key) as a CanvasItem shader on a TextureRect of the camera/video.
- **History:** keep the ring on the GPU. Each frame, copy SubViewport A's texture into layer `head` of a Texture2DArray (RenderingDevice texture copy, or a compute pass). Avoid reading back to CPU Images every frame (slow at 60 fps), and avoid a chain of L SubViewports (too heavy).
- **Composite:** a CanvasItem shader on a full-screen ColorRect samples the array with uniform `head`, loops k up to 12, max-combines.
- Uniforms: `copies`, `delay_frames`, `open`, `decay`, `black`, `hue_spread`, `mode`, `head`.
- Post: WorldEnvironment glow (Glow, intensity 0.6, HDR threshold 0.8) for the 2D canvas.
- Output to Resolume through a Spout addon if available on the platform, otherwise run as the final output.

## Audio reactivity

- **Kick (40–120 Hz):** onset over threshold (about +6 dB above a 1 s running average) triggers `open` → set value; attack 0 ms, release 300 ms. Debounce 120 ms.
- **Snare/clap (1–4 kHz transient):** onset triggers freeze capture, hold one beat.
- **Hi-hats (8–14 kHz):** each onset flickers the oldest 2 copies for one frame; continuous energy (attack 20 ms, release 150 ms) can add up to +2 copies.
- **Overall loudness (RMS, release 2 s):** slowly raises the open rest value 0.1 → 0.5 through a build; drops it in breaks.
- Use beat clock (BPM) for delay, not audio, so spacing stays on the grid even when the analysis wobbles.

## Performance tips

- Memory: 96 frames × 960×540 × R8 ≈ 50 MB; RGBA8 ≈ 200 MB; at 1920×1080 RGBA8 ≈ 800 MB. Store one channel at half resolution; the contour survives the upscale.
- P1 cost: N texture reads per pixel (≤ 12), trivial on any GPU. The buffer write is one copy per frame.
- Use a texture array or atlas, not dozens of separate layers/clips, when N > 6.
- Odd aspect ratios (ultra-wide LED strips): crop the source to a band around the figure before P0; a figure must take less than about 30 % of the frame width or the copies cannot separate.
- Lock the source and output frame rates (60/60). Dropped frames change the effective delay and copies jitter.
- Strobe and flicker: the hi-hat flicker should stay on old, dim copies; avoid full-frame flashes above 3 per second for safety.
- Source quality matters more than GPU: black cloth, side light, white or light clothing, no front fill. Bright busy footage turns the chain to grey mush.

## Further references

- [Pas de deux, Norman McLaren, 1968 (NFB, YouTube)](https://www.youtube.com/watch?v=WopqmACy5XI) — the reference film; watch how the copy count builds and folds.
- [Trails & Frame Delays in TouchDesigner (Derivative)](https://derivative.ca/community-post/tutorial/trails-frame-delays-touchdesigner-tutorial/64075) — Cache TOP route for crisp, separate delayed copies.
- [Wire Variable Step Delay with Composite Mode (Resolume forum)](https://resolume.com/forum/viewtopic.php?p=88114) — Ring Buffer, Read, Sequence, Split and Merge nodes for a stepped frame delay in Wire.
- [Marey, Chronophotograph of a Man on a Bicycle (NGA)](https://www.nga.gov/collection/art-object-page.125658.html) — the chronophotographic precursor: one figure repeated across a dark ground.
