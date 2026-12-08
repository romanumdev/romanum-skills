---
name: romanum-roblox-production
description: Implement or review Roblox profile persistence, earned transactions, shared rewards, source-to-Studio parity and regression evidence. Use for state and delivery correctness; not routine concept pitches or a substitute for visual or gameplay review.
license: "Romanum Source-Available License 1.0; see LICENSE or https://github.com/romanumdev/Romanum/blob/main/LICENSE. Commercial project outputs are permitted."
---

# Roblox production correctness

Start from the supplied current source, intended state model and reported failure. Separate a source finding from a reproduced runtime failure. Preserve working architecture and the task's execution permissions; this guide does not authorize live-player mutations or publication.

- For source/generated/installed mismatches or a handoff, read [source parity](references/source-parity.md). Verify the relevant dependency graph and non-secret configuration at the reviewed revision.
- For profile ownership, inventory records, earned acquisitions or retry/replay behavior, read [profiles and transactions](references/profiles-and-transactions.md). State the ownership/schema contract and do not acknowledge an uncertain mutation as durably complete.
- For cumulative run/cross-place payouts, scoped live-ops claims or time-based progression, read [durable progression](references/cross-place-and-active-progress.md). Choose it only when those systems are in scope.
- For acceptance or a regression record, read [verification](references/verification.md). Select affected cases and distinguish static, mock, rendered, device, multiplayer and live-service evidence.

Economy policy, value/odds and allocation belong in [game economy](../romanum-game-economy/SKILL.md); device composition in [UI](../romanum-ui-workflow/SKILL.md); character motion/observer presentation in [character animation](../romanum-character-animation/SKILL.md). A technical invariant is not a new balance decision, a passed runtime check or permission to expand the feature.

## Lessons

- **Shared lifecycle events:** Two server scripts listening to the same death or state event can run in either order. Publish the shared timestamp once as an attribute and have the second script read it (or subscribe once), rather than assuming listener order.
- **Validate before crediting hit ledgers:** Assists and healing/mend hooks often read the same hit ledger. Validate every client combat report before recording the player as an eligible striker so a rejected report earns nothing.
- **Guard late replies on dead entities:** A late reply (such as a block or parry answer) can reach an entity after it has already died. Guard every reply on a dead entity before changing state or firing an event across all entity kinds, not only the one that reproduced the bug.
- **Sweep Toolbox models for nested backdoors:** A Toolbox animation pack can hide a server `Script` inside its animation `Pose` hierarchy that exits under `IsStudio()` and, on live servers, calls `require()` on an asset ID stored in a `NumberPose` (remote code execution). Before keeping any Toolbox model, sweep every nested script for numeric or `.Value` `require` calls, `IsStudio`/`JobId` gates, `getfenv`/`loadstring`, and suspicious numeric `Value`/`Pose` objects—read the `Source` directly; never `require` or run a suspect script to inspect it.
- **Full incident damage check after a backdoor:** Do not stop checking at the first `403`. When Open Cloud refuses a DataStore listing, Studio's `DataStoreService` (with API access enabled) can read the same live stores read-only, and Open Cloud version history (`published: true`) identifies the exact window infected versions were live. Audit DataStores, saved records, `MemoryStore` maps, and whether any live public servers still run an old version before declaring an experience clean.
- **Verify audio in actual recordings:** "It's in the code" is not proof players hear a cue. Record the running client with sound, verify the waveform/playback against the source asset, and check its level against the mix—a cue played too quietly or trimmed across its signature attack reads as missing.
- **Diff live Team Create against git before building on it:** Work edited live in Team Create may not be committed to git. Dump the live scripts and diff them against the nearest branch commit before authoring changes so you know what changed and what remains unchecked.
