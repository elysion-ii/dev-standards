---
status: accepted
---

# Specification Decision Authority and Self-Contained Reasons

## Context

`dist/rules/documentation.md` previously instructed authors to "Include non-obvious reasons" inside normative requirements, while `dist/rules/specs.md` (`Where Answers Come From`) recorded what an application must do without requiring who decided each behavior or why. In practice, business application specifications written under these rules still left future maintainers unable to tell whether a specification behavior could safely be changed or what constraint a replacement had to preserve, for four reasons:

1. **Writer-subjective threshold**: authors judge reasons obvious immediately after making a decision, so reasons are omitted silently and no reviewer or AUDIT pass can verify obviousness objectively.
2. **Provenance mistaken for rationale**: specifications often cite upstream document sections, issue numbers, or decision dates as "basis" or "source"; tracing provenance outside the repository or to an unlabeled internal decision never tells a reader *why* the behavior exists.
3. **Mutable rule outsourcing**: citing `docs/rules/` in place of stating the protected property inside the specification erases the specification's rationale whenever rule synchronization updates or retires distributed rule files, and hides whether an additional domain constraint also holds.
4. **No home for deep specification rationale**: `documentation.md` prohibited avoided alternatives inside specifications while restricting `docs/adr/` to "architectural" decisions, leaving rejected alternatives and revisit conditions for UI or behavioral specification choices with nowhere to live.

Meanwhile, `specs.md` used `user` both for runtime end users and for whoever answered specification questions, without separating requirements mandated by the requesting party from choices made by developers, and without preventing AI agents from inferring plausible reasons from code comments or inventing reasons as an independent decision authority.

## Decision

- **Require self-contained reasons separated from provenance (`dist/rules/documentation.md`)**:
  - Replace "Include non-obvious reasons" with **State the reason, not just provenance**, forbidding silent omission of reasons on "obvious" grounds and stating explicitly that provenance citations never substitute for stating what property, constraint, or goal is protected inside the repository.
  - Broaden `docs/adr/` (`Document Responsibilities`, `Placement Decision Table`) to **architectural, design, and specification decisions**, keeping concise current reasons (one or two sentences) inline while offloading rejected alternatives, multi-factor trade-offs, revisit conditions, or rationale shared across multiple requirements to `docs/adr/` (or `docs/adr/<App>/`) with a one-sentence conclusion and relative path at the requirement.
- **Separate decision authority into two human roles only (`dist/rules/specs.md`)**:
  - Rename `Where Answers Come From` to `Where Answers and Reasons Come From` and replace the overloaded `user` decision-maker term with **`requester`** (who defines what is wanted of the application; unchanged without requester agreement) and **`developer`** (who settles design or behavioral choices not fixed by the requester, including rule-dictated choices and AI-proposed options explicitly approved by a human developer; revisable by developers while preserving the stated reason and `docs/rules/`). Runtime actors are named `end user`.
  - Exclude AI agents from acting as decision makers and prohibit guessing or fabricating reasons from code, comments, or tests. Code comments remain unconfirmed candidate reasons until confirmed by a human decision maker.
- **Enforce per-decision granularity and permitted reason states (`dist/rules/specs.md`, `Decision Authority and Reasons`)**:
  - Require decision authority and a self-contained reason for each behavioral decision and constraint inside a specification requirement — especially event/error/boundary outcomes, deliberate omissions or prohibitions, exceptions to common requirements, and chosen thresholds, limits, or ordering/comparison rules — rather than one generic heading-level summary or boilerplate reasons on purely enumerative layout/wording lists.
  - Recognize explicit statements of unconstrained `developer` defaults/simplifications (so maintainers know no hidden constraint blocks change), undisclosed `requester` reasons, and unrecorded legacy history (solely when reconstructing existing applications whose original rationale is lost) — while forbidding "reason unknown" on any new `developer` decision.
  - Prohibit outsourcing specification reasons to `docs/rules/` or external documents, while permitting unchanged delegation to a common requirement within the same application's specification that carries the self-contained reason.
- **Propagate into `skills/specify-app/` and `.NET` skeletons**:
  - Update `skills/specify-app/SKILL.md` to capture candidate comment rationale during inventory, confirm decision authority and reasons in question rounds (including for existing requirements missing them), and author `docs/adr/` entries when required.
  - Update `dist/templates/dotnet/{en,ja}/spec.md.tmpl` and `app-rules.md.tmpl` in parity, and update `docs/specs/dev-standards.md` (`Required structure`).

## Alternatives Considered

- **Exempt rule-mandated requirements from stating reasons in specifications** — rejected: `docs/rules/` is synchronized independently across tags; when a distributed rule changes or retires, specifications that relied on pointing to it lose both why the behavior was chosen and whether a domain constraint also required it.
- **Add an `AI` decision-maker category alongside `requester` and `developer`** — rejected: creating a third authority invites agents to resolve open decisions without human confirmation, does not distinguish critical constraints from convenience choices, and obscures responsibility in shared specifications. Convenience choices proposed by an agent and approved by a human developer belong under `developer` with an explicit unconstrained-default reason.
- **Create a separate rationale ledger under `docs/references/<App>/` instead of broadening `docs/adr/`** — rejected: `specs.md` ledgers hold temporary implementation facts excluded from specifications (`unconfirmed-behavior.md`, `violating-behavior.md`) that disappear once resolved, whereas specification rationale persists alongside active requirements and matches Nygard ADR structure (`Context`, `Decision`, `Alternatives considered`, `Revisit when`).
- **Require one reason per `<ID>:` heading rather than per behavioral decision** — rejected: multi-bullet requirements routinely combine `requester` mandates with `developer` choices (such as deliberate non-actions); a heading-level summary masks missing rationale on individual decisions inside the requirement.

## Consequences

- Future readers of specifications compliant with `specs.md` can distinguish `requester` obligations from `developer` choices and see what constraint or simplification underlies each decision without consulting external documents or code.
- Existing untouched decisions in consuming repositories remain deferred under `specs.md` `Scope` until modified or processed by `specify-app`, avoiding a mass non-compliance break on adoption.
- Existing specification requirements encountered during `specify-app` that lack authority or reasons remain `Specified` requirements while their authority and rationale are confirmed or explicitly marked unrecorded, rather than being demoted into `unconfirmed-behavior.md`.
- No files are moved or renamed and no template tokens or mapping formats change, making this a **MINOR** release under `docs/specs/dev-standards.md`.

## Revisit When

- Specifications accumulate so many small UI/behavioral ADRs under `docs/adr/` that architectural decisions become hard to discover despite per-application `docs/adr/<App>/` scoping.
- Fresh-reader audits show confusion between `developer` decisions and `requester` agreements in single-maintainer repositories.
