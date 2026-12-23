# Key flows

Flows where a defect costs the most. Test planning and the coverage audit treat these as key.

## 1. Manual upload

User uploads a manual file → validate CSRF → check content-length → check file type → check magic bytes (PDF) → extract text → check for searchable content → write atomically → update search corpus.

**Risk**: A bypass could allow XSS (via filename), arbitrary file write, or denial of service (via large/malicious PDF).

**Key tests**: `test_admin_upload_replaces_demo_manuals`, `test_upload_*` in `tests/unit/test_manuals.py`

## 2. Manual search

User query → tokenize and stem → search corpus → rank by TF-IDF → fence results as untrusted data → return to model.

**Risk**: Injection from manual text could manipulate model behavior. Missing fence could allow XSS.

**Key tests**: `test_injection_in_manual_is_removed_and_fenced`, `test_fence_cannot_be_closed_from_inside_a_manual`

## 3. Chat search flow

Chat message → model calls `search_manuals` tool → actor check → search corpus → format results with fence → model cites results → reply with `/r/manuals-expert/` pointer.

**Risk**: Unauthenticated access, missing actor check, or skipped fence could expose data or enable injection.

**Key tests**: `test_chat_visitor_must_sign_in`, `test_chat_search_manuals_cited`

## 4. Logged-out access control

Request to `/r/manuals-expert/*` → check authentication → 401 or login redirect if not signed in.

**Risk**: Public search endpoint would expose customer manuals.

**Key tests**: `test_logged_out_search_is_401`, `test_unauthenticated_search_is_401`
