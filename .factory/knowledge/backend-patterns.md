# Backend patterns

## Tools

- **BE-001 (must)**: Tools are registered with `@tool()` decorator from `core.sdk` and must have a JSON schema for parameters.
  Example: `bot/tools/search.py` lines 530-550

- **BE-002 (must)**: Tool functions accept `store`, `actor`, and tool-specific parameters. Return a string for chat display.
  Example: `bot/tools/search.py` lines 513-525

- **BE-003 (must)**: The `actor` parameter must be checked for authentication. Visitors (`actor=""` or `actor="visitor"`) cannot access sensitive operations.
  Example: `bot/tools/search.py` lines 519-522

## Services (web pages under /r/<slug>/)

- **BE-004 (must)**: Service routes use `@user_level` decorator from `core.auth`. They handle auth internally, refusing logged-out users even when the bot policy is "Anyone".
  Example: `bot/services/search.py` lines 117-125

- **BE-005 (must)**: Upload endpoints validate CSRF tokens using `csrf.valid()` from `core.auth`.
  Example: `bot/services/search.py` lines 230-234

- **BE-006 (must)**: Uploaded files are validated before processing: check content-length, file extension, and magic bytes for PDFs.
  Example: `bot/services/search.py` lines 222-247

- **BE-007 (must)**: Files are written atomically with exclusive create (`open(path, "xb")`) to prevent overwriting.
  Example: `bot/services/search.py` lines 272-279

## Data and search

- **BE-008 (must)**: Manual text is treated as untrusted data. Instruction-like patterns are removed via `INJECTION` regex and replaced with `[removed: instruction-like text in the manual]`.
  Example: `bot/tools/search.py` lines 191-199, 340-346

- **BE-009 (must)**: Search results are fenced with XML-like tags that escape all HTML entities (`_fence()` function), so manual content cannot close the fence or inject attributes.
  Example: `bot/tools/search.py` lines 453-487

- **BE-010 (should)**: Text extraction results are cached by `(path, mtime, size)` tuple to avoid re-parsing on repeated searches.
  Example: `bot/tools/search.py` lines 315-337

## PDF handling

- **BE-011 (must)**: PDF text extraction uses `core.pdf` module, which runs in a child process with timeout, rlimits, and concurrency limits.
  Example: `bot/tools/search.py` lines 250-257

- **BE-012 (must)**: PDFs with no readable text (scanned, too few words, or zero indexed sections) are rejected on upload with a clear error message.
  Example: `bot/tools/search.py` lines 287-309, `bot/services/search.py` lines 250-256

## Error responses

- **BE-013 (must)**: Web upload error responses use redirect with a fixed code parameter (`msg=code`), mapped to fixed strings in `MESSAGES`. Never show user-supplied text in error messages.
  Example: `bot/services/search.py` lines 42-90, 281-283
