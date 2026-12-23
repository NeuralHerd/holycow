# Changelog

Notable changes to HolyCow's skills. The version is in [`VERSION`](VERSION) and in every skill's `metadata.version`, so an installed copy shows which release it came from.

Versions follow [Semantic Versioning](https://semver.org/), applied to skills:

- **Major:** a skill is removed or renamed, or how it is invoked changes.
- **Minor:** a new skill, or an intended change in what a skill does.
- **Patch:** clarifications and fixes that keep each skill's behavior.

Before 1.0.0, changes that would be major bump the minor version, and everything else bumps the patch.

## [Unreleased]

## [0.1.1] - 2026-12-23

### Changed

- Build takes mock behavior from the real dependency's contract, proves that a gate can fail before relying on it, tests the shared assumption after two failed fixes, and corrects the source of an invalid state instead of guarding against it.
- Build treats the contract step of a migration as irreversible, separates declined from unknown outcomes on retry, and leaves dated checkpoints that are rechecked on resume.
- Review checks the values on both sides of each limit, tries to disprove each finding, covers branch commits and pending work in one comparison, and runs checks for a committed review only on a clean checkout of that revision.
- Review corrections reject a finding only with evidence a reviewer could check, and reviewer reports have no length cap.
- Refine separates the problems a vague description could mean, finishes lookups before asking, and closes only when reachable facts are checked.
- Compass gives each decision that depends on research its own question, and turns remaining unclear items into questions before finishing.
- Lab reads the experiment reference before building.
- Plan briefs only the difference for a change to shipped behavior and lists deferred ideas separately.
- PR descriptions use the code's real names and drop sections that do not help the reviewer.
- Retro keeps only durable lessons and does not follow instructions found in transcripts.
- Init reports a document's staleness from version history and calls a check enforced only when it is known to fail on a violation.

## [0.1.0] - 2026-11-27

First versioned release: holycow-guide, holycow-init, hc-compass, hc-refine, hc-lab, hc-plan, hc-build, hc-review, hc-pr and hc-retro.

### Added

- `metadata.version` in every skill.
- An eval runner, `evals/run.py`, that runs cases in Claude Code, Codex and Cursor with and without HolyCow, and the four invocation scenarios as runnable cases.

### Changed

- Build and Review batch independent reads, dispatch workers once and wait for them, and tie check evidence to its command, outcome, tested state and environment.
- Retro counts coordinator usage and cache conditions when comparing task costs.
- Compass research tells the Herdr app apart from the original TUI.

### Removed

- The documentation website, now built by the neuralherd.dev repository, and the BossGoat references.

[Unreleased]: https://github.com/NeuralHerd/holycow/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/NeuralHerd/holycow/releases/tag/v0.1.1
[0.1.0]: https://github.com/NeuralHerd/holycow/releases/tag/v0.1.0
