# AI Agent Guidelines
> Last Updated on: 12/21/2026

- Default to `dev` unless the user requests another branch. Never push to `main`.
- Keep `lat.md/.cache/` ignored and untracked.
- Keep AGENTS.md brief. Add only durable rules. Put examples and history in docs.
- Verify before committing. Use one scoped conventional commit per task, amend unpublished corrections, then push. Check related issues and link only confirmed fixes. Use conventional PR titles. Omit AI attribution.
- Treat unknown databases as live. Prefer read-only checks. Verify backups and get explicit approval for the exact target and operation before risky writes or downtime.
- Follow `AGENTS.lat.md` and run `lat check`.
- Append finished work to the root CHANGELOG.md under one MM/DD/YYYY heading per day, newest first. Skip AGENTS.md-only edits.
- Update UI copy in en_US, it_IT, de_DE, zh_CN, zh_TW, ja_JP, tr_TR and ar_SA (RTL).
- No emoji in code or docs. Prefer `.agents/` for shared tools.

Follow `IDENTITY.md`. Only humans may edit it.
