# Profile ownership and earned transactions

## Own and validate the record

Declare the profile schema/version and session ownership mechanism before restoring mutable state. Acquire ownership, serialize mutations/saves, reject stale writers and define behavior after failed load, lease loss, overlapping close/save or ownership contention. Do not save a fresh default over an unresolved existing profile.

Validate record shape, types, bounded values, catalog identities and per-instance identity before sorting, indexing or applying it. Migrate known old schemas deliberately; reject or quarantine conflicting/duplicate records with a visible recovery path rather than silently discarding valuable ownership. A collection of unique catalog entitlements and an inventory containing several physical copies need different schemas.

## Commit earned mutations honestly

For an affected earned acquisition or exchange, persist a stable operation identity with the debit, exact selected outcome, grant and completion marker as one authoritative mutation. Resolve the exact owned instance being moved, sold or consumed; an ambiguous duplicate UID must not select several values and destroy only one object.

Retry the same logical operation after uncertain writes. Do not reroll, charge again or mint a different result while recovering its original outcome. Return pending/recovering until the authoritative result is confirmed, and return the same recorded result on replay. Only presentation may replay without granting again.

State the deduplication scope and retention window. A bounded short journal is not an unlimited replay guarantee; use a durable operation/run watermark where the business rule must survive eviction. Preserve the exact queued item and relevant economic version for accepted promises.

Choose focused checks: concurrent writers, stale sessions, invalid/duplicate identities, ambiguous commit, repeated requests, reload, lost acknowledgement and close/save overlap. Distinguish source/mock evidence from an actual service round trip. Paid receipt handling remains a separate existing server-authority contract; do not assume it automatically protects ordinary earned mutations.
