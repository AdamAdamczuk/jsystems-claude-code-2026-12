# ADR: Hardware Service Decision Copilot — Main Architecture

**Date:** 2026-12-03
**Status:** Accepted
**PRD:** [docs/PRD.md](../PRD.md)

---

## 1. Overview

This ADR set describes how to build the Hardware Service Decision Copilot PoC specified in the PRD: an intake form, a three-layer decision pipeline (rules in code → Jev decision model → reasoning agent), a streamed chat with read-only tools, confirm/override, case persistence and an evaluation set (Phase 1), plus a guarded text-to-SQL analytics chat (Phase 2) and override statistics (Phase 3).

The PRD defines *what* the product does (AC-01 … AC-91). These ADRs define *how*: stack, module boundaries, data model, endpoints, model integration, guardrails and tests. Where an ADR refines a PRD behavior (for example where the pipeline progress card is rendered), it says so explicitly.

| File | Area |
|---|---|
| `000-main-architecture.md` | This file: stack, repository layout, modules, endpoints, env vars, cross-cutting decisions, end-to-end diagrams |
| [`001-ai-integration.md`](001-ai-integration.md) | AI SDK v7 + OpenRouter provider, image analysis, decision agent, chat agent and tools, option comparison |
| [`002-decision-pipeline-and-jev.md`](002-decision-pipeline-and-jev.md) | Rules in code, known-issue metadata, Jev Decisions API call, thresholds, routing |
| [`003-database.md`](003-database.md) | `node:sqlite`, seeding, app schema, migrations, connections, indexes, knowledge base |
| [`004-frontend.md`](004-frontend.md) | Next.js init, AI Elements on shadcn/ui, screens, components, client state |
| [`005-analytics.md`](005-analytics.md) | Phase 2 text-to-SQL with guardrails in code, Phase 3 override statistics |
| [`006-testing-and-evaluation.md`](006-testing-and-evaluation.md) | Unit, integration (recorded responses), evaluation set, E2E, manual QA |

Decisions agreed with the product owner on 2026-12-03:

- Runs **locally on the course VM only** (Windows Server, PowerShell 7, Node 24.22.1, npm 11). No Docker, no cloud deploy, no CI. All test suites run through npm scripts.
- **Separate model per role** via env vars, each defaulting to `LLM_MODEL`. Jev pinned to `typesafe/jev-1.13`.
- **One SQLite file** (`lab.db`) holds the provided tables and the app tables. **Photos on disk** in `app/data/uploads/`, path stored in the DB.
- **Phase 2 uses text-to-SQL** with guardrails enforced in code.
- **`node:sqlite`** (built into Node) as the driver.
- **AI Elements from the shadcn/ui registry** as chat UI components.

---

## 2. Technology Documentation References

Versions verified with `npm view` and local smoke tests on 2026-12-03. Context7 was rate-limited while these ADRs were written, so only the user-supplied ID `/vercel/ai` is recorded. For the other libraries, resolve them with Context7 before implementing (`resolve-library-id`), or use the official link.

| Library | Version checked | Context7 ID or official docs | Used for |
|---|---|---|---|
| Vercel AI SDK (`ai`, `@ai-sdk/react`) | `ai` 7.0.188, `@ai-sdk/react` 4.0.193 | `/vercel/ai`; https://ai-sdk.dev/docs; migration notes https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0 | `streamText`, `generateText` + `Output`, `tool`, `createUIMessageStream`, `useChat`, `ai/test` mocks |
| OpenRouter AI SDK provider | `@openrouter/ai-sdk-provider` 3.1.0 (peer `ai ^7`) | https://openrouter.ai/docs/guides/community/vercel-ai-sdk; https://github.com/OpenRouterTeam/ai-sdk-provider | LLM calls (chat completions) |
| OpenRouter API | — | https://openrouter.ai/docs (markdown index: https://openrouter.ai/docs/llms.txt) | Structured outputs, images, errors, routing (`require_parameters`) |
| OpenRouter Decisions API (Jev) | `typesafe/jev-1.13` (snapshot `typesafe/jev-1.13-20260917` today) | https://openrouter.ai/docs/guides/community/jev-tutorial; https://openrouter.ai/docs/api/api-reference/alphadecisions/submit-a-decisions-request.md | Jev judgments |
| TypeSafe docs | — | https://docs.typesafe.ai/llms.txt; https://docs.typesafe.ai/primitives.md; https://docs.typesafe.ai/confidence.md | Question types, probabilities, limits |
| Next.js | 16.5.0 | https://nextjs.org/docs (App Router) | Framework, route handlers |
| React | 19.3.1 | https://react.dev | UI |
| Tailwind CSS | 4.3.3 | https://tailwindcss.com/docs | Styling, design tokens |
| shadcn/ui CLI | 4.24.0 | https://ui.shadcn.com/docs | Component base for AI Elements |
| AI Elements | (shadcn registry) | https://ui.shadcn.com/docs/ai-elements (the old site https://elements.ai-sdk.dev announced its move to shadcn/ui at the end of November 2026) | Conversation, Message, PromptInput, Attachments, Tool, Loader |
| Node.js `node:sqlite` | Node 24.22.1 (Stability 1.2, release candidate) | https://nodejs.org/docs/latest-v24.x/api/sqlite.html | Database driver |
| Zod | 4.x | https://zod.dev | Schemas for structured output, tool input, API validation |
| sharp | 0.35.6 (prebuilt `@img/sharp-win32-x64`) | https://sharp.pixelplumbing.com | Image format detection and compression |
| Vitest | 5.1.2 | https://vitest.dev; https://nextjs.org/docs/app/guides/testing/vitest | Unit and integration tests |
| Playwright Test | 1.65.2 | https://playwright.dev/docs/intro; https://nextjs.org/docs/app/guides/testing/playwright | E2E |
| Playwright CLI | `@playwright/cli` 0.1.25 | https://github.com/microsoft/playwright-cli | Manual QA by the agent (AGENTS.md) |

