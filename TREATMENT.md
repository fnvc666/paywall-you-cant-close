# TREATMENT — "The Paywall That Will Not Close"

30.0 s, 1080×1350, 60 fps, 1,800 frames, one unbroken camera move, loops. 120 BPM, a beat is 0.5 s.
Every visible object is one of the paywall's own nodes, transformed, extruded or instanced.

## The paywall (layout in px, frame = 1080×1350)

| node | rect / note |
|---|---|
| backdrop | full frame, soft morning gradient (peach top-left → lilac bottom-right) |
| card | x 72, y 80, 936×1190, radius 56, white (frosted glass in depth) |
| close ✕ | centre (128,136), 30 px glyph, low-contrast grey #B9B6C4 |
| title | "Go Premium", centred, y≈232, cap 64 px, bold, ink #1D1A2E |
| feature rows ×3 | y 360 / 440 / 520: violet check badge Ø46 + label 40 px |
| plan cards ×2 | Weekly x120–520, Yearly x560–960, y 640–880, radius 34; each = name text + price text |
| ribbon | "BEST VALUE" pill on the Yearly card's top edge, coral |
| countdown | "Offer ends in 00:10", y≈930, 36 px, violet |
| button | pill x120–960, y 985–1115, violet→magenta; label "Continue" 52 px white |
| fine print | "3 days free, then $9.99/week. Cancel anytime." 28 px grey |
| restore | "Restore purchases", 26 px, underlined violet link |

Letterforms: my own monoline stroke font (lines + arcs, round caps), distance-baked into one SDF atlas at load.

## Beats

