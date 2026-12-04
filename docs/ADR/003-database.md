# ADR-003: Database, Seeding, Access Control and Knowledge Base

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** `docs/ADR/000-main-architecture.md`

---

## 1. Scope

Covers:
- the SQLite driver choice;
- where the database file lives and how it is seeded from `course-materials/exercise-data/`;
- the app's own tables and how migrations run;
- connection roles (read-only vs writer) and how read-only access is enforced in code;
- indexes, with measured query plans;
- the knowledge-base approach for the 12 product cards.

Not covered: the Phase 2 SQL guard and executor, which use the connections defined here ([005](005-analytics.md)).

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| Node.js `node:sqlite` (Node 24.22.1, Stability 1.2 release candidate since v24.15) | https://nodejs.org/docs/latest-v24.x/api/sqlite.html | `DatabaseSync`, `StatementSync`, `readOnly`, `timeout`, `setAuthorizer`, `limits`, FTS5 |
| SQLite | https://www.sqlite.org/lang.html; https://www.sqlite.org/eqp.html; https://www.sqlite.org/wal.html; https://www.sqlite.org/fts5.html | SQL dialect, EXPLAIN QUERY PLAN, WAL, FTS5 |
| Course dataset | `course-materials/exercise-data/README.md`, `schema.sql`, `load-sqlite.mjs` | Provided tables and loader |
| Next.js instrumentation | https://nextjs.org/docs/app/guides/instrumentation | Run migrations once at server start |

Verified on this VM (Node 24.22.1) on 2026-12-03:
- `node:sqlite` loads without a flag and without an ExperimentalWarning.
- A connection opened with `readOnly: true` rejects `INSERT` and `DROP TABLE` with "attempt to write a readonly database".
- FTS5 virtual tables work.
- `stmt.iterate()` works, and the `timeout` and `limits` options are accepted.
- There is **no** `interrupt()` and no progress handler, so a running query cannot be cancelled from the same thread.
- Inside a Next 16.5 route handler, `node:sqlite` builds and runs without `serverExternalPackages`.
- TypeScript needs `@types/node@24`. The `@types/node@20` that `create-next-app` installs reports "Cannot find module 'node:sqlite'".

---

## 3. Component Design

### 3.1 File layout and lifecycle

- **Database file:** `app/data/lab.db` (`DATABASE_PATH`). `*.db` is already in the root `.gitignore`. Add `app/data/uploads/` and `app/data/*.db-*` (WAL/SHM files) to `.gitignore`.
- **One file** holds the provided tables (products, customers, orders, order_items, complaints) **and** the app tables. Analytics can then join app cases with provided data without `ATTACH` (PRD AC-89).
- **Provided tables are never written by the app** (PRD AC-66). This is enforced by the authorizer on every non-writer connection, and the writer repository has no statement that touches them.

### 3.2 Seeding (`npm run db:setup`)

`app/scripts/db-setup.mjs`:
1. If `app/data/lab.db` exists and its `cases` table has rows, **abort** with "Baza zawiera zgłoszenia aplikacji. Użyj `npm run db:setup -- --force`, aby je usunąć." The course loader deletes and recreates `lab.db`, so seeding is a reset.
2. With `--force`, first copy the old file to `app/data/backup/lab-<timestamp>.db` (gitignored).
3. Run the **existing course loader unchanged**: `node <EXERCISE_DATA_DIR>/load-sqlite.mjs` with `cwd = app/data`. The loader writes `lab.db` into its working directory and prints the row counts: products 60, customers 800, orders 5042, order_items 6880, complaints 435.
4. Run all migrations (§3.4), then `ANALYZE`.
5. Verify the row counts above. A mismatch exits non-zero.

`npm run db:reset` = `db:setup --force` + empty `app/data/uploads/`.

The dataset is not regenerated or modified (PRD Out of Scope: no new sample data).

### 3.3 Connections and pragmas (`server/db/connection`)

