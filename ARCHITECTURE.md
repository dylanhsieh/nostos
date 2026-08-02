# NOSTOS — architecture

One file, `index.html`. **The game is ONE island** — the Isle of the Cyclopes. Three.js r170 through a CDN import map; no build step, no
bundler, no framework. Recorded audio lives in `sfx/`. The gate lives in `tools/`.

```
odyssey-adventure/
├── index.html          the entire game
├── sfx/*.mp3           14 ElevenLabs cues, fetched same-origin
├── tools/judges.mjs    13 judges, run concurrently
├── tools/pad_check.mjs live DualSense hardware probe (needs a human thumb)
├── DESIGN.md           pillars, translation decisions, stated deviations
└── shots/              renders somebody actually looked at
```

---

## The frame

```
requestAnimationFrame
  ├─ raw = min(delta, 0.1)                    wall clock
  ├─ hitstop?  →  freeze the SIM only         render and input keep running
  ├─ acc += raw * SIM_SPEED                   the multiplier feeds the ACCUMULATOR
  ├─ while (acc >= 1/60) step(1/60)           fixed, up to 20 steps
  ├─ cosmetics(raw * SIM_SPEED)               bow pose, camera, particles, shockwaves
  └─ render
```

**The multiplier must never touch `dt`.** Eight steps of 1/60 is the same physics as one; one
step of 8/60 is a different game. The first build got this wrong and every measurement a judge
took at speed was quietly describing something nobody plays. The `timestep` judge holds the line
by firing the same shot at 1× and 6× and comparing the *trajectory* — height at a given distance,
which does not care what the clock did. Current agreement: 6 cm at 20 m.

A fixed step also makes the sim frame-rate independent, so a 120 Hz laptop and a 60 Hz monitor
produce the same fight.

`cosmetics()` runs on wall time on purpose — a ring-down or a particle decay belongs to the
frame, not to the simulation.

---

## Layers

**Input** — `readInput()` collapses keyboard, mouse and gamepad into one `IN` struct. Nothing
downstream asks which device produced a value. Keys are edge-triggered with a 0.15 s jump buffer;
polling inside the frame drops a press that starts and ends between two frames, which at 120 fps
is an 8 ms window.

**DualSense** — standard mapping, so no vendor remap. The part that matters is `buttons[6].value`
being **analog 0..1**: on a pad the trigger *is* the string, and letting it go is the loose. The
deadzone is **radial**; a per-axis one kills a component of a diagonal and snaps you to a cardinal
direction. Aim assist is stick *slowdown* while drawn, never magnetism.

**World** — procedural. `solids[]` is a flat array of AABBs; `hitsSolid()` does movement with
axis-slide fallback, `pointInSolid()` does arrow and line-of-sight tests. No spatial index — at
~120 volumes the linear scan does not show up in the profile.

**Entities** — boxes on small transform hierarchies. Gameplay drives transforms, never meshes:
hide every mesh and the game still plays. A generated model can replace any of it without a line
of combat code changing.

**Projectiles** — arrows are objects with gravity, substepped so a 118 m/s shaft cannot tunnel.
Nothing is hitscan. They land, they embed in bodies, and you walk out and collect them.

**Audio** — recorded cues from `sfx/`, fetched same-origin, each with a synthesised fallback.
The fallback is not dead code: it is the `file://` path, where `fetch` cannot reach a sibling
file. The draw is the one cue that tracks a continuous input, so its recording is rate-scaled by
the bow's own draw time and triggered on the pull's rising edge.

**Content** — `BOWS`, `HEADS`, `ENEMIES`, `LOOT` are tables at the top. Tuning must never mean
editing logic.

---

## The one number the game is about

`G.drawT`, 0..1. It scales damage 40% → 100% with a 110% window in the last 6%; it drives arrow
speed, camera FOV 90° → 80°, movement slowdown, the limb bend, the reticle arc, and the tremor.
Over-hold drains Steadiness, and low Steadiness puts spread on the shot — so the price of panic
is a miss, not a smaller number.

---

## Determinism

Loot and spread roll from a seeded `mulberry32`. The seed comes from `?seed=` when present, and
every judge pins `20260801`. Without that the gate rolled fresh spawns per load and the combat
judge passed or failed on dice — **a fence that flickers is one you learn to shrug at**, which is
worse than not having it. Two consecutive full gate runs are now identical check for check.

---

## The gate

