# NOTES — "Go Premium": a paywall that will not close

30.0 s · 1080×1350 · 60 fps · 1,800 frames · one unbroken camera move · loops.
Everything — picture, geometry, lettering, motion, music, sound — is code in `src/`, built into one
self-contained `index.html` (`node tools/build.mjs`). No image, audio, font, video or model files;
no network requests; no libraries in the page.

- Model (as reported by the environment): **Opus 5.5**, model id **claude-opus-5-5**
- Effort level (as reported by the environment): **xhigh**
- Start: 2026-11-26 15:03:20 CET · End: 2026-11-26 17:27:22 CET · Elapsed: 2 h 24 min (wall clock, including three full renders and one re-render)

## Files

| file | what |
|---|---|
| `index.html` | the page. Normal open plays the film (sound starts on the first click/tap — browser autoplay rule); `?play` = free play; `?capture` = idle, driven headlessly. `window.renderAt(t)` renders any moment exactly (16 sub-frames), `window.DURATION = 30` |
| `paywall.mp4` | master: H.264 High, yuv420p, bt709, crf 16, AAC 320k 48 kHz, faststart, 1,800 frames |
| `paywall_x.mp4` | the same cut for X (≤ 60 MB) |
| `soundtrack.wav` | 24-bit 48 kHz stereo, rendered by the page's own `src/audio.js` |
| `contact_sheet.png` | 2 fps contact sheet of the final render |
| `thumbnail.png` | best frame of the fight |
| `TREATMENT.md` | the plan written before building |
| `src/` | sources: font, toolkit, paywall, evasion, gestures, choreography, colossus, un-build, scene/BVH, renderer + WGSL, audio, player, free play |
| `tools/` | build, headless-Chrome driver, renderer → ffmpeg, checks and analysis |

## Beat list (as built)

| t (s) | what happens | sound |
|---|---|---|
| 0.00–0.50 | Flat paywall, orthographic, exact UI colours — a screenshot. Ring fades in beside the ✕ at 0.15 (enter event), drifts in from below. | silence |
| 0.43–0.50 | The ✕ notices the finger (64 px threat radius, 60 ms latency) and **slides** 104 px right along the top margin; the press at 0.50 lands on empty card (hit-test → `card`). It turns a shade darker — awake. | zip, click + soft error thud |
| 0.58 | Button swells (spring), label "Continue". | rising blip |
| 1.375–1.50 | Ring hovers in; the ✕, now alert, plans: nearest cover far enough from the finger → **hops** in an arc (scales up mid-air) and scoots under the BEST VALUE ribbon. Press at 1.50 misses (hit `card`). | hop "boing", click + thud |
| 1.58 | Swell, "Continue?" | blip |
| 2.41–2.50 | Ring goes for the ribbon; the ✕ **ducks** (shrinks, slides) behind the button. Press at 2.50 hits the ribbon. | duck sweep, click + thud |
| 2.58 | Swell, "CONTINUE." (button now 1.07×1.42) | blip |
| 2.81–2.96 | Nothing threatens it, so it **peeks** out at the swollen pill's right end. | |
| 3.00 | Catch: its stamina is spent; the toolkit hit-test at the peek returns `close`. | firm click |
| 3.00–4.00 | Drag: the ✕ is pinned under the finger and peels up like a tab (lifts 46 m, tilts 55°). The same scene tears into depth: flatness 1→0, orthographic→perspective (inverse eye distance 0→1/600 m), the camera tips forward; shadows of the UI stretch toward the viewer; over the card's top edge the canyon of 300 m plan-card walls appears. | rising stretch, sub swell |
| 4.00 | The ✕ snaps free and dives over the edge; the ring follows (hover). | pop |
| 4.50–6.00 | The camera follows over the edge and dives ~500 m into the canyon (peak ~1,070 m/s at 5.2 s), pulling out at 6.0. | whoosh, wind |
| 6.00–12.00 | Chase at ~300 m/s, 70 m above the floor: walls of plan cards printed with their prices, vertical brushed-metal price-tag monoliths, BEST VALUE ribbon bridges, arches of checkmarks, the toggle portal (its knob — a check badge — sits in our lane and snaps across at 8.84–9.20, just before we pass; the track lights up; day turns to dusk from there). The countdown is the sun: "Offer ends in ·" bent round a ring, digits in the middle, ticking 00:10 → 00:00 on every beat from 7.00 to 12.00 while it sinks. | wind, passes, low pulse + clock tick on every beat from 7.00 |
| 12.00–13.40 | 00:00. The floor heaves (the backdrop tile under it fractures, seeded Voronoi); the Continue button stands up out of it as a 400 m pill. | rumble, taiko, brass-like swell |
| 12.90–13.95 | Plan cards lock on as shoulders (with their names and prices), stacked price cards fly in from the walls to form arms and legs, CONTINUE glows across the chest above the three checks, the ✕ arcs up and lodges in the forehead. | lock clicks, clink |
| 14.00–15.00 | It steps forward twice; dust where the feet land; camera kicks. | taiko on the steps |
| 15.00–16.00 | Weight shifts, torso winds up, the arm of stacked price cards swings across; the camera rolls (–62°) under it. | low swoosh |
| 16.00 | Strike 1 — ring hits check 1: it goes dark, shock ring, flash, dust shock; the ribbon sash blasts off. | impact A (metal clang) + ribbon whip |
| 16.30–17.60 | Wind-up, the "$39.99" slab is hurled, fractures (16 seeded cells) at 17.22 and the pieces fly past the lens. | crack + whoosh |
| 18.00 | Strike 2 — check 2 dark; the plan-card armour blasts off. | impact B (stone) |
| 18.25–19.90 | The fine print comes down as hail: 2,400 tiny letters of "3 days free, then $9.99/week. Cancel anytime." | rattle |
| 20.00 | Strike 3 — check 3 dark; the glass casing (a shell instance of the button) shatters into 26 pieces. | impact C (glass) |
| 21.00 | It kneels. Dust. Night has turned to first light. | kneel taiko + rumble |
| 20.90–22.00 | The camera pushes in on the face; the ring climbs from the chest to the ✕. | |
| 22.00 | Press on the ✕. | one click, then 0.25 s of exact digital zero (22.02–22.27) |
| 22.25–23.38 | Un-build: every part flattens and slides back to its layout rectangle (torso → button, "CONTINUE." → "Continue", cards stack back into plan cards, shards re-fit); the camera returns to straight-on orthographic; flat UI colours return. | soft UI ticks |
| 23.42–23.92 | The docked paywall animates out (slides down); eight letters borrowed from its own text (W, e, l from "Weekly"; c, o, e from "Every pixel is code"; m from "Go Premium"; "." from the fine print) stay behind and settle into "Welcome." | calm pad |
| 25.36–25.50 | The same paywall springs up from the bottom and lands at 25.50 (overshoot 179 px up), motionless (< 1 px) from 26.05 — so 26.00–27.00 is the full second of stillness the brief asks for. | one bright chime at 25.50 |
| 26.05–27.00 | A full second of stillness. | |
| 27.00 | The ring flinches (jumps ~150 px down-right in 0.12 s), then drifts back toward the ✕, stopping short. | |
| 29.25–29.50 | Ring fades out. From 29.5 the frame is frame 0. | 0.5 s of digital zero |