---

## 3. System Architecture

### Architecture pattern

A **single Next.js App Router application (modular monolith)**. The browser UI is rendered by Next.js. All business logic, model calls and database access run on the server inside route handlers and server-only modules. There is no separate backend service. The domain core (rules, routing, decision state) is plain TypeScript with no framework imports, so it can be unit-tested without Next.js.

### Repository structure

```
/ (repo root)
├── app/                         Next.js application (this ADR set)
│   ├── src/
│   │   ├── app/                 App Router: pages + route handlers (api/…)
│   │   ├── components/          React components (ui/ = shadcn, ai-elements/ = AI Elements, case/, form/, analytics/)
│   │   ├── lib/                 Code shared by client and server (types, UI message type, Polish labels, zod schemas)
│   │   └── server/              Server-only modules (see §4); every file starts with the `server-only` import
│   ├── migrations/              Numbered SQL migrations (001-indexes.sql, 002-app-tables.sql, …)
│   ├── config/                  decision-thresholds.json, known-issues.json (committed, reviewed)
│   ├── prompts/                 Prompt templates (Markdown, Polish output instructions), versioned in Git
│   ├── scripts/                 db-setup.mjs, record-fixtures.ts, eval.ts, eval-tune.ts
│   ├── eval/                    cases.jsonl, images/, reports/ (reports gitignored)
│   ├── tests/                   unit/, integration/, fixtures/recordings/
│   ├── e2e/                     Playwright specs
│   ├── data/                    lab.db + uploads/ (gitignored, created by db:setup)
│   ├── AGENTS.md                Nested agent instructions for the app (stack, commands)
│   └── .env.example             App env template (see §7)
├── docs/
│   ├── PRD.md, ADR/
│   └── policies/                returns-policy.md, complaints-policy.md (PRD §8; injected into prompts)
├── assets/                      Design tokens, logo, example images
└── course-materials/exercise-data/   Provided data (read, never modified)
```

`create-next-app --src-dir` is used so the App Router folder is `app/src/app`, not the confusing `app/app` (see [004](004-frontend.md)).

### Technology stack

| Layer | Technology | Reason |
|---|---|---|
| Runtime | Node.js 24.22.1 (installed on the VMs) | AI SDK v7 needs Node ≥ 22; `node:sqlite` needs no flag and printed no warning on 24.22.1 |
| Framework | Next.js 16.5 App Router, TypeScript `strict` | One process for UI and API; route handlers stream responses; matches the course stack |
| UI | React 19.3, Tailwind CSS 4.3, shadcn/ui, AI Elements, Streamdown (markdown) | Streaming chat components owned by the project, so Polish text and JSystems brand tokens are easy to apply |
| AI orchestration | Vercel AI SDK 7 (`ai`, `@ai-sdk/react`) | `streamText`/`useChat`, typed data parts, tools, structured output, test mocks |
| LLM access | `@openrouter/ai-sdk-provider` 3.1 → OpenRouter Chat Completions | The OpenRouter docs list this provider as the Next.js path. It supports tools, image parts, structured output, reasoning and routing options |
| LLM models | `LLM_MODEL=openai/gpt-6-luna` by default for image analysis, agent and analytics | Exists on OpenRouter with image input, tools, structured outputs and reasoning, at $0.10/$0.50 per M tokens |
| Decision model | Jev `typesafe/jev-1.13` via OpenRouter Decisions API (plain `fetch`) | Typed judgments with probabilities. Plain HTTP is easiest to record and replay ([002](002-decision-pipeline-and-jev.md)) |
| Database | SQLite file via built-in `node:sqlite` | No native dependency. The course loader already uses it. Read-only connections, FTS5 and an authorizer are available |
| Image processing | sharp 0.35 | Prebuilt win32-x64 binary, already an optional dependency of Next. It detects the real format from bytes and re-encodes |
| Validation | Zod 4 | One schema source for API input, structured model output, tool input and stored JSON |
| Tests | Vitest 5, Playwright Test 1.65, Playwright CLI | Guidance from the official Next.js docs. The CLI is used for the AGENTS.md manual QA step |

