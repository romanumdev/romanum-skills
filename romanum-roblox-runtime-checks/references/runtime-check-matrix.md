# Roblox runtime check matrix

Pick only the rows relevant to the change. A good case specifies the initial state, the action, the invariant and what would count as failure.

| Area | Case worth running | Expected evidence |
| --- | --- | --- |
| Replication and ownership | Start a Studio server with two clients. Have one client perform the normal action; watch the second client, then repeat after a respawn or late join if the feature persists. | Server state is authoritative. The owner and observer see the intended result without a duplicate effect or stale state. Review server-side validation of type, bounds, permission and relevant state; client checks are presentation, not authority. |
| Streaming | With streaming enabled, enter from outside the loaded area, leave, and approach again. If the change depends on a server-spawned model, verify the project's streaming policy and handle objects not yet available on the client. | No endless wait, missing interaction or duplicate UI/listener when content becomes available again. |
| Persistence | In a separate test experience, cover a new profile, a normal reconnect, and one relevant failure case with a test double or isolated fixture (for example: load failure, concurrent session or migration). | A failed load cannot save defaults over an existing profile. A successfully saved change survives reconnect. Existing session ownership and schema rules hold. Real persistence is unverified if only a mock was used. |
| Developer-product receipts | Test the grant handler with synthetic receipt fixtures: a first grant, the same purchase ID again, and a transient persistence failure. Review what happens if the player leaves before completion. | One durable reward per purchase ID across retries. The receipt is not acknowledged before the grant is durable, and a failed grant can be retried. The purchase-prompt closed signal is not proof of payment. |
| Cleanup | Repeat the affected spawn, screen open/close, equip, cast or encounter at least twice, then exit while it is active if relevant. | Connections, render bindings, tasks and temporary instances end with their owning lifecycle; no doubled sound, input, damage or visuals on the second run. |
| Performance | Run the same representative route and load before and after, on the same device and settings. Capture the worst moment on the target tier; use MicroProfiler if frame times spike. | Report measured frame-time behaviour and where time went. No universal part, FPS or player-count target is assumed. A desktop Studio run is not evidence of console or mobile performance. |
| Presentation and input | For a player-visible change, capture the intended view and check the relevant input mode, including focus/back behaviour on gamepad if supported. Watch the full transition, not just the final frame. | No cut-off, hitch or stuck focus; key visual and sound cues play once and in order. State whether a real device or emulator was used. |

Start with the existing test harness and keep controlled test state or test doubles out of production. If Studio is unavailable, give a handoff with exact starting conditions, player count, actions and expected observations. Do not label that handoff a passed test.

## Official references

- [Studio testing modes](https://create.roblox.com/docs/studio/testing-modes)
- [Securing the client-server boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary)
- [Instance streaming](https://create.roblox.com/docs/workspace/streaming)
- [Data stores and isolated Studio testing](https://create.roblox.com/docs/cloud-services/data-stores)
- [MarketplaceService.ProcessReceipt](https://create.roblox.com/docs/reference/engine/classes/MarketplaceService#ProcessReceipt)
- [MicroProfiler](https://create.roblox.com/docs/performance-optimization/microprofiler)
