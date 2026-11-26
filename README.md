# A paywall that will not close

A 30-second film made entirely in code, plus a page where you try to close the paywall yourself.

- **Play:** open `index.html?play` (needs a browser with WebGPU). Catch the ✕ and it shows your time.
- **Film:** `index.html` plays it live; `paywall_x.mp4` is the rendered cut (1080×1350, 60 fps, 1,800 frames).
- **Prompt:** `prompt.md`. Before sending it, `{{FOLDER}}` is replaced with the path of an empty output folder.
- **The model's own notes:** `NOTES.md` (how it is built, every check it ran, its honest weak spots) and `TREATMENT.md` (the plan it wrote first).

## How it was made

| | |
|---|---|
| Model | Opus 5.5 (as reported by the environment) |
| Harness | Claude Code |
| Effort | xhigh |
| Build time | 2 h 24 min, wall clock, from the prompt to the final reply |
| Agents | one lead; after a mid-run message asking it to go faster, two helper subagents (free-play testing, final-check tooling) |
| Follow-ups | one: "use helper agents to go faster". No feedback on the picture or the sound. |

Picture, geometry, lettering, motion, music and sound are all code the model wrote. No image, audio, font, video or 3D model files, no libraries in the page, no network requests, no generative image or video model.

The model cannot watch video or hear audio. Its checks are measurements, and `NOTES.md` says plainly what it could not judge.

The prompt's structure (a timed beat table, "everything is code", checks, a delivery list) is borrowed from @RezAIT00's public prompt in `RezAIT00/agent-demos`. The film itself is original.