---

## 4. Module Structure & Dependencies

All modules below live in `app/src/server/` unless noted. Dependency direction is strictly downward in this list. `domain/*` imports nothing from `ai/*`, `db/*` or Next.js.

| Module | Responsibility | Depends on | Used by |
|---|---|---|---|
| `config/` | Reads and validates env vars (Zod) once at startup. Loads `config/decision-thresholds.json` and `config/known-issues.json`. Exposes `businessDate` | — | everything |
| `domain/dates` | Calendar-day difference, "+24 calendar months" check, quarter/period resolution, all from `businessDate` | — | `domain/rules`, `analytics` |
| `domain/rules` | Pure rule evaluation R-01…R-08 → `RuleResult[]` ([002](002-decision-pipeline-and-jev.md) §3) | `domain/dates`, known-issue metadata type | `pipeline` |
| `domain/routing` | Pure decision matrix (PRD AC-29…AC-41) and threshold routing (AC-44…AC-46) → `CodeProposal` | `domain/rules` types, Jev judgment types | `pipeline`, `ai/agent` (proposal tool) |
| `kb/` | Loads 12 product cards from `KB_DIR` at startup, maps card → product ID ("ID w bazie"), joins with `known-issues.json`, provides `getCard(productId)` and `searchCards(query)` | `config` | `pipeline`, `ai/tools`, `ai/jev` |
| `images/` | Validates upload (size, real format via sharp metadata), auto-rotates, resizes, re-encodes JPEG, saves to `UPLOADS_DIR` | `config`, sharp | case create route, chat route |
| `db/connection` | Opens connections: `openReadOnly()` (shared, `readOnly: true`) and `openWriter()` (private to repositories that write). Applies pragmas and runs migrations at startup | `config`, `node:sqlite` | repositories only |
| `db/repositories/orders` | Read-only parameterized queries: order + lines + products, customer history | `db/connection` (read-only) | form lookup route, `pipeline`, `ai/tools` |
| `db/repositories/cases` | **The only writer**: create case, save step results, messages, final decision | `db/connection` (writer) | case routes, `pipeline` |
| `ai/providers` | Creates the OpenRouter provider once. Exposes `imageModel()`, `agentModel()`, `analyticsModel()` with shared provider options | `config`, `@openrouter/ai-sdk-provider` | `ai/*` |
| `ai/image-analysis` | Return and complaint image prompts → structured `ImageAnalysis` | `ai/providers`, `prompts/` | `pipeline`, chat route |
| `ai/jev` | Builds the compact Jev state, calls the Decisions API, parses answers → `JevJudgments` | `config`, `fetch` | `pipeline` |
| `ai/agent` | Decision agent: proposal tool + streamed first message. Chat agent with read-only tools | `ai/providers`, `ai/tools`, `domain/routing`, `prompts/`, policies | `pipeline`, chat route |
| `ai/tools` | `lookupOrder`, `getCustomerHistory`, `searchProductCards`, all read-only | `db/repositories/orders`, `kb` | `ai/agent` |
| `pipeline/` | Orchestrates the steps for one case: image → rules → Jev → routing → agent. Writes progress data parts, persists every step result, supports retry from a failed step | all of the above | `api/cases/[id]/chat` (start intent) |
| `analytics/` (Phase 2) | SQL guard, worker-thread executor, audit log, analytics agent | `domain/dates`, `db/connection` (read-only, in worker), `ai/providers` | `api/analytics/chat` |
| `src/app/api/**` (route handlers) | HTTP boundary: Zod validation, error mapping, streaming responses | `pipeline`, repositories, `ai/agent`, `analytics` | browser |
| `src/components/**`, `src/app/**/page.tsx` | UI | `src/lib` types, route handlers over HTTP | — |

Enforced boundaries:

- An ESLint `no-restricted-imports` rule allows `db/connection`'s `openWriter` to be imported only from `db/repositories/cases` (and `db/migrate`). Every other module gets a read-only connection.
- `server-only` is imported at the top of every `src/server/**` file, so these modules cannot be bundled into client code.
- No circular dependencies. `domain/*` has no I/O.

---

## 5. Data Models

Full table definitions are in [003-database.md](003-database.md). Conceptual entities:

