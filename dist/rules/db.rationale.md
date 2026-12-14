# Database Standards — Rationale

Reasons for the rules in `db.md`. Each heading below matches the heading of the same name
in `db.md`, and each labeled entry gives the reason for the rule with the same label there.
This file states no obligation of its own: the rules are in `db.md`.

A database outlives the code versions that use it and is shared by concurrent users,
instances, and sometimes other applications; these rules keep its structure, its data, and
the load placed on it under control across all of them.

## Schema Ownership

- **One owning repository per schema**: Changes from several repositories conflict, break the schema, and leave migration histories that disagree about what has been applied.
- **Non-owners treat the schema as external**: A consumer that alters a schema it does not own breaks the owner's migrations; documenting the dependency tells the owner and later maintainers what the consumer relies on.

## Database Constraints

- **Enforce structural invariants in the schema**: Application checks alone are bypassed by concurrent writes, by other applications writing the same data, and by bugs; only the schema sees every write.
- **Application pre-checks are for user feedback only**: A pre-check can give a clearer message, but it runs before the write and can be outrun by a concurrent one, so the constraint stays the guarantee and its rejection must still be handled.

## Schema Changes and Migrations

- **Versioned migration scripts only**: Committed scripts keep every schema change reviewable and reproducible in every environment; manual edits leave environments that differ in unknown ways.
- **Deterministic apply order**: Migrations applied in different orders in different environments produce different schemas.
- **Reference data belongs in migrations**: Baseline rows inserted by hand get forgotten in some environment, and the application then fails there.
- **Record applied migrations in the database**: The database itself is the only reliable record of what was applied to it; tracking by hand leads to migrations applied twice or skipped.
- **Forward-only once shared**: Another environment may already have applied a shared migration; editing or deleting it makes that environment's history disagree with the repository and blocks deployment. Sharing is the trigger — a push to any shared repository or environment — because from then on someone else can apply the migration without its author knowing; a migration whose distribution history is unknown is treated as shared for the same reason.
- **Convert existing rows on semantic change**: Without conversion, rows with the old meaning and rows with the new meaning sit silently side by side in the same column.

## Deploying Schema Changes

- **Keep migrations compatible with concurrent code versions**: Instances and clients rarely all switch to a new version at the same instant, so old and new code run against the same schema for a while.
- **Expand before contracting**: Dropping or renaming structure that live old code still uses breaks it during the rollout; removing it only after no running version needs it avoids that.
- **Apply migrations before dependent code**: Code that runs before its migration fails on columns and tables that do not exist yet.
- **Application-embedded databases migrate at startup**: No central pipeline reaches a database file on each installation, so the application is the only thing that can bring it up to date.

## Query Shape and Parameters

- **Execute set operations in the database**: Loading broad row sets only to filter or aggregate them in memory transfers unnecessary data and loads both sides, whereas the query engine can apply indexes and return only the rows needed. The cost of moving such a decision out of pure in-memory code is paid back by testing it against a real database, which also verifies the query itself. Small, stable reference data is the exception because caching it whole costs little and saves repeated queries.
- **Avoid per-row query loops**: One query per row of a previous result multiplies round trips with the data size (the N+1 problem).
- **Select explicit columns**: With a wildcard, an added column silently changes what every query returns, breaking positional reads and transferring data nobody uses; this holds even when today every column is needed.
- **Keep search predicates index-friendly**: Wrapping an indexed column in a function or expression prevents the index from being used, turning a lookup into a full scan.
- **Keep bound parameter counts within engine limits**: Engines have a hard parameter ceiling; a query whose parameter count grows with input fails once the input is large enough. A single transaction across chunks keeps an all-or-nothing write all-or-nothing.
- **Declare explicit parameter types and sizes**: Inferred types cause implicit conversions that disable indexes or change comparison results, and inferred lengths create a separate cached query plan for every distinct length; the mismatch can affect any parameter, not only those on indexed columns.
- **Bound and deterministically order list queries**: An unbounded list grows with the stored data; without a unique tie-breaker, rows with equal sort keys can move between pages, so pages duplicate or skip rows.
- **Stream large result sets**: Materializing an unbounded result set in memory exhausts it; reading and changing the same rows in bounded chunks avoids modifying a source while it is being iterated.
- **Set explicit query timeouts**: A stalled query or a lock wait would otherwise hang its caller indefinitely.

## Transactions, Concurrency, and Batching

- **Keep transactions short and pure-database**: A transaction held open across user interaction or network calls holds its locks for that whole time, causing blocking and deadlocks.
- **Choose isolation intentionally without dirty reads**: Dirty reads expose uncommitted rows and miscount data that is being moved, so decisions are made on state that never existed.
- **Batch large bulk writes cleanly**: One giant transaction causes lock escalation, blocks other users, and can exhaust the transaction log; per-chunk transactions avoid that wherever atomicity across chunks is not required, and idempotence makes an interrupted run converge on retry.
- **Retry transient concurrency failures carefully**: Unbounded retries never end, and retrying a transaction with external side effects would repeat those side effects.

## Access Control and Text Comparison

- **Least-privilege runtime account**: When the application is compromised or has a bug, data-only permissions keep it from destroying the schema; migrations still have the rights they need under their own credential.
- **Encrypted connections verify the server**: An encrypted connection to an unverified server can be intercepted by anyone who can pose as the server, so it protects nothing against eavesdropping and impersonation.
- **Align text collation rules with application rules**: Filtering, sorting, and uniqueness then behave identically in the database and in the application; a mismatch lets the database accept duplicates the application rejects, or the reverse.
