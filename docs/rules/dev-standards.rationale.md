---
status: active
created: 2026-12-14
---

# dev-standards Repository Rules — Rationale

Reasons for the rules in `dev-standards.md`. Each heading below matches the heading of the
same name in `dev-standards.md`, and each labeled entry gives the reason for the rule with
the same label there. This file states no obligation of its own: the rules are in
`dev-standards.md`.

## Language

- **English for maintained and distributed content**: The repository is public and consumed by repositories and readers whose language is not known in advance; English is the language every consumer can be assumed to read.
- **Localized template variants are exempt**: A localized variant exists precisely to give a generated repository documents in its own language; its parity with the English variant keeps the content identical.

## No Private References

- **No private references anywhere**: Consumers and the public know only the tag interface specified in `docs/specs/dev-standards.md`; a reference to someone's personal tooling or machine means nothing to them, leaks details of that person's environment, and breaks for everyone else.
- **What counts as private**: Concrete examples make the boundary checkable instead of a matter of taste.
- **Describe personal-tooling problems generically**: The underlying problem is what a later reader needs to understand the decision; the name of one person's tool tells them nothing they can use.

## Distributed content (`dist/`)

- **Distributed rules are token-free**: Rule files are copied verbatim with no token replacement, so a token would ship unreplaced; commands with real names belong to the one repository they describe.
- **No front matter or in-file marker in distributed rules**: Distributed files are copied byte-identical, and consuming repositories detect local edits and retired rules by matching file contents against this repository's tag history; front matter or a marker would either have to change per repository, breaking that match, or say nothing the tag history does not already say.
- **Every distributed rule file has its rationale pair**: Consuming agents read the rule files in full before every change, so rule files hold norms only and stay short; the reasons must still be complete and findable for boundary cases, exceptions, overrides, and rule changes. Identical headings and labels make the correspondence exact enough to check mechanically, so a rule can never silently lose its reason. Rationale: `docs/adr/0008-separate-rule-rationale-files.md`.
- **Distributed rationale is self-contained**: Consuming repositories receive only `docs/rules/`; a reason that points into this repository's ADRs or maintenance documents points at files the reader does not have.
- **Template tokens are interface**: Scaffolding tooling replaces tokens by name, so a renamed or removed token leaves text unreplaced in every repository generated with older tooling.
- **Language variants stay in parity**: A change made to one variant only makes generated repositories differ in substance depending on the language chosen.
- **Every rule, template, and tool file is registered in a mapping**: Tooling distributes only what a mapping names, so an unregistered file is never distributed and a stale row points at nothing; registering a rule and its rationale in one row is what makes tooling copy, update, and retire them together.
- **A tool is self-contained and documented**: A tool is copied out of this repository into another one; anything it needs that is not in its directory or named in its README is missing there.
- **A new mechanism inside an existing scaffold file gets a marker row**: Existing repositories already have the scaffold file and are never regenerated; retrofit recognizes and ports a mechanism only through its marker row, so a mechanism without one never reaches them.
- **Each mapping's structure is part of the interface**: Published skills parse the mappings; a structure they were not written for would be misread silently unless the format number tells them to stop.

## Published skills (`skills/`)

- **Skills hold procedure only**: A skill is installed once and used against many tags; a copy of a catalog, target path, or rule inside it would go stale against the tag it actually applies.
- **Skills are in the Claude Code format**: Users of other harnesses need to know which parts to adapt; stating the format and the adaptation notes tells them.

## Changing this repository

- **Spec-first applies to this repository too**: The specification is the contract consumers rely on; changing the structure first and the contract later leaves a window in which the contract is false.
- **Grep before renaming**: `dist/` and `docs/` cross-reference each other, and a stale reference in a distributed file ships to every consumer.
- **New or edited document → re-check against No Private References**: It is the rule most easily missed, because a personal tool or path name slips naturally into a Context or rationale section while drafting.
- **A core change creates no contradiction**: Consuming agents apply every shared file at once; a contradiction between two of them forces a guess, and stating a subject twice invites the copies to diverge.
- **New rule → matrix row**: The matrix is how AUDIT knows which stack rules need manual checking; a rule missing from it is never checked.
- **Impact check before editing distributed content**: Every change under `dist/` lands in every consuming repository at its next sync or retrofit, and the version number is how consumers learn what kind of change to expect.
- **`docs/specs/template-requirements.md` may name concrete .NET mechanisms**: The reference-realization column shows how each stack-agnostic requirement is actually met, which makes the requirements traceable to the template set; without it, a new stack would have no worked example.
- **Rule text goes to `dist/rules/`, never to templates**: Rule text in a template would be copied once at scaffolding and never updated by rule synchronization, so it would drift from `dist/rules/`. The app-rules skeletons are the exception because the files they seed are where a generated repository writes its own rules and their reasons.

## Growing the rule set

Rationale for the placement criteria as a whole: `docs/adr/0006-rebuild-rules-and-selective-distribution.md`.

