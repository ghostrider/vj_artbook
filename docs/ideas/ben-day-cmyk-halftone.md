---
tags:
  - look
  - print
  - halftone
  - pop-art
  - color
---

# Ben-Day CMYK Halftone Pop

> Any footage becomes a comic page blown up to wall size, built from four rotated screens of ink dots that swell, drift and snap back on the beat.

## The idea

Four dot screens, one each for cyan, magenta, yellow and black, sit on a sheet of paper. Each ink has its own grid at its own angle. Where the screens overlap they form small rosettes. The eye mixes the dots back into colour: skin becomes pink dot fields, shadows become dense black dots, sky becomes cyan dots with a yellow haze. On an LED wall everyone is up close, so the dots are what people see.

The look comes from print. The Ben-Day process was developed in 1879 and laid fine dot patterns over line art to print tints. True Ben-Day dots are equal in size and evenly spaced, while photographic halftone dots vary in size ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)). Cheap four-colour comics used the dots for shading and secondary colours: widely spaced magenta dots read as pink, and interleaved cyan and yellow dots read as green. Roy Lichtenstein made the dots a trademark in the early 1960s by enlarging them ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)).

On stage the grid gives a calm, mechanical rhythm that the music can disturb. The dots can swell on the kick, jump from newsprint grain to giant comic dots on the bar, and fall out of register before a drop. The design offers two styles to blend between. **Process** is the photographic halftone, where dot size follows the image. **Ben-Day** is the Lichtenstein look: flat primaries, equal-sized dots in the mid-tones and a thick black outline.

**Suits:** big shapes, faces, text and bold graphics. Busy wide shots turn to mush once the dots pass about 32 px. Dark footage prints mostly black dots, so lift the darks first.

## Origins and references

- **Benjamin Henry Day Jr., Ben-Day process, 1879.** Transparent sheets with dot patterns laid over line art, then photoengraved ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)). MoMA describes the dots as small coloured dots, typically cyan, magenta, yellow and black, that combine to create shading and colour ([MoMA](https://www.moma.org/collection/terms/ben-day-dots)).
- **William Fox Talbot, 1852, and Georg Meisenbach, 1882.** Talbot patented photographic "screens or veils". Meisenbach patented a commercially successful halftone "autotype" process in Germany ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)).
- **Roy Lichtenstein, *Whaam!*, 1963.** Magna acrylic and oil on canvas, at Tate Modern. It is based on a panel by Irv Novick from DC Comics' *All-American Men of War* no. 89 (February 1962). Lichtenstein applied the dots with a scrub brush and a handmade metal screen ([Wikipedia: Whaam!](https://en.wikipedia.org/wiki/Whaam!)). One commentator argues that he painted "Roy Lichtenstein dots", not true giant Ben-Day dots, because the dots he copied were comic-book printing dots that everyone then called Ben-Day ([Legion of Andy](https://legionofandy.com/2013/06/03/roy-lichtenstein-the-man-who-didnt-paint-benday-dots/)).
- **Spider-Verse, 2018 onwards.** The animated films and series use visible Ben Day dots in their illustration ([Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)).
- **Realtime tools.** Paper's HalftoneCMYK is a WebGL shader for retro print and risograph looks ([Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader)). "CMYK Halftone Dot Filter" by meatwithdreams is a TouchDesigner .tox from September 2024 ([Derivative](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288)).

## Visual language

- **Shape:** round, regular dots on a white or cream paper ground, plus bold black.
- **Colour:** saturated primaries that mix optically. Skin turns into pink dots, shadows into black dots.
- **Rhythm:** the grid and the screen angles give a calm, mechanical beat. Large dots read as comic pop art. Fine dots read as newsprint.
- **Charm:** plate misregistration (an offset between the inks), edge noise and paper tint add the cheap-print feel ([Derivative](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288)).
- **Cousins:** risograph, duotone, newspaper grey and gooey merged ink ([Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader)).
- **Motion:** something should always move: dot size, register or angle. A frozen grid at a fixed size looks like a filter preset.

## See it

