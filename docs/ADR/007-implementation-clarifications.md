# ADR-007: Implementation Clarifications and Errata

**Date:** 2026-12-04
**Status:** Proposed. D-1…D-3 were answered by the product owner on 2026-12-04 (recommendations accepted). §3.9, §3.10 and S-7…S-12 were added on 2026-12-04 and still await review. The status becomes Accepted when T-00 commits it
**Relates to:** [000](000-main-architecture.md), [001](001-ai-integration.md), [002](002-decision-pipeline-and-jev.md), [003](003-database.md), [004](004-frontend.md), [006](006-testing-and-evaluation.md); plan [`docs/plans/decision-copilot-implementation-plan.md`](../plans/decision-copilot-implementation-plan.md)

---

## 1. Scope

While preparing the implementation plan, the PRD, ADR-000…006 and `AGENTS.md` were checked against each other. This ADR records the gaps and contradictions that would stop an implementing agent or leave it guessing, and proposes one resolution for each. Items marked **Decision needed** have more than one reasonable answer and need the product owner. The others are proposed defaults that the reviewer can accept as a block.

It changes no PRD behavior except where stated. It adds two dev dependencies: `@vitest/coverage-v8` (§3.7) and `tsx` (§3.9).

---

## 2. Errata (wording errors in accepted ADRs)

