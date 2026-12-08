# Runtime verification and acceptance

Use when reviewing an implemented game change or recording an observed defect. Select checks that could change the acceptance decision for that change; do not impose a full gameplay suite on a documentation or small visual edit. Execute gameplay only within the task's granted permissions.

## Keep a checkable record

Record the place/build or source version, scenario, starting state, device/input, expected result, reproduction steps, observed result and evidence location. Mark checks passed, failed or not run. Requirements, comments, plans, code inspection, successful generation/export, Studio application, Play testing and publication are distinct evidence states. A comment or implementation claim is not proof of runtime behavior.

Reproduce an original failure where it occurs. A Studio-only pass does not close a failure reported only in the intended test/live environment. Use an isolated test destination when needed and authorized; a test-place recommendation does not authorize publication or live-player changes.

## Select relevant scenarios

| Changed behavior | Useful acceptance scenarios |
| --- | --- |
| First loop/navigation | Fresh and returning state where relevant; best/worst assigned spawn or plot; first independent repeat; real target input. |
| Menus/rewards | Actual trigger; movement/jump and competing prompts; platform pause/People menu where relevant; usable close/claim route; accurate displayed and granted state; interruption or repeated claim. |
| Shared gameplay/items | One player and the required populated case; two distinct clients for affected shared state; owner/other-client views; join/leave/rejoin or late arrival where relevant. Trace authoritative identity through affected pickup/carry/place or equip transitions. |
| Timing-sensitive multiplayer | Representative latency/contending actions, feedback and outcome fairness. Treat a latency concern as a hypothesis until exercised; a single-client simulation does not establish replication correctness. |
| Eligibility/anti-abuse | The reported abuse route and legitimate knockback, spawn/reset, teleports or special movement that could trigger the same check. Verify server-owned eligibility and avoid losing earned/gifted/purchased progress through a false classification. |
| Audio/content branches | Enumerate the required zones/states/triggers in scope; listen to the actual cues, including less-traveled branches. Record omissions rather than claiming a whole-set pass after a convenient subset. |

Exercise recovery/cancellation and cleanup where the change owns temporary state. A round or shared interaction also needs an understandable end/recovery path; an unresolved stalemate is a prototype question, not proof that a particular mechanism must be added.

## Close the issue and handoff

Keep the reported behavior, current reproduction, fix and acceptance result separate. Assign an owner and a concrete expected outcome; "done", a future promise or praise does not close a runtime issue. Record whether the accepted change is only local, applied to a test destination or published. Do not reset a player's progression based only on a large number: inspect evidence distinguishing earned, purchased, gifted and exploited progression before a consequential action.

## Keep the regression contract current

Bind fixtures to the current modules, schemas and intended mechanic. When a mechanic changes, update or retire obsolete assertions rather than claiming a legacy suite verifies it. Keep a source/test contract conflict distinct from a freshly observed failing exit code.

Separate compile/static checks, isolated mocks, actual renders, device/input interaction, multi-client behavior and live-service round trips in the result. Historical pass counts are not current results. For shared payouts, exercise interleaved consumers and conservation; for persistence, include the relevant ownership/replay/failure cases from the production references.
