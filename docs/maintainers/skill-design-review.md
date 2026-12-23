# HolyCow skill design review

The latest review is [2026-12-23](#upstream-review-of-2026-12-23). The first review follows.

Reviewed on 2026-10-20 against the repositories' then-current revisions. This compares workflow design and relevant source instructions; it is not a benchmark of agent performance.

## What each source contributes

| Source | Useful contribution | HolyCow decision |
| --- | --- | --- |
| [Matt Pocock](https://github.com/mattpocock/skills/tree/5beb35b040e3de97e54fa9e386d7e42d15c295c2/skills) | Dependency-aware questioning, evolving decision maps, experiments, vertical delivery slices, and distinct review perspectives. | Keep the existing workflow foundation. This is the same revision already credited by HolyCow. A clear request can still go directly to Build. |
| [pstack by Lauren Tan / poteto](https://github.com/cursor/plugins/tree/88d47514b82e7c44f00f2b2a72ff6dd12158038c/pstack) | Deliberate domain models, simpler interfaces, tracing consequences beyond the diff, and checking pivotal assumptions against running code. | Strengthen Build and Review without adopting the full orchestration framework. |
| [Addy Osmani's agent-skills](https://github.com/addyosmani/agent-skills/tree/aeac41d4d005999432bb7312f7ff06383a91d59d) | Standing quality requirements, protection against weakened checks, focused adversarial review, and operational verification. | Strengthen Init, Plan, Build, and Review. Keep detailed production guidance conditional. |

## Review of all ten skills

| Skill | Decision and reason |
| --- | --- |
| `holycow-guide` | Keep. It already selects the smallest useful next step and reads actual skill definitions. |
| `holycow-init` | Extend discovery to standing quality requirements. Link canonical policy; distinguish enforced checks, aspirations, and exceptions. Do not manufacture numerical budgets. |
| `hc-compass` | Keep. It already separates questions from delivery tickets, records evidence, and coordinates bounded research under the user's delegation rules. |
| `hc-refine` | Keep. Recommendations, dependency-aware rounds, factual investigation, partial answers, and optional glossary/ADR updates are already present. |
| `hc-lab` | Keep. It already offers executable experiments, fair alternatives, real-service evidence when necessary, and explicit limits on simulations. |
| `hc-plan` | Link standing quality requirements separately from acceptance criteria and include affected operational concerns in the delivery brief. |
| `hc-build` | Identify state ownership and invariants before implementation. Characterize behavior before refactoring, probe critical external assumptions, preserve checks, and retain a concrete resumption checkpoint. Load production guidance only for affected work. |
| `hc-review` | Follow serialized data and runtime dependencies beyond symbol callers. Check critical safety assumptions and changes that weaken tests or gates. Give authorized reviewers the contract and evidence without persuasive author framing. |
| `hc-pr` | Keep. Its existing evidence, compatibility, and recovery guidance already distinguishes a Git revert from undoing system effects. |
| `hc-retro` | Keep. It already prefers structural remedies over more instructions and distinguishes applied changes from demonstrated improvement. |

## Sources for the enhancements

From pstack:

- [Model the domain](https://github.com/cursor/plugins/blob/88d47514b82e7c44f00f2b2a72ff6dd12158038c/pstack/skills/principle-model-the-domain/SKILL.md) and [architect](https://github.com/cursor/plugins/blob/88d47514b82e7c44f00f2b2a72ff6dd12158038c/pstack/skills/architect/SKILL.md): caller needs, state shape, invariants, and recognizing a mistaken model.
- [Blast radius](https://github.com/cursor/plugins/blob/88d47514b82e7c44f00f2b2a72ff6dd12158038c/pstack/skills/blast-radius/SKILL.md) and [prove it works](https://github.com/cursor/plugins/blob/88d47514b82e7c44f00f2b2a72ff6dd12158038c/pstack/skills/principle-prove-it-works/SKILL.md): trace non-obvious consumers and test the assumption a safety claim depends on.

From Addy's toolkit:

- [Definition of done](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/references/definition-of-done.md) and [constraint-driven development](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/constraint-driven-development/SKILL.md): standing requirements and detecting weakened quality gates.
- [Code simplification](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/code-simplification/SKILL.md) and [doubt-driven development](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/doubt-driven-development/SKILL.md): preserve behavior and review artifacts against contracts without inheriting the author's conclusions.
- [Security](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/security-and-hardening/SKILL.md), [API design](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/api-and-interface-design/SKILL.md), [observability](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/observability-and-instrumentation/SKILL.md), and [shipping](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/shipping-and-launch/SKILL.md): access boundaries, retry safety, useful operational signals, and recovery.
- [Browser testing](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/browser-testing-with-devtools/SKILL.md) and [context engineering](https://github.com/addyosmani/agent-skills/blob/aeac41d4d005999432bb7312f7ff06383a91d59d/skills/context-engineering/SKILL.md): runtime evidence and restartable handoffs.

The affected standalone skills retain upstream MIT copyright notices in their own `LICENSE` files so attribution travels with selective installation.

## Deliberate boundaries

HolyCow does not adopt pstack's persistent mode, automatic external actions, fixed model defaults, or mandatory parallel design candidates. It does not adopt a mandatory spec phase, universal test ratios, numerical release thresholds, or repeated cross-model approval prompts from Addy's toolkit. These choices must fit the user's task, project, harness capabilities, and authorization.

Herdr remains optional. Claude, Codex, and Cursor keep explicit invocation controls. No additional skill, hook, global instruction, or agent runtime is introduced by this review.

## Evaluation still needed

The new cases in [Init](../../evals/holycow-init.md), [Plan](../../evals/hc-plan.md), [Build](../../evals/hc-build.md), and [Review](../../evals/hc-review.md) describe expected behavior; they are not passing results.

For live comparison, use equivalent fixtures and permissions in fresh sessions, keep expected results hidden from the executing agent, and record the skill revision, harness/model, actual outcomes, and observed context use. Include simple tasks to detect unnecessary process as well as failure cases. Repeat consequential cases before attributing a difference to the skill change. File validation and word counts cannot establish behavioral improvement or token savings.

## Upstream review of 2026-12-23

This compares each source with the revision HolyCow last used. Ponytail, HumanLayer, and EGM had no pinned revision, so their history was read from the date HolyCow adopted them. Start the next review from the revisions below.

| Source | From | To |
| --- | --- | --- |
| Matt Pocock | `5beb35b` | [`6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb) |
| pstack | `88d4751` | [`48669ee2`](https://github.com/cursor/plugins/tree/48669ee2546d78385e7ef9373fa389050f03b910/pstack) |
| Addy Osmani | `aeac41d` | [`702dac3`](https://github.com/addyosmani/agent-skills/tree/702dac3bb2282d8c88c003acb15070e21331cd08) |
| HumanLayer | 2026-10-20 | [`4d69d20`](https://github.com/humanlayer/skills/tree/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329) |
| Ponytail | 2026-10-21 | [`c018488`](https://github.com/DietrichGebert/ponytail/tree/c01848810e995f356b91dfcf5d1d24fa8c5dda67) |
| EGM | 2026-10-26 | [`b60338c`](https://github.com/google/elephant-goldfish-model/tree/b60338cdfbccfd2783ada25473513f3b2a20ac5f) |

### Adopted

| Skill | Change | Source |
| --- | --- | --- |
| `hc-build` | Mock behavior comes from the real contract. | Matt [#1580](https://github.com/mattpocock/skills/pull/1580) |
| `hc-build` | Dated checkpoints, rechecked on resume. | Matt [#1554](https://github.com/mattpocock/skills/pull/1554) |
| `hc-build`, `holycow-init` | A gate must be shown to fail before it counts as enforced. | Addy [constraint-driven development](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/constraint-driven-development/SKILL.md) |
| `hc-build` | Gitignored files are missing from fresh checkouts; layout settles before measurement. | Addy [CI](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/ci-cd-and-automation/SKILL.md), [browser testing](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/browser-testing-with-devtools/SKILL.md) |
| `hc-build`, `hc-plan` | The contract step is irreversible; declined and unknown outcomes differ; crashes and rollbacks need the real boundary. | Addy [migration](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/deprecation-and-migration/SKILL.md), [API design](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/api-and-interface-design/SKILL.md), [testing](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/test-driven-development/SKILL.md) |
| `hc-build` | Test a shared assumption after two failed fixes, correct the source of an invalid state, explain a measured number, and judge tests by two imagined edits. These predate the first review and were missed then. | pstack [premise](https://github.com/cursor/plugins/blob/48669ee2546d78385e7ef9373fa389050f03b910/pstack/skills/principle-attack-the-premise/SKILL.md), [root causes](https://github.com/cursor/plugins/blob/48669ee2546d78385e7ef9373fa389050f03b910/pstack/skills/principle-fix-root-causes/SKILL.md), [numbers](https://github.com/cursor/plugins/blob/48669ee2546d78385e7ef9373fa389050f03b910/pstack/skills/principle-explain-the-number/SKILL.md), [tests](https://github.com/cursor/plugins/blob/48669ee2546d78385e7ef9373fa389050f03b910/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) |
| `hc-review` | Check values on both sides of each limit. | Ponytail [#1634](https://github.com/DietrichGebert/ponytail/pull/1634) |
| `hc-review` | Disprove findings against callers, guards, and tests; run checks on a clean checkout of the reviewed revision. | Addy [code review](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/code-review-and-quality/SKILL.md) |
| `hc-review` | One comparison for commits and pending work; no cap on reviewer reports. | Matt [#1532](https://github.com/mattpocock/skills/pull/1532), [#1605](https://github.com/mattpocock/skills/pull/1605) |
| `hc-review`, `hc-build` | Give reviewers contradicting evidence, check inputs before dispatch, and reject findings only with checkable evidence. | Addy [doubt-driven development](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/doubt-driven-development/SKILL.md); EGM as design inspiration |
| `hc-refine` | Every reachable fact is checked before closing; questions stay stable while the user answers. | Matt [#1574](https://github.com/mattpocock/skills/pull/1574), [#1553](https://github.com/mattpocock/skills/pull/1553) |
| `hc-refine` | Separate the problems a vague description could mean. | pstack [reframe](https://github.com/cursor/plugins/blob/48669ee2546d78385e7ef9373fa389050f03b910/pstack/skills/reframe/SKILL.md) |
| `hc-compass` | Research leads to a user decision; unclear items keep the map open. | Matt [#1620](https://github.com/mattpocock/skills/pull/1620), [#1621](https://github.com/mattpocock/skills/pull/1621) |
| `hc-lab` | No summaries that let an agent skip the reference. | Matt [#1545](https://github.com/mattpocock/skills/pull/1545) |
| `hc-plan` | Difference-only briefs and a deferred list; parent named by title. | Addy [spec-driven development](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/spec-driven-development/SKILL.md); Matt `to-tickets` |
| `hc-pr` | Cut what does not help the reader and use real names. | HumanLayer [prose](https://github.com/humanlayer/skills/blob/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329/plugins/rpi/skills/rpi/references/prose.md) |
| `hc-retro` | Keep durable lessons; transcripts are data. | pstack [reflect](https://github.com/cursor/plugins/blob/48669ee2546d78385e7ef9373fa389050f03b910/pstack/skills/reflect/SKILL.md) |
| `holycow-init` | Split a glossary by meaning, not by package; judge staleness from history. | Matt [#1550](https://github.com/mattpocock/skills/pull/1550); Addy [documentation](https://github.com/addyosmani/agent-skills/blob/702dac3bb2282d8c88c003acb15070e21331cd08/skills/documentation-and-adrs/SKILL.md) |

### Not adopted

- **New skills:** Matt's `software-factory`, `perfect-docs`, and `ea`; pstack's `statechart`, `no-prose`, and `ketchup-video`; Addy's `accessibility-engineering`. They are separate responsibilities or technology guidance that can be installed alongside HolyCow.
- **`ponytail-task-to-pr`:** up to ten review rounds with automatic pushes and replies conflicts with HolyCow's bounded correction cycle and explicit authorization.
- **Deleting a superseded ADR (Matt #1507):** HolyCow follows the project's own supersession convention.
- **Only findings proven by a run (pstack `interrogate`):** this would discard requirement and standards findings. Review already labels source-only reasoning.
- **EGM Format Modules and fixed review stages:** these serve its document pipeline.

The new evaluation scenarios describe expected behavior and have not been run. Upstream measurements, such as Ponytail's for #1634, do not establish the same effect in HolyCow.
