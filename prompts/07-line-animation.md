# Line Animation

Tier A. Lines draw themselves, like a magic marker.

Paste this into Codex with GPT-6.3 Astra. Replace {IDEA} with your brand, product, message or scene.

```
Make a line animation for {IDEA}: one continuous line that draws the whole story. Build it as one HTML page with SVG and GSAP, 1920x1080, 60 fps, about 8 seconds (480 frames), and render it to MP4.

LOOK
- One line, 6 px, round caps, dark ink on a warm off-white background.
- One accent color for a single important object.
- Simple icon-like drawings: a hand, a phone, a rocket, whatever fits {IDEA}.

MOTION
- The line never breaks: it draws one drawing, then keeps going to become the next one.
- Draw speed follows the shape: slow on curves, fast on straight parts (sine.inOut per segment).
- A small pen dot leads the line.
- When a drawing is finished, it does one small action (a wave, a blink, a bounce), then the line pulls it apart into the next drawing.

END
- The line writes the final word in handwriting, then underlines it.

Before you show me anything: watch the full render, not single frames. List anything that pops, stutters, moves at a flat robotic speed or lands off the beat, with timestamps, and fix the three worst.
```
