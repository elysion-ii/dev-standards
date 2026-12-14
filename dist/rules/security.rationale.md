# Security Standards — Rationale

Reasons for the rules in `security.md`. Each heading below matches the heading of the same
name in `security.md`, and each labeled entry gives the reason for the rule with the same
label there. This file states no obligation of its own: the rules are in `security.md`.

Secrets and personal data cause lasting harm once they leak, and a leak is rarely noticed
when it happens; these rules keep such data out of the places it spreads from and make
stolen copies useless.

## Keep Secrets and Personal Data Out of Exposure Channels

- **Redact secrets and personal data from diagnostics**: Logs, exception messages, crash dumps, and error responses are copied widely — to monitoring systems, support staff, and end users — so anything written there leaks a second time far beyond the application. Error responses are included without exception, even for values the caller just submitted, because responses are themselves logged, cached, displayed, and forwarded by proxies, clients, and support tooling; an error can identify the failing field without repeating its value.
- **Keep credentials out of URLs**: URLs and query strings are recorded in server access logs, proxies, and browser histories, where credentials persist in plain text. A scoped, short-lived transfer URL is different: it grants one operation briefly and contains no caller credential.

## Secret Storage and Credential Management

- **Store secrets in platform secret stores**: Secrets in source code or plaintext configuration spread through repository history, distributed packages, and backups, and cannot be revoked from all of those copies. Short-lived or managed cloud identities avoid holding a long-lived secret at all.

## Data Protection at Rest and in Transit

- **Protect sensitive data in transit**: Traffic over shared networks can be read and altered by anyone on the path unless it is encrypted and the peer is verified.
- **Encrypt sensitive stored data with separated keys**: Authenticated encryption detects tampering as well as hiding content, and keys kept apart from the data mean that compromising the storage alone does not reveal it.

## Passwords and Cryptographic Randomness

- **Hash passwords with adaptive password hashing**: When stored credentials leak, plaintext is exposed immediately and fast hashes fall to brute force in a short time; deliberately slow, salted hashing makes each guess expensive.
- **Use cryptographic randomness for security values**: The output of a general-purpose pseudo-random generator can be predicted from earlier output, so tokens and codes made with it can be guessed.

## Authorization on Every Access

- **Enforce object-level authorization on a trusted boundary**: A caller can put another user's ID into a request; without a check on every record, they reach resources that are not theirs (insecure direct object reference). Hiding a control in the UI is no protection, because the caller can send the request without the UI.
