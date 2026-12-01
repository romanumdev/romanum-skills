---
name: romanum-roblox-runtime-checks
license: "Romanum Source-Available License 1.0; see LICENSE. Commercial project outputs are permitted."
description: Verify Roblox gameplay changes from Luau source review through Studio playtesting. Use for replication, streaming, save and purchase reliability, lifecycle cleanup, or performance regression checks.
---

# Roblox runtime checks

Choose the smallest check that could disprove the change works. Do not turn a narrow fix into a full release audit.

1. **Identify the source of truth.** Check the repository's conventions and Roblox project mapping. Find the authoritative server code, the client presentation, and the state that must survive respawn, reconnect or server changes. If a source-controlled script is synced to Studio, edit the canonical file, not both copies.
2. **Check what you can actually run.** With only the repo, inspect the diff and run the project's existing Luau analysis, build or unit tests as applicable. Report those separately from Studio results. For Studio, confirm the connected place, current edit/play state and actual tool capabilities before acting. Use the [Roblox Studio MCP docs](https://create.roblox.com/docs/studio/mcp) rather than assuming fixed tool names or that a cloud session can reach someone's open Studio. Use an authorised test place, not production.
3. **Select relevant cases.** Use [the runtime check matrix](references/runtime-check-matrix.md) for specific checks. A solo run is not evidence of multiplayer replication, persistence or device performance. Use an observing client when a change is meant to be visible to other players.
4. **Report evidence, not confidence.** Record the build/commit or place version, test mode, number of clients, device or emulator if relevant, and observed outcome. Mark each claim as **source reviewed**, **automated check passed**, **observed in Studio/device**, or **not run**, as appropriate. Attach a log or capture for the important result if available. For a fix, replay the original scenario and one adjacent case; stop and hand off if the necessary environment is unavailable. Never treat this skill as permission to install a bridge, publish, run paid transactions or touch live data.

For visual/UI, animation or VFX changes, use the relevant Romanum creative skill for art direction; this skill checks that the effect behaves as intended at runtime.

## Credit

Brock Martin's [roblox-game-skill](https://github.com/brockmartin/roblox-game-skill/tree/3f38c3f6cce34d325b7e504bb7f39f41051d4c47) prompted this review. Romanum's guide is newly written and uses Roblox's official documentation for engine behaviour. No upstream prose, snippets, templates or tools are bundled.
