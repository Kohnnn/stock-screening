# Swarm-ready handoff

Repository: `Kohnnn/stock-screening`. Contract: `swarm-ready/v1`. Source inspection: 2026-11-23.
Default branch: `main`. Inspected base: [da3bc5c87408](https://github.com/Kohnnn/stock-screening/commit/da3bc5c874085f07a949e113ec21ed254bbfabea).

**Status: documented; runtime qualification is unverified.** This file defines an agent workflow. It does not install a shell command, enroll the repository in a scheduler, certify test success, or activate VMs. Follow the current user task and existing repository instructions; retain prior authorization within its actual scope.

## Invoke

Give the working agent this prompt:

```text
swarm ready: <one measurable repository objective>
Read SWARM_READY.md and the applicable AGENTS.md. Continue the current owned
work or ready issue, establish the baseline and acceptance check, then prepare
a bounded worker handoff. Use existing authorized tools and capacity. Report
what is documented, implemented, tested, and observed separately.
```

If a `swarm-ready` skill is installed, load it. Otherwise execute the documented workflow directly. Treat the phrase as an agent instruction unless the installed CLI explicitly advertises it. Inspect help/version before using optional command adapters.

## Repository starting point

Read: [README.md](README.md), [package.json](package.json).

Continue an existing approved issue or a clearly scoped user objective after inspecting the source map below. If none is selected, return the smallest useful improvement and its verifier as the handoff; do not begin a portfolio-wide rewrite.

Start with one writer. Add workers only for disjoint changes or independent experiments whose results can be checked separately. Keep shared interfaces and final integration with one owner.

The base above is an inspection snapshot, not a permanent working branch. Refresh the actual target branch, current issues, incumbent worker and applicable nested instructions before editing. Preserve unrelated changes and upstream/fork boundaries.

### Upstream-first engineering

Before changing behavior, trace the affected data from its provider to the UI.
Record the local call sites, the upstream contract at the version in use, and
the invariant the change must preserve.

- **Ingestion.** In the [update scheduler](backend/update_scheduler.py), trace `_update_screener_data`'s source selection and fallbacks through the [Vnstock collector](backend/vnstock_collector.py) and the [Cophieu68 collector](backend/cophieu68_collector.py).
  In the [standalone collector](backend/collect_data.py), `collect_stock_prices` calls VCI's `stock.quote.history` directly via `rate_limited_call`, then writes through `Database.upsert_stock_prices` and `Database.upsert_price_history`.
  Compare provider columns, units, trading dates, and empty/error results with the upstream contract. For Vnstock, consult the [3.3.1 source snapshot](https://github.com/thinh-vu/vnstock/tree/c140d46bf6a47b3b7f270e9eb40a725a72f23b4d/vnstock) matching [the dependency pin](backend/requirements.txt), not the latest API examples.
  Preserve provider precedence and rate limits. Cophieu68 converts `57.50` thousand VND to `57,500` VND for `current_price`; do not assume every feed uses that input scale.
- **SQLite.** Read the [schema](backend/database_schema.sql) and [write methods](backend/database.py) alongside [SQLite conflict handling](https://sqlite.org/lang_conflict.html) and [backup guidance](https://sqlite.org/backup.html).
  Replaying a daily bar must still leave one `price_history` row per `(symbol, date)`; `INSERT OR REPLACE` is not an in-place update.
  Keep [`DATABASE_PATH`](backend/config.py) (default `backend/data/vnstock_data.db`), the [`backend/data` bind mount](docker-compose.yml), and the [documented backup location](README.md#how-to-backup) intact. [Startup](backend/main.py) copies `backend/data/initial_database.db` only when the runtime database is missing; verification must not regenerate the seed or overwrite persisted data or backups.
- **API/UI.** Trace `GET /api/stocks/screener` from the [handler](backend/main.py) and its joined SQLite query to the [screener's direct fetch and mapping](src/components/StockScreener.tsx) and the [shared API client](src/services/api.ts).
  Preserve query names and units, the distinction between a missing value and zero, and the `stocks`, `total`, `page`, `page_size` response fields. Keep `/api/stocks/screener` ahead of `/api/stocks/{symbol}` per [FastAPI route ordering](https://github.com/fastapi/fastapi/blob/0.111.0/docs/en/docs/tutorial/path-params.md#order-matters).

Require an independent check in a clean offline checkout of the exact candidate:
record the commit SHA, or the base SHA and patch SHA-256 for an uncommitted
candidate. Fix the expected values before editing and use only the fixtures
needed for the affected boundary: synthetic provider responses, a temporary
SQLite database, or in-process requests and stubbed UI responses. For example,
replay a daily bar and assert one row with the expected values, or check a
known price and a null metric in the screener JSON and UI mapping. Record the
fixture identity, command and exit status, expected versus observed result,
and evidence location. A UI fallback or a run on different bytes is not
acceptance evidence. Leave live providers, credentials, and persisted files
out of offline verification.

## Execution logic

1. **Recover context.** Read the current issue, work order and last evidence-backed handoff. Keep useful work and the active worker. Record source commit, unresolved criteria and the next action; avoid repeating completed investigation.
2. **Define success.** State one outcome, baseline, target, changed paths, verification command and expected result. Keep acceptance criteria and reference data fixed unless the user changes the requirement.
3. **Bound the attempt.** Reuse the existing owner/task/attempt identities, action scope, resource limits, time/cost budget and retry allowance. Do not demand a new user-written permission receipt for already authorized work. If a real capability or grant is missing, name the exact blocked action and continue independent work.
4. **Partition only useful work.** Use one writer per branch/worktree and non-overlapping change scope. Reuse the existing task ledger and dependency graph. Reserve verification capacity before adding workers; avoid recursive worker growth and duplicate coordinators.
5. **Implement and measure.** Make the smallest coherent change. Use differential checks when a trusted reference exists, and deterministic failure simulation when it materially improves reproduction. Record the seed/configuration and counterexamples. Do not weaken tests, rewrite baselines or hide pre-existing failures to claim success.
6. **Verify and integrate.** Verify the exact returned commit independently in a clean environment. Recheck the final integrated revision when changes interact. Follow existing review, merge and deployment rules; a green worker report alone cannot override them. Use the narrowest checks that resolve a concrete risk.
7. **Checkpoint and finish.** Save candidate SHA, evidence, measured outcome, remaining blockers and a precise next action before context/lease expiry. Reconcile lost or duplicate completions before retrying. Release only the run's owned resources after preserving evidence. Stop when the requested outcome is met or a concrete blocker prevents the next required action.

## Verification starting point

| Declared command | Source and limit |
| --- | --- |
| `pnpm run build` | package.json scripts; inspect hooks and select a bounded, non-watch invocation |
| `pnpm run lint` | package.json scripts; inspect hooks and select a bounded, non-watch invocation |

These commands were read from source, not executed for this documentation change. Build, syntax and lint success are not functional acceptance. Confirm the current setup, lockfile, hooks, required services and focused test scope before running.

## Required handoff result

Return a concise record with `repository`, `objective`, `issue_or_work_order`, `base_sha`, `candidate_sha`, `owner`, `task_id`, `attempt_id`, `worker/session`, `branch/worktree`, `changed_paths`, `environment`, `resource/budget limits`, `acceptance`, `commands_and_results`, `evidence_refs`, `known_failures`, `blocker_owner`, `next_action`, and `cleanup_status`. Use null/unknown when a field is unavailable; never manufacture evidence or authority.

Keep documentation readiness, command availability, source tests, live environment qualification and accepted outcome as separate states. Count verified outcomes, regressions, elapsed time, cost and human interventions. Commits, lines, tokens and worker count describe activity only.