`node tools/judges.mjs` — 13 judges, one headless page each, **all at once**. 84 checks in ~15 s
wall against ~87 s serial. Serial judging is how a gate becomes something you stop running.

| judge | what it refuses to let through |
|---|---|
| boot | console errors, an unbuilt world, any `localStorage` use |
| locomotion | dropped taps, a crouch that does not lower the eye, walking through walls |
| ballistics | a hitscan bow, a flat-earth arrow, a draw that does not scale damage |
| feel | the §3 spec: FOV travel, tremor ceiling, recoil, ring-down |
| impact | no debris, no embed, hitstop outside 30–50 ms |
| combat | enemies that stand still, a fight you cannot lose |
| recovery | a quiver you cannot run dry, an arrow you cannot get back |
| loot | fewer than 12 items, a compare card that does not compare |
| boss | a body worth as much as the eye, phases that never turn, a boss that cannot die |
| dualsense | a digital trigger, a per-axis deadzone, stick drift that creeps |
| timestep | a speed multiplier that changes the physics |
| audio | a missing cue, or anything fetched off-origin |
| audio-fallback | a game that goes silent when the samples do not load |
| perf | sustained fire below 50 fps p10, retried once because one dip is weather |

**Green is necessary and not sufficient.** Every judge passed on a build whose HUD panels were
stacked in the top-left corner, whose scene rendered as midnight with every light on, whose bow
limbs were square in cross-section and read as a brown pole, and whose Polyphemus had no neck so
his eye looked like a lamp on a crate. None of that is visible from state. Render it and look.

---

## Shape

The player reported "the first boss is still all cube" twice about a class whose source had
*already* been rebuilt out of `CapsuleGeometry`. Both reports were correct and the geometry was
never the problem:

```js
const mat = (color, r, m, extra) =>
  new THREE.MeshStandardMaterial({ ..., flatShading: true, ...extra })   // EVERY material
```

Flat shading discards vertex normals. A capsule with twenty radial segments renders as a
twenty-sided prism; a sphere renders as a geodesic lump. The mesh census said 8 capsules and 0
boxes while the screen showed a crate. Faceting is the right look for a boulder and a defect on a
body, so `mat()` (stone, ground, scrub) and `smat()` (flesh, cloth, worked metal, fired clay,
dressed stone) are now separate, and the `sculpt` judge asserts which is which.

The same lens holds the other two things nothing else can see:

| check | what it refuses |
|---|---|
| `parts(which)` | a body more than a third boxes, or with fewer than six capsule limbs |
| `shading()` | flesh flat-shaded, or rock smooth-shaded |
| `floaters()` | masonry whose underside is >1.2 m clear of the ground with nothing holding it |

`floaters()` came from a 26 m × 4 m lintel sitting at y 3.5 with its nearest column ten metres
behind it. From the spawn it hung across the sky as two flat bars — a lit face over a shadowed
underside — and read as a *rendering fault*. It was masonry placed where nothing could hold it.
The sanctuary is now a terrace: a floor cut at 0.68 (above the 0.569 terrain peak beneath it,
under the 0.70 ceiling `groundAt` will treat as walkable), stairs up the south face and down the
north, columns standing on the floor with their colliders raised to match, and architraves on the
columns. Ten islands is far too much stone to eyeball; the check runs on all of them.

---

## Scope

`VOYAGE_ISLANDS = 1`.

Ten islands were built. The player played them and said the later ones look awful, and they were
right: nine stages sharing three boss frameworks with new biome paint is padding, and a short game
beats a padded one. The voyage is now land, clear fifteen lesser cyclopes, blind Polyphemus, walk
back, put out from the shore.

The other nine stay in the table — `voyage()` keeps the full list in `ALL_STAGES` and hands the
game `slice(0, VOYAGE_ISLANDS)` — because the work in them is real and one number brings them
back. Every transition already reads `STAGES.length`, so nothing else knows the difference.

One rule this broke, worth remembering: `enterVictory()` skipped straight to the ending on the
**last stage**, a rule written for Ithaca, where there genuinely is no ship to walk back to.
Written as an index test it silently deleted the whole return leg the moment the voyage was cut to
one island — Polyphemus fell and the run ended on the spot. It keys off the island's `id` now.
**A rule about one specific thing must name that thing, not its position in a list.**

The `warlord` and `ithaca` judge lenses were removed with the scope, not kept limping. A fence in
front of code no player can reach reads as coverage it is not. Both notes in `judges.mjs` say
exactly which commit should restore them.
