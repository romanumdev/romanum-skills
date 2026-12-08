# Stable audio cues

Use a stable cue key rather than heuristic object names when an effect or character depends on reusable sounds. Record each cue's authorized source/asset, intended trigger, owner, load/availability status, settings/mix role and deliberate missing-cue response. Keep a missing asset, a placeholder, a failed load and intentional silence distinguishable.

Resolve cues through that manifest and report required missing cues rather than silently skipping them. Preserve the existing cast/action lifecycle: delayed and overlapping audio must not outlive or attach to a reused owner. Existing cleanup rules still apply.

Verify actual playback at the real trigger and intended settings, including repeated/overlapping cases and the relevant content branches. Preload success or an object named correctly does not verify audible timing, comfort or a faithful reference. If the source clip was not heard, do not invent its audio. The [production evidence record](../../romanum-roblox-production/references/verification.md) distinguishes these checks.
