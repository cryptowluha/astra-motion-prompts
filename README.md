# Astra Motion Prompts

12 copy-paste motion design prompts for GPT-6.3 Astra. Pick a style, add your idea, get a finished motion piece.

| # | Style | Tier | Looks like | Preview | Prompt |
|---|---|---|---|---|---|
| 01 | Kinetic Typography | S | words that dance to the beat, made for reels | <img src="previews/01.gif" width="180"> | [prompt](prompts/01-kinetic-typography.md) |
| 02 | Liquid Motion | S | shapes melt into each other like lava lamp goo | <img src="previews/02.gif" width="180"> | [prompt](prompts/02-liquid-motion.md) |
| 03 | Logo Reveal | S | makes any logo look like a movie intro | <img src="previews/03.gif" width="180"> | [prompt](prompts/03-logo-reveal.md) |
| 04 | Glitch | S | the screen breaks on purpose, made for edits | <img src="previews/04.gif" width="180"> | [prompt](prompts/04-glitch.md) |
| 05 | Isometric Explainer | A | a tiny 3D world that explains any app | <img src="previews/05.gif" width="180"> | [prompt](prompts/05-isometric-explainer.md) |
| 06 | Neon Lines | A | glowing lines that pulse on the beat | <img src="previews/06.gif" width="180"> | [prompt](prompts/06-neon-lines.md) |
| 07 | Line Animation | A | lines draw themselves, like a magic marker | <img src="previews/07.gif" width="180"> | [prompt](prompts/07-line-animation.md) |
| 08 | Particles | A | thousands of dots that swarm into your logo | <img src="previews/08.gif" width="180"> | [prompt](prompts/08-particles.md) |
| 09 | Paper Cut | B | paper layers that slide in, handmade vibe | <img src="previews/09.gif" width="180"> | [prompt](prompts/09-paper-cut.md) |
| 10 | Flat 2D Explainer | B | the clean cartoon style every startup video uses | <img src="previews/10.gif" width="180"> | [prompt](prompts/10-flat-2d-explainer.md) |
| 11 | Data Viz | B | boring numbers turned into bars that race | <img src="previews/11.gif" width="180"> | [prompt](prompts/11-data-viz.md) |
| 12 | Y2K Chrome | B | chrome, bubbles and early 2000s vibes | <img src="previews/12.gif" width="180"> | [prompt](prompts/12-y2k-chrome.md) |

## How to use

1. Open Codex and pick GPT-6.3 Astra.
2. Open a prompt file, copy the block and replace `{IDEA}` with your brand, product or message. Short and concrete works best: "a coffee app called Drip, tagline: wake up faster".
3. Send it. Astra writes the code, renders the frames and records the MP4.
4. Send notes by scene ("the logo snap is too slow, make it 6 frames"), and ask it to watch the render again before the next version.

## What every prompt sets

- Timing in frames at 60 fps, so the motion lands on the beat.
- Easing by name (power4.out, back.out, elastic.out), so nothing moves at a flat robotic speed.
- Transitions, colors and type.
- A self-check at the end: Astra watches its own video and fixes the three worst problems. Keep that part, it is where most of the quality comes from.

## Tips

- Give it your logo file or brand colors and it will use them.
- Want vertical? Change 1920x1080 to 1080x1920.
- Run the same idea through all 12 styles to find your look in one evening.
