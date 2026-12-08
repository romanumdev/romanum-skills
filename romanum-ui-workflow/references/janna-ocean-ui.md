# Janna's ocean-themed UI study

Use this reference for a themed shop journey and its reward feedback. Adapt the visual responsibilities to the project's own art direction; the ocean artwork and exact layout are not assets or a template to copy.

## Source and evidence limits

- Creator: Janna, @janna_wrk; source described as **Ocean-Themed UI**, displayed 22 October 2026.
- [Original post](https://x.com/janna_wrk/status/2112895586168918032) and [video](https://x.com/janna_wrk/status/2112895586168918032/video/1).
- Reviewed from sampled frames across approximately 39 seconds on 23 October 2026. The times below locate samples, not measured animation boundaries or recommended durations.
- Audio is author-described only; it was not audibly verified. Source code, easing, performance, mobile behavior, backend correctness and accessibility were not verified.
- No source video, artwork or runtime assets are redistributed here. Visible purchase and owned states do not establish a completed transaction or an inventory grant.

## Observed sequence

| Approximate sample | Visible content |
| --- | --- |
| 0 s | Avatar on a baseplate with an illustrated wave **SHOP** entry button. |
| 3 s | A large, block-built, expressive angry blue wave. |
| 6 s | **TSUNAMI SHOP** uses cyan/blue, dark outlines, white text and gold purchase actions. Shell, sandcastle, palm, beachball, starfish, lifebuoy and foam decorations break the panel silhouette. Title, pearl balance, add-currency and close controls remain recognizable. Chest/gamepass groups and a name/rarity/stats hover tooltip are visible. |
| 13 s | Three chests are staged on a tropical 3D beach with a wave, palms and surfboard. |
| 16 s | Octopus and pufferfish reward icons have names, rarity and detail. |
| 18 s | A water-droplet full-screen transition. |
| 25 s | Gamepasses and pearl bundles appear in a scrolling view. |
| 31 s | A large upgrade icon and **X2 UPGRADE UNLOCKED** appear over the dimmed shop, with an **OWNED** state. |
| 38 s | Return to the avatar/baseplate view. |

The samples show the same ocean theme across the entry icon, palette, frame decorations, transition, reward stage and confirmation. They establish visible states; they do not show every intervening interaction or prove input responsiveness.

## Derived design recommendations

These are our design interpretations and implementation recommendations, not claims about Janna's code or measured UX results.

- **Carry one theme through the journey.** Define a small set of motifs, colors and shapes that can appear in the entry control, frame, transition, reward stage and confirmation. Translate those roles into the project's own theme rather than reproducing the ocean art or exact layout.
- **Compose a distinctive silhouette.** Layer separately authored image props behind and in front of editable native controls. Allow selected decorations to extend beyond the panel; keep scrolling content clipped within its own viewport. Decoration must not obscure title, balance, prices, detail, purchase, close or navigation focus.
- **Plan complete states.** Map entry, detail, scroll, selection, result, owned and exit before animating. Keep the functional hierarchy legible beneath the decoration. Use actual item and purchase state for result and owned labels; animation completion cannot grant an item or confirm a purchase.
- **Give major rewards a readable arc.** Plan anticipation, reveal, an identifiable result with name/rarity/detail, and a clear return. A separate themed stage can give a major reward room to read. Routine actions should use proportionate feedback; a full-screen transition is a deliberate beat, not a requirement for every click. Reuse the project's reward feedback recipe when it fits the event.
- **Separate first-use spectacle from repeat access.** Consider a fuller first opening and a fast repeat opening, with optional skip and reduced motion that preserve all essential information. [A viewer reply](https://x.com/memezch/status/2112911972719337898) warns that a long opening may delay buyers and become repetitive. Treat that as a UX counterweight to test, not measured conversion or retention evidence.
- **Support details beyond hover.** Provide a deliberate tap/selection detail state on touch and a focus/selection route on controller. Keep input focus with the active shop, detail or reward state; restore it on return. These device and accessibility choices were not demonstrated by the sampled video.
- **Bound the presentation.** Cap particles, image layers, concurrent sounds and transition coverage; stop effects and callbacks on close, skip or interruption. Choose decorative layering and input blocking deliberately. These are our implementation guardrails, not observed source internals.

## Runtime acceptance checks

Use actual screenshots and motion playback from the target UI. A compile, exported hierarchy or static concept alone does not establish completion.

- Capture entry, detail, scrolling content, selected item, reveal/result, owned confirmation and exit at real target display sizes. Compare the intended theme and silhouette while checking text, prices, balances, close controls, clipping and focus visibility.
- Inspect the complete sequence in motion, including first opening and rapid repeated openings. Check that repeat access is prompt, skip/reduced motion reaches the same truthful state, decorations do not intercept intended input, and interrupted sequences leave no overlay or effects behind.
- Exercise mouse, touch and controller detail/navigation where those devices are supported. Verify readable tooltips or their alternatives, scrolling, selection, purchase feedback, close and focus return on the actual device route.
- Verify result and owned displays against the real authoritative state, including pending/failed/cancelled actions. An attractive reward screen is not evidence of a successful grant.
- Listen to the implemented audio with the sequence, and check sound settings, overlaps and cleanup on skip/close. Report audio review as pending if it was not heard; the source samples do not supply verified sound design.
- Inspect target-device frame time and effect cleanup during repeated use. Report the screenshots, motion/audio review and device checks actually completed, with remaining verification gaps.