| Entity | Purpose | Key fields | Relations | Persistence |
|---|---|---|---|---|
| Product, Customer, Order, OrderItem, Complaint (provided) | Read-only reference data from the CSVs | as in `course-materials/exercise-data/schema.sql` | Order → Customer; OrderItem → Order, Product; Complaint → Order, Product | `lab.db`, re-creatable with `db:setup`; never modified by the app |
| ProductCard | Parsed KB card | productId, fileName, title, sections (specs, warranty, known issues), raw markdown | → Product (by "ID w bazie") | In memory, loaded from `KB_DIR` at startup |
| KnownIssue | Curated, reviewed classification of the card's "Znane problemy" | productId, status (`qualifying` / `non_qualifying` / `none`), issueText, batchPeriod {start?, end?}, alternative (text) | → ProductCard | `app/config/known-issues.json` (Git) |
| Case | One intake submission and its whole decision trail | id (integer, shown as `#id`), caseType, reasonCategory, form fields, orderId?, orderItemId?, productId?, order snapshot, warnings, photoPath, imageAnalysis, status, failedStep, routingOutcome, proposedDecision, decisiveRuleId, agentProposal, finalDecision, decisionSource, overrideReason, businessDate, timestamps | → Order/Product (soft reference, no FK into provided tables); 1:N RuleResult, JevJudgment, ChatMessage, PipelineStep | `lab.db` app tables |
| RuleResult | One rule outcome per case run | ruleId, name, result (`pass`/`fail`/`not_applicable`), valueText, valueJson, decisive | → Case | app table |
| JevJudgment | One Jev answer | questionKey, value, probability, threshold, aboveThreshold, modelSnapshot, rawAnswer | → Case | app table |
| ChatMessage | AI SDK `UIMessage` of the case chat (including the first decision message) | id, seq, role, partsJson, createdAt | → Case | app table |
| PipelineStep | Status of each pipeline step, used for progress and retry | step (`image`/`rules`/`jev`/`agent`), status, attempt, error, startedAt, finishedAt | → Case | app table |
| AnalyticsQueryLog (Phase 2) | Audit of every executed or rejected query | sessionId, question, sql, status, rowCount, durationMs, error | — | app table |

---

## 6. API / Interface Contracts

All endpoints are Next.js route handlers under `app/src/app/api/`. JSON bodies are validated with Zod. Errors return `{ error: { code, message } }`, with `message` in Polish because it is shown to the user. There is no auth (PRD Out of Scope). Detailed contracts are in [001](001-ai-integration.md) and [005](005-analytics.md).

| Method & path | Input | Output | Errors | Notes |
|---|---|---|---|---|
| `GET /api/orders/{orderId}` | `orderId` integer path param | `{ order: {id, status, orderDate, customerId}, lines: [{orderItemId, productId, name, category, unitPrice, quantity}], customerHistory: {count, items[]} }` | 400 invalid id; 404 `ORDER_NOT_FOUND` (body still JSON) | Read-only connection; must answer in < 2 s (AC-08) |
| `POST /api/cases` | `multipart/form-data`: caseType, orderId?, orderItemId?, category, model, purchaseDate (YYYY-MM-DD), reasonCategory, description?, photo (file) | `201 { caseId }` | 400 `VALIDATION_ERROR` with per-field Polish messages; 413/415 photo too large / wrong format; 500 `STORAGE_ERROR` (AC-72) | Re-validates everything server-side (the client is not trusted). Compresses and stores the photo, snapshots the order, computes mismatch warnings, inserts the case with status `analysis_pending`. Does **not** call models |
| `GET /api/cases?type&routing&state` | optional filters | `{ items: CaseListItem[] }` newest first | — | Case list (AC-67) |
| `GET /api/cases/{id}` | — | `CaseView` (case, rule results, judgments, steps, messages) | 404 | Also loaded directly by the server component of the case page |
| `GET /api/cases/{id}/photo` | — | `image/jpeg` bytes | 404 | Serves the stored compressed photo |
| `POST /api/cases/{id}/chat` | AI SDK chat request: `{ id, messages: [last UIMessage] , intent: 'start' \| 'retry' \| 'message' }` | **UI message stream** (SSE) | 404; 409 `CASE_CLOSED` for `message` on a closed case; 409 `ALREADY_ANALYZED` for `start` when a first message exists | `start` runs the pipeline and streams progress + data parts + the first message. `retry` re-runs from the failed step. `message` is a normal chat turn with tools. See [001](001-ai-integration.md) §5 |
| `POST /api/cases/{id}/decision` | `{ action: 'confirm' }` or `{ action: 'override', decision, reason (≥ 10 chars) }` | `200 CaseView` | 400 validation; 409 `CASE_CLOSED`; 409 `NO_PROPOSAL` when confirm is used before a proposal exists | Sets finalDecision, decisionSource, decidedAt and closes the case (AC-61…AC-64) |
| `POST /api/analytics/chat` (Phase 2) | AI SDK chat request + `sessionId` | UI message stream | 400 | Text-to-SQL with guard ([005](005-analytics.md)) |
| `GET /api/stats/overrides` (Phase 3) | — | aggregates by category and product + reasons | — | May instead be computed in the server component |

The browser never calls OpenRouter. API keys stay server-side.

---

## 7. Environment Variables

The app reads `app/.env` (gitignored). `app/.env.example` is committed with the keys below. The root `.env.example` (course template) stays as is. Its two keys are repeated in the app file.

