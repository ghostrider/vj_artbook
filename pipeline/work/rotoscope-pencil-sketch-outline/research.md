# Rotoscope Pencil-Sketch Outline — research

## Origin
Rotoscoping means tracing over live-action film, frame by frame. Max Fleischer filed the patent in December 1915; US patent 1,242,674, "Method of producing moving-picture cartoons", was issued on 9 October 1917 ([Wikipedia](https://en.wikipedia.org/wiki/Rotoscoping), [Fleischer Studios](https://fleischerstudios.com/rotoscope)). His first films with it starred Koko the Clown in the *Out of the Inkwell* series, made around 1918 to 1921 ([Fleischer Studios](https://fleischerstudios.com/rotoscope)). Disney used it for the human figures in *Snow White* (1937), and Ralph Bakshi used it heavily in *Wizards* (1977) and *The Lord of the Rings* (1978) ([Wikipedia](https://en.wikipedia.org/wiki/Rotoscoping)).

The "pencil-sketch" pop look comes from a-ha's "Take On Me" (1985): the live-action part was directed by Steve Barron, and Michael Patterson and Candace Reckinger did the animation ([Animation Magazine](https://animationmagazine.net/2022/04/take-on-me-revisiting-the-making-of-a-has-trailblazing-animated-music-video)). The digital version of the look came from Bob Sabiston's Rotoshop (1997), used in Richard Linklater's *Waking Life* (2001) and *A Scanner Darkly* (2006) ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)).

## Key works and artists
- **"Take On Me", a-ha, 1985.** Live action blended with pencil-style animation, in a love story where the singer is pulled into a comic ([Rolling Stone](https://www.rollingstone.com/music/music-news/a-ha-remaster-4k-take-on-me-music-video-931947/)). Patterson drew all the animation. The animation took about 16 weeks, was shot "in camera" with no computers, and Reckinger hand-cut over 900 paper windows ([Animation Magazine](https://animationmagazine.net/2022/04/take-on-me-revisiting-the-making-of-a-has-trailblazing-animated-music-video)). Filming the band took two days ([Mental Floss](https://www.mentalfloss.com/article/641682/a-ha-take-on-me-music-video)). It won an MTV VMA for Best Special Effects ([Befores & Afters](https://beforesandafters.com/2020/02/20/a-has-rotoscoped-1985-music-video-for-take-on-me-has-been-watched-a-lot)).
- **Out of the Inkwell, Max Fleischer, c. 1918-21.** The original rotoscope: frames projected onto the back of a glass panel and traced on paper ([Fleischer Studios](https://fleischerstudios.com/rotoscope)).
- **Waking Life, Richard Linklater with Bob Sabiston, 2001.** Digital video shot first, then a team of artists animated over it with Sabiston's software, giving a shimmering, wobbling look ([AWN](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)).
- **A Scanner Darkly, Linklater, 2006.** Sabiston was Head of Animation and heavily modified Rotoshop for the film ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)).
- **Snack and Drink, Bob Sabiston and Tommy Pallotta, 1999.** Short film now in the MoMA video collection ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)).

## How it works
Classic rotoscoping: each film frame is projected, and an artist traces it by hand. No two traces are identical, so the lines tremble from frame to frame. Rotoshop automates the in-betweens. Artists draw shapes and lines on key frames and the software interpolates them across the video ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)). The AWN article credits the "jittery wobble" to the imperfect link between eye, hand and drawing surface. It adds that animators let facial features drift on separate planes ([AWN](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)).

