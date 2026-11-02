# Handoff
status: active
date: 2026-11-02
from-chat-tokens: unknown

## Goal
Bring Portfolio_Analysis (FastAPI + Next.js + legacy Streamlit) to release-ready locally. Owner says this repo is an older version of Portfolio_Management_Pro.

## State
- Done: audit (docs/AUDIT_2026-10-24.md); previously untracked code committed; API-key auth, CORS allowlist, CSV 2MB limit, portfolio_id sanitization, 404 instead of 500; equal_weight 500 bug fixed; yfinance show_errors kwarg removed.
- Done: next 15.5.28 + postcss override (npm audit --omit=dev: 0 vulns; tsc, eslint, build OK); 29 pytest passed in Docker (python:3.12); deps pinned; run.py and LICENSE.txt removed; README updated.
- Done: Docker non-root (uid 1000) and 127.0.0.1 ports verified live (API 401/200, UI 200, missing portfolio 404). Test containers/images removed.
- Running: nothing.
- Branch/commit: chore/audit @ a9d8d6d0, tree clean (HANDOFF.md committed after). Nothing pushed by me. Owner reports PR #2 is open on GitHub.

## Decisions
- Auth is opt-in via API_KEY (empty = disabled, localhost only) - local-first tool; web proxy forwards the key server-side.
- Python deps pinned to versions verified in Docker 3.12; transitive deps not locked.

## Next
1. Ask owner whether to close PR #2 (project is an older version of Portfolio_Management_Pro) and whether to push/merge chore/audit.
2. If kept: re-run tests in Docker after the last show_errors fix (not re-run after that commit).
3. Optional hardening: lock file for transitive Python deps, CI, security headers, rate limit, close /docs.

## Open questions
- Close PR #2 and drop this project in favour of Portfolio_Management_Pro, or keep and merge?

## Traps
- Docker api exited(1) once: stale image built before a NUL-byte fix in data_fetcher.py (tests passed because source was mounted). Always rebuild images before live checks.
- Host matplotlib DLL blocked by Windows App Control: run Python tests in Docker.
- Writing files with Python text mode on Windows flips CRLF/LF; use binary writes.

## Verify
- `docker run --rm -v <repo>:/app:ro --entrypoint "" <api-image> sh -c "pip install -q pytest==9.1.1 httpx==0.28.1 && cd /app && python -m pytest tests -q -W ignore"`
- `cd frontend && npm audit --omit=dev && npx tsc --noEmit`