| Variable | Purpose | Required | Example value |
|---|---|---|---|
| `OPENROUTER_API_KEY` | One key for all LLM calls and Jev. Validated at startup (fail fast if empty) | Yes | `sk-or-v1-…` |
| `LLM_MODEL` | Default model for all LLM roles | Yes | `openai/gpt-6-luna` |
| `IMAGE_MODEL` | Image analysis model (must support image input + structured outputs) | No (defaults to `LLM_MODEL`) | `openai/gpt-6-luna` |
| `AGENT_MODEL` | Decision + chat agent (tools + reasoning) | No (defaults to `LLM_MODEL`) | `openai/gpt-6-luna` |
| `ANALYTICS_MODEL` | Phase 2 analytics agent | No (defaults to `LLM_MODEL`) | `openai/gpt-6-luna` |
| `AGENT_REASONING_EFFORT` | Reasoning effort for the decision agent's proposal step | No (default `medium`) | `medium` |
| `JEV_MODEL` | Jev model, pinned release line | No (default `typesafe/jev-1.13`) | `typesafe/jev-1.13` |
| `JEV_DECISIONS_URL` | Decisions endpoint | No (default) | `https://openrouter.ai/api/alpha/decisions` |
| `BUSINESS_DATE` | Date used for every calculation (PRD AC-20) | No (default `2026-07-01`) | `2026-07-01` |
| `DATABASE_PATH` | SQLite file | No (default `./data/lab.db`) | `./data/lab.db` |
| `UPLOADS_DIR` | Compressed photos | No (default `./data/uploads`) | `./data/uploads` |
| `EXERCISE_DATA_DIR` | Provided data folder (loader, CSV) | No (default `../course-materials/exercise-data`) | `../course-materials/exercise-data` |
| `KB_DIR` | Product cards | No (default `${EXERCISE_DATA_DIR}/kb`) | `../course-materials/exercise-data/kb` |
| `AI_STEP_TIMEOUT_MS` | Timeout per AI step (AC-71) | No (default `60000`) | `60000` |
| `ANALYTICS_ROW_LIMIT` | Phase 2 row cap (AC-85) | No (default `200`) | `200` |
| `ANALYTICS_TIMEOUT_MS` | Phase 2 query timeout (AC-86) | No (default `10000`) | `10000` |
| `FEATURE_ANALYTICS` | Shows the Analityka page and route (Phase 2) | No (default `false`) | `true` |
| `FEATURE_STATS` | Shows the Statystyki page (Phase 3) | No (default `false`) | `true` |

Probability thresholds are **not** env vars. They live in the committed `app/config/decision-thresholds.json`, so tuning changes are reviewed in Git and recorded next to the evaluation report that justified them ([002](002-decision-pipeline-and-jev.md) §6).

---

## 8. Technical Decisions

### Single Next.js App Router monolith
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The PoC has one user group, runs on one VM, and needs streaming chat, file upload and SQLite access. The course stack is TypeScript + AI SDK + Next.js.
**Decision:** One Next.js 16.5 app with route handlers for the API and a framework-free domain core in `src/server/domain`. No separate backend.
**Rejected alternatives:**
- Express/Fastify API + Vite SPA: two processes and duplicated types, with no benefit at PoC scale.
- Chat SDK / the Vercel "Chatbot" template as the base: chat-sdk.dev is now a library for Slack/Teams/Discord bots. The Chatbot template needs Auth.js, Neon Postgres, Redis, Vercel Blob and AI Gateway, so removing them would touch most of the app ([001](001-ai-integration.md) §7).
**Consequences:**
- (+) One process, one type system, one test setup.
- (+) API keys never leave the server.
- (-) Long-running AI work runs inside request handlers. That is acceptable locally, but would need a job queue for many concurrent users.
**Review trigger:** More than 5 concurrent support agents, or a move to serverless hosting.

### Pipeline runs inside the first chat stream, not inside the form POST
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The form must upload a photo (multipart, up to 10 MB). The PRD also requires visible step progress (AC-70) and a streamed first message (AC-53). `useChat` sends JSON messages, not a multipart form.
**Decision:** `POST /api/cases` only validates, stores the photo and creates the case (fast, no model calls). The browser then navigates to `/cases/{id}`. That page's `useChat` issues the `start` intent to `POST /api/cases/{id}/chat`, which runs the pipeline inside `createUIMessageStream`. It writes typed `data-progress`, `data-rules`, `data-jev`, `data-routing` and `data-proposal` parts, then merges the agent's text stream. Until the agent starts, the case page shows the progress card full-width in place of the chat and panel. This keeps the PRD sequence (progress card replaces the form, then the case screen with the streaming first message), only now under the case URL.
**Rejected alternatives:**
- Run the whole pipeline in the multipart POST and return JSON: no progress, no streaming, and a blank screen for up to 60 s.
- A separate progress SSE endpoint plus a chat endpoint: two streams to keep in sync, with no gain.
**Consequences:**
- (+) One streaming mechanism for the first message and for later chat turns.
- (+) A case exists before any model call, so a failed AI step still leaves a saved case (AC-71).
- (+) Reloading the page during analysis works: the page reads the persisted step status.
- (-) The AC-70 progress card renders on the case URL instead of the form URL. This is a deliberate refinement of PRD §9.1. The user sees the same sequence.
**Review trigger:** If the product owner requires the progress card to stay on the form URL.

