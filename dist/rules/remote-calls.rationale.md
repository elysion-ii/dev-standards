# Remote Call Standards — Rationale

Reasons for the rules in `remote-calls.md`. Each heading below matches the heading of the
same name in `remote-calls.md`, and each labeled entry gives the reason for the rule with
the same label there. This file states no obligation of its own: the rules are in
`remote-calls.md`.

A remote system can be slow, down, overloaded, impersonated, or simply wrong, and the
application cannot fix any of that; it can only bound how long it waits, how hard it
retries, and how much it trusts what comes back.

## Timeouts and Cancellation

- **Set explicit timeouts on every call**: An unresponsive remote system otherwise hangs its caller indefinitely and ties up threads until none are left. One home for the default timeout policy keeps every client consistent and adjustable in one place.
- **Propagate cancellation**: An aborted or timed-out operation can then release its socket and other resources at once instead of holding them until the remote side answers.

## Bounded Retries

- **Retry transient failures only on idempotent operations**: Automatically repeating an operation that is not safe to repeat causes its side effect twice — a duplicate registration, a double charge.
- **Bound retries with exponential backoff and jitter**: Clients that retry in lockstep hit a recovering service all at once and knock it down again; growing, randomized delays spread the load, and an application-measured bound guarantees the retrying ends.

## Connection Reuse

- **Reuse managed network clients and connection pools**: Creating and disposing a client per call exhausts sockets and ephemeral ports under load; a bounded connection lifetime lets DNS changes take effect without restarting the application.

## Transport Identity and Response Boundaries

- **Enforce certificate and peer validation**: Without validation, anyone between the application and the remote system can pose as that system and read or alter the traffic. Tests may trust a certificate they created themselves because they control it, but switching verification off globally would leak into production.
- **Treat remote responses as untrusted input with size limits**: A failing or compromised remote system can return malformed or enormous responses; validating at the boundary keeps corrupt data out, and a size limit keeps a huge response from exhausting memory.
