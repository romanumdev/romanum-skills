# Durable run rewards and active progression

Use the subsection relevant to the system in scope; not every game needs a cross-place payout protocol.

## Cumulative run and destination rewards

For cumulative server-authoritative results, persist a monotonic per-recipient, per-run watermark for each rewarded quantity. Credit only the positive increase over the maximum already accepted; equal or lower replays grant nothing. Keep this protection beyond any shorter request journal when the run can still be replayed. Define run identity, permitted revisions and retention/recovery limits.

Stage destination rewards durably and claim pending rewards atomically with the grant. Arrival animation, teleport acknowledgement or a destination scene opening must not mint the credit. Check equal/lower/higher cumulative results, interleaved claims, source/destination reconnect, lost acknowledgement and replay after short-journal eviction. A mock teleport does not verify live cross-server transport.

## Scoped live-ops claims

Declare account, run, day, week or visit eligibility and the exact rollover/time basis. Persist the relevant period/session marker with the grant. Preserve already-accepted reward/receipt versions and exact queued item identity across retunes, superseded sessions and recovery. A per-visit reset or a best-permanent-bonus rule is a game choice, not a default for every progression system.

## Active-time sampling

Sample eligible activity without yielding and continue collecting while one writer flushes. Subtract only the accepted batch; retain pending progress on failed/thrown writes. Validate the server action or eligibility event before counting it. Check a yielding writer, additional accrual during the flush, failure/retry, idle/death/location changes and stale sessions as applicable. Do not infer useful engagement from a counter alone.