| Connection | Opened with | Pragmas / settings | Who may use it |
|---|---|---|---|
| **Writer** (one per process) | `new DatabaseSync(path, { timeout: 5000 })` | `journal_mode=WAL` (set once), `foreign_keys=ON`, `synchronous=NORMAL` | `db/repositories/cases` and `db/migrate`; in Phase 2 also `db/repositories/analytics-audit` (one INSERT into `analytics_query_log`, [005](005-analytics.md) §3.4). ESLint-enforced, TAC-03 in 000 |
| **Read-only app** (one per process, shared) | `{ readOnly: true, timeout: 5000 }` | `query_only=ON` (belt and braces); authorizer allowing only read actions (§3.5) | `db/repositories/orders`, `ai/tools`, case list/detail reads |
| **Analytics** (Phase 2, one per worker thread) | `{ readOnly: true, timeout: 2000 }` | `query_only=ON`; strict authorizer; `limits` (§3.5) | `analytics/worker` only |

- The writer is opened first during startup, so the WAL and SHM files exist before read-only connections open. A read-only connection on a WAL database needs the `-shm` file.
- All SQL uses parameter binding. Statements are prepared once and cached per connection.
- `node:sqlite` is synchronous. Queries in this app are sub-millisecond to a few milliseconds (§3.6), so blocking the event loop is acceptable for request handlers. Analytics queries are arbitrary and run in a worker thread ([005](005-analytics.md)).

### 3.4 Migrations (`server/db/migrate`)

- **Files:** plain SQL in `app/migrations/NNN-name.sql`, applied in numeric order.
- **Tracking:** in `schema_migrations(id, name, checksum, applied_at)`. Each migration runs in one transaction. The checksum (SHA-256 of the file) is stored.
- **Edited migration:** if an applied file's checksum changes, startup fails with "Migracja NNN została zmieniona po zastosowaniu". Never edit an applied migration; add a new one.
- **When migrations run:**
  - automatically, once per server start, from `src/instrumentation.ts` `register()`, guarded by `process.env.NEXT_RUNTIME === 'nodejs'`;
  - manually via `npm run db:migrate`;
  - by `db:setup`.
- **Migration list:**

| File | Content | Phase |
|---|---|---|
| `001-indexes.sql` | Indexes on provided tables (§3.6) + `ANALYZE` | 1 |
| `002-app-tables.sql` | `cases`, `case_rule_results`, `case_jev_judgments`, `case_messages`, `case_pipeline_steps` | 1 |
| `003-analytics.sql` | `analytics_query_log`, views `v_complaints`, `v_app_cases`, `v_orders` | 2 |

### 3.5 Read-only enforcement in code

Several independent layers. Each one alone would block writes.

1. `readOnly: true` on every non-writer connection: SQLite refuses writes at the file level.
2. `PRAGMA query_only = ON`.
3. **`setAuthorizer`** on non-writer connections:
   - allow `SQLITE_READ`, `SQLITE_SELECT`, `SQLITE_FUNCTION` (with a deny-list: `load_extension`, `readfile`, `writefile`, `edit`, `fts3_tokenizer`) and `SQLITE_RECURSIVE`;
   - allow `SQLITE_PRAGMA` only for `table_info`/`table_xinfo` on the analytics connection, used for schema introspection;
   - deny everything else (`INSERT`, `UPDATE`, `DELETE`, `CREATE_*`, `DROP_*`, `ALTER_TABLE`, `ATTACH`, `DETACH`, `TRANSACTION`, `SAVEPOINT`, other pragmas).
4. Extensions are never enabled (`allowExtension` stays false).
5. Module boundary: only the cases repository can obtain the writer (ESLint `no-restricted-imports`).

The analytics connection additionally sets `limits` (max SQL length 10 000 chars, max expression depth 100, max compound SELECT 10), and the executor caps rows and time ([005](005-analytics.md)).

### 3.6 Indexes and measured query plans

`schema.sql` deliberately has no secondary indexes. The queries the app actually runs are:
- order lookup (form, tool, pipeline);
- customer history (pipeline, tool, Jev state);
- typical analytics questions (PRD §4.10).

Measured on a fresh `lab.db` on this VM with `EXPLAIN QUERY PLAN`, average of 200 runs:

