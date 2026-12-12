# Work log: Burger-bar

Newest first. One entry per piece of work, written in the same PR as the work:
what was done, how it was checked, and what's left. Plans live in [`STATUS.md`](STATUS.md).

## 2026-12-12 · Adopt the CLAW repo standard

- **Did:** Added `docs/STATUS.md` (this repo's hand-off), `docs/LOG.md`, the session protocol in `CLAUDE.md` and the `.claude/hooks/docs-check.sh` Stop hook, which stops a session once if it changed files but not these two docs. Moved `AUDIT.md` and `REVIEW.md` to `docs/archive/`. Removed `archive/` (a backup copy of the old multi-map build; it stays in git history, linked from ARCHITECTURE.md).
- **Verified:** The hook was run against a scratch repo: clean tree passes, a code change without docs is stopped with the message, the second stop is let through, work plus docs passes. Links in moved files were checked with grep.
- **Left:** Bundle ID and support contact (Caleb).

## Before this log

Last change: Nov 13, 2026 (PR #18: empire, autopilot, full-size layout). Earlier history is in git log.
