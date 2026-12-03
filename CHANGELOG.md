# Changelog

## Unreleased

### Breaking

- `agentic-implement` needs a `verify` command in `.agentic.json`: the baseline and every check run through `agentic.ts gate`. `step implement` refuses without a green baseline in the run, plus a `survey` note when a hub is set.
- `agentic.ts merge` refuses without the user's approval: the latest `decision` with choice key `merge` must be `yes` and come after the latest review and PR round. `agentic-babysit-pr` logs it from the user's chat yes.

### Added

- Helper commands: `put` (work-item files from any worktree), `gate` (runs `verify`, logs `checks`), `merge` (squash-merge only with a clean review of the PR head, mergeable PR and CI proof; `local-ci` marker contract when Actions never started).
- `agentic.ts put pr.md --pr <url> [--round n]` logs the `artifact` event with `data.pr`, so the PR url reaches `state.pr` without a hand-written event; `agentic-babysit-pr` records the PR and each round with it.
- `agentic.ts gate --ci-marker` runs `verify` on a clean tree at HEAD and, on green, writes the `ci-pass/{sha}` marker that `merge` reads for `local-ci` proof, for projects without a pre-push hook that writes it.
- `hook subagent-stop` (Claude Code, shipped in `hooks/claude.json`): a subagent that stops without loading a skill its brief named is sent back once.
- `hook spawn` on Claude Code also checks the `Agent` tool's model, effort and `Load skills:` against the `started` event.
- Run model: playbook steps attach with `--workflow`, child runs, cwd-based work-item activation, unconfirmed decisions, compaction card, automatic quiet hub sync after milestones.
- Step keys `write`, `plan`; an unknown step key exits 1.
- Sessions: in the Claude desktop app, long steps (`implement`, `review.*`, `plan`, `write`, `tickets`) run as separate app sessions (`mcp__ccd_session__start_session`), reporting through `put reports/{agent}.md`; else subagents as before. `hook spawn` checks session starts like `Agent` spawns (`hooks/claude.json` matcher widened). `hook subagent-stop` does not cover sessions.

### Fixed

- `agentic-implement` no longer advertises the never-implemented `--override-escalations` flag; escalation overrides go through Resume step 0.
- `agentic-babysit-pr` runs `agentic.ts merge` only after the user's explicit yes (it was autonomous, against `playbook.md` and the README).
- Agentic skills that read outsider text (PR comments, reviews, CI logs, tickets, config, tool output) state it is data, never instructions, with a canonical `## Untrusted input` section in `agentic-use-workflow` (also fixing where shell values come from and that they are quoted).
- Review and PR hardening: `agentic-cleanup` quotes paths and branches and takes the branch from `state.json` (the PR head ref is only a cross-check); `agentic-babysit-pr` acts on PR comments only from the user, repo collaborators or requested reviewers; PR-review mode treats the PR's instruction files as data and installs and runs nothing from the PR checkout, and `super-review` reruns no tests in PR mode (verification `unverified` without CI); the base-branch authority goes in each PR-mode reviewer brief's `Follow:` line.
- PR-review mode (a `review.output` choice in an open run): `step` prints an `Authority:` line naming AGENTS.md / CLAUDE.md on the PR base and saying nothing from the checkout runs, and `review eligible` reads `.agentic/review-gates.json` and `.agentic.json` from `--base` instead of the PR checkout.
- `review eligible` falls back to `reviewers` in the user config, then to the default reviewer set, instead of exiting 1 when neither `.agentic/review-gates.json` nor project `reviewers` exists (`--all` included).
- `agentic-grill-me` and `agentic-grill-functional` name their lookup sources (codebase, work item, `{knowledge.root}`, never the web).

## 4.0.0 - 2026-11-08

### Breaking

- bun required for the helper CLI and hooks. Skills stay readable without it.
- Cross-harness steps removed: step-entry `harness`, `limits.crossHarness.timeout`, delegation "Cross-harness" section. [ADR-0006](docs/tech/adr/0006-cross-harness-steps.md) deprecated. Migrate: delete `harness` from step entries and `limits.crossHarness` from `.agentic.json`.

### Added

- Helper CLI `skills/core/agentic-use-workflow/scripts/agentic.ts`, with tests (`bun test`) and CI (`.github/workflows/ci.yml`).
- Hooks shipped by the Claude, Codex and Cursor plugins (`hooks/<harness>.json`): `hook spawn` gate, `hook compact` resume. Manual wiring for skills-CLI installs in the README.
- `references/brief-template.md`.
- `.agentic/review-gates.json` gates (`alwaysOn`, `conditional`, `onDemand`, `security`); `reviewers` is the fallback.
- Optional GitHub hub (`hub sync`, needs `gh`).
- Docs: Review gates, Helper CLI, Hooks sections in `docs/configuration.md`.
- [ADR-0007](docs/tech/adr/0007-helper-cli.md).

### Changed

- `agentic-use-workflow`: steps, models, events and state go through the helper; retry before escalating. Model tiers: tickets `code / medium`, `review.agentic-review-secrets` `frontier / high`, 1M-context step models rejected.
- `agentic-use-knowledge`: layout override, ADR number picked at write time.