| Query | Before (plan, time) | After (plan, time) |
|---|---|---|
| Order lines for order 1234 (`order_items` ⨝ `products` WHERE `order_id`) | `SCAN oi` + PK lookup p, 0.74 ms | `SEARCH oi USING INDEX idx_order_items_order (order_id=?)`, 0.43 ms |
| Customer history (`complaints` ⨝ `orders` WHERE `customer_id`, ORDER BY `created_at`) | `SCAN c` + PK lookup o + temp B-tree, 0.46 ms | `SEARCH o USING COVERING INDEX idx_orders_customer` + `SEARCH c USING INDEX idx_complaints_order`, 0.42 ms |
| Product returns in a quarter (`complaints` WHERE `product_id` AND `created_at` BETWEEN) | `SCAN complaints`, 0.36 ms | `SEARCH complaints USING INDEX idx_complaints_product_created (product_id=? AND created_at>? AND created_at<?)`, 0.56 ms (noise at this size) |
| Supplier monthly trend (all complaints ⨝ products, GROUP BY) | `SCAN c` + temp B-tree | `SCAN c` (unchanged: a full aggregation must read every row) |
| Orders per month since 2026-01-01 | `SCAN orders`, 1.46 ms | `SEARCH orders USING COVERING INDEX idx_orders_date (order_date>?)` |

Indexes in `001-indexes.sql`:
- `idx_order_items_order` on `order_items(order_id)`
- `idx_orders_customer` on `orders(customer_id)`
- `idx_orders_date` on `orders(order_date)`
- `idx_complaints_order` on `complaints(order_id)`
- `idx_complaints_product_created` on `complaints(product_id, created_at)`
- `idx_complaints_created` on `complaints(created_at)`

App tables get indexes on their foreign key (`case_id`) and on `cases(created_at)`, `cases(status)`, `cases(product_id)`, `cases(reason_category)`.

**Interpretation:** with 5k orders every query is around 1 ms with or without indexes, so wall-clock time is not the argument. The indexes turn per-request lookups from full scans into `SEARCH`, which keeps lookups flat as the data grows (AC-08 asks for < 2 s), and they serve the date-range filters the analytics agent will generate. Whole-table aggregations stay scans by design. The implementing agent re-runs the plan script (`npm run db:plans`, prints the table above) after `db:setup`, to show the before/after plans in the course.

### 3.7 Knowledge base (12 product cards)

- **Load:** at startup `kb/` reads `KB_DIR/*.md` (12 files, 9 066 bytes in total, about 3k tokens) and splits each card into sections by `##` headings. It maps each card to a product by the "ID w bazie" line and joins it with `config/known-issues.json` ([002](002-decision-pipeline-and-jev.md) §3.3).
- **Decision agent:** the **full card of the case's product** is injected into the dossier (one card ≈ 250 tokens).
- **`searchProductCards(query, productId?)` tool:** an in-memory search over the 36 sections.
  - Normalize text: lowercase, strip Polish diacritics, split into tokens.
  - Score sections by matching tokens, using prefix matching so Polish inflections such as "bateria/baterii/baterię" match.
  - A `productId` argument filters to that card.
  - Return the top 3 sections with file name and section title.

---

## 4. Data Structures (app tables, conceptual)

Types are SQLite affinities. Dates are ISO-8601 text. JSON columns are TEXT validated with Zod on write and read. There are no foreign keys into provided tables (soft references), so `db:setup` never conflicts with app data. Foreign keys between app tables use `ON DELETE CASCADE`.

### `cases`

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER PK AUTOINCREMENT | Shown as `#id` |
| `created_at`, `updated_at` | TEXT | ISO timestamp |
| `business_date` | TEXT | Value of `BUSINESS_DATE` used |
| `case_type` | TEXT | `return` / `complaint` |
| `reason_category` | TEXT | One of the 9 snake_case keys (`battery_issue`, `connectivity_issues`, `damaged_in_transport`, `manufacturing_defect`, `performance_issues`, `screen_defect`, `changed_mind`, `does_not_meet_expectations`, `wrong_item_delivered`), indexed for Phase 3. `src/lib/categories.ts` maps each key to the dataset's spaced value (`battery issue`, …) for joins with provided `complaints`, and to its Polish label |
| `order_id`, `order_item_id`, `customer_id`, `product_id` | INTEGER NULL | From the selected order line; `product_id` is also resolved from the form model name when no order exists, if it matches a product name exactly (case-insensitive) |
| `form_json` | TEXT | category, model, purchaseDate, description, orderId as entered |
| `order_snapshot_json` | TEXT NULL | order + lines + status at submission time |
| `warnings_json` | TEXT | `[ {code, messagePl, details} ]`: order not found/cancelled/pending, mismatch per field, injection suspected, purchase unverified |
| `photo_path` | TEXT | Relative to `UPLOADS_DIR` |
| `image_analysis_json` | TEXT NULL | `ImageAnalysis` |
| `status` | TEXT | `analysis_pending` → `analyzing` → `open` → `closed` |
| `failed_step` | TEXT NULL | `image` / `jev` / `agent` |
| `routing_outcome` | TEXT NULL | `ready_for_confirmation` / `needs_human` / `more_info_needed` |
| `routing_reasons_json` | TEXT NULL | Reason codes |
| `proposed_decision` | TEXT NULL | `accept` / `reject` / `partial_refund` |
| `decisive_rule_id` | TEXT NULL | e.g. `R-04` |
| `agent_proposal_json` | TEXT NULL | `ValidatedProposal` |
| `thresholds_version` | TEXT | From `decision-thresholds.json` |
| `models_json` | TEXT | Image/agent model ids, Jev snapshot, prompt versions |
| `final_decision` | TEXT NULL | Set on confirm/override |
| `decision_source` | TEXT NULL | `ai` / `human` |
| `override_reason` | TEXT NULL | ≥ 10 chars when `human` |
| `confirmed_flagged_case` | INTEGER (0/1) | 1 when confirm was clicked on a `needs_human` case (AC-63) |
| `decided_at` | TEXT NULL | |

