---
name: hc-plan
description: Use when the user wants to turn agreed ideas, decisions, a plan, or prototype findings into an implementation brief or dependency-aware delivery tickets.
license: MIT
disable-model-invocation: true
metadata:
  version: "0.1.0"
---

# hc-plan

Turn accepted understanding into work another session can implement and verify. Preserve the decisions and evidence; do not invent the missing design.

In a repository, use the HolyCow context linked by its instructions, or `docs/agents/holycow.md` when present. Read only relevant sections and reuse context already loaded. Continue without it; recorded capabilities may need rechecking in this session.

For a review-only assignment, inspect the supplied plan using the readiness guidance below and return findings and coverage limits. Do not rewrite the plan, publish tickets, or launch another reviewer.

## Gather the settled context

Use the conversation, provided plan, existing issue, Compass map, or Lab outcome. Read referenced source material and relevant updates, not just titles. For an existing system, inspect the affected responsibilities, interfaces, project instructions, glossary, decisions, and test conventions. Reuse context already gathered.

Separate accepted requirements, observed behavior, proposals, and unresolved questions. Resolve contradictions that affect the work before presenting it as ready. Preserve explicit exclusions and limitations of prototype evidence.

Do not repeat a full interview. Ask only about gaps that change scope, expected behavior, or verification, with a recommendation, reason, and trade-off. If further discussion or experimentation is needed, recommend `hc-refine` or `hc-lab` when available; do not require their installation. Keep affected work blocked while preparing independent settled work.

## Produce the right-sized brief

Honor the requested output: a brief, tickets, or both. A small change may need one ticket with its brief included. Reuse a suitable existing specification instead of rewriting it. For a change to behavior that is already specified and shipped, brief only the difference: current behavior, new behavior, and what must not change. Link the original and update it after the change ships. A long user-story inventory or a separate specification document is not mandatory.

Capture only what an implementer needs:

- **Outcome and scope:** The problem, intended behavior, affected users or systems, and explicit exclusions. List deferred ideas separately with a reason, so they are neither lost nor built by accident.
- **Accepted decisions:** Relevant contracts, constraints, and links to canonical decisions or experiments. Preserve important failure and recovery behavior.
- **Acceptance criteria:** Observable results that establish success, including consequential edge cases. Do not invent thresholds or turn implementation steps into acceptance criteria.
- **Verification:** Where the behavior can be exercised and what evidence is required. Prefer existing test boundaries and behavior-level checks; identify materially new test boundaries as proposals. Link the project's standing quality requirements separately from task-specific acceptance criteria; both apply.
- **Dependencies and uncertainty:** Required capabilities, open decisions, and operational considerations that actually affect delivery, such as access boundaries, retry safety, observability, or migration recovery. Include only affected concerns and leave unagreed thresholds explicit.

Describe responsibilities and interfaces rather than prescribing an unverified file-by-file implementation. Verified code pointers may help navigation. Include a small accepted schema, type, or state-transition snippet when it expresses a decision more precisely than prose; link its source and preserve its limitations.

Make the brief usable without the originating conversation: include consequential decisions and link canonical evidence. Keep one source of truth; omit discarded alternatives and raw transcripts unless they explain an active constraint. Readers may follow relevant dependencies beyond the initial pointers.

## Plan by verifiable outcomes

When tickets are requested, read [ticket design and storage](references/tickets.md).

Prefer narrow end-to-end increments through the layers actually affected. Each ticket should deliver behavior or evidence that can be demonstrated independently and fit a focused implementation session. Do not split mechanically into database, backend, and frontend tickets, or force a UI into backend-only work.

Where feasible, make increments independently releasable as well as testable. Splitting development into small tickets but regrouping every ticket for one release preserves the long feedback loop. Keep genuine compatibility dependencies explicit; do not invent independence or reopen an already accepted release solely to change its batch size.

Put observable acceptance criteria on every ticket and link the brief and relevant decisions. Keep one canonical brief rather than copying it into every issue.

Infrastructure prerequisites, justified preparatory refactors, and migrations may be separate when independently verifiable and necessary. Explain what they enable. For broad compatibility changes, use an expand-migrate-contract sequence instead of forcing slices that cannot work independently.

For changes across repositories, identify participating repositories, interface contracts, compatibility requirements, and rollout dependencies. Keep the complete outcome and its integration verification explicit even when implementation must be split.

## Check scope and dependencies

Show the proposed ticket names, what each delivers, and what blocks it. Recommend a granularity and explain material trade-offs. Seek confirmation where the breakdown introduces an unsettled scope, sequencing, or delivery choice; reuse an already-approved breakdown and existing publication authorization.

Dependencies express genuine prerequisites, not a preferred work order. Check for missing blockers and cycles. No blockers does not establish that simultaneous edits are safe; identify shared-code or ownership conflicts separately.

Check that every in-scope acceptance criterion is covered and that no ticket adds unaccepted behavior. Mark tickets with unresolved decisions or unmet prerequisites as blocked or draft. A closed decision record or excluded ticket is not automatically a delivered prerequisite.

## Check implementation readiness

A small, settled change needs a direct readiness check. For substantial work with consequential design uncertainty, use one fresh, read-only reviewer when delegation is authorized and available. An existing independent plan reviewer satisfies this role; do not launch a duplicate or let reviewers recruit others.

Give that reviewer the brief, accepted decisions, applicable project rules, and relevant source pointers without the drafting conversation or author's conclusions. Ask which missing contracts, failure behavior, prerequisites, or verification criteria would force an implementer to invent consequential decisions. Routine implementation choices and missing file-by-file recipes are not blockers. If fresh context is unavailable, check directly and disclose that it was not independent.

Validate findings against source evidence and accepted scope. Correct supported omissions within the planning authorization; leave unresolved product choices explicit. Use one pass and at most one focused recheck after corrections unless an existing user or coordinator policy specifies otherwise. Remaining material gaps stay blocked, not implicitly accepted.

## Save and hand off

Use the destination and write authorization in the user's request. Reuse the configured tracker or project planning location; local Markdown is available when no tracker is configured or the user chooses it. A draft-only request stays draft.

Verify created records and dependency links. On retry, reconcile existing records instead of duplicating them. Report partial publication and outstanding work accurately.

Return the brief and ticket links, the ready work, and the blockers. Readiness requires settled behavior, usable acceptance criteria, available evidence, and satisfied prerequisites. Keep Compass decision records distinct from delivery tickets and preserve parent status unless the user asked to change it.

This skill prepares implementation; an authorized readiness review does not authorize implementation agents, product-code changes, or execution of prepared tickets.

For a separately requested implementation, hand off the ready work to `hc-build` when installed. If it is unavailable, disclose that before proceeding directly within the user's implementation request.