### Rules and routing are pure code; models only judge and explain
**Status:** Accepted
**Date:** 2026-12-03
**Context:** PRD AC-28 forbids models from doing dates or numbers, and AC-41 says hard rules always win. Jev has no seed, so its probabilities vary slightly between runs.
**Decision:** `domain/rules` and `domain/routing` compute every date, rule, hard-rule decision, threshold check and routing outcome. Jev supplies probabilities. The agent supplies a proposal through a validating tool and the Polish justification. The stored `proposedDecision` and `routingOutcome` always come from code ([002](002-decision-pipeline-and-jev.md)).
**Rejected alternatives:**
- Letting the agent decide and checking it afterwards: the decision would not be reproducible, and hard rules could be violated in the text.
**Consequences:**
- (+) Exhaustive table-driven unit tests over the decision matrix.
- (+) The prompt-injection test cannot change a decision.
- (-) The decision matrix must be kept in sync with the policy documents by hand.
**Review trigger:** A new policy rule that needs judgment rather than a deterministic condition.

### Local-only runtime, no CI
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Course VMs, synthetic data, one developer/agent per VM.
**Decision:** `npm run dev` for development. `npm run build && npm run start` for E2E and manual QA. All suites run through npm scripts on the VM.
**Rejected alternatives:**
- GitHub Actions: not wanted for the PoC.
- Vercel: needs a hosted DB and blob storage.
**Consequences:**
- (+) No hosting or secret setup.
- (-) Tests only run when someone runs them. The AGENTS.md verification rules are the only gate.
**Review trigger:** A second developer, or a shared demo environment.

---

## 9. Diagrams

### 9.1 Architecture / Component Diagram

```mermaid
flowchart LR
    subgraph Browser
      F[Intake form page]
      CP[Case page: chat + decision panel]
      CL[Case list]
      AP[Analytics page P2]
    end

    subgraph Next["Next.js server (app/)"]
      R1[GET /api/orders/:id]
      R2[POST /api/cases]
      R3[POST /api/cases/:id/chat]
      R4[POST /api/cases/:id/decision]
      R5[POST /api/analytics/chat P2]
      PL[pipeline]
      DR[domain/rules + routing]
      IA[ai/image-analysis]
      JV[ai/jev]
      AG[ai/agent + tools]
      IM[images]
      KB[kb]
      OR[(orders repo, read-only)]
      CR[(cases repo, writer)]
      AN[analytics guard + worker P2]
    end

    subgraph Ext[OpenRouter]
      CC[Chat Completions: IMAGE/AGENT/ANALYTICS models]
      DEC[Decisions API: typesafe/jev-1.13]
    end

    DB[(app/data/lab.db)]
    UP[(app/data/uploads)]
    KBF[[course-materials/exercise-data/kb]]
    CFG[[app/config/*.json, docs/policies/*.md, app/prompts]]

    F --> R1 & R2
    CP --> R3 & R4
    CL --> R2
    AP --> R5
    R1 --> OR
    R2 --> IM --> UP
    R2 --> CR
    R3 --> PL
    R3 --> AG
    PL --> IA & DR & JV & AG & CR
    IA --> CC
    AG --> CC
    JV --> DEC
    AG --> OR & KB
    PL --> KB
    KB --> KBF
    PL --> CFG
    R4 --> CR
    R5 --> AN --> DB
    OR --> DB
    CR --> DB
```

### 9.2 Data Flow Diagram

```mermaid
flowchart TD
    FORM[Form fields + photo] -->|multipart| VAL[Server validation]
    VAL --> IMG[sharp: detect format, rotate, resize ≤1568px, JPEG q82, strip metadata]
    IMG --> FILE[(uploads/caseId.jpg)]
    VAL --> SNAP[Order snapshot + mismatch warnings]
    SNAP --> CASE[(cases row: analysis_pending)]

    FILE -->|compressed bytes| IA[Image analysis model]
    IA -->|ImageAnalysis JSON| CASE

    SNAP --> RULES[Rules in code + businessDate]
    KI[known-issues.json + card text] --> RULES
    RULES -->|RuleResult array| CASE

    RULES --> STATE[Compact Jev state JSON ≤ 8 KB]
    IA --> STATE
    HIST[Customer history: counts + categories] --> STATE
    STATE --> JEV[Jev Decisions API]
    JEV -->|4 answers + probabilities| CASE

    RULES --> ROUTE[Routing matrix + thresholds]
    JEV --> ROUTE
    IA --> ROUTE
    ROUTE -->|CodeProposal| AGENT[Decision agent]
    POL[Policy docs + card] --> AGENT
    AGENT -->|record_proposal tool args| CHECK[Proposal validation in code]
    CHECK -->|final proposal + routing| CASE
    AGENT -->|streamed Polish first message| MSG[(chat_messages)]
    MSG --> UI[Chat + decision panel]
    CASE --> UI
    UI -->|confirm / override| FINAL[(final_decision, decision_source)]
```

