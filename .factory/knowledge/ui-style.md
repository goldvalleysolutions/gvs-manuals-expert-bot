# UI style and frontend rules

This bot uses Core's UI components. Bot-specific pages are under `/r/manuals-expert/`.

## Tokens

| Token | Value |
| --- | --- |
| Primary pages | `/r/manuals-expert/`, `/r/manuals-expert/search` |
| Toast classes | `.toast.ok`, `.toast.error`, `.toast.demo-mode` |

## Visual rules

- **UI-001 (must)**: Use Core's `page()` function from `core.ui.html` for all HTML responses. Provides consistent nav, CSP, and styling.
  Example: `bot/services/search.py` lines 203-209

- **UI-002 (must)**: Demo mode is clearly labeled with a `.demo-mode` toast explaining that answers need an AI key.
  Example: `bot/services/search.py` lines 149-153

- **UI-003 (must)**: Error messages use `.toast.error` with `role=alert`. Success messages use `.toast.ok` with `role=status`.
  Example: `bot/services/search.py` lines 165-172

- **UI-004 (must)**: The upload form is visible only to admins.
  Example: `bot/services/search.py` lines 194-201

## Frontend code rules

- **FE-001 (must)**: All user-visible text is escaped with `esc()` from `core.ui.html` to prevent XSS.
  Example: `bot/services/search.py` lines 164, 183-185

- **FE-002 (must)**: Search hint placeholder varies based on whether demo manuals are in use ("e.g. descale espresso" for demo, "e.g. error code or cleaning" for owner manuals).
  Example: `bot/services/search.py` lines 159-161