A live shader can fake this look. A Sobel edge pass on luma finds outlines, and a normal-based pass adds detail inside objects. Noise-scaled shading gives stippled squiggles, and a smooth noise texture offsets the sampling position so lines look hand-drawn ([Codrops pencil effect](https://tympanus.net/codrops/2022/11/29/sketchy-pencil-effect-with-three-js-post-processing/)). Time-based jitter at a low frame rate is not covered by that tutorial. It is a design idea for the chapter.

## Visual language
- Dark, slightly offset outlines on pale paper, with hatching or stipple only on curved or shaded areas.
- Lines that wobble and "boil" from frame to frame.
- Flat colour fills that may not match the outline, or colour held back for a single moment, such as the reveal.
- The "liquid" feel of Waking Life: facial features sway, with eyes dominant and breaking the face outline ([AWN](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)).
- Contrast between the drawn world and the photographic one. In "Take On Me" the crossing from one to the other is the story.

## Live potential
- **Kick:** a jitter burst, or a step in line weight or displacement amplitude.
- **Hi-hats:** a pulse of paper-grain or hatching density, or a re-seed of the line noise.
- **BPM:** quantise the boil rate to a note division, for example a new "drawing" every 1/8 or 1/16, held at 8-12 fps.
- **Faders:** line weight, jitter amount, jitter rate, fill amount, hatching density, and a sketch-to-photo crossfade.
- **Layering:** run it on a camera or clip layer and mix it with the original in Resolume. Use a transparent-background version (lines only) over other generative visuals. Feed one layer's edges into the next.
- **Boring on a big screen:** a constant, uniform wobble on a static shot. Fix it by changing density and fill over time, and by having the photo break through the lines on accents.

## Variations
1. **Reveal wipe.** A drawn "hand" or mask edge sweeps across the frame on a snare. Sketch on one side and photo on the other, as in the video's world-crossing.
2. **Drifting features.** Offset the edge layer per region (high-detail areas vs. low), so the lines slide off the shapes in the Waking Life manner.
3. **Colour held back.** Line art in black and white, with colour fill released only on the drop.
4. **Paper stack.** Paper grain, pencil-smudge and hatching layers, each with its own fader and noise seed.
5. **Source swap.** Use the same look on a UE5 Niagara scene or a TouchDesigner feed through Spout, so generative material looks hand-drawn.

## Facts
- Fleischer filmed at 16 frames per second, so each second of animation needed 16 drawings ([Fleischer Studios](https://fleischerstudios.com/rotoscope)).
- Rotoshop was written in 1997 for an MTV animation contest ([Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)).
- Linklater is described as the first director to use digital rotoscoping across a whole feature ([Wikipedia: Rotoscoping](https://en.wikipedia.org/wiki/Rotoscoping)).
- "Take On Me" has two versions: a 1984 video and the 1985 video made for the *Hunting High and Low* album. The 4K remaster was made from the original 35mm film ([Rolling Stone](https://www.rollingstone.com/music/music-news/a-ha-remaster-4k-take-on-me-music-video-931947/)).
- The video received 11 VMA nominations and won eight ([Mental Floss](https://www.mentalfloss.com/article/641682/a-ha-take-on-me-music-video)).
- Ralph Bakshi turned to rotoscoping on *Wizards* after the studio refused a $50,000 budget increase ([Wikipedia: Rotoscoping](https://en.wikipedia.org/wiki/Rotoscoping)).

## Visual references
- [Codrops: Sketchy pencil effect](https://tympanus.net/codrops/2022/11/29/sketchy-pencil-effect-with-three-js-post-processing/) — tutorial for a real-time pencil outline shader with wobble and stipple, with images of the result.
- [AWN: Waking Life and Liquid Caricature](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature) — description of the wobbling, shimmering rotoscope look in Waking Life.
- [Open Culture: Waking Life clips](https://www.openculture.com/2014/12/richard-linklaters-waking-life.html) — page embedding several Waking Life clips (YouTube and Vimeo).
- [Rolling Stone: Take On Me 4K remaster](https://www.rollingstone.com/music/music-news/a-ha-remaster-4k-take-on-me-music-video-931947/) — article on the remastered video, with the official video embedded.

## Lead image
NONE. I could not open a free-licence Commons file page (the Commons API and file pages were blocked in this session), and I found no Unsplash or Pexels photo that I confirmed shows the pencil-outline look.

## Quotation images
none

## Sources
- [Animation Magazine: Take On Me making-of](https://animationmagazine.net/2022/04/take-on-me-revisiting-the-making-of-a-has-trailblazing-animated-music-video)
- [Befores & Afters: Take On Me](https://beforesandafters.com/2020/02/20/a-has-rotoscoped-1985-music-video-for-take-on-me-has-been-watched-a-lot)
- [Mental Floss: Take On Me video](https://www.mentalfloss.com/article/641682/a-ha-take-on-me-music-video)
- [Rolling Stone: 4K remaster](https://www.rollingstone.com/music/music-news/a-ha-remaster-4k-take-on-me-music-video-931947/)
- [Fleischer Studios: 100 years of rotoscoping](https://fleischerstudios.com/rotoscope)
- [Wikipedia: Rotoscoping](https://en.wikipedia.org/wiki/Rotoscoping)
- [Wikipedia: Bob Sabiston](https://en.wikipedia.org/wiki/Bob_Sabiston)
- [AWN: Waking Life and Liquid Caricature](https://www.awn.com/print/animationworld/waking-life-and-liquid-caricature)
- [Codrops: Sketchy pencil effect](https://tympanus.net/codrops/2022/11/29/sketchy-pencil-effect-with-three-js-post-processing/)
- [Open Culture: Waking Life](https://www.openculture.com/2014/12/richard-linklaters-waking-life.html)
