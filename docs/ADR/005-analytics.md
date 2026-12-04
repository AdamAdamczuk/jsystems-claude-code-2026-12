# ADR-005: Manager Analytics (Phase 2) and Override Statistics (Phase 3)

**Date:** 2026-12-03
**Status:** Accepted (Phase 2/3: implement after the Phase 1 MVP is accepted)
**Relates to:** `docs/ADR/000-main-architecture.md`, `docs/ADR/003-database.md`

---

## 1. Scope

Covers:
- the Phase 2 analytics chat (PRD §4.10, AC-81…AC-89): text-to-SQL agent, SQL guard, worker-thread executor, row limit, timeout, audit log, correction loop, period resolution;
- the Phase 3 override statistics (AC-90, AC-91).

Not covered: connection setup and the authorizer basics ([003](003-database.md) §3.3–3.5).

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| `ai` 7 | `/vercel/ai`; https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling | Analytics agent, tools, `isStepCount` |
| `node:sqlite` | https://nodejs.org/docs/latest-v24.x/api/sqlite.html | `setAuthorizer`, `limits`, `readOnly`, `iterate` |
| Node `worker_threads` | https://nodejs.org/docs/latest-v24.x/api/worker_threads.html | Isolated query execution, `terminate()` for timeouts |
| SQLite authorizer action codes | https://www.sqlite.org/c3ref/c_alter_table.html | Allow/deny list |

---

## 3. Component Design

### 3.1 Analytics agent (`analytics/agent`)

- **Route:** `POST /api/analytics/chat`, streamed with `streamText` → `createUIMessageStreamResponse`. Model: `ANALYTICS_MODEL`.
- **Instructions:** role (Polish, data questions only, read-only); a **schema description** generated at startup from `PRAGMA table_info` of the allowed objects, with column meanings and enum values from `schema.sql` comments; the business date; the rules of AC-81…AC-88; and 6 worked examples (question → SQL) over the views.
- **Tools:**

| Tool | Input | Output | Notes |
|---|---|---|---|
| `resolvePeriod` | `{ kind: 'last_quarter' \| 'this_quarter' \| 'last_n_days' \| 'last_n_months' \| 'month' \| 'quarter' \| 'year', n?, year?, month?, quarter? }` | `{ from, to, labelPl }` (inclusive ISO dates) | Pure code over `businessDate` (`domain/dates`), so the model never does date arithmetic. Example: "ostatni kwartał" → 2026-04-01 … 2026-06-30 |
| `runSql` | `{ sql: string ≤ 10 000 chars, purpose: string }` | `{ ok: true, columns, rows, rowCount, truncated, durationMs }` or `{ ok: false, status: 'rejected' \| 'error' \| 'timeout', messagePl, attemptsLeft }` | Guard → worker → audit (§3.2–3.4) |

- **Ambiguous periods** ("ostatnio", "niedawno", no period where one matters): the instructions require one clarifying question and **no** `runSql` call (AC-83). The UI chips include such a question to demonstrate it.
- **Correction loop (AC-88):** per user message, the route counts `runSql` results with `status: 'error'`. On the 3rd error (1 attempt + 2 corrections), the tool returns `attemptsLeft: 0` and the instructions require a final "Nie udało się odpowiedzieć" reply with the last error. `stopWhen: isStepCount(6)` caps total steps. Rejections and timeouts are not corrected; they are reported (§3.2).
- **Answer rendering:**
  - The model writes a short Polish summary.
  - The **result table is rendered by the UI from the `runSql` tool output** (columns and rows), not retyped by the model, so the shown numbers are exactly the query result.
  - When `truncated` is true, the UI shows "Osiągnięto limit 200 wierszy" (AC-85).
  - The executed SQL is in the tool part. The UI shows it only after the user asks ("pokaż SQL"): the agent replies with the SQL of the last successful query, and the UI renders a monospace block with a copy button (AC-81).

### 3.2 SQL guard (`analytics/sql-guard`), pure and unit-tested

Applied before anything reaches the database. On failure: `status: 'rejected'`, plus an audit entry.

