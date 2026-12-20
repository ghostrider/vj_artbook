# Anaglyph Red-Cyan 3D — design

## Look
A dark stage with sharp, high-contrast shapes (line art, particles, wireframes, tunnels, footage cut out against black), each edge doubled: a red ghost on one side and a cyan ghost on the other. With cheap red-cyan paper glasses the audience sees depth. Near objects float in front of the wall, the background sinks behind it, and on every kick the image jumps toward the viewer and settles back over half a beat. Without glasses it reads as a deliberate misregistered print or a strong chromatic split, a flat graphic look of its own. The mood is retro-futurist: 1953 3D comic meets the Venetian Snares and Eyesberg live set ([Vimeo](https://vimeo.com/163786797)), where organic and mechanical forms leave the screen. As in Blake Williams' shorts, the format's flaws (red/blue, ghosting) can be part of the subject ([Cinema Scope](https://cinema-scope.com/cinema-scope-magazine/sightsurf-and-brainwave-blake-williams-prototype/)).

## Layer stack
| # | layer | content / technique | blend mode | opacity | notes |
|---|-------|---------------------|-----------|---------|-------|
| 1 | Background | solid #000000, or very dark grey #0A0A0A | Normal | 100 % | Black is what gives depth. A bright background kills the effect. |
| 2 | Source | any mix: footage, generator, particles, or a live Spout input from UE | Normal | 100 % | Best with clear foreground and background separation and luminance contrast. |
| 3 | Pre-grade | desaturate to 0–60 % saturation, pull reds down, lift contrast (black point 0.05, gamma 0.9) | effect on layer 2 | 100 % | Saturated red material ghosts badly and causes retinal rivalry. |
| 4 | Depth source | luminance of layer 3 (default), an audio-band mask, or a real depth pass from UE/TD over Spout | hidden, feeds pass B | — | Bright = near, dark = far. Blur 4–8 px so edges do not tear. |
| 5 | Left view (red) | layer 3 shifted by `+shift(x)`, red channel only | Add | 100 % | Seen by the left eye through the red filter. |
| 6 | Right view (cyan) | layer 3 shifted by `-shift(x)`, green + blue channels only | Add | 100 % | Seen by the right eye through the cyan filter. |
| 7 | Dry / wet | original layer 3 vs anaglyph result | Crossfade (Alpha) | 0–100 % | Fader 8: 2D to 3D. |
| 8 | Post | slight Gaussian blur on the depth only (never on the final image), optional grain 2–4 % | — | — | No bloom: bloom adds red and cyan to the other eye's channel, which shows up as ghosting. |

## Techniques

**1. Channel-split anaglyph (the core)**
1. Make two views of the same image, L and R.
2. Output `R_out = L.r`, `G_out = R.g`, `B_out = R.b`. This is the colour anaglyph. Each filter passes only its own view ([HandWiki](https://handwiki.org/wiki/Anaglyph_3D)).
3. To reduce ghosting and rivalry, convert both views to luma first (`y = 0.299 r + 0.587 g + 0.114 b`) and output `(yL, yR, yR)`. This is the grey anaglyph: least ghosting, no colour.
4. Half-colour mode, the stage default: red output = luma of L, green and blue = R's own g and b. It keeps some colour while avoiding pure-red flicker.
5. Optional best quality: Eric Dubois' least-squares projection, which uses 3×3 matrices per eye plus clamping and is tuned to the glasses' filter spectra ([Dubois anaglyph page](https://www.site.uottawa.ca/~edubois/anaglyph)). p5.anaglyph implements it with colour matrices ([GitHub](https://www.github.com/jdeboi/p5.anaglyph)). Use it as a fourth "Mode" option. Take the matrix values from the paper or an existing implementation rather than tuning them by eye.

**2. Constant parallax (the cheapest pop)**
1. Shift the whole L view horizontally by `+p/2` and the R view by `-p/2` pixels.
2. Sign convention (red on the left eye): when the red copy sits to the **right** of the cyan copy (crossed disparity), the image floats **in front of** the screen. When red sits to the left (uncrossed), it sinks **behind** it.
3. `p` is the stage knob "Depth". The kick envelope is added to it.
4. On its own this only moves the whole flat plane, so it gets dull. Use it for punches, not as the base look.

**3. Depth-map parallax (real relief from 2D)**
1. Depth `d` in 0..1 from luminance (blurred), or from a real depth pass.
2. `shift(x) = (d - convergence) * depth * 0.5`. Here `convergence` (0..1) picks which depth sits at screen level, and `depth` is the maximum parallax in pixels.
3. Gather sampling: `L = src(uv.x - shift/width)`, `R = src(uv.x + shift/width)`. The sign makes bright pixels cross, so they pop forward.
4. Gather sampling stretches pixels at depth edges. That is acceptable at under ~20 px. Blurring the depth map hides the tearing.
5. Convergence driven slowly by the bass or an LFO (see Motion) swings the whole scene through the screen plane.

**4. Time-delay parallax (Variation, after Blake Williams' *Baby Blue*)**
1. R view = current frame. L view = the frame from N frames ago (N = 1–6) ([Grasshopper Film](https://store.grasshopperfilm.com/3d-shorts-williams.html)).
2. With horizontal camera motion or horizontally moving content, the delay produces a real disparity. Depth direction flips with the direction of motion.
3. A ring buffer of 8 frames at output resolution. N goes on a knob.
4. Works only on footage that pans or tracks sideways. On static content it shows as a colour trail, which is a good glasses-free look in itself.

**5. True stereo render (UE5 / Godot)**
1. Two cameras, offset along their local X axis by ±IOD/2, parallel. Convergence comes from a horizontal image shift of `±convergence px` in the composite, not from toeing the cameras in (toe-in causes vertical disparity at the image corners).
2. Render each to its own target, then composite as in Technique 1.
3. IOD is scene-scale dependent. Start at 1/30 of the distance to the nearest object.

## Shaders
Render order: A → B → C. Everything runs at output resolution unless noted.

**Pass A — Pre-grade + depth** (full res, can share a texture with C)
- Inputs: `src` texture; uniforms `saturation` (0–1), `redCut` (0–1), `depthBlur` (px), `depthSource` (luma / audio mask / external).
- Per pixel: (1) grade: `col = mix(luma, col, saturation)`, `col.r *= 1 - redCut * 0.5`; (2) contrast: `col = (col - 0.05) / 0.95`, clamp; (3) depth `d = luma(col)` or the external depth texture's red channel.
- Output: graded RGB plus depth in alpha (or a separate R8 target). Blur the depth separably with a 9-tap Gaussian at half resolution, then upsample bilinearly. This is about 2 cheap passes.

**Pass B — Stereo views + anaglyph combine** (full res)
- Inputs: pass A output, the blurred depth, optional `delayTex` (ring buffer frame N); uniforms `depth` (0–40 px), `convergence` (0–1), `kick` (0–1 envelope), `mode` (0 colour, 1 half-colour, 2 grey, 3 Dubois), `swap` (0/1), `jitterY` (0–3 px), `pairColor` (0 red-cyan, 1 amber-blue, 2 green-magenta).
- Per pixel:
  1. `p = depth + kick * punch` (pixels). `shift = (d(uv) - convergence) * p * 0.5`, where `d` is read at the centre pixel. Good enough at these offsets.
  2. `uvL = uv - (shift / width, 0)`, `uvR = uv + (shift / width, jitterY / height)`. Hi-hat jitter goes on one eye only, vertically. It deliberately breaks fusion for a glitch.
  3. Sample L and R from pass A (or L from `delayTex` in time-delay mode).
  4. Combine according to `mode` (see Technique 1). If `swap` = 1, exchange L and R before combining, for glasses worn the wrong way round or for a deliberate inside-out depth effect.
  5. Colour pairs: red-cyan output = (L→R channel, R→GB). Amber-blue and green-magenta are glasses-free palette variants (the ColorCode 3-D pairing is amber/blue, [HandWiki](https://handwiki.org/wiki/Anaglyph_3D)). Map L to the first colour's channels and R to the second's.
- Output: RGB anaglyph.

**Pass C — Dry/wet + output**
- Inputs: pass A graded image, pass B anaglyph; uniform `wet` (0–1).
- Per pixel: `out = mix(gradedSrc, anaglyph, wet)`, then clamp to 0..1. No tone mapping after this point, because it mixes the channels.
- Output: the final frame to Spout, NDI or the output.

**Time-delay buffer** (only in mode 4): a ring buffer of 8 RGBA8 textures at output resolution, written after pass A each frame. In Wire or TouchDesigner a cache or delay node does this; in UE use a render-target array or a chain of render targets. About 8 × 8 MB at 1080p.

## Color scheme
| role | hex | notes |
|------|-----|-------|
| base / black | #000000 | Background, at least 70 % of the frame area. |
| left eye | #FF0000 | Pure red, the left view's only channel. |
| right eye | #00FFFF | Pure cyan, the right view's green and blue. |
| highlight (fused) | #FFFFFF | Where L and R coincide (screen depth), the image is white or neutral. |
| shadow fringe | #3A0000 / #003A3A | Low-level fringes from the blurred depth. Keep them, they read as depth cues. |
| alt pair A | #FFB000 / #0040FF | Amber / blue, a warmer glasses-free variant. |
| alt pair B | #00FF00 / #FF00FF | Green / magenta, an acid variant. |

- Mapping: there is no ramp. Colour comes only from the channel split. Any palette in the source is reduced through `saturation` (default 0.3).
- Over time: stay in red-cyan when the audience wears glasses. Use the colour-pair swaps only in glasses-free sections, switched on phrase boundaries (16 bars).
- Black level: keep true black (0). Raised blacks turn into a visible red or cyan haze in both eyes. On LED walls, check that the processor's black is not lifted and that the colour temperature is not shifted. Warm white balance tints the cyan.
- Contrast: peak luma in source objects 0.8–0.9, not 1.0, to limit the filter leakage that causes ghosting. Avoid large areas of saturated red in the source (skin, red lights): they show up in one eye only.

## Blending and compositing
- L and R views are combined with **Add** (each holds disjoint channels, so Add is lossless). Never use Screen or Normal here. Screen softens the channel separation.
- In a layer-based build (Resolume without a custom effect), channel isolation is done by **Multiply** with a solid colour: the view multiplied by #FF0000 keeps red only, the view multiplied by #00FFFF keeps green and blue. The two groups are then added.
- Masks: none needed. An optional luma key on the source removes grey backgrounds and gives the cleanest depth.
- Feedback: none by default. Feedback trails duplicate the fringes and destroy fusion. In glasses-free mode, a 20–40 % feedback with a slight zoom is fine as a variation.
- Post chain, in order: (1) depth blur only, (2) anaglyph combine, (3) dry/wet, (4) optional film grain at 2–4 % mono (identical in all channels, so no false disparity). No bloom, no chromatic aberration (it would fight the real disparity), no sharpen after the combine.

## Motion and timing
- **Base depth:** 8–16 px at 1080p (see Performance for physical limits), constant for a section.
- **Kick punch:** `kick` envelope with attack 0 ms (instant), release 150–250 ms, exponential ease-out. It adds `punch` = +6 to +14 px of crossed parallax, so the image jumps forward and settles.
- **Bar LFO:** convergence goes from 0.3 to 0.7 with a sine, one cycle per bar (or 2 bars at under 110 BPM). The scene breathes through the screen plane.
- **Hi-hat glitch:** `jitterY` 1–3 px for one frame on the right eye, at most every 1/16. Only in busy sections, it is tiring.
- **Build-up:** ramp `depth` from 8 to 24 px over the last 8 bars and lower `saturation` toward 0 (grey anaglyph) for maximum depth clarity.
- **Drop:** hard cut to the full depth-map mode with `punch` at maximum. Then hold the convergence at 0.5 for 4 bars, so eyes can fuse before the LFO resumes.
- **Break:** `wet` to 0.3–0.5 (soft 2D), or switch to glasses-free mode: amber/blue pair, constant parallax of 20–30 px as a graphic split, slow drift of ±10 px per 4 bars.
- Avoid changing the sign of the parallax faster than about 2 Hz. Fast in/out swings are what makes people take the glasses off.

## Parameters
| name | range | default | what it does on stage | suggested MIDI/BPM mapping |
|------|-------|---------|----------------------|----------------------------|
| depth | 0–40 px | 12 | Maximum parallax: how far things pop out or sink | KeyStep 37 knob 1 (CC) |
| convergence | 0–1 | 0.5 | Which brightness sits at screen level; moves the whole scene in or out | knob 2, plus a 1-bar sine LFO (BPM sync) with LFO depth on knob 3 |
| punch | 0–20 px | 10 | Extra forward pop per kick | BeatStep Pro drum track kick → note-on triggers the envelope; amount on knob 4 |
| colour | 0–1 | 0.3 | Saturation before the split: 0 = grey anaglyph (cleanest), 1 = full colour (more ghosting) | knob 5 |
| mode | colour / half / grey / delay / pair swap | half | Anaglyph method or variation | KeyStep pads or notes C2–E2 as radio buttons |
| wet | 0–1 | 1 | 2D to anaglyph crossfade | fader, or the KeyStep mod strip |

## Build recipes

### Resolume Arena
**Layer-only build (no custom code):**
1. Layer group "L": the source clip (or a Layer Router of the mix) with a **Transform** effect, Position X = +p/2. Above it in the group, a **Solid Color** source set to #FF0000 in blend mode **Multiply**.
2. Layer group "R": the same source with **Transform** Position X = −p/2, and a Solid Color #00FFFF on top in **Multiply**.
3. Set group R's blend mode to **Add** over group L, on a black composition background.
4. Map `p` to both Transform Position X parameters with opposite signs (one MIDI CC, one inverted range). Add the kick via the clip's audio or BPM-synced envelope on the same parameter.
5. Grade before the split: a **Hue Saturation** effect (or equivalent) on the source, saturation about 30 %.
- This build only does constant parallax (Technique 2). Depth-map and time-delay modes need the custom effect.

**Custom effect build (recommended):** build passes A–C as a Wire patch (see below) and export it as an Arena effect. Put it on the composition as the last effect, with the parameters above published. Resolume's effect parameters can be driven over OSC or the [REST API](https://resolume.com/docs/restapi/) from a sequencer or from UE.

### Resolume Wire
Node outline (check the exact node names in Wire's node browser, they differ between versions):
1. **Effect input texture** → **shader node A** (pre-grade + luma depth, in alpha). Wire can load ISF shaders, so passes A–C can be written as ISF and loaded here.
2. A → **Blur** node (Gaussian, radius = `depthBlur`) on a copy, for the depth.
3. A + blurred depth + **audio analysis / envelope** output (kick band → envelope with release 200 ms) → **shader node B** (stereo views + combine).
4. For time-delay mode: A → a frame-buffer or delay node with 8 frames → B's `delayTex` input; a Select/Switch node chooses by `mode`.
5. B + A → **Mix / Crossfade** node (`wet`) → **effect output**.
6. Publish as effect parameters: depth, convergence, punch, colour, mode, wet, swap, LFO depth. Connect an **LFO** node (BPM-synced, sine, 1 bar) to convergence through an Add node.

### Unreal Engine 5.7
True stereo render (Technique 5):
1. Blueprint actor `BP_AnaglyphRig`: a parent Scene Component carrying the main CineCamera, plus two **SceneCaptureComponent2D** children at local Y = ±IOD/2 (UE's right axis), same FOV as the camera. Capture Source = Final Color (LDR) in RGB. Each writes to a **Texture Render Target 2D** (RT_Left, RT_Right) at output resolution, RGBA8.
2. Composite material `M_Anaglyph` (Material Domain: User Interface, or Post Process with Blendable Location After Tonemapping): two **TextureSample** nodes (RT_Left, RT_Right). The UV for each is TexCoord + (±convergence / width, 0) via Append and Add. **ComponentMask** R from Left, GB from Right, combined with **AppendVector**. Desaturation through the **Desaturation** node with fraction = 1 − colour. A **Lerp** for wet.
3. Kick punch: add `punch * kick` to the IOD (moves the capture components each tick) or, cheaper, to the convergence shift in the material.
4. Parameters in a **Material Parameter Collection** `MPC_Anaglyph` (IOD, Convergence, Colour, Wet, Swap). Blueprint variables on `BP_AnaglyphRig` write to the MPC on Tick. Expose these variables in a **Remote Control Preset** and bind them to MIDI CCs (KeyStep) and OSC addresses (e.g. `/anaglyph/depth`).
5. Niagara content works especially well: a GPU sprite or ribbon system spread in depth (Spawn Burst Instantaneous, 20k particles in a box 0–3000 units deep, Curl Noise Force), on a black sky.
6. Output: draw the material fullscreen in a UMG widget, or let the post process run on the main camera, then send it with the Spout or NDI output plugin to Resolume. Alternative: send RT_Left and RT_Right as two separate Spout senders and do the combine in Resolume, so Resolume keeps the depth knobs.
- Cost: two extra scene captures, about 2× the scene render cost. Lower the capture resolution to 75 % if needed. The anaglyph itself is negligible.

### Godot
1. 2D treatment: a **ColorRect** (full rect) over a **TextureRect** or **SubViewport** source, with a CanvasItem shader reading `screen_texture` (hint_screen_texture) and doing passes A–C in one shader. Depth from the luma of a mipmapped sample (`textureLod` at LOD 2–3 is a cheap blur).
2. True stereo: two **SubViewport** nodes (Update Mode Always, size = window size), each with a **Camera3D** sharing a **World3D** with the main scene (`world_3d` set to the same resource), offset ±IOD/2 on local X. Read them through **ViewportTexture** uniforms in the composite shader.
3. Time delay: an array of 8 SubViewports is heavy. Instead, copy the frame into a ring of `ImageTexture`s from script, or skip this mode in Godot.
4. Uniforms to expose: `depth`, `convergence`, `punch`, `kick`, `colour`, `mode`, `wet`, `swap`. Drive `kick` from an **AudioEffectSpectrumAnalyzer** on the music bus (40–120 Hz band), and the MIDI CCs via `InputEventMIDI`.

## Audio reactivity
| band | drives | smoothing | threshold |
|------|--------|-----------|-----------|
| kick, 40–120 Hz | `punch` envelope (forward pop) | attack 0 ms, release 150–250 ms | trigger at peak above 0.6 of the running max, retrigger at most every 1/8 note |
| sub / bass, 30–80 Hz RMS | slow convergence offset ±0.1 on top of the LFO | attack 300 ms, release 800 ms | none, continuous |
| low mids, 200–800 Hz | the depth-map gain (so loud passages gain relief) | attack 100 ms, release 400 ms | clamp to +50 % of the base depth |
| hats, 6–12 kHz | `jitterY` one-frame spikes, 1–3 px | attack 0, release 1 frame | above 0.7, only when a "glitch" toggle is on |
- Never drive parallax from fast, noisy bands without smoothing. Disparity that flickers frame by frame cannot be fused and quickly causes eye strain.
- With the BeatStep Pro, sending a kick note from the drum sequencer is more reliable than audio detection.

## Performance tips
- GPU cost: the 2D treatment is 3 light passes (about 0.3 ms at 1080p, under 1 ms at 4K). The true stereo render doubles the scene cost. The time-delay buffer costs memory (8 frames, about 66 MB at 1080p, 265 MB at 4K RGBA8).
- **Physical parallax limit:** uncrossed (behind-screen) disparity must never exceed the viewers' eye distance on the physical surface, about 65 mm, or their eyes must diverge. In pixels, max behind = 65 mm / pixel pitch. At a 3.9 mm pitch that is about 16 px. At 2.6 mm, about 25 px. On a projector this depends on the image width: for 1920 px across 8 m, about 15 px. Crossed (in front) disparity may be larger, but keep it under about 3 % of the image width and test from the front row.
- Big walls and wide aspect ratios: the parallax is in **pixels**, so it scales with the canvas, not the physical size. Set `depth` per venue from the pitch and do not copy presets between walls.
- Odd mappings (rotated or split LED sections, ceilings): disparity must stay horizontal in the audience's view. A rotated section turns horizontal disparity into vertical, which cannot be fused. Apply the anaglyph after mapping orientation, or disable it on such slices.
- LED processors with a strong colour correction or low-bit dimming at low brightness push faint fringes into one channel unevenly. Test at show brightness.
- Glasses: test with the actual glasses you hand out (red on the left eye is the convention). Provide a glasses-free section in every set, because many people will not wear them.
- Gather sampling at large offsets shows "rubber" edges. Keep depth-map parallax under about 20 px at 1080p and blur the depth.

## Further references
- [HandWiki: Anaglyph 3D](https://handwiki.org/wiki/Anaglyph_3D): principle, history, drawbacks (ghosting, rivalry), colour-pair variants.
- [Eric Dubois: Dubois anaglyph resources](https://www.site.uottawa.ca/~edubois/anaglyph): least-squares projection method, paper, and a list of software implementing it.
- [p5.anaglyph by Jenna deBoisblanc (GitHub)](https://www.github.com/jdeboi/p5.anaglyph): a creative-coding library using Dubois colour matrices, a readable reference for the matrix mode.
- [Venetian Snares & Eyesberg Live 3D Visual Set (Vimeo)](https://vimeo.com/163786797): live anaglyph VJ set, the closest reference for stage use.
