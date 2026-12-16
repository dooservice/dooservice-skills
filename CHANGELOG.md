# Changelog

## [1.2.0] — 2026-12-16

### Added
- `health.md`: production's health with `weekly_report`, `list_alerts`, `usage_history`, `server_health` and `log_errors` — what each figure means and what to do about it.
- `production.md`: `resize_workers`, a proposal to give production 1, 2, 4 or 8 workers, applied in the server's maintenance window.

### Removed
- `slowness.md` and `explain_slowness`, which the server no longer offers.

## [1.1.0] — 2026-11-13

### Added
- `slowness.md`: why Odoo is slow with `explain_slowness` — the instance's load, its response times, the statements that took its database the most time and the tables read without an index — and how to fix it on a copy and prove it.

## [1.0.0] — 2026-11-10

### Added
- The `dooservice` skill: connecting to Dooservice's MCP server, reading projects and environments, explaining failures, working on copies, changing code in a workspace and publishing it as a pull request, reading and changing Odoo data, and proposing actions on production.
