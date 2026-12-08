---
name: romanum-character-animation
description: Build or review Roblox character locomotion, tool/weapon actions, layered motion and observer playback using mandatory real-world motion references and biomechanical breakdowns. Use for gait, swings, transitions, joint ownership and multiplayer animation delivery; not static modelling, UI tweens or general particle effects.
license: "Romanum Source-Available License 1.0; see LICENSE or https://github.com/romanumdev/Romanum/blob/main/LICENSE. Commercial project outputs are permitted."
---

# Roblox character animation

## Hard rule: research a real reference before authoring motion

Never guess physical motion curves from memory or "generic video-game swing" clichés. Before writing a single keyframe, procedural `Motor6D` pose, or Blender curve for any physical action (tool swings, mining, chopping, melee combos, locomotion, climbing, casting, reloads, or emotes):

1. **Acquire or research a concrete motion reference first.** Use a user-supplied clip or reenactment, real-world sport/trade slow-motion footage, biomechanical kinesiology descriptions, or an open motion-capture/animation reference (see [reference-research-and-biomechanics.md](references/reference-research-and-biomechanics.md)).
2. **Write the 5-point biomechanical contract before keying:** grip and hand ownership, stance and foot plant, kinetic chain and arc plane, impact/recoil/fatigue cadence, and clean exit/prop stow.
3. **Check the actual rig and real gameplay follow camera.** Verify R6 vs R15 joint limits (an R6 limb is a single rigid block with no elbow or knee) and judge readability from the real in-game camera, not an arbitrary free-cam angle.

## Load the relevant references

- Before designing or revising any physical action, tool swing, or actor-coupled VFX timing, read [reference research and biomechanics](references/reference-research-and-biomechanics.md). It covers the mandatory pre-keying research protocol, the grounded two-handed tool swing (pickaxe/axe/sledgehammer), R6 two-handed prop ownership, progressive fatigue, clean prop exit, and motion-to-VFX coupling.
- For stride, air/landing transitions, stance, and joint ownership across layers, read [locomotion and joint ownership](references/locomotion.md).
- For what other clients see in multiplayer, read [observer playback](references/observer-playback.md); local motion and observer reconstruction are separate delivery paths.

## Core workflow

1. **Inspect before animating:** Read the target rig's joint hierarchy (`Motor6D` `C0`/`C1` rest offsets), existing animation controller, active prop pivots/datums, and gameplay input states (start, loop, cancel, respawn, move-interrupt).
2. **Preserve reference cadence and weight:** Match the reference's asymmetric timing—clear anticipation, sharp acceleration into contact, brief resistance/recoil, and grounded recovery. Treat timing values as tunable design choices unless measured from a supplied source.
3. **Own joints and props cleanly:** Declare which joints each action owns so locomotion continues cleanly on unowned joints, and ensure cancelling or stopping mid-loop cleanly stows or hides held props rather than leaving them frozen in front of the chest.
4. **Verify in normal-speed gameplay playback:** Review actual playback at normal speed and quarter-speed around peak swings from the real gameplay follow camera. Confirm foot grounding (no unintended foot-skating), smooth pose transitions (no single-frame limb snaps or 180° solver flips), and clean interruption. A rig file, successful import, or local mirror does not establish a real second-client multiplayer check.
