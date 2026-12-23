# Testing

## General rules

- **TS-001 (must)**: Every change ships with a test that fails without it.
- **TS-002 (must)**: Tests check behaviour through public interfaces, not implementation details.
- **TS-003 (should)**: Prefer integration tests through the API over unit tests of internals.

## Unit tests (`tests/unit/`)

- **TS-010 (must)**: Unit tests use pytest and run without Docker or Core running. They import the bot's modules directly.
  Example: `tests/unit/test_manuals.py`

- **TS-011 (must)**: Use `monkeypatch` for environment variables (`GVS_DATA_DIR`, `GVS_BOT_DIR`) and `tmp_path` for temporary directories.
  Example: `tests/unit/test_manuals.py` lines 26-30

- **TS-012 (must)**: Test functions that return user-visible text: verify injection patterns are removed, fences cannot be broken, and error messages match expected fixed strings.
  Example: `tests/unit/test_manuals.py` lines 90-131

## E2E tests (`tests/e2e/`)

- **TS-020 (must)**: E2E tests use Playwright with both desktop and mobile viewports (parametrized via `page` fixture).
  Example: `tests/e2e/conftest.py` lines 32-42, 224-226

- **TS-021 (must)**: E2E tests run against Core from source with the stub LLM (no API keys, no network calls to AI providers).
  Example: `tests/e2e/conftest.py` lines 100-106

- **TS-022 (must)**: Core is pinned by `CORE_SHA` constant. The suite refuses to run if the checkout is at a different commit.
  Example: `tests/e2e/conftest.py` lines 27, 62-73

- **TS-023 (must)**: On failure, save a screenshot and Playwright trace to `tests/e2e/artifacts/`.
  Example: `tests/e2e/conftest.py` lines 239-247

- **TS-024 (must)**: Each test module can define `HTTP_SETUP` dict for setup configuration passed to `Web.setup()`.
  Example: `tests/e2e/test_manuals_expert.py` line 34

- **TS-025 (should)**: Test both access policies ("anyone" and "signed_in") for authenticated endpoints.
  Example: `tests/e2e/test_manuals_expert.py` lines 88-104

## Image walkthrough (`scripts/manuals-expert-steps.sh`)

- **TS-030 (should)**: The image walkthrough script tests the built Docker image end-to-end: start container, run setup, verify health, test features, clean up.
  Example: `scripts/manuals-expert-steps.sh`
