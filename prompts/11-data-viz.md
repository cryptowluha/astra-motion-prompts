# Data Viz

Tier B. Boring numbers turned into bars that race.

Paste this into Codex with GPT-6.3 Astra. Replace {IDEA} with your brand, product, message or scene.

```
Make an animated data visualization for {IDEA}. Use the numbers I give, or make clearly fake example numbers and label them as an example. Build it as one HTML page with SVG and GSAP (or D3), 1920x1080, 60 fps, about 8 seconds (480 frames), and render it to MP4.

LOOK
- Dark background, one highlight color for the hero data, grey for everything else.
- Big bold numbers in a tabular figures font. Thin gridlines at 10 percent opacity.

MOTION
- Bars grow from zero with power3.out, 30 frames, staggered by 4 frames.
- Numbers count up in sync with their bars, rounded on every frame.
- If the data changes over time, bars re-sort smoothly (positions animate, 20 frames, power2.inOut).
- One moment of emphasis: the hero bar glows and its number scales to 120 percent, then settles.

TRANSITIONS
- The chart morphs into the next chart (bars turn into a line, a line into a pie), never a cut.
- End on one big number and a one-line takeaway.

Before you show me anything: watch the full render, not single frames. List anything that pops, stutters, moves at a flat robotic speed or lands off the beat, with timestamps, and fix the three worst.
```
