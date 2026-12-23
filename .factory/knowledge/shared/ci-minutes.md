<!-- shared: goldvalleysolutions/gvs-factory standards/ci-minutes.md @ 1914b1e0a6a559eee6b82b7e7751e9d584e70253. Change it at the source; /factory-reinitialize refreshes it. -->
# CI minutes standard

Version 2 (2026-10-30). Supersedes version 1.

CI minutes are a limited budget. All validation runs locally, before any merge to `test`. CI keeps only the work that must run on the hosted Git service.

## 1. Local verification

Before a pull request is merged to `test`, the developer agent runs every check locally on the exact head commit:

- Lint and type checks
- Unit tests
- Functional tests
- The Playwright e2e suite under `tests/e2e/` (desktop and mobile projects, stub LLM by default; screenshot and trace on every failure). It must PASS before any merge to `test` whenever the repo has an application runtime, suite, or configured e2e command. The narrow docs-only N/A in `standards/definition-of-done.md` is a native N/A row with recorded rationale, not a PASS and not invented desktop/mobile counts.
- Security: gitleaks (secrets), Semgrep (free rules, `p/ci`), `npm audit` or `pip-audit` (dependencies), and Trivy (`HIGH,CRITICAL`, `--ignore-unfixed`) on every image built from a Dockerfile
- Container checks: build each Dockerfile; when the repo has a compose file, bring the stack up and test against it

Docker is required whenever the repo has a Dockerfile or the compose variables are set. Without it the row is `MISSING`.

### Container variables

The factory knows no project names. Each project sets these in its `AGENTS.md` or verify command:

| Variable | Effect |
|---|---|
| `VERIFY_COMPOSE_FILE` | Compose file to use. Default: the first of `compose.yaml`, `compose.yml`, `docker-compose.yaml`, `docker-compose.yml` at the root |
| `VERIFY_COMPOSE_TEST` | Command run against the stack: `docker compose up -d --build --wait`, the command, then `docker compose down -v` (always) |
| `VERIFY_E2E_CMD` | End-to-end command. Default when `tests/e2e/` exists: `npx playwright test`. Runs while the stack is up, or on its own when there is no compose file. A configured command always stays applicable. |
| `VERIFY_E2E_NA_REASON` | Native docs-only N/A rationale. Accepted when there is no application runtime, no compose, no `tests/e2e/`, and no `VERIFY_E2E_CMD`. Records an N/A row with that rationale, not PASS. |
| `SEMGREP_CONFIG` | Semgrep rules. Default `p/ci` |
| `VERIFY_DIRS` | Directories to check. Default: `.` and first-level subdirectories with a project file |
| `VERIFY_DOCKER_TARGET` | Build target for the root `Dockerfile` of each checked directory |
| `VERIFY_DOCKERFILES` | Extra Dockerfiles to build and scan, for example `Dockerfile.worker` |
| `VERIFY_DOCKER_BUILD_ARGS` | Extra `docker build` flags, for example `--network host` |
| `VERIFY_SKIP` | Checks to skip (first word of the row, e.g. `mypy`); the row shows `SKIP` with `VERIFY_SKIP_REASON` (default "not part of this repo's gate"). Name each skip in the pull request. Gitleaks and Semgrep cannot be skipped. |

`VERIFY_COMPOSE_TEST` and `VERIFY_E2E_CMD` get `COMPOSE_PROJECT_NAME` and `COMPOSE_FILE` in their environment, so plain `docker compose ...` calls inside them hit the script's stack. A repo can commit these settings in `.verify-local.env` (`KEY=VALUE` lines; only `VERIFY_*` and `SEMGREP_CONFIG` are read, the file is never sourced, and the environment wins).

`scripts/verify-local.sh` runs these and prints the block below. Paste it into the pull request description. For work done through the factory, list the same checks as the gate's `commands` in `.factory/config.yaml`: the gate runs them on the exact commit, and its report is the block.

### Block format

- Title `## Local verification`
- Repo, branch, head SHA (`git rev-parse HEAD`), time, and a dirty-tree line
- The Playwright e2e result: real passes per project (for example `desktop 12/12, mobile 12/12`) when the suite ran, or native `N/A (rationale)` for an eligible docs-only repo. Never invent counts.
- A table with one row per command: command, result (`PASS`, `FAIL` or `SKIP` with a reason), duration
- An overall line: `Overall: PASS` or `Overall: FAIL`

### Example (fictional)

```markdown
## Local verification

- Repo: example-app
- Branch: feature/add-login
- Head SHA: 0123456789abcdef0123456789abcdef01234567
- Tree: clean
- Time: 2026-10-30 14:05 America/New_York

| Command | Result | Duration |
|---|---|---|
| `npm ci` | PASS | 21s |
| `npm run lint` | PASS | 6s |
| `npm run typecheck` | PASS | 9s |
| `npm test` | PASS | 14s |
| `npm run test:e2e` | PASS | 48s |
| `npm audit --audit-level=high` | PASS | 3s |
| `gitleaks dir` | PASS | 1s |
| `semgrep scan --config p/ci --error` | PASS | 30s |
| `docker build` | PASS | 40s |
| `trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1` | PASS | 12s |

Overall: PASS
```

## 2. Merge rule

- No Local verification block, a block with any `FAIL`, or a block on a SHA other than the pull request's head means **no merge**.
- Any new commit needs a new block.
- `MISSING` tools count as `FAIL`. Security scanners (gitleaks, semgrep) must be installed, execute, and pass; `--allow-missing` is not acceptance. A docs-only browser e2e N/A is recorded as an N/A row with rationale, not SKIP and not a missing-tool waiver.
- Agents merge to `test`. Only the human merges to `main`.

## 3. What CI keeps

- **Build and publish images** to the container registry on `push` to `test` or `main`, with `paths` filters limited to the Dockerfile and source directories.
- **Website deploy** from `main`.
- **Release workflow**, still gated by the human.

Pull-request-triggered test, lint and scan jobs are removed.

Exception: `gvs-plugins` keeps its `validate.yml` workflow running on every pull request (approved by Mike, December 11, 2026). It is cheap, and public contributors rely on it.

Security scanners must actually run: gitleaks and Semgrep are required to execute and pass in local verification. A missing scanner, a skipped row, or a silent skip is not acceptance (approved by Mike, December 11, 2026).

## 4. Optional `run-ci` label

A repo may keep one manual check workflow that runs only when a pull request has the `run-ci` label, or by `workflow_dispatch`, for a one-off run:

```yaml
on:
  pull_request:
    types: [labeled]
  workflow_dispatch:
jobs:
  check:
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.label.name == 'run-ci' }}
```

## 5. Rules for the workflows that remain

1. **Timeouts.** Set `timeout-minutes` to 10 to 15 on every job.
2. **Concurrency.** Cancel superseded runs:
   ```yaml
   concurrency:
     group: ${{ github.workflow }}-${{ github.ref }}
     cancel-in-progress: true
   ```
3. **Path filters.** Build only when the Dockerfile or source changes; never on docs-only changes.
4. **Cache container builds.** Use `docker/build-push-action` with `cache-from: type=gha` and `cache-to: type=gha,mode=max`.
5. **Document it.** Record these rules in each repo's `AGENTS.md`.