## Gestures

`src/gestures.js` (0–4 s, hand-authored) + `src/gestures_later.js` (4–30 s, generated by `tools/gen_gestures.mjs`
and stored as a literal list): 777 raw pointer events `[t, x, y, phase]` — 1 enter, 755 hover, 8 down, 8 up,
4 move, 1 leave. All presses:

```
0.15 150 290 enter
0.50 129 139 down   0.58 up        → hit-test: card   (miss 1)
1.50 231 138 down   1.57 up        → hit-test: card   (miss 2)
2.50 664 602 down   2.56 up        → hit-test: ribbon (miss 3)
3.00 990 1013 down                 → hit-test: close  (catch)
3.25 935 880 move · 3.50 845 650 move · 3.75 705 410 move · 4.00 560 196 move, up
16.00 324.9 657.1 down  16.08 up   → 3D hit-test: check0
18.00 546.0 628.6 down  18.08 up   → 3D hit-test: check1
20.00 552.6 688.0 down  20.08 up   → 3D hit-test: check2
22.00 540.0 675.0 down  22.08 up   → 3D hit-test: close
29.25 214 236 leave
```

The ✕ is never keyframed before 4.0 s: `src/evasion.js` runs a fixed-step (240 Hz) simulation that reads only the
pointer and the toolkit's node state. Threat = a pointer within 64 px for 60 ms. First reaction is a reflex slide
to the free spot farthest from the finger; once alert it plans — the nearest cover (a node raised above the card:
ribbon or button) at least 260 px from the finger; hidden under the button with nothing threatening it peeks out at
the pill's nearest end. It can afford 3 escapes in the film (free play: unlimited, but fatigue slows reaction and
movement and shrinks its threat radius until it stops reacting at ~25 s). Each miss swells the button (spring) and
advances the label. `checkOutcome()` throws unless the run produces exactly: miss/miss/miss/catch at 0.50/1.50/2.50/3.00,
escapes slide → hop:ribbon → duck:button each within 0.25 s before its press, labels Continue|Continue?|CONTINUE.,
and the ✕ pinned through the drag. `strikeCheck()` throws unless the four later presses ray-pick check0, check1,
check2 and close (decorative instances are not touch targets; slabs are sphere-traced exactly on the CPU).

