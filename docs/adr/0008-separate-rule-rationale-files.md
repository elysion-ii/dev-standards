---
status: accepted
---

# Separate Rule Reasons into Paired Rationale Files

## Context

`dist/rules/documentation.md` (`Writing` — State the reason, not just provenance) required
every rule in `docs/rules/` to state its reason at the rule or its enclosing section, and
the distributed rule files did so inline, typically as trailing "so that ...", "because
...", or "preventing ..." clauses and as reason sentences opening a section. Two forces
pulled against each other:

1. **Regular reading cost**: agents in consuming repositories read every applicable rule
   file in full at the start of every session (the session-start hook lists every file
   under `docs/rules/`) and again at AUDIT step 1, so every word in a rule file is paid on
   every change, although most changes never need a rule's reason.
2. **Reason quality**: that cost kept reasons compressed into one clause, losing the
   nuance that decides boundary cases, exceptions, application-rule overrides, and rule
   changes — the situations reasons exist for — and several rules had no stated reason at
   all. Writing complete reasons inline would have grown the regularly read text of the
   distributed rules by roughly 80 percent.

Specifications are different: `specs.md` requires a decision authority and a reason at
each behavioral decision, and that reason is part of the decision record, read whenever the
decision is.

Separately, three gaps in `documentation.md` had been settled:

- Archiving a document that replaces an earlier one with the same role produced filename
  collisions in `docs/archive/<category>/` (handled only for plans, as "renaming on
  collision"), and an archive listing did not show when each document was retired.
- `Source of Truth` ranked "table-driven tests > reference document > current code", which
  put a document above the code users actually run and invited decisions based on stale
  documents.
- The `.NET` specification skeleton repeated that precedence.

## Decision

- **Pair every rule file with a rationale file**: each rule file `docs/rules/<name>.md` —
  distributed shared and stack rules and repository-authored application rules alike —
  has `docs/rules/<name>.rationale.md` beside it. The rule file states norms only (what to
  protect, what is required or prohibited, and the boundaries); the rationale file gives
  the reason for every rule under the same headings, labeled like the rule, states no
  obligation of its own, and stands on its own in the consuming repository (distributed
  rationale files never point into this repository's `docs/adr/`). Specifications keep
  their reasons inline.
- **Leave rationale files out of regular reading**: `standard.md` (`Required reading`,
  AUDIT step 1), the router templates, and the session-start hooks exclude
  `*.rationale.md`; an agent reads the rationale file paired with a rule when the rule's
  purpose is unclear, when the rule text does not settle a boundary case, or when
  considering an exception, an override, or a change to the rule.
- **Distribute, synchronize, and retire pairs as one unit**: each row of
  `dist/templates/shared/rules-mapping.md` names a rule file and its rationale file; the
  catalog moves to `Mapping format: 2`. `sync-rules`, `init-dotnet-app`, and
  `retrofit-dotnet-app` read format 2, the `.NET` template set gains
  `app-rules.rationale.md.tmpl` (en/ja), and retrofit's mechanism markers converge the
  session-start hook.
- **Check the pairing mechanically**: `docs/guides/release.md` gains a rule rationale
  pairing check (same title plus ` — Rationale`, same headings, same labels), run for
  `dist/rules/` and for this repository's own `docs/rules/`.
- **Date-prefix archived non-ADR documents**: a non-ADR document moved into
  `docs/archive/<category>/` takes the move date as a `YYYY-MM-DD-` filename prefix
  (`documentation.md` Naming, referenced from Lifecycle, Archive vs Delete, and the
  `docs/plans/` note); ADRs keep their `NNNN-` numbers.
- **Make running code the facts**: `Source of Truth` now states that current code and its
  tests are the facts of what the application does, every document is a reference, and a
  divergence is resolved — through `specs.md` for a specification, by correcting the
  document or fixing the code otherwise. The `.NET` specification skeleton follows.

## Alternatives Considered

- **Keep reasons inline but shorter** — rejected: it saves reading cost only by losing
  the nuance that boundary cases and overrides depend on, which is the problem in the
  first place.
- **One rationale document for all rules (or a `docs/rules/rationale/` subfolder)** —
  rejected: a single file must be read whole to find one reason and drifts from the rule
  files it describes; a subfolder breaks `documentation.md`'s flat active folders and
  hides the one-to-one correspondence that adjacent `<name>.md` / `<name>.rationale.md`
  files show in any directory listing.
- **Keep reasons in this repository's ADRs** — rejected: ADRs are not distributed, so
  consuming repositories would hold rules without reasons.
- **Separate rationale files for specifications too** — rejected: a specification's
  reason belongs to the individual decision it records and is read with it; `specs.md`
  keeps it inline.
- **Add rationale files as separate catalog rows without a format change** — rejected:
  tooling written for format 1 would distribute rule files without their rationale files
  or treat rationale files as unknown, breaking the pair invariant silently.

## Consequences

- Every rule now has a complete, stated reason one step away, while the rule files read
  before every change stay at their former size (the inline reason clauses removed from
  them roughly offset the text added for the new rules and the pairing instructions).
- The rules-mapping structure changed (`Mapping format: 2`), so this is a **MAJOR**
  release under `docs/specs/dev-standards.md`; skills copied from earlier tags stop and ask
  to be recopied.
- Consuming repositories gain the distributed rationale files at their next `sync-rules`
  run; repository-authored application rules files need their reasons moved into
  `docs/rules/<App>.rationale.md` (`retrofit-dotnet-app` does this for `.NET`
  repositories; `sync-rules` reports authored rule files without a rationale file).
- Existing session-start hooks keep listing rationale files until converged
  (`retrofit-dotnet-app` replaces them; `sync-rules` reports them).
- Every change to a distributed rule now also changes its rationale file, enforced by the
  pairing check.

## Revisit When

- Agents in consuming repositories routinely need reasons during ordinary changes, so
  that excluding rationale files from regular reading costs more than it saves.
- Agent harnesses gain a way to load a rule's reason on demand that makes a separate file
  unnecessary.
