Make a 30-second film, entirely in code, for posting on X as a showcase: a subscription paywall that will not let itself be closed. It opens as an ordinary paywall screen. A fingertip (shown only as a soft touch ring) goes for the tiny ✕, the ✕ runs, and the attempt to close the paywall escalates in one unbroken shot into a chase through a canyon built of paywall parts and a fight with a colossus that is the “Continue” button. It has to work twice: as a joke that anyone who has ever built or dismissed a paywall gets in the first second, and as spectacle (light, scale, speed, destruction) that a stranger refuses to believe is all code. It ends where it began, so it loops. Build it yourself and start no subagents.

## The paywall

Your own design for a fictional app with no name: no real brand, no logos, no copy of any operating system's purchase sheet. Portrait card on a soft gradient, readable at phone size. It contains exactly these nodes, and nothing else in the film may be made of anything but them:

- a tiny, low-contrast ✕ in the top-left corner
- title: “Go Premium”
- three feature rows, each with a checkmark: “Every pixel is code”, “Every sound is code”, “No video model”
- two plan cards: “Weekly $9.99” and “Yearly $39.99”, the yearly one wearing a “BEST VALUE” ribbon
- a countdown line: “Offer ends in 00:10”
- one large pill button: “Continue”
- fine print: “3 days free, then $9.99/week. Cancel anytime.” and a tiny “Restore purchases” link

## The film

One continuous camera move, 1080×1350 (4:5) at 60 fps, exactly 30.0 seconds, 1,800 frames. The score runs at 120 BPM and every press lands on a beat (the 0.5 s grid). Frame 1,799 leads into frame 0.

| Time (s) | Touch | What happens |
|---|---|---|
| 0.0–0.5 | The ring fades in beside the ✕ at 0.15 and presses at 0.50. | The paywall, still and flat, shot straight on like a screenshot. |
| 0.5–3.0 | Presses at 0.50, 1.50 and 2.50, all misses. | First miss: the ✕ slides out from under the finger. Second: it hops under the “BEST VALUE” ribbon. Third: it ducks behind the button. With each miss the button swells and its label changes: “Continue”, “Continue?”, “CONTINUE.” The countdown has not started. |
| 3.0–6.0 | Catch at 3.00, drag until 4.00. | The finger pins the ✕ and pulls. It does not press; it comes away like a tab, and the flat screen tears open in depth: shadows lengthen, parallax appears, and the camera tips forward to reveal that the card was the roof of a canyon whose walls are plan cards 300 m tall. At 4.00 the ✕ snaps free and dives over the edge. The ring follows, and at 4.50 so does the camera. |
| 6.0–12.0 | The ring chases; no presses. | A low, fast chase down the canyon: price tags stand as monoliths, ribbons span the gap as bridges, checkmarks form arches. They fly through a toggle's track as a tunnel; the toggle flips as they pass and day turns to dusk. Overhead the countdown hangs as a ring-shaped sun and ticks down once per beat from 00:10 at 7.00 to 00:00 at 12.00. |
| 12.0–14.0 | None. | 00:00. The canyon floor heaves and the button, a 400 m pill, stands upright. Plan cards lock on as shoulders and arms. The colossus rises with CONTINUE glowing across its chest above the three checkmarks. The ✕ flies up and lodges in its forehead. |
| 14.0–22.0 | Strikes at 16.00, 18.00 and 20.00. | The fight. It swings an arm of stacked price cards and the camera rolls under it. It hurls the “$39.99” slab, which shatters past the lens. The fine print comes down as a hailstorm of thousands of tiny letters. The ring hits the three checkmarks one at a time; each goes dark with a shock ring and a layer blasts off: the ribbon, then the plan cards, then the pill's casing. Dusk becomes night lit by the colossus's own glow, then first light. At 21.00 it kneels. |
| 22.0–25.0 | Press at 22.00. | The ring climbs its face and presses the ✕. A real press: one click, a quarter second of true digital silence, and then everything un-builds. Each part flattens, slides and docks back into its place the way UI animates out; the canyon folds flat; the camera rotates back to straight-on. By 24.00 there is a clean, empty, calm screen in soft morning light with one word: “Welcome.” |
| 25.0–29.0 | The ring recoils at 27.00. | At 26.00, with a cheerful spring, the same paywall slides up from the bottom, identical in every node. The ring flinches, then drifts back toward the ✕. |
| 29.0–30.0 | The ring fades out by 29.50. | The paywall sits exactly as in frame 0. The loop starts the next attempt. |

**Everything is the paywall.** Lay the paywall out once with a small UI toolkit you write, and keep its nodes in one scene graph. Every object in the film (canyon walls, monoliths, bridges, the sun, the colossus and its armour, the hail) is one of those nodes, transformed, extruded or instanced, never a separate model. Add a check that throws if a frame draws geometry that does not come from a paywall node, and another that the un-build docks every node back to its layout rectangle within half a pixel by 24.00.

**The touches are real.** Keep the film's touches as a `GESTURES` list of raw pointer events (time, x, y, phase) and run them through the toolkit's own hit-testing. The ✕ is driven by a deterministic evasion behaviour that reads the pointer position; the three misses and the catch must be what that behaviour produces for this gesture list, not keyframes. Add a check that throws if the outcome differs from the table.

**Free play.** Opened with `?play`, the same page gives the ✕ to the viewer: real pointer and touch input, the same evasion behaviour, and a running timer. The ✕ tires gradually so that anyone catches it within about 30 seconds. On the catch, play the un-build, show “Closed in 12.4 s” (the real time) on the calm screen, then slide the paywall back up with a “Try again” state. One sub-frame per frame is fine here; aim for 30 fps or better on a laptop. If WebGPU is unavailable, show one plain line saying so.