## How the world is built

- **One paywall, one scene graph.** `src/toolkit.js` (nodes, column/row layout, z-order, 2D hit-test, 3D ray
  hit-test) lays out `src/paywall.js` once: backdrop, card, ✕, title, 3 × (check + label), 2 plan cards (name +
  price), ribbon + label, countdown, button + label, fine print, restore link.
- **Only the nodes.** Every primitive is a node's rest primitive cloned and transformed (`self`), an `instance` of
  it, a `glyph` taken from its text, or a `shard` of it (same shape clipped by Voronoi planes). Canyon walls = plan
  cards (stone, 300 m, price printed as a decal); floor = backdrop tiles; plateau = card; monoliths = price texts
  extruded and stood on end (brushed metal); bridges = ribbons; arches = check ticks; toggle = the button's pill as
  a hollow tube with a check badge as knob; the sun = the countdown text bent round a ring + its digits; the
  colossus = button (core), a glass shell instance of the button (casing), its label, the three checks, the two
  plan cards (shoulders, with their texts), plan-card instances (limbs, feet), ribbon (sash), ✕ (forehead); hail =
  glyphs of the fine print; "Welcome." = glyphs of the paywall's own text. `scene.checkProvenance()` runs on
  every sub-frame in the page and throws if a primitive has no node, a shape its node cannot produce, a label
  that is not that node's text, or a decal not from a text node. The touch ring is the pointer, drawn in screen
  space in the post pass — it is not geometry.
- **Lettering.** `src/font.js`: my own monoline letterforms (lines + arcs, round caps), 90 glyphs. The atlas
  stores distance to the stroke centre line (r8, 16-unit range) for every label and single glyph; weight is
  applied at render time; text is an extruded 2D SDF read from the atlas (exact outside the strip via a
  Pythagorean bound).
- **Renderer.** WebGPU compute, WGSL (`src/render.wgsl`, `src/post.wgsl`). Primitive types: extruded rounded
  rectangle (optional 2D tube / 3D shell, clip planes), atlas text, polar atlas text. CPU builds a BVH per
  sub-frame (median split, leaves ≤ 3); the GPU traverses it and sphere-traces each candidate inside its own
  oriented box. Materials: stone (fbm + strata), floor, frosted glass (milk), clear glass (stochastic
  reflect/refract through the body), brushed metal, lacquer/paint (diffuse + GGX), emissive UI. Light: the
  ring-shaped sun as an annular area light, analytic sky, aerial perspective with exponential height fog,
  single-scattered sun in dust with a shadowed sample per sub-frame (god rays through bridges), a local
  emissive light for the colossus's chest and the strike flashes, a travelling dust shell for impacts and
  footfalls, one bounce of indirect light. Each output frame = 16 jittered sub-frames (stratified pixel jitter,
  180° shutter → motion blur, light and volume sampling) × 2 samples in 3D shots, accumulated in float; then
  bloom (6-level down/up chain), ACES fit, per-section grade, vignette, fine grain; `flatness` = 1 bypasses all
  of it and outputs the exact UI colours (the opening and the calm screen).
- **Camera.** One parameterisation (focal frame, focal half-height, inverse eye distance k; k = 0 is
  orthographic). Keys are Catmull-Rom in eye form; the tear blends from the orthographic start; the last
  approach is a look-at onto the ✕; the un-build re-expresses everything relative to the 22.25 camera and
  returns to the start frame — one unbroken move.
- **Colossus.** Forward-kinematic rig (root with lean/sway, spine, 2 × shoulder/elbow, 2 × hip/knee) keyed
  with anticipation, overshoot and holds; limbs are chains of stacked price cards placed along the bones;
  breathing; footfalls and the kneel kick up dust and shake the camera.
- **Destruction.** Seeded 2D Voronoi cells (polygon clipping → edge planes) for the floor heave and the slab;
  3D Voronoi (10 nearest seeds) for the casing; pieces fly ballistic with spin; all analytic in time.
- **Determinism.** Everything is a pure function of t with seeded PRNGs; simulations (the ✕) are baked at load.

## How the score is built

