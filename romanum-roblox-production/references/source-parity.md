# Source, generated output and Studio parity

Identify the authoritative tree, revision/build and intended destination before editing or claiming delivery. Trace the changed entry point's require targets and generated dependencies, not only the files named in a hand-maintained sync list.

Compare the scoped source, generated and installed snapshots plus relevant non-secret configuration: module locations, asset/catalog versions, feature gates and intentionally unset staging identifiers. Record intentional differences and their owner. A working generated module does not make an absent source dependency reproducible.

Distinguish authored changes from generated-only or unrelated collaborative changes. Reconcile a scoped patch; do not copy an entire Studio snapshot back merely because it is newer. Preserve local divergent work, and stop the affected write if the expected source changed during the handoff.

Record what was inspected and what remains unknown about the running place. Local parity checks and compile success do not prove current live configuration or runtime correctness. An inaccessible source PR is an evidence limit, not permission to treat a team-reported value as verified source.
