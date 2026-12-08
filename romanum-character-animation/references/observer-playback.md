# Owner and observer playback

Define the local-owner animation path and other-client reconstruction separately.

## Network contract and server authority

- Keep gameplay authority (hits, stamina, cooldowns, tool state) server-owned. Never let a cosmetic animation relay grant damage or bypass validation.
- Specify a bounded, validated action message carrying only actor identity, action ID, start timestamp/sequence, and cancellation state. Reject unknown IDs, out-of-range numbers, and spammed requests per player.
- Persist or replicate durable presentation state (current stance, equipped weapon/tool, active loop state) via attributes or state snapshots so late-joining or streaming-in observers reconstruct the right stance immediately without replaying transient one-shot events.

## Lifecycle and verification

- Handle late/expired actions, mid-action cancels, character respawn, streaming out/in, and player removal so observers never get stuck with frozen poses, lingering props, or leaked connections.
- When multiplayer delivery is in scope, test with a real second client (e.g. Studio Local Server with 2 players) including late arrival and mid-action interruption. Record owner view, observer view, interruption, and cleanup separately; a local mirror alone is diagnostic, not proof of observer parity.