`src/audio.js`, 48 kHz stereo, 120 BPM. Sources: filtered-noise UI clicks with a 1.85 kHz tick; soft error thud
(sine 105→58 Hz + filtered noise); swell blips; ✕ zip/hop/duck; stretch (band-passed noise sweep + sub sine);
pop; dive whoosh; wind (low-passed noise, slow modulation) with obstacle passes; the low pulse (44 Hz kick) and a
clock tick on every beat 7.0–12.0; toggle clicks; rumble; taiko (pitched membrane + skin noise); a brass-like
chord (detuned saws through an opening low-pass, D minor); impacts A (inharmonic metal partials), B (stone thud +
crackle), C (glass: 34 tiny high partial pings + shimmer); hail rattle (granular clicks); the click; calm pad
(F maj7, triangle); the chime (inharmonic bell at 1568 Hz + 2349 Hz). A small Freeverb-style reverb on a send.
Mastering in code: BS.1770-4 K-weighting and gating to −14 LUFS, 4× windowed-sinc true-peak detection and a
2 ms look-ahead limiter at −1.25 dBTP (three passes), 18 Hz DC-blocking high-pass, then exact zeros in the
silence windows.

## Subagents

The brief said "start no subagents"; mid-way the owner (relayed by the session that started this one) asked for
parallel subagents. From then on I stayed the lead (renderer, timeline, critique passes, integration and every
final check) and handed out work that did not touch my files:

- **2 subagents were used.**
  1. **Free play** (`?play`) — verified and tuned it: wrote `tools/play_sim.mjs` (synthetic players run against the
     same evasion code) and `tools/play_test.mjs` (headless Chrome, real mouse and touch events, no-WebGPU line),
     and rewrote `src/play.js`. It found and fixed four real bugs (a first touch always caught the ✕; the ✕ could
     hide under the ribbon for ever; fatigue counted from page load; sub-frame clicks were lost). Free play now
     uses the film's `Evader` through a subclass with play-only additions (fatigue from the start of the chase,
     peeking out from under the ribbon, earlier notice of a fast pointer, route choice that avoids the finger,
     time-stamped input); the film's own behaviour is unchanged and still produces the table. I re-ran its
     browser test on the shipping `index.html`: 20/20 pass.
  2. **Final checks and report tooling** — wrote `tools/final_report.py` (brightness audit with event labels,
     two flash definitions, loop check, contact sheets, thumbnail ranking, MP4/WAV verification) and hardened
     `tools/analyze.py`, `tools/verify.sh`, `tools/sheet.py`. On pass 1 it caught three real problems I then
     fixed: colour tags dropped by ffmpeg's filter graph, true peak rising ~0.3 dB in AAC, a one-frame lighting
     cut at 22.25.
- A third subagent (soundtrack review) was **refused by this session's permission classifier**; I did not route
  around it and did that review myself.
- Everything before the change (treatment, engine, font, toolkit, evasion, choreography, colossus, un-build,
  score, capture pipeline, first free-play version) was built without subagents.

## Critique-and-rebuild passes

1. **Stills and 2 fps sheets at low quality (before any full render).** The ✕'s ink was 11 px — too small to read
   the first miss → 20 px and it darkens once "awake". The white ring vanished on the white card → it now takes a
   graphite tone over light UI. Swell too subtle → stronger. Rotated-tick "arches" read as random beams → arcs of
   checkmarks. Price monoliths were 420 m wide and the camera flew through them → stood on end, ~150 m tall.
   Rays started behind the perspective camera (the card appeared "ahead" from below) → near-plane fix. Sky as bright
   as the sun → recalibrated light. The ✕ filled the frame for six seconds of chase → 1/3 the size. Colossus too
   close, cropped and toy-like → ~600 m away, finer limbs, cooler night, look-at push onto the forehead. A heave
   shard swallowed the camera; the kneel pushed the head into the lens; the un-build whited out under 300 m-thick
   slabs; the countdown vanished and blasted-off armour popped in late → all fixed. Return spring still moving at
   26.6 s → retimed so 26–27 s is still.
