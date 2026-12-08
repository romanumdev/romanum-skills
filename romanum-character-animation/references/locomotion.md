# Locomotion and joint ownership

Compare the approved motion reference at normal speed against actual gameplay playback. Review stride length and cadence relative to distance travelled and character proportions—not elapsed time at a single walk speed. For example, an R6 leg is only 2 studs long, so an exaggerated 3-stud stride reads awkwardly unless cadence and body lean support it.

## Transitions and blending

- Review idle, walk, jog/sprint, start/stop, sharp turns, jump/fall, landing, and action release together as one state machine.
- Fade walk-only adjustments cleanly out as speed climbs into a jog or sprint, and compare final joint transforms at matching phases before and after tuning.
- When a secondary layer (lean, flinch, hurt recoil, idle breath) joins a running track, compose it as an eased offset on top of the active pose rather than writing a rest pose in a single frame.
- Never synthesize an idle loop by scrubbing another clip's playback time back and forth; pose once, cache, and add gentle breathing as an explicit transform offset so joints never flip 180° across solver discontinuities.

## Joint ownership and cleanup

- Explicitly declare which joints each action owns (`Torso`, `Right Shoulder`, `Left Shoulder`, hips, head) and how layers compose by priority.
- Preserve locomotion cleanly on unowned joints during upper-body actions (or intentionally plant lower-body stance for heavy grounded swings), and release owned joints smoothly back to the active gait or idle on exit.
- Test interrupted and overlapping actions, equipment swaps, movement cancels, respawn, and character removal so no stale `Motor6D` transform, held prop, or connection leaks.
- A visually smooth local rig does not prove multiplayer fidelity; follow [observer playback](observer-playback.md) whenever other clients see the character.