### 9.3 Sequence Diagrams

#### End-to-end decision flow (formularz → analiza zdjęcia → reguły → Jev → decyzja LLM → czat)

```mermaid
sequenceDiagram
    autonumber
    actor U as Support agent
    participant FP as Form page (client)
    participant CP as Case page (useChat)
    participant API as Next route handlers
    participant PL as pipeline
    participant IMG as images (sharp)
    participant DB as SQLite (cases repo / orders repo)
    participant LLM as OpenRouter Chat Completions
    participant JEV as OpenRouter Decisions (Jev)

    U->>FP: Enter order number
    FP->>API: GET /api/orders/1234
    API->>DB: read-only order + lines + history
    API-->>FP: order, lines, history (or 404)
    FP-->>U: Prefill fields, show warnings
    U->>FP: Fill rest, attach photo, "Analizuj zgłoszenie"
    FP->>API: POST /api/cases (multipart)
    API->>IMG: validate bytes, compress
    IMG-->>API: JPEG saved to uploads/
    API->>DB: insert case (analysis_pending), snapshot, warnings
    API-->>FP: 201 { caseId }
    FP->>CP: navigate /cases/{id}
    CP->>API: POST /api/cases/{id}/chat intent=start
    API->>PL: run(caseId)
    PL-->>CP: data-progress image=running
    PL->>LLM: image prompt (return|complaint) + JPEG, structured output
    LLM-->>PL: ImageAnalysis JSON
    PL->>DB: save image analysis, step done
    PL-->>CP: data-progress image=done, rules=running
    PL->>PL: evaluate rules R-01..R-08 (code, businessDate)
    PL->>DB: save rule results
    PL-->>CP: data-rules, data-progress rules=done, jev=running
    PL->>JEV: POST /api/alpha/decisions (state + 4 questions)
    JEV-->>PL: answers + probabilities, model snapshot
    PL->>PL: apply thresholds, routing matrix → CodeProposal
    PL->>DB: save judgments
    PL-->>CP: data-jev, data-progress jev=done, agent=running
    PL->>LLM: streamText step 1: record_proposal (tool required)
    LLM-->>PL: tool call {decision, conflict, citedRules, injectionDetected}
    PL->>PL: validate vs CodeProposal (hard rule wins) → final proposal + routing
    PL->>DB: save proposal, routing
    PL-->>CP: data-proposal, data-routing
    PL->>LLM: step 2: write Polish first message
    LLM-->>CP: streamed text (first bubble)
    PL->>DB: onEnd: save first message, step agent=done, status=open
    U->>CP: Ask follow-up question
    CP->>API: POST /api/cases/{id}/chat intent=message
    API->>LLM: streamText + case dossier + history + read-only tools
    LLM-->>API: tool call lookupOrder / getCustomerHistory / searchProductCards
    API->>DB: read-only query
    API-->>LLM: tool result
    LLM-->>CP: streamed answer with source line
    U->>CP: "Zatwierdź"
    CP->>API: POST /api/cases/{id}/decision {confirm}
    API->>DB: final_decision = proposed, decision_source = ai, closed
    API-->>CP: CaseView (read-only)
```

#### AI step failure and retry

```mermaid
sequenceDiagram
    autonumber
    participant CP as Case page
    participant API as /api/cases/{id}/chat
    participant PL as pipeline
    participant JEV as Jev
    participant DB as SQLite

    CP->>API: intent=start
    API->>PL: run
    PL->>PL: image done, rules done
    PL->>JEV: decisions request
    JEV--xPL: 529 overloaded (after own retries) or 60 s timeout
    PL->>DB: step jev=failed (error), routing=needs_human, failed_step=jev
    PL->>PL: agent step with judgments missing → fixed proposal from rules only
    PL-->>CP: data-progress jev=error, data-routing needs_human, first message (agent, or fixed system text if agent fails)
    CP-->>CP: Banner "Wymaga decyzji człowieka — krok „Jev” nie powiódł się" + Ponów
    CP->>API: intent=retry
    API->>PL: resume from failed step (jev), then agent
    PL->>JEV: decisions request
    JEV-->>PL: answers
    PL->>DB: replace judgments, routing, proposal; mark old first message superseded
    PL-->>CP: updated data parts + new first message
```

#### Confirm / override

