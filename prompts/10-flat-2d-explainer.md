# Flat 2D Explainer

Tier B. The clean cartoon style every startup video uses.

Paste this into Codex with GPT-6.3 Astra. Replace {IDEA} with your brand, product, message or scene.

```
Make a flat 2D explainer for {IDEA}. Plan 3 scenes: the problem, the product, the result. Build it as one HTML page with SVG and GSAP (or Remotion), 1920x1080, 60 fps, about 10 seconds (600 frames), and render it to MP4.

LOOK
- Flat vector shapes, no outlines, soft rounded corners.
- A friendly 5-color palette with one brand accent. Light background.
- Simple characters with round heads and long limbs, and simple UI screens with placeholder blocks.
- A clean geometric sans for 3 to 5 word captions.

MOTION
- Everything enters with overshoot: scale from 0 with back.out(2), 15 frames, staggered by 3 frames.
- Characters move with anticipation (a small pull back before every move).
- UI elements pop in one by one, and a cursor clicks the main button.
- Secondary motion: a plant sways, a notification bounces.

TRANSITIONS
- Circle wipes from the clicked button, or a match cut where a shape becomes the next scene's main object.

Before you show me anything: watch the full render, not single frames. List anything that pops, stutters, moves at a flat robotic speed or lands off the beat, with timestamps, and fix the three worst.
```