- [Shades of Halftone, Maxime Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/) — step-by-step interactive halftone demos, including CMYK at four angles, moiré and gooey ink.
- [HalftoneCMYK shader, Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader) — retro print, riso and pop-art presets with live controls.
- [Comic book (halftone) shader, Alexander Ameye](http://ameye.dev/notes/halftone-shader/) — Unity shader graph breakdown of CMYK dots with rotation.
- [CMYK Halftone Dot Filter, TouchDesigner asset](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288) — .tox with angle, offset and noise controls.
- [Whaam!, Wikipedia](https://en.wikipedia.org/wiki/Whaam!) — the reference painting and its comic source.
- [Roy Lichtenstein, Allan's Canvas (YouTube)](https://www.youtube.com/watch?v=eYlJ7OOzW8Q) — overview of Lichtenstein's comic-based work.

## Code design

The effect is one multipass shader. Three rules hold it together. Inks only subtract, so nothing is brighter than the paper. Dot size is set in output pixels, never in normalised UV, so dots stay round on odd aspect ratios. Something is always moving.

The passes run in order, with no feedback:

1. **P0 Prefilter** at half resolution. Box blur to cell scale, then gamma, black lift and saturation. This stops dark footage printing as solid black and stops dots shimmering.
2. **P1 Edges** at half resolution. Sobel on luma, for the black outline in Ben-Day style.
3. **P2 Print** at full resolution. Separate into C, M, Y and K coverage with `k = 1 - max(r, g, b)` ([Ameye](http://ameye.dev/notes/halftone-shader/)). Draw each ink on its own rotated grid at 15°, 75°, 0° and 45° for C, M, Y and K ([Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/)). Dot radius follows the square root of coverage, so dot area tracks the ink. Search the 3×3 neighbour cells so big dots merge cleanly ([Paper](https://paper.design/blog/retro-print-cmyk-halftone-shader) samples about 36 cells for the same reason). Composite with Multiply onto the paper colour.
4. **P3 Ink spread**, optional. A sub-pixel blur and slight darkening where dots overlap.

The `style` control lerps coverages between Process and Ben-Day before the dots are drawn, so the dots morph instead of cross-fading two images. In Ben-Day style the image is posterised into a few flat inks, mid-tones get equal-sized dots, and a black outline is added.

Inks: cyan `#009FE3`, magenta `#E5007E`, yellow `#FFE600`, black `#1A1718`, on paper `#F4EEDC`. Alternative sets: Lichtenstein primaries, neon riso, newsprint mono, duotone. Swap them on a hard cut, never a cross-fade.

=== "Resolume Wire"
    Build the effect as a Wire patch and save it as an effect. Arena then loads it like a built-in one. Resolume runs ISF shaders inside Wire through the ISF node ([Resolume: ISF](https://resolume.com/support/en/isf)).

    - **Chain:** Input Texture, then ISF nodes P0, P1, P2 and optional P3, then a Mix node against the original input, then Output Texture. Alternatively, put all passes into one multipass ISF with half-size targets ([ISF multipass reference](https://docs.isf.video/ref_multipass.html)).
    - **Inputs:** floats `dot_size` (6–96), `pump`, `drift` (0–24), `spin`, `style`, `detune`, `ucr`, `gamma`, `black_lift`, `gooey`, `rough`, `line_px`, `mix`; bool `stagger`; colours `paper` and four inks. Resolume lists float, bool, colour and event inputs for ISF ([Resolume: ISF](https://resolume.com/support/en/isf)).
    - **Ink sets:** a selector node feeds five colour presets from an integer `ink_set`. Only `ink_set` is exposed to Arena.
    - **Time:** ISF `TIME` runs the drift LFOs. Spin and the dot dolly arrive as BPM-synced Arena parameters.
    - **Kick:** an exposed `kick` float, driven by audio FFT or OSC, scales the drift impulse and adds to `pump`.
    - **Fallback without Wire (rough):** two copies of the clip. The lower one gets a strong posterise and Hue Rotate to an ink colour. The upper one gets the built-in PolkaDot effect in Multiply ([Resolume effects reference 7.7](https://resolume.com/support/en/7.7/effects)). This gives a single-plate dot look, not the four-screen rosette.
=== "Unreal Engine 5.7"
    - **Post-process material:** domain Post Process, blendable location After Tonemapping, so bloom cannot glow on the dots. Source is `SceneTexture:PostProcessInput0`.
    - **Dot loop:** per plate, take `ScreenPosition` in pixels, rotate, add the plate offset, divide by `DotSize`, then `Floor` and `Frac`. Put the 3×3 neighbour loop in one Custom HLSL node with the four plates unrolled. 36 samples are unwieldy as a node graph.
    - **Parameters:** scalars (`DotSize`, `Pump`, `Drift`, `Spin`, `Style`, `Detune`, `UCR`, `Mix`) in a Material Parameter Collection `MPC_BenDay`, plus vector parameters for paper and inks.
    - **Remote Control:** expose the MPC values in a Remote Control Preset. Bind `DotSize`, `Drift` and `Style` to MIDI CC from the KeyStep, and `Pump` and `Spin` to OSC from Resolume or a beat detector.
    - **Output:** send over Spout to Resolume on one machine. Over NDI, send the clean render and print on the receiving side, because compression smears one-pixel dot edges.
    - **Niagara variant (a design idea, not a sourced technique):** render the scene into a Render Target, spawn one sprite grid per ink at its screen angle, and sample the target per particle. Set sprite size from the square root of coverage. Ink planes at slightly different depths give real parallax between the four screens on a camera dolly.
=== "GODOT"
    - **Setup:** a full-rect ColorRect on a top CanvasLayer with a `canvas_item` ShaderMaterial. Read the frame below through `hint_screen_texture` with `filter_linear_mipmap`, so `textureLod` at `log2(cell / 4)` gives the prefilter for free.
    - **Edges:** render the source in a half-size SubViewport with a second ColorRect shader doing the Sobel, and pass its ViewportTexture in as `edge_tex`.
    - **Video:** a VideoStreamPlayer inside the SubViewport, or a camera or NDI texture from a plugin if one exists for your platform.
    - **Uniforms:** `dot_size`, `pump`, `drift`, `spin`, `style`, `detune`, `ucr`, `gamma`, `black_lift`, `gooey`, `rough`, `stagger`, `line_px`, `mix`, `paper` and `ink_c/m/y/k` as `source_color`.
    - **Drive:** an `AudioEffectSpectrumAnalyzer` on the music bus for `pump` and `detune`, and `InputEventMIDI` for the KeyStep.

## On stage

**Place in the chain:** last, or last before a plain level trim. The print should come after every other effect. No bloom (ink does not glow), no chromatic aberration (misregistration already is the colour fringe), no film grain (the screen is the grain), no sharpen (it rings around dot edges). To layer it over other footage, set the printed layer to Multiply and the paper to pure white, so only the dots darken what is below. To print one element only (a face, a logo, text), apply it to that layer alone.

**Audio reactivity**

| Band | Drives | Feel |
|------|--------|------|
| Kick, 40–120 Hz | `pump` up to 0.6, and a drift impulse along each plate's direction | attack 5–10 ms, release 150–200 ms: dots swell toward solid ink and open again |
| Bass, slow envelope | `detune` on the magenta angle, 0–8° | moiré blooms as the angles leave their ideal spacing, then clears ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)) |
| Hi-hats, 6–12 kHz | `rough` and a one-frame flicker of `gooey` | keep it subtle, 16th hats get busy fast |
| Beat clock | `spin` +7.5° per beat, `dot_size` presets per bar, `ink_set` per phrase | via Arena BPM sync or the BeatStep Pro clock |

Let only one parameter react to the kick at full strength, pump or drift, or the dots turn to noise.

**MIDI mapping**

| Control | Parameter |
|---------|-----------|
| KeyStep 37 knob 1 | `dot_size`, 6–96 px |
| KeyStep 37 knob 2 | `spin` |
| KeyStep 37 pads or notes C1–E1 | `ink_set`, on phrase starts |
| Fader 1 | `drift`, snap to 0 on the drop by a MIDI note |
| Fader 2 | `style`, note-triggered cut to 1 on the drop |
| BeatStep Pro steps | stepped CC values for `dot_size` presets on the bar |
| BeatStep Pro drum gate | `pump` through OSC or MIDI CC |

**Arc of a set**

- **Dot dolly:** step `dot_size` through 8, 16, 32, 64 px on bar boundaries, easing out over half a beat, scaled around the frame centre like a camera pushing into a page.
- **Build:** raise `drift` from 1–4 px to 12–24 px over 4–8 bars. The print falls apart.
- **Drop:** on beat 1, drift snaps to 0, the cells jump to 48–64 px, `style` cuts to Ben-Day with outlines and the ink set cuts to Lichtenstein primaries. The register snap carries the hit.
- **Break:** newsprint mono, cells of 8–10 px, `style` 0, spin off, drift at 0.05 Hz. The image calms into a quiet newspaper photo.

**Tips**

- A dot needs at least 6 LED pixels per cell to read as round. On a 2.6 mm pitch wall at 3840×1080, start at 24 px and go up.
- The 0° yellow plate can beat against LED rows at small sizes. Set its angle to 7.5° or 90°, or enlarge the cell.
- Render at the wall's native resolution. Scaling after the print blurs or aliases the dots. In UE use `r.ScreenPercentage 100`.
- Do not send halftone over NDI or record it to DXV or HAP. Send the clean source and print on the playback side.
- Keep the paper at 85–90 % brightness on LED walls. Full white is a lot of light.
- Do not park `mix` below 40 %. It looks like a broken filter, so ramp through it in half a beat.
- Ease `dot_size` between integer sizes. Non-integer jumps every frame make the dots crawl.

## Variations

1. **Dot-size dolly:** a beat-synced grid scale that jumps from newsprint to giant dots, as if zooming in on a comic page.
2. **Plate drift:** each ink has its own slow LFO for offset, so the print misregisters and registers again on the drop.
3. **Ink swap:** replace C, M, Y and K with custom palettes (neon, riso fluo, duotone), triggered per scene.
4. **Shape change:** square, line or ring cells, or gooey merged ink on the bass ([Heckel](https://blog.maximeheckel.com/posts/shades-of-halftone/)).
5. **Dots as geometry:** feed the cell grid into Unreal Niagara so the dots become real particles in 3D. A design idea, not a sourced technique.

## Did you know?

- Talbot proposed halftone screens in 1852, 27 years before Ben Day ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone), [Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)).
- *Whaam!* is based on a single comic panel by Irv Novick ([Wikipedia: Whaam!](https://en.wikipedia.org/wiki/Whaam!)).
- Lichtenstein used a handmade metal screen and a scrub brush for his dots ([Wikipedia: Whaam!](https://en.wikipedia.org/wiki/Whaam!)).
- Rotating the colour screens against each other cuts moiré and forms rosettes. Some angle choices can make colours look dimmer ([Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)).

## Sources

- [Wikipedia: Ben Day process](https://en.wikipedia.org/wiki/Ben_Day_process)
- [Wikipedia: Halftone](https://en.wikipedia.org/wiki/Halftone)
- [Wikipedia: Whaam!](https://en.wikipedia.org/wiki/Whaam!)
- [MoMA: Ben-Day dots](https://www.moma.org/collection/terms/ben-day-dots)
- [Legion of Andy](https://legionofandy.com/2013/06/03/roy-lichtenstein-the-man-who-didnt-paint-benday-dots/)
- [Ameye: halftone shader](http://ameye.dev/notes/halftone-shader/)
- [Heckel: Shades of Halftone](https://blog.maximeheckel.com/posts/shades-of-halftone/)
- [Paper: HalftoneCMYK](https://paper.design/blog/retro-print-cmyk-halftone-shader)
- [Derivative: CMYK Halftone Dot Filter](https://derivative.ca/community-post/asset/cmyk-halftone-dot-filter/70288)
- [YouTube: Allan's Canvas](https://www.youtube.com/watch?v=eYlJ7OOzW8Q)
- [WebGL halftone shader tutorial (Linköping University)](https://itn-web.it.liu.se/~stegu76/webglshadertutorial/shadertutorial.html)
- [Resolume: ISF](https://resolume.com/support/en/isf)
- [Resolume effects reference 7.7](https://resolume.com/support/en/7.7/effects)
- [ISF multipass reference](https://docs.isf.video/ref_multipass.html)