Constraints: CHECK lists on the enum columns; CHECK (`decision_source = 'human'` ⇒ `override_reason` NOT NULL); CHECK (`status = 'closed'` ⇔ `final_decision` NOT NULL).

### `case_rule_results`

Columns: `case_id`, `attempt`, `rule_id`, `name_pl`, `result` (`pass` / `fail` / `not_applicable`), `value_text`, `value_json`, `decisive` (0/1). PK (`case_id`, `attempt`, `rule_id`).

### `case_jev_judgments`

Columns: `case_id`, `attempt`, `question_key`, `type`, `value`, `probability`, `all_probabilities_json`, `threshold`, `above_threshold`, `refused`, `model_snapshot`, `request_id`, `created_at`. PK (`case_id`, `attempt`, `question_key`).

### `case_pipeline_steps`

Columns: `case_id`, `attempt`, `step`, `status` (`pending` / `running` / `done` / `error`), `error_code`, `error_message`, `cost_usd`, `started_at`, `finished_at`. PK (`case_id`, `attempt`, `step`).

### `case_messages`

Columns: `id` (UIMessage id, TEXT PK), `case_id`, `seq`, `role`, `kind` (`decision` / `chat` / `system`), `parts_json` (full `UIMessage.parts`, with images replaced by stored file references), `metadata_json`, `superseded_at`, `created_at`. Unique (`case_id`, `seq`).

### `analytics_query_log` (Phase 2)

See [005](005-analytics.md) §4.

### Entity-relationship diagram

```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--o{ order_items : contains
    products ||--o{ order_items : "is sold as"
    orders ||--o{ complaints : "has (provided)"
    products ||--o{ complaints : "about (provided)"
    cases ||--o{ case_rule_results : has
    cases ||--o{ case_jev_judgments : has
    cases ||--o{ case_pipeline_steps : has
    cases ||--o{ case_messages : has
    orders |o..o{ cases : "soft ref order_id"
    products |o..o{ cases : "soft ref product_id"
    customers |o..o{ cases : "soft ref customer_id"
```

---

## 5. Interface Contracts

| Interface | Input | Output | Errors |
|---|---|---|---|
| `ordersRepo.getOrderWithLines(orderId)` | int | `{order, lines[]}` or null | — |
| `ordersRepo.getCustomerHistory(customerId, { sinceMonths: 24 })` | int | provided complaints + app cases for this customer: date, product, type, reason category (no provided `decision`) | — |
| `casesRepo.create(input)` | validated case DTO | case id | `STORAGE_ERROR` on SQLite errors (route maps it to AC-72) |
| `casesRepo.saveStep(caseId, attempt, step, result)` | step result | — | `STORAGE_ERROR` |
| `casesRepo.appendMessages(caseId, messages)` | UIMessage[] | — | duplicate id ignored (idempotent on stream replays) |
| `casesRepo.close(caseId, {decision, source, reason})` | as named | updated case | `CASE_CLOSED`, `NO_PROPOSAL` |
| `casesRepo.list(filters)` / `get(caseId)` | filters / id | list items / `CaseView` | — (implemented on the read-only connection) |
| `kb.getCard(productId)` / `kb.searchCards(query, productId?)` | | card / top-3 sections | — |
| npm scripts | `db:setup [--force]`, `db:reset`, `db:migrate`, `db:plans` | console report, exit code | non-zero on failure |

