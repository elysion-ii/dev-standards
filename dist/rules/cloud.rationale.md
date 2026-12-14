# Cloud Storage and Managed Services Standards — Rationale

Reasons for the rules in `cloud.md`. Each heading below matches the heading of the same
name in `cloud.md`, and each labeled entry gives the reason for the rule with the same
label there. This file states no obligation of its own: the rules are in `cloud.md`.

Cloud storage is reachable from anywhere by default, so a single permissive setting or a
leaked credential exposes data to the whole internet; these rules keep exposure limited even
when one layer fails.

## Storage Access Defaults

- **Keep storage containers private**: A misconfiguration or a permissive default otherwise publishes data to everyone, and public listing reveals what exists. Public assets are an exception only where the application's specification and rules designate them explicitly, so that public exposure is always a recorded decision.

## Encryption at Rest and Key Management

- **Encrypt stored objects with separated key governance**: When key management is separated from storage permissions, an attacker who gains access to the stored data still cannot decrypt it without also compromising the keys — defense in depth instead of a single point of failure.

## Short-Lived Signed Transfer URLs

- **Issue scoped, short-lived signed URLs for direct transfers**: A URL can be leaked or shared; limiting it to one object, one operation, and the shortest practical time keeps the damage of a leak to that. Such URLs carry a scoped grant rather than a caller's credentials, which is why `security.md` does not forbid them.

## Short-Lived and Managed Cloud Identities

- **Authenticate with managed identities or short-lived tokens**: Static long-lived keys leak through code, configuration, and logs, and rotations get missed; managed identities and short-lived tokens leave no long-lived secret to leak. Where an external constraint forces a static key, a secret store and a rotation schedule limit the exposure.

## Verified Backup Restoration

- **Periodically test restoring backups**: A backup that has never been restored is an assumption; only an actual restore shows the data is complete, can be decrypted, and works. Drills run in an isolated environment so a restore cannot damage production, and they are separate from automated test suites because they test operational recovery, not code.