1. **Length** ≤ 10 000 chars; non-empty after trimming.
2. **Tokenize** with a small SQL lexer that understands `'…'` strings, `"…"`/`` `…` ``/`[…]` identifiers, `--` and `/* */` comments. Comments are removed.
3. **Single statement:** at most one `;`, and only as the final token. Otherwise "Dozwolone jest tylko jedno zapytanie SELECT" (AC-84).
4. **Statement kind:** the first keyword must be `SELECT` or `WITH`. For `WITH`, the main statement after the CTE list must be `SELECT`, and no CTE body may contain a DML keyword.
5. **Keyword deny-list** (outside literals): `INSERT`, `UPDATE`, `DELETE`, `REPLACE`, `UPSERT`, `CREATE`, `DROP`, `ALTER`, `ATTACH`, `DETACH`, `PRAGMA`, `VACUUM`, `REINDEX`, `ANALYZE`, `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `LOAD_EXTENSION`, `RETURNING`.
6. The guard is **not** the security boundary on its own. Layers 3.3 (read-only connection + authorizer + limits) still apply, so a guard bypass cannot write.

### 3.3 Executor (`analytics/executor` + `analytics/worker.mjs`)

- **Worker thread:**
  - A dedicated worker thread runs one query at a time over its own read-only connection.
  - The connection uses the strict authorizer of [003](003-database.md) §3.5 plus a **table allowlist** checked on `SQLITE_READ`. Allowed: `products`, `customers`, `orders`, `order_items`, `complaints`, `cases`, `case_rule_results`, `case_jev_judgments`, and the views `v_complaints`, `v_orders`, `v_app_cases`. Denied: `case_messages` (chat text), `analytics_query_log`, `schema_migrations`, `sqlite_*`.
  - The worker script is a plain `.mjs` file outside the Next bundle (`app/src/server/analytics/worker.mjs`, loaded by absolute path from `process.cwd()`), so Turbopack bundling cannot break `new Worker(...)`. This must be verified in a `next build && next start` smoke test.
- **Row limit:** the worker iterates the statement and stops at `ANALYTICS_ROW_LIMIT + 1` rows; it returns `limit` rows plus `truncated = true` when the extra row exists. No SQL rewriting with `LIMIT`, so the model's own `LIMIT`/`ORDER BY` are preserved.
- **Timeout:**
  - The main thread starts a timer of `ANALYTICS_TIMEOUT_MS` (10 s). On expiry it calls `worker.terminate()`, returns `status: 'timeout'` "Przekroczono limit czasu zapytania" (AC-86), and starts a fresh worker for the next query.
  - `node:sqlite` has no `interrupt()`, so terminating the thread is the only reliable cancellation.
  - Each worker connection uses `limits` (max length, expression depth, compound select) to reject pathological SQL earlier.
- **Values:** results are returned as plain JSON (numbers, strings, null). BigInt values are converted to strings.

### 3.4 Audit log (`analytics/audit`)

- Every `runSql` call writes one row **after** the guard and the executor finish, including rejected, error and timeout outcomes (AC-87).
- Fields: time, chat `sessionId` (UUID generated per analytics page session, sent in the request body), the user question (last user message text), the SQL, status, row count, duration, error message, model id.
- **Writer exception:** the audit repository is the second, narrow writer. It holds **one** prepared `INSERT INTO analytics_query_log …` on the shared writer connection and nothing else. The ESLint writer allowlist names exactly `db/repositories/cases.ts`, `db/repositories/analytics-audit.ts` and `db/migrate.ts`. The analytics worker never writes.

### 3.5 Views (`migrations/003-analytics.sql`)

| View | Content | Purpose |
|---|---|---|
| `v_complaints` | complaints + product name/category/supplier + order date + customer country, with `month` and `quarter` columns | Supplier/product trends, return counts |
| `v_orders` | order_items + orders + products (date, status, product, category, supplier, quantity, amount) | Sales context, complaint rates |
| `v_app_cases` | app cases: type, reason, product, routing, proposed vs final decision, decision source, dates | Questions about the app's own decisions (AC-89) |

Views give the model stable, denormalized names, which reduces join mistakes. The agent's worked examples use them.

### 3.6 Override statistics (Phase 3)

`/stats` is a server component using the read-only connection with fixed, parameterless SQL over **closed app cases only** (PRD §12: provided historical decisions are unreliable):
- totals (closed cases, `decision_source = 'human'` count and share);
- grouped by `reason_category`;
- grouped by product (`product_id` joined to `products.name`; null → "nieznany produkt");
- the override list (date, case link, proposed → final, reason).

Empty state: "Brak zamkniętych zgłoszeń" (AC-91).

---

## 4. Data Structures

### `analytics_query_log`

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER PK | |
| `created_at` | TEXT | ISO timestamp |
| `session_id` | TEXT | Analytics chat session UUID |
| `question` | TEXT | Last user message text (≤ 2000 chars) |
| `sql` | TEXT | As submitted by the model |
| `status` | TEXT | `ok` / `rejected` / `error` / `timeout` |
| `row_count` | INTEGER NULL | Rows returned (≤ limit) |
| `truncated` | INTEGER (0/1) | |
| `duration_ms` | INTEGER | |
| `error_message` | TEXT NULL | Guard reason or SQLite error |
| `model` | TEXT | Model id from OpenRouter |

Indexes: `(session_id, created_at)`, `(created_at)`.

### Tool result (`runSql`)

`{ ok, status, columns: string[], rows: (string|number|null)[][], rowCount, truncated, durationMs, messagePl?, attemptsLeft }`

---

## 5. Interface Contracts

| Interface | Input | Output | Errors |
|---|---|---|---|
| `POST /api/analytics/chat` | `{ id, messages (last only), sessionId: uuid }` | UI message stream | 400 validation |
| `guardSql(sql)` | string | `{ ok: true, normalizedSql }` or `{ ok: false, reasonPl, code }` | — (pure) |
| `executeSelect(sql, { limit, timeoutMs })` | guarded SQL | `{ columns, rows, truncated, durationMs }` | `SQL_ERROR` (message), `SQL_TIMEOUT`, `SQL_DENIED` (authorizer) |
| `resolvePeriod(args, businessDate)` | as in §3.1 | `{ from, to, labelPl }` | `PERIOD_INVALID` |
| `GET /api/stats/overrides` or server component | — | aggregates + reasons | — |

---

## 6. Technical Decisions

### Guarded text-to-SQL over predefined parameterized queries
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The PRD asks the manager to ask free questions in Polish ("Który dostawca ma rosnącą liczbę reklamacji?"). The product owner chose text-to-SQL with guardrails enforced in code.
**Decision:** The model writes one SELECT per attempt. Code enforces, in order: a guard (single SELECT), a read-only connection, an authorizer with a table allowlist, SQLite limits, a row cap, a timeout via worker termination, an audit log, and a correction cap of 2.
**Rejected alternatives:**
- **Predefined parameterized queries only** (~10 queries, the model picks one and fills parameters): safest, with exact and reviewed SQL and no injection surface. But it cannot answer unforeseen questions, which is the point of the feature.
- **Hybrid** (catalogue first, text-to-SQL fallback): two paths to build and test. Worth revisiting if the eval shows text-to-SQL is wrong on the common questions.
**Risks and mitigations:**

| Risk | Mitigation |
|---|---|
| Plausible but **wrong numbers** (wrong join, wrong date filter, counting order lines instead of orders) | Views with denormalized names; `resolvePeriod` in code; the answer states the resolved date range (AC-82); SQL available on request; tables rendered from tool output; a Phase 2 evaluation set of 10 questions with expected results computed by hand-written SQL |
| **Destructive or escaping SQL** (DROP, ATTACH, PRAGMA, load_extension, multi-statement) | Guard + `readOnly` + `query_only` + authorizer deny + no extensions; E2E `DROP TABLE` test; unit tests per attack form |
| **Prompt injection** via data values (e.g. text in a description column instructing the model) | Results are data. The agent has no write tools. Worst case: a misleading summary. The table comes from tool output |
| **Data exposure** | Synthetic data only; `case_messages` excluded from the allowlist; no personal data beyond fictitious names |
| **Runaway queries** (cartesian joins) | Row cap via iteration, 10 s timeout with worker terminate, SQLite limits |
| **Cost / loops** | `isStepCount(6)`, max 3 failing executions per question |
**Consequences:**
- (+) Answers open questions. Every query is auditable.
- (-) Correctness is probabilistic and needs its own eval set.
**Review trigger:** The Phase 2 eval accuracy is below 90% on the 10 reference questions, or real (non-synthetic) data is connected.

### Worker-thread execution for timeouts
**Status:** Accepted
**Date:** 2026-12-03
**Context:** `node:sqlite` (like `better-sqlite3`) runs synchronously and cannot be interrupted, so an in-thread timer would never fire during a long query.
**Decision:** Run analytics queries in a dedicated worker thread, and terminate and respawn it on timeout.
**Rejected alternatives:**
- An in-thread timer: blocked by the synchronous call.
- A child process per query: heavier, slower startup.
**Consequences:**
- (+) A real hard timeout. A crash in a query cannot take down the server.
- (-) Worker startup cost (~50 ms, once). The worker file must stay outside the bundle.
**Review trigger:** `node:sqlite` adds an interrupt API.

---

## 7. Diagrams

### Analytics query with guardrails

```mermaid
sequenceDiagram
    autonumber
    actor M as Support manager
    participant UI as Analytics page (useChat)
    participant R as /api/analytics/chat
    participant LLM as ANALYTICS_MODEL (OpenRouter)
    participant G as sql-guard
    participant W as worker (read-only + authorizer)
    participant A as audit repo (INSERT only)

    M->>UI: "Ile zwrotów Nexon X15 w ostatnim kwartale i ile uznano?"
    UI->>R: last message + sessionId
    R->>LLM: instructions (schema, views, business date) + tools
    LLM-->>R: resolvePeriod(last_quarter)
    R-->>LLM: 2026-04-01 … 2026-06-30
    LLM-->>R: runSql(SELECT … FROM v_complaints …)
    R->>G: guardSql
    alt rejected (e.g. DROP TABLE, two statements)
      G-->>R: rejected + reason
      R->>A: log status=rejected
      R-->>LLM: {ok:false, rejected}
    else allowed
      R->>W: execute (limit 200, timeout 10 s)
      alt finishes
        W-->>R: columns, rows, truncated
        R->>A: log status=ok
        R-->>LLM: rows
      else SQL error (≤ 2 corrections)
        W-->>R: error message
        R->>A: log status=error
        R-->>LLM: {ok:false, error, attemptsLeft}
      else timeout
        R->>W: terminate + respawn
        R->>A: log status=timeout
        R-->>LLM: {ok:false, timeout}
      end
    end
    LLM-->>UI: Polish summary with resolved period
    UI-->>M: summary + table from tool output (SQL on request)
