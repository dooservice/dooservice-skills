# Production health

When someone says Odoo is slow, failing or full, measure before you change anything.

## Measure

1. Call `weekly_report` with the project: each production environment's last seven days and the workers it needs.
2. Call `list_alerts` with the project: what is wrong now, since when, with its figures.
3. Call `usage_history` with the environment and `period` `day` or `week` to find the hours it happened.
4. Call `server_health` with the project when the server itself may be short: memory, disk, services down.
5. Call `log_errors` with the environment when it has server errors.

## Read the figures

- `p95_ms` is the time 95 in 100 requests were answered within; above 1500 is slow for people.
- `server_errors` above zero means requests fail; read `log_errors`, then `explain_failure`.
- `memory_peak_bytes` near `memory_limit_bytes`, or `out_of_memory` above zero, means the instance is short of memory, not of code.
- `cpu_mean` is in percent of one core; near 100 per worker means every worker is busy.
- `advice` says how many workers production needs and why: `slow_and_busy`, `memory`, `idle`, `fine` or `little_data`.
- `disk_full_in_days` under 30 means the disk fills within a month; say so before anything else.

## Act

- When `advice.suggested` differs from `advice.current`, call `resize_workers` with that count; read `production.md`.
- When it is slow with idle workers, the code is slow: clone production with `clone_environment`, fix it in a workspace (an index on the field a search filters on, a query moved out of a loop), deploy the branch to the copy and compare its `usage_history` before you say it is faster.
- When the disk fills, tell the person what grows: `database_growth_bytes` or `filestore_growth_bytes`.

## Do not

- Do not change PostgreSQL settings or ask for them: the platform sizes them for the server.
- Do not add workers to hide errors: errors are code, workers are load.
- Do not run heavy queries with `odoo_search_read` on production to investigate; read the copy.
