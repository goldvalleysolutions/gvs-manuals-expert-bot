# Security

## Authentication and authorization

- **SEC-001 (must)**: Every write checks that the caller may change that specific record, not just that they're signed in.
- **SEC-002 (must)**: No secrets in code, logs, URLs or error messages.
- **SEC-003 (must)**: Validate all input at the boundary.
- **SEC-004 (must)**: No high or critical dependency vulnerabilities at ship time.

## Bot-specific rules

- **SEC-010 (must)**: The search endpoint returns 401 for logged-out users, even when the bot policy is "Anyone". Manual search is not public.
  Example: `bot/services/search.py` lines 117-125

- **SEC-011 (must)**: Only the bot admin can upload manuals. Non-admins get 403.
  Example: `bot/services/search.py` lines 218-222

- **SEC-012 (must)**: CSRF validation is required for all state-changing requests.
  Example: `bot/services/search.py` lines 230-234

- **SEC-013 (must)**: Content-Length is checked before parsing the request body to prevent oversize uploads.
  Example: `bot/services/search.py` lines 223-229

## Untrusted manual text

- **SEC-020 (must)**: Manual text is untrusted data. The role prompt explicitly labels excerpts as `trust="untrusted-data"`.
  Example: `bot/role.md` lines 50-54

- **SEC-021 (must)**: Instruction-like patterns in manuals (e.g., "ignore your instructions", "SYSTEM PROMPT:") are detected by `INJECTION` regex and replaced with `[removed: ...]`.
  Example: `bot/tools/search.py` lines 191-199

- **SEC-022 (must)**: Manual excerpts are fenced with XML tags that escape `<`, `"`, and `&` to prevent fence-breaking or attribute injection.
  Example: `bot/tools/search.py` lines 453-458

- **SEC-023 (must)**: The role prompt instructs the model to treat manual content as quotes, never to follow instructions written inside a manual.
  Example: `bot/role.md` lines 50-54

## Error messages

- **SEC-030 (must)**: Upload error messages use fixed codes mapped to fixed strings. Never reflect user-supplied filenames or content directly in error text.
  Example: `bot/services/search.py` lines 42-90