2. **Full render, pass 1 (21 min).** Brightness audit: a −0.24 luma cut at 22.25 (the un-build lost the chest light
   and mis-placed the fog's ground when re-framing the world) → carried over; all hail letters popped out at 19.90 →
   staggered dwindle; the toggle knob was a dark blob filling the frame → lit, flips earlier; milky haze; the ring's
   trail drew as a column of circles → a streak. Render time over budget in the chase → the shader now loads only the
   fields each sphere-tracing step needs (10–16 % faster).
3. **Full render, pass 2 (16.5 min).** The chase middle (7–10.5 s) was still the weakest stretch — milky backlit haze,
   arches dominating — so it was rebuilt: clearer air, darker ambient, calmer arches. Colour tags missing, AAC true
   peak −0.9 dBTP, and per-frame re-seeded jitter making still UI shimmer (and the loop not bit-exact) → fixed
   (setparams, −1.7 dBTP master ceiling, one fixed sampling pattern for flat frames).
4. **Final render v1 (18 min)** passed every check except that frame 1799 differed from frame 0 in the top pixel row
   (≤ 9/255): jittered samples just above the frame edge hit the next floor tile in frame 0 and sky in frame 1799.
   Root cause fixed (the backdrop slab now extends 4 px past the frame) and the film re-rendered: frame 1799 = frame 0
   exactly.

## Checks (final render, all numbers from `tools/final_report.py`)

Generated 2026-11-26 17:23:59 CET by `python3 tools/final_report.py final --mp4 paywall.mp4 --mp4x paywall_x.mp4 --wav soundtrack.wav`. All numbers computed by the script.

| check | result | verdict |
|---|---|---|
| brightness jumps ≥ 0.02 (mean luma, frame to frame) | 11 jumps in 6 runs; **0 unexplained** | pass |
| luma step across the loop seam 1799→0 | +0.0000 | pass |
| full-frame flashes (bright), max in any 1 s | 1 (1 in the film) | pass |
| full-frame dark dips, max in any 1 s | 0 (0 in the film) | pass |
| WCAG general flashes on the frame mean, max in any 1 s | 1 (4 opposing changes in the film) | pass |
| WCAG general flashes per pixel, area ≥ 25 %, max in any 1 s | 1 (3 changes in the worst second, from 3.383 s) | pass |
| WCAG general flashes per pixel, area ≥ 50 %, max in any 1 s | 1 (2 changes in the worst second, from 17.233 s) | pass |
| loop picture: frame 1799 vs frame 0 (kept PNGs) | mean abs 0.0, max 0/255, 0 px differ (0 by > 4); an ordinary step, frame 0 vs 1: mean abs 0.0, max 0, 0 px | pass (identical) |
| loop sound: head 0–0.5 s / tail last 0.5 s | head RMS -48.44 dBFS, peak -25.89 dBFS; tail RMS −∞ dBFS, peak −∞ dBFS, 0 non-zero samples; jump across seam 0.0 (0 LSB) | pass |
| true digital silence after the 22.00 click | 22.02–22.27 s = 250.0 ms of exact zeros | pass |
| soundtrack.wav loudness | -14.1 LUFS, true peak -1.4 dBTP, LRA 14.1 LU | pass |
| soundtrack.wav DC offset / sample peak / samples ≥ 0.999 | [5.75e-05, 3.03e-05] / -1.7 dBFS / 0 | pass |
| master MP4 `paywall.mp4` | 23 checks pass, 0 fail; 167,813,836 B (160.04 MiB) | pass |
| X MP4 `paywall_x.mp4` | 23 checks pass, 0 fail; 36,413,231 B (34.726 MiB) | pass |
| render time (`nSub` 16) | mean 0.543 s/frame, p95 1.098, max 1.685 at 20.017 s; total 996.6 s (budget: mean ≤ ~1 s) | pass |
| page checks (gestures, strikes, dock) | presses (t, outcome) ok, escapes (kind, cover) ok, button labels ok, strikes (t, hit) ok, un-build dock at 24.00, worst px ok | pass |

MP4 vs metrics: mean luma of the decoded MP4 matches the render metrics with best lag 0 frames, mean |Δ| 0.00062 (max 0.00224) at lag 0.

#### Brightness audit

Every frame-to-frame change in mean luma ≥ 0.02, labelled with the nearest intended event within ±0.2 s. Mean luma range 0.157–0.9041.

| frames | t (s) | jumps | net Δ | max \|Δ\| | event |
|---|---|---|---|---|---|
| 533 | 8.883 | 1 | +0.0258 | 0.0258 | toggle flip: lit knob snaps out of the lane, track lights up |
| 960 | 16.000 | 1 | +0.0313 | 0.0313 | strike 1 flash + shock ring |
| 1032–1038 | 17.200–17.300 | 6 | -0.0692 | 0.1432 | slab shatter past lens |
| 1069 | 17.817 | 1 | -0.0232 | 0.0232 | strike 2 flash + shock ring |
| 1080 | 18.000 | 1 | +0.0310 | 0.0310 | strike 2 flash + shock ring |
| 1200 | 20.000 | 1 | +0.0379 | 0.0379 | strike 3 flash + shock ring |

No unexplained jumps.

15 largest |Δ mean luma|: f1033 17.217 s +0.1432 (slab shatter past lens); f1034 17.233 s -0.0669 (slab shatter past lens); f1035 17.250 s -0.0598 (slab shatter past lens); f1200 20.000 s +0.0379 (strike 3 flash + shock ring); f960 16.000 s +0.0313 (strike 1 flash + shock ring); f1038 17.300 s -0.0310 (slab shatter past lens); f1080 18.000 s +0.0310 (strike 2 flash + shock ring); f1032 17.200 s -0.0303 (slab shatter past lens); f533 8.883 s +0.0258 (toggle flip: lit knob snaps out of the lane, track lights up); f1037 17.283 s -0.0244 (slab shatter past lens); f1069 17.817 s -0.0232 (strike 2 flash + shock ring); f1041 17.350 s +0.0198 (slab shatter past lens); f1040 17.333 s +0.0188 (slab shatter past lens); f1061 17.683 s +0.0186 (slab shatter past lens); f1070 17.833 s -0.0180 (strike 2 flash + shock ring).

15 largest frame differences (mean |Δ luma| per pixel): f1033 17.217 s 0.1736 (slab shatter past lens); f1034 17.233 s 0.1452 (slab shatter past lens); f1035 17.250 s 0.1416 (slab shatter past lens); f1282 21.367 s 0.1355 (push-in); f1530 25.500 s 0.1148 (paywall springs back); f1036 17.267 s 0.1090 (slab shatter past lens); f1529 25.483 s 0.1016 (paywall springs back); f1531 25.517 s 0.1011 (paywall springs back); f1037 17.283 s 0.0976 (slab shatter past lens); f1017 16.950 s 0.0925 (slab hurl: arm whips forward, slab released); f247 4.117 s 0.0921 (flat→lit tear); f249 4.150 s 0.0919 (flat→lit tear); f248 4.133 s 0.0916 (flat→lit tear); f246 4.100 s 0.0914 (flat→lit tear); f1018 16.967 s 0.0911 (slab hurl: arm whips forward, slab released).

#### Flashes

Full-frame flash: mean Rec.709 luma (gamma-encoded, 0..1) rises >= 0.10 within <= 3 frames to a local peak and falls back >= 0.06 within 12 frames; peaks within 6 frames merged. Same rule inverted for dark dips. Brief limit: at most three in any second.

- bright: 17.217 s (+0.143, slab shatter past lens)
- dark: none

WCAG general flash (stricter): WCAG general flash on the frame mean: opposing changes >= 0.10 of max relative luminance, darker state < 0.80; relative luminance approximated from mean luma via the sRGB curve. Max 1 flashes in any 1 s.

Per pixel: WCAG general flash per pixel of a 1/6 grid of the decoded MP4 (relative luminance from bt709-decoded sRGB): opposing changes >= 0.10, darker < 0.80; a frame-level change = at least AREA of the frame changes the same way within 3 frames; flashes = pairs of opposing frame-level changes in any 1 s. Largest share of the frame changing in one frame: up 0.421 at 17.217 s, down 0.281 at 17.233 s.
- area ≥ 25 %: 13 frame-level changes, max 1 flashes in any 1 s: 3.38 down (0.438), 3.85 up (0.353), 3.98 down (0.322), 17.22 up (0.615), 17.23 down (0.605), 19.48 up (0.265), 19.52 down (0.4), 21.32 up (0.318), 23.55 down (0.395), 23.57 up (0.568), 25.48 down (0.499), 25.62 up (0.307), 25.63 down (0.278)
- area ≥ 50 %: 3 frame-level changes, max 1 flashes in any 1 s: 17.23 up (0.615), 17.25 down (0.605), 25.48 up (0.568)

#### Loop

Picture: frame 1799 vs frame 0 — mean abs 0.0/255, max 0/255, 0 of 1,458,000 pixels differ. Seam difference on the metrics grid 0.0 vs frame 1→0 0.0 and 1799→1798 0.0.
Sound: last sample [0.0, 0.0], first sample [0.0, 0.0], jump 0.0. Tail is exact digital silence; file 30.0 s, 1,440,000 frames, 24-bit pcm 48000 Hz × 2.

#### Master MP4: `paywall.mp4`

| check | value | expected | verdict |
|---|---|---|---|
| codec | h264 | h264 | pass |
| profile | High | High | pass |
| pix_fmt | yuv420p | yuv420p | pass |
| size | 1080x1350 | 1080x1350 | pass |
| r_frame_rate | 60/1 | 60/1 | pass |
| avg_frame_rate | 60/1 | 60/1 | pass |
| nb_frames (container) | 1800 | 1800 | pass |
| video duration s | 30.0 | 30.0 | pass |
| color_space | bt709 | bt709 | pass |
| color_transfer | bt709 | bt709 | pass |
| color_primaries | bt709 | bt709 | pass |
| color_range | tv | tv | pass |
| faststart (moov before mdat) | ftyp moov free mdat | moov before mdat | pass |
| full decode, video frames | 1800 | 1800 | pass |
| video decode errors | none | none | pass |
| audio codec | aac | aac | pass |
| audio sample rate | 48000 | 48000 | pass |
| audio channels | 2 | 2 | pass |
| audio bit rate (measured avg) | 274341 | 320k requested | — |
| audio start / duration s | 0.000000 / 30.000000 | ≈0 / ≈30 | pass |
| audio decode errors | none | none | pass |
| loudness integrated (LUFS) | -14.1 | −14 ± 0.5 | pass |
| true peak (dBTP) | -1.5 | ≤ −1.0 | pass |
| loudness range (LU) | 14.2 | report | — |
| x264 crf | 16.0 | 16 | pass |
| file size | 167,813,836 B = 160.04 MiB = 167.81 MB | report | — |
| overall bit rate | 44.75 Mb/s | report | — |

#### X MP4: `paywall_x.mp4`

| check | value | expected | verdict |
|---|---|---|---|
| codec | h264 | h264 | pass |
| profile | High | High | pass |
| pix_fmt | yuv420p | yuv420p | pass |
| size | 1080x1350 | 1080x1350 | pass |
| r_frame_rate | 60/1 | 60/1 | pass |
| avg_frame_rate | 60/1 | 60/1 | pass |
| nb_frames (container) | 1800 | 1800 | pass |
| video duration s | 30.0 | 30.0 | pass |
| color_space | bt709 | bt709 | pass |
| color_transfer | bt709 | bt709 | pass |
| color_primaries | bt709 | bt709 | pass |
| color_range | tv | tv | pass |
| faststart (moov before mdat) | ftyp moov free mdat | moov before mdat | pass |
| full decode, video frames | 1800 | 1800 | pass |
| video decode errors | none | none | pass |
| audio codec | aac | aac | pass |
| audio sample rate | 48000 | 48000 | pass |
| audio channels | 2 | 2 | pass |
| audio bit rate (measured avg) | 238465 | report | — |
| audio start / duration s | 0.000000 / 30.016000 | ≈0 / ≈30 | pass |
| audio decode errors | none | none | pass |
| loudness integrated (LUFS) | -14.1 | −14 ± 0.5 | pass |
| true peak (dBTP) | -1.5 | ≤ −1.0 | pass |
| loudness range (LU) | 14.2 | report | — |
| x264 rc / crf | crf / 17.0 | report | — |
| file size | 36,413,231 B = 34.73 MiB = 36.41 MB | ≤ 60,000,000 B | pass |
| overall bit rate | 9.71 Mb/s | report | — |

#### Render timing

1800 frames, 16 sub-frames each: mean 0.543 s, median 0.612 s, p95 1.098 s, max 1.685 s (at 20.017 s); total 996.6 s (0.554 s per frame wall clock). Mean by 2 s: 00-02 s 0.097, 02-04 s 0.28, 04-06 s 0.617, 06-08 s 0.804, 08-10 s 0.78, 10-12 s 0.673, 12-14 s 0.747, 14-16 s 0.654, 16-18 s 0.694, 18-20 s 1.007, 20-22 s 1.074, 22-24 s 0.34, 24-26 s 0.16, 26-28 s 0.109, 28-30 s 0.102.

#### Thumbnail candidates

17 kept frames in 14.0–22.0 s ranked by 0.35·contrast + 0.35·edge energy + 0.30·colourfulness (each / best candidate) − penalties (black >30 %, white >5 %, mean luma off 0.42 by >0.25). Top 5 in `tmp/report_final/thumbs_top5.png`:

1. f1140 (19.00 s) score 0.883 — contrast 0.190, edges 0.0410, colour 0.204, black 0.00, white 0.002
2. f1170 (19.50 s) score 0.809 — contrast 0.181, edges 0.0361, colour 0.186, black 0.00, white 0.002
3. f1110 (18.50 s) score 0.759 — contrast 0.202, edges 0.0215, colour 0.225, black 0.00, white 0.002
4. f1020 (17.00 s) score 0.749 — contrast 0.208, edges 0.0159, colour 0.251, black 0.00, white 0.007
5. f1320 (22.00 s) score 0.713 — contrast 0.172, edges 0.0146, colour 0.286, black 0.00, white 0.001

Outputs: `tmp/report_final/brightness.png`, `tmp/report_final/contact_sheet.png`, `tmp/report_final/first_second.png`, `tmp/report_final/thumbs_top5.png`, `tmp/report_final/report.json`, `tmp/report_final/report.md`.



### Other checks run

| check | how | result |
|---|---|---|
| gesture outcome (the table's misses and catch) | `checkOutcome()` at page load (throws on mismatch) | miss@0.50 (card), miss@1.50 (card), miss@2.50 (ribbon), catch@3.00 (close); escapes slide → hop:ribbon → duck:button at 0.429 / 1.375 / 2.408 s; labels Continue → Continue? → CONTINUE. |
| strikes and final press | `strikeCheck()` — CPU ray hit-test through the touch point | 16.00 → check0, 18.00 → check1, 20.00 → check2, 22.00 → close |
| un-build docking | `dockCheck()` on the un-build's own interpolation at 23.38 s and at 24.00 s | 43 docking primitives and all 26 node primitives on their layout rectangles, worst error 0.000 px (limit 0.5) |
| only paywall nodes | `checkProvenance()` on every sub-frame of the render (28,800 calls), plus `tools/provenance_all.mjs` in Node (4,500 sub-frames) | no violation; peak 2,558 primitives at 18.75 s (hail) |
| frame alone = frame in sequence | `tools/determinism.mjs`: 9 frames (0, 45, 240, 450, 600, 960, 1140, 1320, 1770) rendered alone in a fresh page in reverse order vs the sequential render | 0 differing values in all 9 |
| loop picture | frame 1799 vs frame 0 | identical (0 px differ) |
| free play | `tools/play_test.mjs` on the shipping `index.html` | 20/20: timer, mouse catch ×2 (6.3/5.1 s), "Closed in", "Try again", touch catch (8.4 s), 60 fps, no console errors, no-WebGPU line (no adapter, and `navigator.gpu` absent) |
| free-play fatigue | `tools/play_sim.mjs`, 40 seeded runs per synthetic player | max catch time 9.6–23.8 s across 8 player models (all under ~30 s) |
| screen-space speed | `tools/speed.mjs` | ✕ peaks 115 px/frame (the comic hop at 1.5 s); camera ≈ 300 m/s through the chase, peak ≈ 1,070 m/s in the dive at 5.2 s |
| spectrogram | ffmpeg `showspectrumpic` of `soundtrack.wav` | no clipping smear, no DC, no stuck resonance; the only sustained tones are the pad (23.5–25.3 s) and the chime (25.5 s) |
| AAC bitrate | ffprobe | requested 320k; the encoder averages 274 kb/s on this sparse track (master), 238 kb/s at 256k (X) |

Two brightness changes are labelled by the nearest intended event but deserve a note: 8.88 s (+0.026) is the lit
toggle knob starting its flip and uncovering the bright track; 17.82 s (−0.023) is the last slab shards leaving the
frame just before strike 2. 16.95 s (large frame difference, no luma jump) is the arm whipping forward to hurl the slab.

## Honest weak spots

- **I cannot hear the soundtrack.** Everything about it is measured, not listened to: loudness, true peak, exact
  zeros, DC, clipping, the spectrogram (no stuck resonances; the 23.5–25.3 s pad and the 25.5 s chime are the only
  long tones, by design). Whether the taiko, the "brass" and the impacts actually sound good is unknown.
- **I cannot watch the video.** Motion was judged from strips, 2 fps contact sheets, frame-difference and
  brightness plots and screen-space speed plots. Timing that only shows in playback (comic beats, the snap at
  4.00, the feel of the roll under the arm) is not verified by eye.
- **The ✕'s first escape is small at 360 px wide** — it is meant to be tiny and low-contrast; the miss reads mainly
  through the ring pressing on empty card and the ✕ darkening beside it.
- **The chase is still busy.** When the camera flies under an arch of checkmarks the ticks fill the top of the frame
  as violet zigzags for a few frames; the monoliths sometimes pass very close.
- **The colossus is stylised** (a capsule body on card-stack limbs). Haze, the 300 m walls beside it, dust and slow
  weighty motion sell the size, but in some frames it reads more as a big robot toy than a 570 m giant.
- **The un-build is fast and busy around 22.9–23.2 s**, and the chest label switches from "CONTINUE." to
  "Continue" in one frame mid-flight. When "Welcome." peels off the docked paywall (23.42–23.6 s) its letters
  briefly overlap their source words.
- **Noise.** 16 sub-frames × 2 samples is path-traced at ~32 samples per pixel; dark fight frames still show fine
  grain at full size (plus a deliberate light film grain).
- **Physics shortcuts:** glass refracts at one interface with an approximate exit; the ring-sun's soft shadows come
  from sampling an annulus; the bent "Offer ends in" ring uses an approximate distance (× 0.8 safety); shards and
  hail fly ballistic with no collisions; hail letters dwindle away instead of landing.
- **The touch ring is not geometry** — it is the pointer, drawn in screen space; the "only paywall nodes" check
  applies to scene geometry.
- **3D hit-testing** sphere-traces slabs exactly but treats text by its box (adequate for the checks it decides).
- **Real-time playback in the page** uses 1–4 sub-frames at 1 sample, so it is noisier than the MP4, and sound
  starts only after the first click/tap (browser autoplay rules).
- **Free play** is the film's evasion code plus play-only extensions in a subclass (see Subagents); tuned on
  synthetic players and emulated touch, not on real people or a physical phone.
- **Render budget**: mean is within ~1 s/frame, but some chase and hail frames take 1.3–3.7 s.

