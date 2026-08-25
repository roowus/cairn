# Parallel sessions (issue #2)

> **Status:** backend landed, interactive UI still missing. A `SessionPool` runs
> N concurrent sessions on one asyncio loop with a shared audit log, per-session
> budgets, cancel-by-id, and on-demand graph merge. Today it is reachable only
> **headlessly**, through `interfaces/parallel.py`; there is no `/spawn`, no
> `/pool`, and no laned view in the REPL. This doc is the contract that UI must
> implement against.
>
> The original blocker ("deferred until U6") is **gone** — U6 landed with the
> rest of the UI overhaul ([roadmap](../roadmap.md) marks U1–U6 ✅), so the
> session store and ids now exist. The remaining blocker is that `repl.py`
> dispatches slash commands from one long `if/elif` chain with no
> `CommandRegistry` to register into, so every new command edits that chain.
>
> **Issue:** [#2 — Multi-agent / parallel sessions](https://github.com/roowus/cairn/issues/2).
> The hard-stop is unchanged: concurrency here is throughput/orchestration only.

## What landed (v1)

- **`orchestration/session_pool.py`** — `SessionPool`: a `Semaphore`-gated pool
  of `Session`s with a FIFO spawn order, per-session `SessionBudget`
  (max-calls / max-spend), programmatic `cancel(session_id)` / `cancel_all()`,
  `merge_graphs()`, and `aclose()`.
- **Shared audit log.** Every pooled session opens its **own** sqlite3
  connection to the same `cairn.db` file; WAL + `PRAGMA busy_timeout=5000`
  (`storage/db.py`) serialize writes. Each audit row carries a `session_id`
  column (new migration `0003`, back-filled by `Database._ensure_columns`), set
  by the pool via `session.audit.session_id` — the same id it passes to
  `Session(session_id=...)`, see [the id seam](#the-id-seam) below.
- **`storage/graph_store.py`** — `NetworkXGraphStore.merge()` folds one session's
  graph into another, de-duping by the existing `"type:value"` node key (so an
  entity mined by two sessions collapses to one node, sources accumulated). A
  re-entrant guard makes mutation safe if a graph is ever shared at runtime.
- **`orchestration/cancellation.py`** — `cancel_async_task` / `cancel_tasks`: the
  programmatic cancel primitive (issue #2: "`tool_call_id` keying →
  `session_id`"). These are terminal-free, so they live *below* `interfaces`;
  importing them from `interfaces/interrupt.py` was an upward import, now caught
  by `tests/unit/test_layering.py`. The interactive stdin-watcher
  `run_cancellable` stays in `interfaces/interrupt.py`, unchanged.
- **`core/config.py`** — `max_concurrent_sessions` (default 4) and optional
  `session_max_spend` / `session_max_calls`.

## v1 design decisions (from the issue's open questions)

| Question | Decision | Why |
|---|---|---|
| Process vs asyncio | **asyncio, one loop** | Cheap; shared audit/registry; the issue says "v1 likely the former." No subprocess isolation in v1. |
| Resource ceiling | `Semaphore(max_concurrent)` + per-session `SessionBudget` | Reuses `UsageTracker` for the numbers; the **pool** enforces (tracker stays observer-only). |
| Shared state | **Shared audit *file*, per-session graphs merged on demand** | Separate connections avoid the "shared connection closed by one session" bug; per-session graphs have zero write contention; merge dedups. |
| Cancellation | `cancel_async_task` by session id | The REPL's stdin watcher stays for the foreground session; pooled/background sessions cancel by id. |
| UI | **Not built** | `/spawn` + a laned view both route through `repl.py` + `tui/*`. Originally deferred to avoid colliding with the in-flight U1–U6 overhaul; that has landed, so what's left is the `CommandRegistry` extraction. |

### Why the pool enforces budgets (not the tracker)
`UsageTracker` is documented *observer-only — never influences execution*. A
hard spend/call ceiling *does* influence execution, so the ceiling lives in the
pool: `SessionPool._check_budget` reads a session's tracker *between turns* and
raises `BudgetExceeded` before the next turn runs. An in-flight turn always
completes. This preserves the accountant/hook invariants exactly.

## Build order (issue #2), with status

1. ✅ Cheaply instantiable N sessions + `SessionPool` with a concurrency cap.
   (Cheapness win: `discover()` runs **once** and the registry is shared across
   sessions via `Session(registry=shared)`.)
2. ⏳ `/spawn <task>` + a pool listing — **not built**; needs `CommandRegistry`.
3. ⏳ Laned UI (one ToolCard region per live session) — **not built**.
4. ✅ Shared-graph merge + cross-session entity de-dup (`merge_graphs()`).

## The id seam

The pool tracks `session_id ↔ Session` in its own `_sessions` map, but the id
itself is **shared, not parallel**: `spawn()` mints one 12-hex id and passes it
to `Session(session_id=...)` *and* to `session.audit.session_id`, so the pool
key, the session's transcript id, and every audit row it writes are the same
value. (They used to diverge — `Session` minted its own — which was harmless
only because pooled sessions never set `persist=True`. Pinned by
`tests/unit/test_session_pool.py::test_spawn_gives_session_the_pool_id`.)

Consequences for the UI:

- `/sessions` reads JSONL *headers*, and pooled sessions run with
  `persist=False`, so they don't appear there at all yet. When one does persist,
  its ids already agree, so its rows join back to `audit_log` with no
  translation step.
- **Naming:** `/sessions` is already taken by the on-disk resume/fork list, so
  the live-pool surface needs a different name — recommended `/pool` or
  `/agents`.

## What's explicitly deferred
- **`/spawn` + laned UI** — blocked on extracting a `CommandRegistry` from
  `repl.py`'s `if/elif` dispatch chain, so a new command is a registration
  rather than an edit to that chain.
- **aiosqlite + a write queue** — `busy_timeout` + WAL handle v1 concurrency
  correctly; queue aiosqlite only if real contention is measured.
- **Subprocess-isolated workers** — v1 is one-process; isolation is a later
  trade-off (perf vs blast-radius of a misbehaving plugin).