- **Placement by applicability**: A rule placed wider than its readers is skipped where it does not fit, which teaches readers to skip; a rule placed narrower goes unread where it applies.
- **Principle versus mechanism**: A mechanism stated in a shared rule file binds every stack to one toolchain, while the property alone stays valid for all of them.
- **A conditional shared file states its condition first**: A factual condition gives every reader the same answer about whether the file applies; a condition phrased as relevance to the current edit turns skipping the file into an ad-hoc guess.
- **A conditional shared file carries only what its condition requires**: A hazard placed in a conditional file is missed by every application that lacks the domain but still has the hazard.
- **A new stack rule file needs two samples**: A stack rule file states mechanisms, and mechanisms drawn from a single repository carry that repository's platform and product choices into every consumer.
- **A new conditional shared file requires a stack-agnostic domain hazard**: Conditional files are distributed selectively, so a new one leaves unrelated consumers unaffected; it is justified only by a hazard that is real across stacks, otherwise it belongs to a stack or a repository.
- **The same rule in two stack rule files moves to shared rules**: A property stated twice drifts; once it holds for two stacks it is no longer stack-specific.
- **A new distributed rule file reaches every catalog and list**: Each of those places is read by tooling or readers to discover rule files; a file missing from one of them is invisible there.
- **A changed `Applies when` updates the `standard.md` list**: The list repeats each condition's opening so agents can recognize a missing domain; an outdated copy makes them report the wrong thing.

## Rule selection criteria

- **Current best practice is the default**: Established practice is already known to readers and tested by the industry; departing from it costs readers effort that only a concrete advantage repays.
- **Opinionated conventions require an engineering advantage and a stated reason**: A narrowing of general practice without a stated advantage cannot be evaluated later and will be ignored or argued over; the rationale entry is where every rule's reason lives.
- **Preferences without engineering advantage stay out**: A rule with no engineering advantage spends every consumer's attention and compliance effort for nothing.
- **Application-specific choices stay in specifications or application rules**: A choice that varies by product would be wrong for some consumers if shared, and they would have to override it.
- **Template tooling stays out of distributed rules**: Many consuming repositories were not generated from the templates; a rule naming template files would be meaningless or false there.

## Authoring distributed rules

- **Stack-agnostic files state ideals only**: A shared file that names a mechanism binds every stack to it; ideals and boundaries stay valid on all stacks, and the reasons live in the paired rationale file.
- **Stack rule files state means and stack constraints only**: Restating a shared ideal in a stack file creates a second copy that drifts from the first.
- **Scope by hazard**: A rule hidden in a conditional file is skipped by every application without that domain, even when the hazard applies to it.
- **Never add per-rule override clauses**: Stating overridability on one rule implies that the other rules cannot be overridden, contradicting the uniform precedence.
- **Enforcement matrix honesty**: A rule marked `Enforced` is not checked by hand; marking a partially guarded rule that way leaves its unguarded part unchecked forever.

## Verifying rule changes

- **Fresh-reader comprehension verification**: A writer cannot see the gaps their own context fills; only readers without that context reveal where a rule is ambiguous or a rationale fails to explain its rule.
  - **Rule files (without rationale files)**: Reading the rule files without the rationale files reproduces how consuming agents read them day to day, proving the norms stand on their own.
  - **Rationale files (paired with their rule files)**: Reading the paired rationale files confirms they actually work as supporting reasons when consulted, without adding unstated obligations.
- **Pass criterion and defect boundary**: A fixed pass criterion and defect boundary make verification converge instead of chasing every stylistic remark.
  - **Pass**: Consuming agents apply rules from the rule files alone, so the rules must be clear without their reasons and point clearly to where the reasons live; when consulted, the rationale files must accurately support the rules without sneaking in new rules or broken references.
  - **In-scope defects (must fix)**: Each listed defect makes readers misapply a rule, contradict another, follow a dead reference, or receive a missing, contradictory, or obligation-inventing rationale.
  - **Out of scope (do not fix)**: Means are deliberately left to stack rules, application rules, and specifications, and phrasing preferences on an already accurate rationale add churn without improving comprehension; prose bent to silence either would bury the rules and reasons.
- **Mechanical checks before completion**: These properties can be checked exactly by tools, which are more reliable than reading for them.
- **Escalate policy conflicts instead of compromising in prose**: A wording compromise over a real policy conflict hides the conflict and changes the rule's intent without anyone deciding it.

## Testing and specifications (overrides `dist/rules/testing.md`, `dist/rules/specs.md`, and `dist/rules/documentation.md` Requirement IDs and Source of Truth)

- **No tests or requirement IDs here**: This repository is not an application and has no test code to trace requirements to.
- **`specs.md` binds consumers only**: This repository makes no decisions at run time, so it has no decisions for `specs.md` to govern.
- **The distributed content is the fact**: This repository has no running code or tests; what it provides is its distributed content, and the `specs.md` procedure that resolves divergences in applications does not apply here, so divergences are resolved directly.
- **Distributed scripts are run**: Reading a script does not prove it works; recording how it was run lets a reviewer reproduce the check.

## Git

- **Work directly on `main`**: Consumers never read untagged `main` (`docs/specs/dev-standards.md` Versioning contract), so a commit on `main` reaches nobody until a release tag is cut; the tag, not a branch, is the gate that protects consumers.

## Releases

- **Tags are the consumption interface**: Consumers and skills read only tagged content, so an untagged change does not reach them; changes outside `dist/` and `skills/` affect no consumer.