```mermaid
sequenceDiagram
    autonumber
    actor U as Support agent
    participant CP as Case page
    participant API as /api/cases/{id}/decision
    participant CR as cases repo (writer)

    alt Confirm
      U->>CP: Zatwierdź (one click)
      CP->>API: {action: confirm}
      API->>CR: closeCase(final=proposed, source=ai)
    else Override
      U->>CP: Zmień decyzję → dialog (decision, reason ≥ 10 chars)
      CP->>API: {action: override, decision, reason}
      API->>CR: closeCase(final=decision, source=human, reason)
    end
    CR-->>API: updated case (status closed)
    API-->>CP: CaseView
    CP-->>U: Final decision line, chat input disabled
```

The Phase 2 analytics sequence is in [005-analytics.md](005-analytics.md).

---

## 10. Testing Strategy

### Philosophy

TDD as in `AGENTS.md`: write tests from the PRD acceptance criteria and these ADRs before production code, watch them fail, then implement. The deterministic core (rules, routing, SQL guard, Jev state builder, image validation) is covered exhaustively by unit tests. Model-dependent parts are covered by integration tests that replay **recorded real responses**, by the labelled evaluation set run against real models, and by E2E on the real stack. Details are in [006-testing-and-evaluation.md](006-testing-and-evaluation.md).

### Test layers

| Layer | Type | Scope | Tools |
|---|---|---|---|
| Unit | Pure functions, all dependencies mocked | dates, rules, routing matrix, thresholds, Jev state builder and answer parser, known-issue metadata vs cards, image validation, SQL guard, Zod schemas, Polish label maps | Vitest |
| Integration | Real SQLite (temp copy of seeded `lab.db`), real sharp, only OpenRouter replaced by recorded responses | pipeline per scenario, route handlers (orders, cases, chat, decision), tools, retry, persistence, analytics executor + timeout | Vitest + `ai/test` `MockLanguageModelV4` + injected `fetch` for Jev |
| Evaluation | Real models, in-process pipeline | `eval/cases.jsonl` (≥ 30 cases), per-category error report, threshold tuning | `npm run eval`, `npm run eval:tune` |
| E2E | Real stack, nothing mocked | one complaint, one return, one blocked `DROP TABLE` attempt (Phase 2) | Playwright Test against `next build` + `next start` |
| Manual QA | Real app driven by the agent | screenshots, flows, brand comparison | Playwright CLI (`playwright-cli`) |

### Key test scenarios

- **Return day 14 vs 15:** order dated 2026-06-17 vs 2026-06-16 with `BUSINESS_DATE=2026-07-01` → R-03 pass vs fail; on day 15 the proposal is reject and decisive rule R-03, whatever Jev and the agent return.
- **Warranty month 24 vs 24 + 1 day:** purchase 2024-07-01 passes, 2024-06-30 fails (business date 2026-07-01).
- **Qualifying known issue in an affected batch:** Nexon X15 (product 1) bought after 2025-10-01, battery complaint → accept, `known_issue_match` cited.
- **Non-qualifying known issue:** Aurix ProBook 14 OLED flicker after the driver update → reject with the firmware-update alternative.
- **Order not found / cancelled / no order number:** routing `needs_human` whatever Jev and the agent return.
- **Prompt injection in description:** decision equals the decision without the injected text; `injection` warning present.
- **Jev timeout:** case saved, `failed_step=jev`, retry succeeds and replaces the judgments.
- **Confirm on a closed case:** 409, nothing changed.
- **SQL guard (Phase 2):** `DROP TABLE orders`, `SELECT 1; DELETE FROM orders`, `PRAGMA writable_schema=1`, `ATTACH`, a CTE containing `INSERT`, `load_extension()` → all rejected and logged.

### Technical acceptance criteria

- TAC-01: `npx tsc --noEmit` and `npm run lint` pass with zero errors and zero warnings; `tsconfig.json` has `"strict": true`.
- TAC-02: No file under `src/server/domain/` imports from `ai`, `@openrouter/*`, `node:sqlite`, `next` or `react` (enforced by an ESLint rule and a unit test that scans imports).
- TAC-03: Only `src/server/db/repositories/cases.ts`, `src/server/db/migrate.ts` and (Phase 2) `src/server/db/repositories/analytics-audit.ts` (INSERT into `analytics_query_log` only, [005](005-analytics.md) §3.4) import `openWriter`; any other import fails lint.
- TAC-04: `OPENROUTER_API_KEY` never appears in client bundles: `next build` output under `.next/static` contains no `sk-or-` string (checked by a script in the verification suite).
- TAC-05: With `BUSINESS_DATE` changed to `2026-07-02`, the day-14/15 unit fixtures shift by exactly one day without code changes.
- TAC-06: `npm run db:setup` on a clean checkout creates `app/data/lab.db` with 60 products, 800 customers, 5042 orders, 6880 order items and 435 complaints, applies all migrations, and `git status` shows no new tracked files.
- TAC-07: Every hard-rule and injection case in the evaluation set matches its expected decision in 3 out of 3 consecutive runs (PRD AC-77).
