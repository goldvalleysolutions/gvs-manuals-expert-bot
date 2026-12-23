<!-- shared: goldvalleysolutions/gvs-factory standards/definition-of-done.md @ 1914b1e0a6a559eee6b82b7e7751e9d584e70253. Change it at the source; /factory-reinitialize refreshes it. -->
# Definition of done: Gold Valley additions

The factory's own definition of done is `plugins/factory/references/definition-of-done.md`. The engine checks most of it: evidence for every criterion, the gate on the exact commit, the quality floor, independent review, scope, and the human's merge. This file adds what Gold Valley repos need on top. Projects import it through `shared_standards` (see `docs/adopt.md`), and the reviewer cites these rules by ID.

## Git flow

- **GV-001** Work items build on branches off `test`, and their pull requests target `test` (`pipeline.base_branch: test`). Only the human merges `test` into `main`. A merge to `main` is the publish switch (BOT-016).
- **GV-002** Lessons from rework rounds go to `/factory-feedback`. A lesson that only clarifies an existing rule may tighten it. A lesson that adds or relaxes policy needs the human's approval through `/factory-update`. An agent's say-so is never approval.

## Playwright end-to-end rule (2026-10-30)

Standing rule for Core and every bot repo:

- **E2E-001** All user-facing testing uses Playwright.
- **E2E-002** The repo keeps a committed Playwright suite under `tests/e2e/`. It runs on a desktop and a mobile project, with the stub LLM by default.
- **E2E-003** The suite has one opt-in live-provider smoke test, behind a marker or env flag, using a cheap model. Keys are never logged.
- **E2E-004** Every failure saves a screenshot and a trace.
- **E2E-005** The suite is one of the gate's commands (`commands.e2e` in `.factory/config.yaml`), so it must pass on the exact commit before any merge to `test`. Repos outside the factory run it through `scripts/verify-local.sh` (see `standards/ci-minutes.md`).
- **E2E-006** The pull request lists the suite result (passes per project) and the commit. The gate's report gives both.
- **E2E-007** The tester's evidence includes the suite.
- **E2E-008** New user-facing behaviour adds or updates its e2e tests in the same pull request.
- **E2E-009** A repo with no application runtime, browser UI or `tests/e2e/` records the e2e check as N/A with its reason. That isn't a pass. Secret and code scans still run and must pass.
