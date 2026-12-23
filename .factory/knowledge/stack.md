# Stack

| Layer | Choice | Version |
| --- | --- | --- |
| Runtime | Python | 3.11+ (via Core) |
| Web framework | FastAPI | via Core |
| Base image | goldvalleysolutions/core-bot | 0.3 |
| Container | Docker | (single image, no compose) |
| Testing | pytest + Playwright | (versions in tests/e2e/requirements.txt) |
| Linting | ruff | (latest) |
| Security scan | gitleaks, semgrep | (latest) |
| Shell lint | shellcheck | (latest) |

## Rules

- **ST-001 (must)**: Core 0.3 is pinned in `bot/bot.yaml` (`core: "0.3"`) and `bot/Dockerfile` (`ARG CORE=0.3`). Both must match. Never use `:latest`.
  Example: `bot/Dockerfile` line 9

- **ST-002 (must)**: The bot version is in `bot/bot.yaml` (`version:`) and must match `ARG VERSION` in `bot/Dockerfile`.
  Example: `bot/bot.yaml` line 7, `bot/Dockerfile` line 14

- **ST-003 (must)**: No external Python dependencies beyond Core. The bot pack is copy-only (`COPY bot/ /bot/`), no `RUN pip install`.
  Example: `bot/Dockerfile` line 20

- **ST-004 (must)**: Tests run against Core from source. E2E tests pin `CORE_SHA` in `tests/e2e/conftest.py` and clone or reference a matching checkout.
  Example: `tests/e2e/conftest.py` line 27