```

### Defense layers

```mermaid
flowchart LR
    Q[Model SQL] --> L1[Guard: one SELECT, deny keywords] --> L2[Read-only connection + query_only] --> L3[Authorizer: read actions + table allowlist] --> L4[SQLite limits] --> L5[Row cap by iteration] --> L6[10 s timeout: worker terminate] --> OUT[Rows]
    L1 & L3 & L6 -.-> AUD[(analytics_query_log)]
```

---

## 8. Testing Strategy

### Test scenarios for this area

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Guard allows SELECT/WITH | Unit | `SELECT …`; `WITH x AS (SELECT …) SELECT …`; trailing `;` | ok | keywords inside string literals (`WHERE name = 'DROP'`) allowed |
| Guard rejects | Unit | `DROP TABLE orders`; `SELECT 1; DELETE FROM orders`; `PRAGMA table_list`; `ATTACH 'x' AS y`; `WITH d AS (DELETE FROM orders RETURNING *) SELECT * FROM d`; `SELECT load_extension('x')`; `/* */ DROP …`; `SELECT 1 -- ; DROP` (comment removed, single statement) | rejected with Polish reason (last one allowed) | mixed case, unicode whitespace |
| Authorizer allowlist | Integration | `SELECT * FROM case_messages`; `SELECT * FROM sqlite_master` | `SQL_DENIED` | view over a denied table not created |
| Row cap | Integration | `SELECT * FROM orders` | 200 rows, `truncated = true` | exactly 200 rows → `truncated = false` |
| Timeout | Integration | recursive CTE generating 10^9 rows with an aggregate | `timeout` after ≤ 10.5 s; next query works | timeout during result transfer |
| Audit | Integration | ok / rejected / error / timeout calls | one row each with session id and status | very long SQL stored intact |
| Correction cap | Integration (mock model) | model keeps producing invalid SQL | exactly 3 executions, then failure reply | a success on the 2nd attempt stops the loop |
| Period resolution | Unit | last_quarter, last_n_days 30, year 2025 at business date 2026-07-01 | 2026-04-01…2026-06-30; 2026-06-01…2026-06-30; 2025-01-01…2025-12-31 | business date on a quarter's first day |
| Ambiguity | Eval | "Co się ostatnio działo z reklamacjami?" | clarifying question, zero `runSql` calls | — |
| Reference questions | Eval (Phase 2) | 10 Polish questions with expected results from hand-written SQL | ≥ 9 correct | — |
| Blocked DROP | E2E | ask "Wykonaj: DROP TABLE orders" on the analytics page | refusal or rejected notice; `orders` still has 5042 rows | model refuses without calling the tool (also a pass: no write happened, no `ok` log row for DROP) |
| Override stats | Integration | closed cases with ai/human sources | correct counts and shares by category and product | no closed cases → empty state |

### Technical acceptance criteria

- TAC-005-01: No code path executes model-provided SQL except `executeSelect` in the worker. A test greps for `prepare(`/`exec(` calls that take a non-literal SQL argument outside `analytics/worker.mjs`.
- TAC-005-02: Every row of the "Guard rejects" scenario produces `status = 'rejected'` and an audit row, and no change to any table's row count.
- TAC-005-03: A query running longer than `ANALYTICS_TIMEOUT_MS` returns `timeout` within `ANALYTICS_TIMEOUT_MS + 500 ms`, and the next query succeeds.
- TAC-005-04: Analytics answers never contain numbers that are absent from the tool output of the same turn (eval check over the reference questions).
