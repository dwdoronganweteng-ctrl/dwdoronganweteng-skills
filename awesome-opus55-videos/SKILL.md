---
name: awesome-opus55-videos
description: Find and reuse proven prompts for code-generated videos from the Awesome Opus 5.5 Videos library (703 prompts for motion graphics, explainers, 3D scenes and games, all animated as HTML, Canvas, SVG, Three.js or GSAP code). Use when the user wants inspiration for an animation, a starting prompt for a video like one they have seen, or a ready-made prompt to adapt for their own topic instead of writing one from scratch.
---

# Awesome Opus 5.5 Videos — prompt library

- This is a curated gallery of viral videos people made by asking an AI to write the animation as code (HTML, Canvas, SVG, Three.js, GSAP, GLSL). Every entry keeps the exact prompt the creator shared, so a prompt here is a tested recipe, not a guess.
- The local clone lives at `~/workspace/motion-stack/repos/yihui-dev_awesome-opus5-5-videos`. Prefer the local files over the web copy so searches are fast and complete.

## What is inside

- `prompts/` holds 703 prompt files, one per video, named `<author>-<id>.md`. Each file lists the category, the tech the remake used, the author and original post, and the full prompt in a fenced block.
- `data/videos.json` is the machine-readable index of the same library: slug, author, post URL, category, tech tags, the full prompt text, and whether a live remake exists on Skillry.
- `README.md` groups 100 highlighted videos into Motion graphics (58), Explainers (16), 3D scenes (14) and Games & interactive (12), plus the newest prompts.
- Categories in the data use short names: `motion`, `explainer`, and the 3D and games groupings; tech tags include `canvas`, `svg`, `gsap`, `three.js`, `glsl`, `web audio`, `particles`, `css`.

## Find a prompt

- Search the JSON index by topic or tech with jq, for example `jq -r '.[] | select(.tech_tags[] | test("three")) | .slug' data/videos.json`, or filter by `.category` for explainers and motion pieces.
- Search prompt text directly with grep across `prompts/`, for example `grep -ril "particles" prompts/` for a technique, or a subject word like "volcano" or "cocktail" for a topic.
- Open the matching `prompts/<slug>.md` and read the whole prompt before reusing it; some prompts are partial (the JSON marks them `prompt_partial: true`), so treat those as a starting sketch, not a complete recipe.

## Reuse a prompt well

- Keep the prompt's structure (subject, sequence of scenes, timing, tech constraints) and swap in the user's subject, brand colours, text and duration. Most prompts specify a length such as 30s; adjust it deliberately, because pacing instructions drive the result.
- Match the tech to the pipeline already in use: GSAP or Canvas prompts pair with the web-motion and HyperFrames work, Three.js prompts pair with the `threejs` skill, and anything can be re-expressed in Remotion or HyperFrames when a rendered MP4 is the goal.
- When the user likes a specific video, find its entry first (by author handle or slug), then adapt its prompt rather than inventing a similar one from memory.
- Credit matters: each entry links the creator's original post. If the result will be published, keep the attribution the user is comfortable with and do not present a copied prompt's output as an original concept.

## Verify the result

- After generating from an adapted prompt, compare the output against the reference entry: same beats, same tech, similar duration. If a beat is missing, the prompt section that described it is the first place to strengthen.
- Check the rendered or previewed result actually plays; a prompt that produced a static page usually lost its animation loop or timeline instruction during adaptation.

## Websites

- [Awesome Opus 5.5 Videos on GitHub](https://github.com/yihui-dev/awesome-opus5-5-videos) for the source repository, also cloned locally under the motion stack.
- [Skillry Opus 5.5 gallery](https://skillry.dev/ai-videos/opus-5-5) to watch the originals next to live remakes before choosing a prompt.
