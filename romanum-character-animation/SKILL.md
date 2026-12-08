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
4. **Verify in normal-speed gameplay playback:** Review actual playback at normal speed and quarter-speed around peak swings from the real gameplay follow camera. Confirm foot grounding (no unintended foot-skating), smooth pose transitions (no single-frame limb snaps or 180° solver flips), and clean interruption. A rig file, successful import, or local mirror does not establish a real second-client multiplayer check. Use the relevant [production verification record](../romanum-roblox-production/references/verification.md), leaving unavailable checks explicit. For game pets, also preserve the [pet delivery contract](../romanum-3d-workflow/references/pet-delivery.md); for geometry/material fidelity retain the 3D workflow.

## Lessons

- At a fixed travel speed, shortening stride length increases step cadence. Because an R6 leg is only 2 studs tall, even a 3-stud step is long for it; when a walk's stride looks overstretched, verify whether the faster cadence preserves the intended weight, or propose lowering walk speed alongside the shorter stride.
- A jog blend frequently retains a large contribution from the walk clip. Fade walk-only posture or limb adjustments cleanly to zero by jog speed, and compare final joint transforms at matching cycle phases before and after the change.
- Crowd-reaction tests that measure displacement from spawn pose pass even when extras stand frozen on screen after a single finished run or pause 6–38 frames between tasks. Tag each extra with a stable index attribute, measure rendered torso displacement between two film timestamps directly on screen, and keep nearby threats driving continuous behaviour (face, back off, strike, evade) rather than one-shot runs.
- On-screen movement metrics can still pass while a shot reads as static when figures back straight along the camera axis (yielding only a few pixels of apparent motion). Measure sideways screen crossings in pixels (for example, at least ~60 px across 0.5 s at 1357 × 838 for figures 40+ px tall), project the start pose through the end-frame camera so camera travel does not inflate the score, and ensure threat impacts land inside the foreground rank rather than far behind it.
- Driving an idle breath by scrubbing another animation's timestamp back and forth can trigger 180° limb-solver flips on frames where the underlying solve crosses a discontinuity. Pose once, cache the rest transforms, and layer the idle breath as an additive offset. Before calling a rig smooth, log per-frame joint deltas to flag sudden jumps or reversals and sweep procedural solvers at sub-frame steps.
- When a secondary pose layer (lean, flinch, react) claims joints over an active idle and writes a rest pose in one frame, characters snap visibly. Layer the reaction offset smoothly on top of the running idle with an ease-in curve, and check worst-case per-frame limb rotation at quarter speed (e.g., reducing ~139° snaps to under ~20°).
- Always evaluate melee and tool swings from the real gameplay follow camera computed from actual camera settings, never a guessed showcase angle. A two-handed blow struck squarely away from a camera behind the right shoulder hides behind the torso; rotate the upper chest slightly toward the camera side and align the chest (not just the root) toward the target.
