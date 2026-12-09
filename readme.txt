# The Ascentialist — Archive

## Publish a new issue
1. Add the issue content file to the repository root (e.g., `issue-02-2026`).
2. Add the entry to `issues.json` with `issue` (`MM/YYYY`), `slug`, `title`, and `file`.
3. Keep the latest/highest issue first or let the page script rank by `MM/YYYY`.

## Currency & routing notes
- The Fourthwall page script renders inside `#ttj` and preserves the active currency/locale path (such as `/en-sek/`, `/en-gbp/`, or default `/`).
- Content is fetched from GitHub rather than `/supporters/...` so server redirects do not block loading.
