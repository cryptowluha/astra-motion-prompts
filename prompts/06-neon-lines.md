# Neon Lines

Tier A. Glowing lines that pulse on the beat.

Paste this into Codex with GPT-6.3 Astra. Replace {IDEA} with your brand, product, message or scene.

```
Make a neon line motion piece for {IDEA}. Build it as one HTML page with CSS and GSAP (or Remotion if you prefer React), 1920x1080, 60 fps, about 8 seconds (480 frames), and render it to MP4.

LOOK
- Pure black background.
- Everything is drawn as glowing lines: a 2 to 3 px bright core plus the same path drawn wider, blurred and in additive blending for the glow.
- Only 2 neon colors (cyan and hot pink), plus white for the brightest moment.
- Text is a single-line neon sign font.

TIMING (120 BPM, one beat = 30 frames)
- Lines draw on with the dash offset trick, 20 frames each, power2.inOut.
- Every element pulses on the beat: glow up 30 percent, then back down over 10 frames.
- Bar 4: everything flashes white for 2 frames, then switches to the next shape.

MOTION
- Shapes morph from one to the next along the same line, never fade.
- A neon sign flicker (2 quick off-frames) when a word first appears.
- End on the final word buzzing slightly, then the power cuts out.

Before you show me anything: watch the full render, not single frames. List anything that pops, stutters, moves at a flat robotic speed or lands off the beat, with timestamps, and fix the three worst.
```
