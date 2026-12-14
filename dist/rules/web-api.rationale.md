# Web API Standards — Rationale

Reasons for the rules in `web-api.md`. Each heading below matches the heading of the same
name in `web-api.md`, and each labeled entry gives the reason for the rule with the same
label there. This file states no obligation of its own: the rules are in `web-api.md`.

A published API is called by code the application's developers do not control and cannot
update, often at volumes they do not choose; its contract and its limits have to protect
both the callers and the service.

## Uniform Error Format and Status Codes

- **Consistent error payload across every endpoint**: Callers can handle errors from every endpoint with one piece of code; leaked exception details and host information help attackers and confuse callers.
- **Use HTTP status codes per protocol semantics**: Proxies, HTTP client libraries, and monitoring decide success or failure from the status code; an error wrapped in `200 OK` is counted as a success by all of them.

## Bounded and Paginated Collections

- **Enforce pagination and maximum page size on variable-length lists**: A collection that grows with stored data eventually produces a response too large to build or send; without a total sort order, items with equal sort keys can change position between page requests, so pages skip or repeat them.

## Backward-Compatible Evolution and Versioning

- **Evolve published schemas compatibly or version explicitly**: External callers cannot all be updated at once, so an incompatible change in place breaks every integration that has not yet changed; a new version lets them migrate on their own schedule.

## Request Size and Rate Limits

- **Bound request payload sizes upfront**: Rejecting oversized bodies, headers, and query strings before buffering keeps a single large request from exhausting memory or being used to deny service.
- **Enforce rate and concurrency limits**: A traffic spike — accidental or malicious — otherwise exhausts the service for every caller; standard throttling responses tell well-behaved clients when to retry.

## Transport Encryption and Credentials

- **Require encrypted transport for exposed APIs**: Without encryption, credentials, payloads, and responses can be read or altered by anyone on the network path.
- **Accept credentials in headers or bodies over encrypted transport only**: Credentials in URLs are recorded unencrypted in access logs, proxies, and browser histories, where they outlive the request.
