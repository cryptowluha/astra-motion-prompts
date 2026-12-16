# Logo Reveal

Tier S. Makes any logo look like a movie intro.

Paste this into Codex with GPT-6.3 Astra. Replace {IDEA} with your brand, product, message or scene.

```
Make a 5-second logo reveal for {IDEA} (use the logo file if I give one, otherwise design a simple wordmark). Build it as one HTML page with CSS and GSAP or three.js, 1920x1080, 60 fps, 300 frames, and render it to MP4.

STRUCTURE
- 0 to 1.5 s: build-up. Pieces of the logo (lines, shapes, letters) fly in from off screen on curved paths, still scattered.
- 1.5 to 2.5 s: the snap. Everything locks into place in 10 frames with a strong ease-out (expo.out) and a tiny overshoot.
- 2.5 to 3 s: impact. A white flash, a light sweep across the logo, 4 px camera shake for 6 frames.
- 3 to 5 s: hold. The logo breathes slowly (scale 1 to 1.02), tagline fades up letter by letter with a 2-frame stagger.

LOOK
- Dark background with a soft radial glow behind the logo.
- Brand colors only. A subtle bloom on the light sweep.

Before you show me anything: watch the full render, not single frames. List anything that pops, stutters, moves at a flat robotic speed or lands off the beat, with timestamps, and fix the three worst.
```