| t (s) | Beat | Joke / spectacle | Camera | Light | Sound |
|---|---|---|---|---|---|
| 0.00–0.50 | Still paywall. Ring fades in beside ✕ at 0.15, comes down at 0.50. | Pure screenshot. Nothing hints at a film. | Orthographic, straight on, frame = layout | Flat UI colour, no shading | Silence, then UI click at 0.50 |
| 0.38–0.50 | ✕ sees the finger arrive and **slides** sideways out from under it. Press lands on empty card. | Miss 1. Readable by frame 45: ring pressing on nothing, ✕ sitting 110 px to the right. | — | — | click + soft error thud |
| 0.60–0.85 | Button swells (spring) — label "Continue" | Paywall gloats. Hold a beat. | — | — | low "boop" of the swell |
| 1.30–1.55 | Ring hovers in; ✕ **hops** in an arc and slides under the BEST VALUE ribbon. Press at 1.50 misses. | Miss 2. | — | — | click + thud |
| 1.60–1.85 | Button swells more — "Continue?" | | | | |
| 2.30–2.55 | Ring goes for the ribbon; ✕ **ducks** behind the (now huge) button. Press at 2.50 misses. | Miss 3. | | | click + thud |
| 2.60–2.85 | Button swells again — "CONTINUE." ✕ peeks out at the pill's left end. | The ✕ has run out of places to go. | | | |
| 3.00 | Catch: finger pins the peeking ✕ (stamina 0 — the evasion behaviour can no longer react). | | | | firm click |
| 3.00–4.00 | Drag. ✕ comes away like a tab, rubber-banding. The flat screen tears open in depth: shadows lengthen, parallax appears, the camera tips forward — the card is the roof of a canyon, the plan cards are 300 m walls. | THE TEAR. Same scene: orthographic → perspective (dolly-zoom parameter), flat light → low sun. | Focal plane stays on the card; inverse eye distance ramps 0 → 1/900 m; pitch tips ~65° | flat → late-afternoon sun; shadows stretch | rising stretch creak, sub swell |
| 4.00 | ✕ snaps free and dives over the card's top edge. Ring follows. | | | | snap pop, whoosh |
| 4.50 | Camera follows over the edge. | Vertigo drop into the canyon. | dives 300 m, pulls out of the dive at 6.0 | sun shafts down the gap | wind |
| 6.00–12.00 | The chase: low and fast down a canyon of plan-card walls. Price-tag monoliths ($9.99 / $39.99) stand on the floor, BEST VALUE ribbons span the gap as bridges, giant checkmarks form arches. Through a toggle track (the Continue pill, hollowed) as a tunnel; its knob (a check badge) flips across as they pass → day turns to dusk. The countdown hangs overhead as a ring-shaped sun ("Offer ends in" bent round a ring, digits in the middle) and ticks 00:10 → 00:00, one tick per beat from 7.00 to 12.00, sinking as it goes. | Speed, scale, aerial perspective. | ~40 m above floor, ~260 m/s, banking through bridges and arches | afternoon → dusk at the toggle (≈9.5 s); dust + god rays through the ribbon bridges | wind, low pulse from 7.00 on every beat, tick per beat |
| 12.00–14.00 | 00:00. The floor heaves; the Continue button stands up as a 400 m pill. Plan cards lock on as shoulders, stacked price cards form arms and legs. CONTINUE glows across its chest above three checkmarks. The ✕ flies up and lodges in its forehead. | Reveal of the colossus. | Camera brakes, rises, looks up | dusk; emissive chest lights the canyon | ground rumble, taiko, brass swell |
| 14.00–16.00 | It shifts its weight, then swings an arm of stacked price cards. The camera rolls under the arm. | | barrel roll under the arm | dusk → night, lit by its own glow | taiko, swoosh |
| 16.00 | Strike 1: ring hits check 1 → dark, shock ring, the ribbon sash blasts off. | | | flash 1 | impact A (metal clang) + ribbon whip |
| 16.50–17.60 | It hurls the "$39.99" slab; it fractures along a seeded Voronoi pattern and shatters past the lens. | | slab passes the lens | | crack + whoosh |
| 18.00 | Strike 2: check 2 → dark, the plan-card armour blasts off. | | | flash 2 | impact B (stone crack) |
| 18.30–19.60 | The fine print comes down as hail: thousands of tiny letters. | | | night → first light | hail rattle |
| 20.00 | Strike 3: check 3 → dark, the pill's glass casing shatters away. | | | flash 3 | impact C (glass) |
| 21.00 | It kneels. Ground shock. | | | first light | kneel thud |
| 21.40–22.00 | The ring climbs its face; presses the ✕ at 22.00. | | close on the forehead | | |
| 22.00–22.25 | One click, then a quarter second of true digital silence. | | | | click, then exact zeros |
| 22.25–23.40 | Un-build: every part flattens, slides and docks back to its layout rectangle like UI animating out; the canyon folds flat; camera returns to straight-on orthographic. | Spectacle reversed into UI. | perspective → orthographic | → soft morning, flat | soft UI ticks |
| 23.40–24.00 | The docked paywall slides away; a clean calm screen with one word: "Welcome." (its letters borrowed from the paywall's own text) | Relief. | | soft morning light | calm pad |
| 26.00 | The same paywall springs up from the bottom, identical. One full second of stillness. | The punchline. | | | one bright chime |
| 27.00 | Ring recoils (flinch), then drifts back toward the ✕. | | | | |
| 29.00–30.00 | Ring fades out by 29.50. Paywall exactly as frame 0. | Loop. | | | 0.5 s of silence |

## How it is built

- **Toolkit** (`src/toolkit.js`): nodes with layout rects, z-order, hit-testing; laid out once. A node graph is frozen at load.
- **Everything is the paywall**: the only way to emit geometry is `emit(node, form, …)`. Each primitive carries its node id and form (self / instance / extrude / shard / glyph). A per-frame check throws if a primitive is not traceable to a node or its shape kind is not one the node can produce.
- **Gestures**: `GESTURES` = raw pointer events (t, x, y, phase). A fixed-step (240 Hz) simulation feeds them to the toolkit's hit-test and to the ✕'s deterministic evasion behaviour (threat detection → choose a cover spot by score → slide / hop / duck; stamina). The film's misses and the catch fall out of this; a check throws if they differ from the table. Strikes at 16/18/20/22 are ray-picked against the frame's primitives.
- **Renderer** (`src/render.wgsl`, `src/renderer.js`): WebGPU compute path tracer over signed-distance primitives (rounded slab, shell, ring, SDF-atlas text / glyph, Voronoi-clipped shard). CPU builds a BVH per sub-frame; GPU traverses it and sphere-traces each candidate inside its own box. Materials: stone, frosted and clear glass (stochastic reflect/refract), brushed metal, painted plastic, emissive UI. Sun as an area light (the ring), sky + aerial perspective, single-scattering dust with sun visibility (god rays), local emissive light. 16 jittered sub-frames per frame (shutter, pixel, light, volume) accumulate in float; bloom + filmic tonemap; a `flat` parameter collapses everything to exact UI colours for the screenshot opening and the calm screen.
- **Camera**: one parameterisation (focal frame, focal half-height, inverse eye distance k); k = 0 is orthographic. All keys interpolate continuously — one shot.
- **Colossus**: forward-kinematic rig (hips, spine, head, shoulders, arms, legs) built from button, plan-card, price-card, ribbon and check nodes; poses keyed with anticipation, overshoot and lag.
- **Destruction**: seeded 2D Voronoi cells clip slabs; shards fly ballistic (analytic, baked) with spin.
- **Score** (`src/audio.js`): synthesised at load, 48 kHz stereo, BS.1770 loudness measured and limited in code to −14 LUFS / ≤ −1 dBTP; the same module writes `soundtrack.wav`.
- **Free play** (`?play`): same toolkit, same evasion code, real pointer events, fatigue rises over ~30 s; catch → un-build → "Closed in N s" → paywall returns with "Try again".
