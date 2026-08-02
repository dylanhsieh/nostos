# NOSTOS — architecture

One file, `index.html`, ~1,700 lines. Three.js r170 through a CDN import map; no build step, no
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