---

## 6. Technical Decisions

### `node:sqlite` over `better-sqlite3`
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Windows Server VMs with no C++ build tools. A synchronous SQLite driver is needed inside Next.js route handlers and in a worker thread.
**Decision:** Use the built-in `node:sqlite` (`DatabaseSync`) on Node 24.22.1, and add `@types/node@24`.
**Rejected alternatives:**
- **`better-sqlite3` 13.2.0:** mature, and installed in about 7 s here thanks to bundled win32-x64 prebuilds; Next auto-externalizes it. Rejected because it adds a native dependency whose prebuilds must match every future Node ABI, while the built-in module already covers our needs (read-only open, authorizer, limits, FTS5, iteration). The course loader also already uses `node:sqlite`. Neither driver can interrupt a running query, so it offers no advantage for timeouts.
- **An ORM (Drizzle/Prisma):** unnecessary for about 15 hand-written queries plus a text-to-SQL feature that needs raw SQL anyway.
**Consequences:**
- (+) Zero native dependencies. Same API as the loader.
- (-) `node:sqlite` is a release candidate (Stability 1.2). An API change in a later Node major could require small edits.
**Review trigger:** A Node upgrade that changes `node:sqlite`, or a need for a feature only `better-sqlite3` has.

### One database file, app tables via migrations, photos on disk
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Analytics must cover provided and app data (AC-89). The loader recreates the file.
**Decision:** Use a single `lab.db` with app tables added by migrations after the loader runs. `db:setup` refuses to wipe existing cases without `--force` and takes a backup. Photos live in `app/data/uploads/`, and the DB stores relative paths.
**Rejected alternatives:**
- Two files with `ATTACH`: `ATTACH` would have to be allowed on the analytics connection, which weakens the authorizer.
- Photos as BLOBs: makes the file larger and backups heavier, and adds no value for one VM.
**Consequences:**
- (+) Simple joins. Re-seeding is explicit and safe.
- (-) A reset loses app cases (by design, with a backup).
**Review trigger:** App cases must survive re-seeding routinely.

### Migrations as numbered SQL files applied at startup
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Few tables. The agent must be able to recreate the schema from scratch.
**Decision:** A ~60-line runner with checksums, called from `instrumentation.ts` and from npm scripts.
**Rejected alternatives:**
- A migration framework or ORM migrator: a dependency without benefit at this size.
**Consequences:**
- (+) Transparent SQL that is reviewable in Git.
- (-) No down-migrations. Use `db:reset` instead.
**Review trigger:** More than one developer changing the schema in parallel.

### Knowledge base: full card injection + in-memory section search
**Status:** Accepted
**Date:** 2026-12-03
**Context:** 12 cards, 9 KB in total. The PRD needs the case's card in the decision and a search tool in the chat.

| Option | Cost | Quality at 12 cards | When it becomes worth it |
|---|---|---|---|
| **Full-context injection of the relevant card + in-memory keyword search** (chosen) | No dependencies, nothing to index | Exact: the right card is known from the product ID | — |
| SQLite FTS5 (`unicode61 remove_diacritics 2`, prefix queries) | One virtual table, rebuilt by a script on card changes | Same results as in-memory at this size. No Polish stemming (inflections need prefix queries) | When the KB grows beyond ~100 documents or ~50k tokens (cards plus manuals/FAQ), so that scanning in memory or injecting candidates becomes wasteful and ranking (bm25) matters |
| Local embedding model + vector search (e.g. sqlite-vec) | Model download (100–500 MB), `allowExtension` (weakens the authorizer setup), index rebuild, an evaluation of Polish retrieval quality | Overkill. Lexical matching already finds "bateria" in the X15 card | When there are ~1 000+ chunks **and** the eval shows lexical search missing paraphrased symptoms (e.g. "laptop gaśnie" vs "nagłe wyłączenia"); test a hosted embedding model through OpenRouter first, before a local one |