| ID | Where | Error | Correction |
|---|---|---|---|
| E-1 | [000 §10](000-main-architecture.md#key-test-scenarios) "Return day 14 vs 15" | Names R-03 as the return-window rule and the decisive rule | R-04 is the return window ([002 §3.2](002-decision-pipeline-and-jev.md#32-rules-in-code-domainrules)); R-03 is informational |
| E-2 | [001 §9](001-ai-integration.md#9-testing-strategy) row "Hard rule override in tool" | "CodeProposal reject (R-03 failed)" | "R-04 failed" |
| E-3 | [000 §9.1](000-main-architecture.md#91-architecture--component-diagram) | `CL --> R2` (case list → `POST /api/cases`) | The case list page reads the repository in a server component ([004 §3.2](004-frontend.md#32-pages-and-layout)); the edge is `CL --> cases repo (read)` |

---

## 3. Proposed Clarifications

### 3.1 Hard-rule cases and the AC-46 conditions — **Decided (D-1, 2026-12-04): option A**

- **Conflict:** PRD AC-46 allows `ready_for_confirmation` only when Jev's `next_step` is `auto` above threshold and the agent reports no conflict. [002 §3.5 D.2](002-decision-pipeline-and-jev.md#35-routing-domainrouting) routes every applied hard rule to `ready_for_confirmation` before Jev is consulted.
- **Proposal (option A, recommended):** keep 002. A hard rule fixes the decision from dates alone, so a low Jev probability adds no risk (PRD §4.3, AC-41). The agent can still raise the outcome to `needs_human` through `record_proposal` ([001 §3.3](001-ai-integration.md#33-decision-agent-aiagent-first-message)). The routing unit test cites AC-41 for this row, not AC-46.
- **Option B:** apply AC-46 literally: hard-rule cases go to `ready_for_confirmation` only when Jev also says `auto` above threshold. More human clicks on clear rejections.

### 3.2 Incomplete kit in returns (AC-31)

- **Gap:** the matrix row "kit visibly incomplete → partial_refund" has no structured input. `ImageAnalysis` only has the free-text `completenessVisiblePl`.
- **Proposal:** add `kitComplete: 'yes' | 'no' | 'unsure'` to the return-only part of the `ImageAnalysis` schema ([001 §3.2](001-ai-integration.md#32-image-analysis-aiimage-analysis)). Routing treats `kitComplete = 'no'` like `wearLevel = 'light'`. `unsure` does not trigger partial refund on its own. The Nexon Tab S8 card note (stylus sold separately) is passed to the image prompt as context when the product is the Tab S8.

### 3.3 Transport damage reported in time without a transport cause — **Decided (D-2, 2026-12-04): as proposed**

- **Gap:** [002 §3.5 B](002-decision-pipeline-and-jev.md#35-routing-domainrouting) covers `damaged_in_transport` with R-08 pass **and** `likelyCause = transport`, and R-08 fail. It does not cover R-08 pass with `likelyCause` = `user_mechanical`, `manufacturing` or `cannot_determine`.
- **Proposal:** `user_mechanical` → the existing user-damage row (reject when `user_damage = yes` above threshold). `manufacturing` → the general warranty row (accept, `user_damage = no` required). `cannot_determine` → Jev `recommended_decision` if above threshold, otherwise accept, with forced `needs_human`.

### 3.4 Result column for informational rules (AC-27)

- **Gap:** AC-27 shows *spełniona / niespełniona / nie dotyczy*, but R-03, R-06 and R-07 are informational with multi-valued outcomes.
- **Proposal:**
  - R-03 and R-06: `pass` whenever evaluated; the outcome (`qualifying`, `non_qualifying`, `none`, `no_card`) goes into `value_json.status` and the Polish `value_text`.
  - R-07: `not_applicable` when R-06 has no batch period; otherwise `pass`, with `affected_probable` / `outside` / `unknown` in `value_json.status`. `unknown` adds the routing reason `batch_unknown` (forced `needs_human`).
  - Only R-01, R-02, R-04, R-05 and R-08 can be `fail`.

### 3.5 Policy bullets for the Jev state

- **Contradiction:** [002 §4.2](002-decision-pipeline-and-jev.md#4-data-structures) says the bullets are "generated at startup … and kept in `config/policy-bullets.json` (reviewed)".
- **Proposal:** the bullets are written once by the implementing agent from the approved policy documents, committed in `app/config/policy-bullets.json` with the SHA-256 of each source file, and reviewed in the PR. At startup the server only loads and validates the file, and logs a warning when a policy file's hash no longer matches. Nothing is generated at runtime.

### 3.6 Server start without a seeded database

- **Gap:** migrations run from `instrumentation.ts` ([003 §3.4](003-database.md#34-migrations-serverdbmigrate)). Without `lab.db`, `001-indexes.sql` would fail on missing tables, or SQLite would create an empty file.
- **Proposal:** before migrating, `db/connection` checks that `DATABASE_PATH` exists and contains the five provided tables. If not, startup stops with "Brak bazy danych. Uruchom `npm run db:setup`." It never creates an empty database file.

### 3.7 Test tooling gaps

- **`server-only` in Vitest:** the package throws when imported outside the `react-server` condition, so every `src/server/**` import would fail in unit and integration tests. **Proposal:** alias `server-only` to an empty module in `vitest.config.ts`. The ESLint rule and the build keep the real guard. The implementing agent confirms the current recommendation in the Next.js Vitest guide via Context7.
- **Coverage:** TAC-002-01 requires 100% branch coverage, but [004 §3.1](004-frontend.md#31-project-initialization-from-the-empty-app-folder) lists no coverage provider. **Proposal:** add `@vitest/coverage-v8` (same major as Vitest) and a `test:coverage` script with per-folder thresholds for `src/server/domain/rules` and `src/server/domain/routing`.
- **Seeding into a temp folder:** [006 §3](006-testing-and-evaluation.md#3-test-layers) seeds `app/tests/.tmp/`, but [003 §3.2](003-database.md#32-seeding-npm-run-dbsetup) writes to `app/data`. **Proposal:** `db-setup.mjs` honours `DATABASE_PATH` (and a `--db <path>` flag), and the loader runs with `cwd` set to that file's folder.

### 3.8 Business date per evaluation case

- **Gap:** [006 §5.2](006-testing-and-evaluation.md#52-coverage--30-cases-prd-ac-75) sets `businessDate` per eval case (2026-07-02 for the month-25 cases), while the app reads one `BUSINESS_DATE` from config.
- **Proposal:** `runPipeline(caseId, writer, { fromStep?, businessDate? })`. The routes never pass `businessDate`, so the app always uses config (PRD AC-20). The eval runner passes it per case, and the case row stores the date actually used.

### 3.9 Running server code outside Next.js (scripts)

- **Gap:** `db-setup.mjs` must run the migrations, and `eval.ts`, `eval-tune.ts` and `record-fixtures.ts` run the real pipeline in-process ([006 §5.3](006-testing-and-evaluation.md#53-runner-npm-run-eval)). Every `src/server/**` file imports `server-only`, which throws outside the `react-server` export condition, and the `@/*` path alias does not resolve under plain `node`. No ADR names a script runner. §3.7 solves this for Vitest only.
- **Proposal:** add the dev dependency `tsx` and run every TypeScript script as `tsx --conditions=react-server --tsconfig tsconfig.json scripts/<name>.ts`. `db-setup.mjs` becomes `db-setup.ts` and imports `src/server/db/migrate.ts`, so the migration runner exists once. `db:migrate` uses the same command. T-01 verifies three things before T-04: that `tsx` honours `--conditions`, that it resolves the `@/*` paths, and that `server-only` imported from `src/instrumentation.ts` builds and runs under `next build && next start`.

### 3.10 Analytics worker and the authorizer (Phase 2)

- **Gap:** `analytics/worker.mjs` is a plain `.mjs` file outside the bundle ([005 §3.3](005-analytics.md#33-executor-analyticsexecutor--analyticsworkermjs)), so it cannot import the TypeScript authorizer from `db/connection`.
- **Proposal:** put the authorizer action lists and the table allowlist in one plain module, `src/server/db/authorizer.mjs`. `db/connection.ts` and `worker.mjs` both import it, and a unit test asserts that both connections reject the same statements.

### 3.11 Smaller defaults

| ID | Gap | Proposal |
|---|---|---|
| S-1 | `retry` on a closed case is unspecified | 409 `CASE_CLOSED`, no model call |
| S-2 | Case list "product" when no `product_id` is resolved | Show the form's model text with the suffix "(niezweryfikowany)" |
| S-3 | AC-80 lists Chrome, Edge and Firefox; [006 §6](006-testing-and-evaluation.md#6-e2e-suite-appe2e) runs Chromium only — **Decided (D-3, 2026-12-04): as proposed** | Run the full E2E on Chromium, plus a smoke spec (form renders, order lookup, case list) on Firefox and on the installed Edge channel (`channel: 'msedge'`) |
| S-4 | Retries re-run rules ([002 §3.1](002-decision-pipeline-and-jev.md#31-pipeline-orchestrator-serverpipeline)) while AC-71 says "only the failed step and the steps after it" | Accept: rules are deterministic, so re-running them changes no visible result. The panel shows them unchanged |
| S-5 | `AGENTS.md` says not to read `course-materials/`, but PRD §8 names `course-materials/exercise-data/**` as runtime data | Agents may read `course-materials/exercise-data/**` (CSV, `schema.sql`, `kb/*.md`, `README.md`, loader). Every other course-materials path stays off limits |
| S-6 | AC-53 (first text within 5 s) with a tool step at `medium` reasoning effort | Measure in the agent integration and eval runs. If the 95th percentile exceeds 5 s, set `AGENT_REASONING_EFFORT=low` and re-run the eval before changing code |
| S-7 | [004 §3.6](004-frontend.md#36-polish-texts) puts all strings in one `src/lib/i18n/pl.ts`, so parallel UI tasks would edit the same file | `src/lib/i18n/pl/<namespace>.ts` (one file per area: `common`, `form`, `case`, `cases`, `errors`, later `analytics`, `stats`), re-exported unchanged by `src/lib/i18n/pl.ts`. Imports keep using `@/lib/i18n/pl`. T-06 writes every string the PRD already gives |
| S-8 | [002 §8](002-decision-pipeline-and-jev.md#8-testing-strategy) "retry when no failed step → 409" names no code; status during a retry is unspecified | 409 `NOTHING_TO_RETRY`. A retry sets `status = analyzing` and returns it to `open` when it ends; a second request during it gets 409 `ANALYSIS_IN_PROGRESS` |
| S-9 | A case can stay in `analyzing` forever when the server stops mid-run, and the case page would poll indefinitely | The pipeline runs to completion even if the browser disconnects (its stream is consumed server-side, as for chat in [001 §3.4](001-ai-integration.md#34-chat-agent-intent-message)). At startup, any case `analyzing` with no step finished in the last `AI_STEP_TIMEOUT_MS × 4` gets its running step marked `error` (`SERVER_RESTARTED`), `failed_step` set and status `open`, so **Ponów** appears |
| S-10 | TAC-003-02 greps `src/` for `INSERT\|UPDATE\|DELETE\|CREATE\|DROP\|ALTER`, but the Phase 2 SQL guard ([005 §3.2](005-analytics.md#32-sql-guard-analyticssql-guard-pure-and-unit-tested)) and the Polish-label and test files legitimately contain these words | The test scans only SQL string literals passed to `prepare(`/`exec(` and the `.sql` files. `src/server/analytics/sql-guard.ts` is exempt by name |
| S-11 | Manual QA runs on `npm run dev` ([006 §7](006-testing-and-evaluation.md#7-manual-qa-per-agentsmd)) but gate row 6 says `npm run start` + Manual QA ([006 §8](006-testing-and-evaluation.md#8-verification-gate-before-every-commit-touching-app)) | Each task's Manual QA uses `npm run dev`. Phase acceptance (T-30, T-45, T-51) repeats it on `npm run build && npm run start` |
| S-12 | `AGENTS.md` requires mocks of a **database** to come from a real captured query, while unit tests mock "all deps" | A unit test that stubs a repository uses rows captured from the seeded DB with a script (`tests/fixtures/db/<name>.json`, with the date, query and Node/SQLite version). Integration tests use the real SQLite copy and need no capture |

---

## 4. Consequences

- (+) Every routing row, rule result and startup path has one specified behavior, so the routing table test can name a source for each row.
- (+) Implementing agents do not need to invent behavior for the gaps above.
- (-) `ImageAnalysis` gains one field, so the image recordings must be captured after this ADR is accepted.
- (-) Two more dev dependencies (`@vitest/coverage-v8`, `tsx`).
- (-) §3.9–3.10 and S-7…S-12 were added in the second planning pass (2026-12-04) and have not yet been reviewed by the product owner.

**Review trigger:** any of D-1…D-3 is decided differently from the recommendation. Update this ADR and the affected rows of the plan before the dependent task starts.
