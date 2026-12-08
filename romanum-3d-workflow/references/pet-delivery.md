# Pet and companion delivery

Use for a game pet/companion whose identity, scale or behavior must survive rigging, animation and integration. Keep the approved reference and intended interactions authoritative; a good static model is only part of the delivery.

## Record the required states

Make a compact manifest of the approved reference/version, size/orientation, rig or motion mechanism, export/import requirements and required interaction states. Derive states from the game and reference: held, placed, following, idle, moving, acting or transitioning are examples, not a mandatory universal list.

For each required state record its trigger, pose/motion, entry/exit behavior, signature effects and any required sound. Preserve recognizable proportions, held/world scale and character-specific behavior. Use a different scale only when the brief explicitly calls for it. Do not drop distinctive motion or effects merely because a simpler generic idle looks acceptable.

Audio is required when the approved brief/reference calls for it; record intentional silence otherwise. If source audio cannot be heard, mark that comparison unavailable rather than inventing what the reference sounded like. Keep permissions/source evidence with audio and visual assets.

## Verify the integrated result

- Compare the actual in-game pet with the approved reference at matching views and useful gameplay distance, including held and world states when both exist.
- Capture normal-speed playback of each required motion and transition. An animation asset's existence, a still render or an export success does not show it plays correctly in the game.
- Listen to required cues at their real trigger, with relevant sounds/settings active. Check timing, volume, repeated playback and interruption/cleanup.
- Where ownership or other players affect the pet, verify the relevant local/server/other-client view and identity through pickup, carry, placement or other affected transfer. Distinguish model mismatch from state/replication hypotheses.

Use a proportionate [runtime verification record](../../romanum-roblox-production/references/verification.md). Deliver editable source, exports, required motion/audio assets and actual comparison/playback evidence, with missing or unrun checks explicit. Keep the reference-to-model and Blender delivery checks; this reference adds behavior acceptance rather than replacing geometry/material review.

For locomotion/action layering or what another client sees, use [character animation](../../romanum-character-animation/SKILL.md). The observer path must preserve the required pet states too; a local mirror is diagnostic evidence rather than a real second-client pass.