**Decision:** Full card injection plus in-memory section search.
**Consequences:**
- (+) Nothing to build or keep in sync. Deterministic, testable results.
- (-) Must be revisited when the KB grows (see the triggers above).
**Review trigger:** The KB exceeds 100 documents, or eval recall for product-card citations drops below 95%.

---

## 7. Diagrams

### Connection roles

```mermaid
flowchart LR
    subgraph Process[Next.js server process]
      CR[cases repository] --> W[(Writer connection)]
      MG[migrate] --> W
      OR[orders repository] --> RO[(Read-only connection + authorizer)]
      TL[ai tools] --> OR
      CL[case list / detail reads] --> RO
    end
    subgraph Worker[Analytics worker thread P2]
      EX[executor] --> AN[(Read-only connection + strict authorizer + limits)]
    end
    W & RO & AN --> F[(app/data/lab.db WAL)]
```

### Setup sequence

```mermaid
sequenceDiagram
    autonumber
    actor D as Developer / agent
    participant S as scripts/db-setup.mjs
    participant L as course loader (load-sqlite.mjs)
    participant M as migrate
    participant DB as app/data/lab.db

    D->>S: npm run db:setup
    S->>DB: exists? cases rows?
    alt has cases and no --force
      S-->>D: abort with message (exit 1)
    else
      S->>DB: backup if --force
      S->>L: node load-sqlite.mjs (cwd app/data)
      L->>DB: drop file, schema.sql, import 5 CSVs
      L-->>S: row counts
      S->>M: apply 001..NNN in transactions
      M->>DB: indexes, app tables, schema_migrations
      S->>DB: ANALYZE, verify counts
      S-->>D: OK + counts
    end
```

---

## 8. Testing Strategy

### Test scenarios for this area

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Seed counts | Integration | `db:setup` into a temp dir | 60/800/5042/6880/435 rows, migrations recorded | rerun without `--force` with cases present → exit 1, file unchanged |
| Migration checksum | Integration | modify an applied migration in a temp copy | startup error naming the migration | new migration applied once only |
| Read-only connection | Integration | `INSERT`, `UPDATE`, `DELETE`, `DROP TABLE orders`, `ATTACH 'x.db'`, `PRAGMA writable_schema=1`, `SELECT load_extension('x')` on the read-only connection | each rejected; row counts unchanged | `WITH x AS (DELETE …)` |
| Writer boundary | Unit (lint) | import `openWriter` from `ai/tools` | ESLint error | — |
| Order lookup | Integration | order 1234, unknown id, cancelled order, multi-line order | correct shape; null; status cancelled; all lines | order id 0 / negative → 400 at route level |
| Customer history | Integration | customer with provided complaints + an app case | merged list, newest first, no `decision` field | customer without history → empty list |
| Indexes used | Integration | `EXPLAIN QUERY PLAN` for the 3 lookup queries after migrations | plans contain `SEARCH … USING INDEX` / `COVERING INDEX` | — |
| Case persistence | Integration | full pipeline run (recorded models) | all columns of PRD AC-65 populated | failed Jev step → judgments absent, `failed_step='jev'`, case still stored |
| Closed case integrity | Integration | confirm twice | second call 409; `decided_at` unchanged | override with 9-char reason → 400 |
| KB load | Unit | 12 cards | 12 cards mapped to product IDs 1–12, 3 sections each | missing "ID w bazie" line → startup error |
| KB search | Unit | "bateria wyłącza się" with productId 1; "bateria" without productId | X15 known-issue section first; X15 and X15 Creator sections in the top 3 | query with diacritics vs without returns the same result |

### Technical acceptance criteria

- TAC-003-01: After `npm run db:setup`, `git status --porcelain` shows no changes (DB, WAL, uploads and backups are ignored).
- TAC-003-02: Every write statement in the codebase lives in `src/server/db/repositories/cases.ts`, `src/server/db/migrate.ts` or (Phase 2) `src/server/db/repositories/analytics-audit.ts` (a test greps `src/` for `INSERT|UPDATE|DELETE|CREATE|DROP|ALTER` outside these files and `migrations/`).
- TAC-003-03: The provided tables' row counts are identical before and after the full test suite runs.
- TAC-003-04: `npm run db:plans` prints `SEARCH` plans for the order-lines and customer-history queries.
- TAC-003-05: The read-only connection rejects every statement in the read-only scenario row above, and the rejection is detected before any row changes.
