# NOSTOS — Phase 0 design summary

**Build target B** (Three.js, **first-person**). Vertical slice, single player, English.
Runs in the browser; **DualSense supported over Bluetooth**, so no native Mac build is needed.

> **Deviation from the original brief, stated plainly.** The master prompt describes a
> third-person cover shooter. On 1 Aug the user offered "you can make it a pure fps game, its
> fine", and I took it. Three reasons: it deletes risk 3 below outright — there is no follow
> camera left to push through a wall; the bow becomes the thing you are looking at, which is the
> whole premise; and it removes the character-model dependency that has cost this project the
> most time. **Cover survives as a mechanic** — it becomes crouch-and-lean against geometry
> rather than a snap-to-wall state, which is the more natural reading in first person anyway.

---

## Pillars, and what each one costs

**Precision over spray.** Damage scales 40% → 100% across the draw, with a 110% window in the
0.15 s at the top. The cost is that a panicked player does *less* damage — which is the point, and
the reason Steadiness drains on an over-held draw.

**Positioning is the weapon.** Cover is a verb. Snap, peek, arc-loose over the top, rotate. Enemies
flank rather than out-damage you, so the pressure is spatial, not numeric.

**Loot is myth.** Every drop names a bowyer, a region, or a grudge. Rarity is provenance.

**Gods are systems.** Armour segments, exposure windows, arena hazards. Gear lowers the skill
required; it never replaces it.

**Scarcity you can fix.** Arrows are objects. You shoot them, you walk out and get them back, and
walking out is the risk.

---

## Translation decisions I made, and why

**The draw *is* the weapon-class system.** Rather than six stat blocks, the six bows are six
positions on one axis — draw time against damage and pierce. Recurve 0.35 s / low, Longbow 1.35 s /
pierces. Everything else (crit, stability, quiver) modifies that trade. One mechanic, six feels.

**Ammo types are not damage types, they are *answers*.** Bodkin answers plate. Fire answers packs.
Bone-Whistle answers being flanked. If an arrow type only changes a number, it gets cut.

**Cover-shooter "suppression" becomes *exposure*.** You cannot suppress with a bow — the fire rate
is wrong. So enemies advance on you while you are drawn, and the arc-loose exists to punish a
turtling enemy. The tension is "I am committed to this draw and something is moving".

**Arrow recovery replaces the ammo economy entirely.** No ammo pickups. 40% base recovery means a
sustained fight *forces* you out of cover, which is where the difficulty comes from at low gear
level. Recovery % is a gear stat, so progression literally buys you the right to stay in cover.

**Weak points replace headshots** and are per-enemy, not per-species: eye, throat, wing joint,
ankle seam. That makes enemy identification a skill, not a reflex.

**TTK is enforced by the tuning table in §19, not by feel.** Thrall dies to one full-draw weak
point. Elite requires an armour break first. If a build violates that table, the build is wrong.

---

## Architecture

Fixed 60 Hz simulation with interpolated render — the same accumulator discipline as the
Whirlwind build, where the compression multiplier feeds the accumulator and never `dt`.

All content is data at the top of the file: bows, arrowheads, enemies, gear, boss phases. Logic
reads tables; a designer tunes without touching systems.

Pooled arrows, particles and damage numbers. No per-frame allocation in the hot loop.

Seeded RNG for loot, so a run is reproducible and a balance pass can simulate a thousand rolls.

**The model stays late-bound** (FLOW.md §0b). Gameplay drives bones, never meshes. POC 01 already
proves this: hiding all 54 meshes leaves a walking, controllable character. Odysseus can be
replaced by a generated mesh later without touching a line of combat code.

---

## Three risks

**1. The bow may feel floaty, and floaty is fatal here.** Travel time plus drop is the whole brief;
too much and it reads as lag, too little and it is a rifle. Mitigation: gravity and speed are
tuning constants, and the acceptance test is that drop is *observable* at 30 m — a fence, not an
opinion. This is the risk most likely to sink the slice.

**2. Arrow recovery could become tedious rather than tense.** Walking back for arrows is only
interesting under threat. If the fight is over, it is admin. Mitigation: recovery has a generous
pickup radius and a single key; and enemy waves are paced so recovery happens *during* a lull, not
after a victory.

**3. ~~Cover in third person fights the camera.~~ RETIRED by the first-person pivot.** This was
the risk that already bit once: the follow camera walked through a wall and left an empty frame
while every state fence read healthy. First person has no follow camera, so the failure mode is
gone rather than mitigated. The camera judge still runs — a retired risk that stops being
watched is how it comes back.

**3'. Its replacement: a bow you cannot see yourself holding.** First person costs the readable
third-person draw pose, so the draw must be legible from the viewmodel and the reticle alone.
Mitigation: the draw is on an ANALOG trigger, so L2 travel maps continuously to string tension,
and the HUD shows draw as a bar the gate can read as a number.

---

## Definition of done for Phase 1

Per §18, and each of these is a fence the bot can check, not a claim:
zero console errors · draw/arc/drop observable · recovery works and running dry is possible ·
armour break, weak points and statuses each have distinct feedback · enemies take cover, flank and
retreat, verifiable in the overlay · 12+ rolled loot items with equip/compare · Polyphemus with
three phases and one non-shooting mechanic · controls learnable without a manual · 60 fps with
20 entities and 100 projectiles.

---

## DualSense: what is verified, and what is not

**Verified in software.** Six parallel judges drive the game through a synthetic pad shaped from
the real device's Chrome report (standard mapping, 4 axes, 17 buttons, Sony `054c`/`0ce6`):
sticks move and look, Cross jumps, the radial deadzone survives a diagonal, and L2 arrives as
`0.42` rather than as `pressed`.

**VERIFIED ON HARDWARE — 2 August 2026.** A DualSense over USB-C, recorded in
`playtest/pad_hardware.json`: standard mapping, four axes, both sticks to full deflection, and
**L2 confirmed as an analog axis**. The user played the game with it and reported it working well.

Two things that only real hardware taught us:

- **Chrome reports the same pad differently depending on how it is attached.** Over Bluetooth the
  id carries `Vendor: 054c Product: 0ce6`; over USB-C it is just
  `DualSense Wireless Controller (STANDARD GAMEPAD)`. The fence asserted the vendor hex and would
  have gone red on a wired pad that worked perfectly. It matches the device name and the standard
  mapping now — the things that are actually stable.
- **An intermediate trigger reading is the proof, not a full squeeze.** R2 peaked at 0.161 because
  it was only partly pulled, and the check failed it for not reaching 0.9 — while 0.161 is itself
  something a digital button can never report. The check was asking whether the tester squeezed
  hard, not whether the trigger is an axis.
