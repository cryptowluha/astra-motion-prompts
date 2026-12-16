# Isometric Explainer

Tier A. A tiny 3D world that explains any app.

Paste this into Codex with GPT-6.3 Astra. Replace {IDEA} with your brand, product, message or scene.

```
Make an isometric explainer for {IDEA}. Plan 3 short scenes that explain how it works. Build it in three.js with an orthographic camera at a true isometric angle (or SVG with an isometric grid), 1920x1080, 60 fps, about 10 seconds (600 frames), and render it to MP4.

LOOK
- Clean isometric blocks: buildings, devices, people, arrows. Flat colors with 3 shades per color for top, left and right faces.
- Soft pastel palette with one strong brand accent for the important path.
- Short labels in a clean sans, always flat to the screen.

MOTION
- Objects build themselves: blocks rise from the floor with back.out(1.7), 12 frames each, staggered by 4 frames.
- Little things move on paths: data packets slide along pipes, people walk between buildings, arrows draw on.
- Each scene lasts about 3 seconds.

TRANSITIONS
- The camera glides smoothly to the next part of the same world (power2.inOut, 30 frames). Never a hard cut.

Before you show me anything: watch the full render, not single frames. List anything that pops, stutters, moves at a flat robotic speed or lands off the beat, with timestamps, and fix the three worst.
```