## How to build it

- **Renderer:** your own WebGPU renderer in WGSL and JavaScript, with no libraries. Since every shape is a rounded box, pill, ring, tick or glyph, build the world as signed-distance geometry with real materials: frosted and clear glass with refraction, brushed metal, stone for the canyon. For the film, accumulate 16 jittered sub-frames per output frame for motion blur, anti-aliasing, soft shadows and converged volumetrics.
- **Flat to deep:** the opening is the same scene viewed straight on with an orthographic camera and flat light. The tear at 3.00 is the camera and the light changing, not a swap to another scene.
- **Colossus:** an articulated rig of paywall nodes with weight in its movement: it shifts balance before a swing, and the ground reacts to each step. It must read as a giant at 360 px wide, not as a pile of boxes.
- **Destruction:** shattered slabs fracture along seeded patterns and fly as rigid pieces with motion blur; each armour layer leaves as its own event with its own sound.
- **Light:** sun and sky with aerial perspective down the canyon, dust in the air, light shafts through the ribbon bridges, and emissive UI (the label, the checkmarks, the countdown) that actually lights its surroundings.
- **Lettering:** your own stroke letterforms baked to an SDF atlas. No system or web fonts. Every label named above must be legible at 360 px wide whenever it is the subject of the shot.
- **Touch ring:** a soft ring that presses in on touch-down and leaves a short trail in flight. Never draw a hand.

## Look and sound

- The first half second must pass for an ordinary screenshot of a paywall. From 3.00 on, pause any frame and it should look like a frame from a big-budget film: one focal point, depth, atmosphere, real light. Avoid neon grids, plain particle clouds and anything that reads as a WebGL demo.
- Comedy needs timing: hold a beat after each miss, let the button's new label land before the next press, and give the returning paywall at 26.00 a full second of stillness before the ring reacts.
- Synthesize the soundtrack in code at 120 BPM and keep it sparse: UI clicks and a soft error thud for the misses, a low pulse that starts with the countdown, taiko and a brass-like swell for the colossus, three distinct impacts for the strikes, the click and silence at 22.00, a calm pad for “Welcome.”, and one bright chime when the paywall slides back. End with half a second of silence so the loop is clean. You cannot hear it, so prefer few clean sources to many layered ones, and leave out anything you cannot verify by measurement. Master at −14 LUFS integrated with true peak at or below −1 dBTP.

## Rules

- Everything is code you write: picture, geometry, textures, motion, lettering, music and sound. No image, video, audio, font or 3D model files, no generative image, video, music or speech models, no network requests. Original work only: no existing characters, scenes, games, logos or brand marks, and no real app's paywall.
- Deterministic: the film is a pure function of time with seeded randomness. Expose `window.renderAt(tSeconds)` and `window.DURATION`. Anything simulated is baked from code at load. A frame rendered alone must match the same frame rendered in sequence.
- Render budget: at most about 1 second per final frame, so a full re-render takes about half an hour.
- No strobing: at most three full-frame flashes in any second.
- Work only inside `{{FOLDER}}` (create it if missing), apart from tool installs and caches. Leave no background processes running at the end.

## Process and checks

You cannot watch video, so compensate. Judge motion from strips of consecutive frames, 2 fps contact sheets of the whole cut, screen-space speed plots and frame-difference metrics. View stills at full size and at 360 px wide. Pick frames at random, not flattering ones.

1. Write `TREATMENT.md` first: every beat, its joke or its spectacle, camera, light and sound, and how it will be built.
2. Prove the hardest stretch first: build 0–6 s (the misses and the tear into depth) at final quality with final sound, critique it, and rebuild what fails before extending the same engine.
3. Check the first second on its own: lay out frames 0–60 as a strip. With the sound off, is it clear by frame 45 that the ✕ escaped the finger?
4. Do at least three full critique-and-rebuild passes as a bored X viewer: is each joke readable without sound, is any stretch weaker than the tear, does the colossus read as a giant, does any frame look like a demo, does the returning paywall land. Rebuild what fails rather than polishing it.
5. Audit every frame-to-frame jump in mean brightness and decide for each whether it is intended or a bug, and fix bugs at the root.
6. Check the loop: frame 1,799 against frame 0, and the audio tail against the head.
7. Count flashes, measure loudness, confirm the silence at 22.00 is true digital zero, and look at a spectrogram of the soundtrack for clipping, DC offset and stuck resonances. Say plainly what you could not judge, including that you cannot hear the sound.

## Delivery

1. `index.html`: one self-contained page, built from your sources. Opened normally it plays the film; `?play` gives free play; `renderAt` and `DURATION` render any frame exactly.
2. `paywall.mp4`: rendered frame by frame from that page by driving the machine's Chrome headlessly. H.264 High, yuv420p, bt709, crf 16, AAC 320k at 48 kHz, `-movflags +faststart`, exactly 1,800 frames.
3. `paywall_x.mp4`: the same cut for X, at most 60 MB.
4. `soundtrack.wav`, `contact_sheet.png` (2 fps) and `thumbnail.png` (the best frame of the fight).
5. `NOTES.md`: the beat list with timestamps, the gesture list, how the world and the score are built, every check you ran with its numbers, honest weak spots, the start and end times, and the model name and effort level exactly as your environment reports them (write “unknown” if it does not).

Verify with `ffprobe`, a full decode of both MP4s, loudness and the flash count. In your final reply give the absolute paths, duration, elapsed time, seconds per frame, and the honest weak spots.
