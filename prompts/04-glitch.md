# Glitch

Tier S. The screen breaks on purpose, made for edits.

Paste this into Codex with GPT-6.3 Astra. Replace {IDEA} with your brand, product, message or scene.

```
Make a glitch motion piece for {IDEA}. Build it as one HTML page with CSS and GSAP (or Remotion if you prefer React), 1920x1080, 60 fps, about 8 seconds (480 frames), and render it to MP4.

LOOK
- Bold text and shapes on black, in white plus one acid color (lime or magenta).
- A post-process pass for the glitches: RGB split (channels offset 4 to 12 px), horizontal slice displacement (strips of the image shifted sideways), pixel blocks, scanlines and noise.

TIMING (128 BPM)
- Clean frames most of the time. Glitches are short bursts of 3 to 8 frames, always on a beat or an off-beat.
- One big glitch every bar: the whole frame tears into slices for 10 frames, then snaps back clean.
- Text changes only inside a glitch, never in a clean frame.

MOTION
- Hard, stepped moves (steps(4) easing) mixed with sudden smooth zooms.
- Random flicker on small elements: 1-frame on, 1-frame off.

END
- The final word appears clean, holds for 1 second, then one last glitch cuts to black.

Before you show me anything: watch the full render, not single frames. List anything that pops, stutters, moves at a flat robotic speed or lands off the beat, with timestamps, and fix the three worst.
```
