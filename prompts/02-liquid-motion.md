# Liquid Motion

Tier S. Shapes melt into each other like lava lamp goo.

Paste this into Codex with GPT-6.3 Astra. Replace {IDEA} with your brand, product, message or scene.

```
Make a liquid motion piece for {IDEA}. Build it as one HTML page with CSS and GSAP (or Remotion if you prefer React), 1920x1080, 60 fps, about 8 seconds (480 frames), and render it to MP4.

LOOK
- Soft blobs that merge and split: draw circles, blur them and apply a contrast threshold (the gooey metaball trick in SVG or a shader).
- Palette: 3 bold colors on a light background, or candy gradients inside the blobs.
- Short words or an icon from {IDEA} appear inside the biggest blob.

MOTION
- Nothing moves in straight lines. Blobs travel on arcs and wobble with an elastic ease (elastic.out(1, 0.4)).
- Blobs stretch in the direction they move and squash when they stop.
- Every 2 seconds, everything melts into one big drop and splashes out into the next layout.
- Small satellite drops trail behind the big ones and catch up 6 frames late.

TRANSITIONS
- A drop grows to fill the whole frame, its color becomes the new background.
- End: all blobs pour into the shape of the logo or final word, then settle with a small jiggle.

Before you show me anything: watch the full render, not single frames. List anything that pops, stutters, moves at a flat robotic speed or lands off the beat, with timestamps, and fix the three worst.
```
