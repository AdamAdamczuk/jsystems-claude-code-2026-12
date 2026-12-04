# Implementation Plan — Hardware Service Decision Copilot

> **Status: DRAFT, awaiting the product owner's review.** Planning does not authorize execution, starting agents, pushing, publishing or merging. Nothing in the Status column below moves past `todo` until the review gate (§12) is passed.

| | |
|---|---|
| Plan name | `decision-copilot` |
| Date | 2026-12-04 |
| Branch | `app-implementation` (repository `AdamAdamczuk/jsystems-claude-code-2026-12`, a fork of `LucasMatuszewski/jsystems-claude-code-2026-12`) |
| Scope | PRD Phases 1, 2 and 3, gated: Phase 2 starts only after Phase 1 is accepted, and Phase 3 after Phase 2 ([ADR-005](../ADR/005-analytics.md) status line) |
| Specification | [PRD](../PRD.md), [ADR-000…006](../ADR/000-main-architecture.md), proposed [ADR-007](../ADR/007-implementation-clarifications.md), [design guidelines](../design-guidelines.md), root [`AGENTS.md`](../../AGENTS.md) |
| Task tracking | Plan IDs `T-xx` in the Status column and in the orchestrator's session task list. GitHub Issues are disabled on the fork (re-checked 2026-12-04), and the product owner chose not to enable them, so no issues are created. Upstream has Issues, but this account only has `READ` there |
| PR shape | One PR per phase into the fork's `main`, each pushed only after an explicit go-ahead |
| Revision | 2 (2026-12-04): baseline re-verified, C-24…C-33 added, D-5 and D-6 answered, ADR-007 extended with §3.9, §3.10 and S-7…S-12 |

This plan links to the specification instead of copying it. When a task row and a linked document disagree, the linked document wins. Report the disagreement to the orchestrator, who resolves it and updates this plan.

---

## 1. Baseline: what exists today (verified 2026-12-04)

| Item | State | How verified |
|---|---|---|
| Application code | **None.** `app/` contains only `README.md` (scaffold checklist). No `package.json` in the repo root or `app/` | `ls`, `find app` |
| Entry points, tests, build | None exist, so there is no test suite and no baseline test failure to report | as above |
| Specification | `docs/PRD.md` and `docs/ADR/000…006` exist but are **untracked** (`git status`: `?? docs/ADR/`, `?? docs/PRD.md`). `docs/design-guidelines.md` and `assets/*` are committed | `git status --short` |
| Policy documents | `docs/policies/` does **not** exist (PRD §8 says "to be written") | `ls docs/policies` |
| Runtime | Node `v24.22.1`, npm `11.19.1` (match [ADR-000 §1](../ADR/000-main-architecture.md#1-overview)) | `node --version`, `npm --version` |
| Provided data | `course-materials/exercise-data/` has `csv/`, `kb/` (12 cards), `schema.sql`, `load-sqlite.mjs`. The loader ran in a scratch folder in 0.6 s and produced 60 / 800 / 5042 / 6880 / 435 rows; order dates 2024-07-01…2026-06-30; statuses completed 4639, cancelled 386, pending 17 | `node load-sqlite.mjs` in the scratchpad, `node:sqlite` count queries |
| Tools | `gh` 2.103.3 (authenticated; `viewerPermission: ADMIN` on the fork). `opencode` v2.2.5 with `openrouter/openai/gpt-6-luna`; free models today: `opencode/mimo-v2.6-flash-free`, `opencode/deepseek-v4.1-flash-free`, `opencode/nemotron-3.5-super-vl-free` and others. `opencode auth list` shows an OpenRouter credential. `ctx7` 0.13.1 runs through `npx ctx7` (not on PATH). `@playwright/cli` 0.1.25 is installed globally, but `%APPDATA%\npm` is **not on the PowerShell PATH**: call `& "$env:APPDATA\npm\playwright-cli.cmd"` until T-03 installs it into `app/`, then `npx playwright-cli` from `app/` | `--version` / `opencode models` / `opencode run --help` / `npm ls -g` (2026-12-04) |
| GitHub Issues | Disabled on the fork | `gh repo view --json hasIssuesEnabled` |
| Branches | `app-implementation` is **3 commits behind `main`** and 1 ahead. `main` tracks `.agents/skills/**` (201 files) and changes `skills-lock.json`. This branch's 7485087 ignores `.agents/skills/` and changes the same lock file, so a PR would conflict (C-24, D-6) | `git rev-list --left-right --count main...app-implementation`, `git diff --stat` |
| API key | `OPENROUTER_API_KEY` is set in the shell environment (name checked, value not read). Next.js gives process env precedence over `app/.env`, so the app would use it unless H-1 says otherwise | `opencode auth list` ("environment" row) |
| Claude Code config | `.claude/settings.json` allows npm/git/vitest/tsc/eslint; denies reading `.env*`, `rm`, `git reset --hard`, force push and pushing to `main`; asks before `git worktree add`. `plansDirectory` is `./docs/plans`. No `.claude/agents/` (no custom roles) | read the file |
| `.gitignore` | Ignores `*.db`, `.env*`, `test-results/`, `playwright-report/`, `.playwright-cli`, and **every `.agent-briefs/` folder** | read the file |

Commands not yet verifiable (no project exists): `npm run typecheck|lint|test|build|start`. They are created in T-03/T-04 and become the gate in [ADR-006 §8](../ADR/006-testing-and-evaluation.md#8-verification-gate-before-every-commit-touching-app).

---

## 2. Contradictions and ambiguities found (plan ↔ PRD ↔ ADRs ↔ AGENTS.md)

Every item below would stop an agent or leave it unsure. Proposed resolutions for architecture gaps live in [ADR-007](../ADR/007-implementation-clarifications.md), not in this plan.

| # | Finding | Sources | Resolution | Blocks |
|---|---|---|---|---|
| C-01 | Return-window rule called R-03 in two test descriptions; R-03 is informational and R-04 is the window | ADR-000 §10, ADR-001 §9 vs ADR-002 §3.2 | Errata E-1/E-2 in ADR-007 | T-12, T-13 |
| C-02 | Hard-rule cases routed `ready_for_confirmation` regardless of Jev, while AC-46 demands Jev `next_step=auto` | PRD AC-46 vs ADR-002 §3.5 D.2 | **D-1** (ADR-007 §3.1) | T-13 |
| C-03 | "Incomplete kit" has no structured image field | PRD AC-31, ADR-002 §3.5 B vs ADR-001 §3.2 schema | ADR-007 §3.2 adds `kitComplete` | T-13, T-19 |
| C-04 | Transport complaint within 14 days but image cause not `transport`: no matrix row | PRD AC-35, ADR-002 §3.5 B | **D-2** (ADR-007 §3.3) | T-13 |
| C-05 | Informational rules vs the 3-valued result column | PRD AC-27 vs ADR-002 §3.2 | ADR-007 §3.4 | T-12, T-26 |
| C-06 | Policy bullets "generated at startup" and also "kept in a reviewed JSON file" | ADR-002 §4.2 | ADR-007 §3.5 | T-20 |
| C-07 | Policy documents do not exist but are injected into prompts (AC-48), summarized for Jev and used to label the eval set (AC-74) | PRD §8 | T-02 drafts them; the product owner approves them (gate G-2) | T-20, T-21, T-27 |
| C-08 | Goal says commit briefs in `docs/.agent-briefs/`; `.gitignore` ignores every `.agent-briefs/` | `.gitignore` | Product owner chose to commit them: T-00 adds `!docs/.agent-briefs/` | dispatch |
| C-09 | `AGENTS.md` forbids reading `course-materials/`; the PRD names `course-materials/exercise-data/**` as runtime data | AGENTS.md vs PRD §8, ADR-003 | ADR-007 S-5: only `exercise-data/**` may be read | T-07, T-11, T-28 |
| C-10 | Startup behavior without a seeded DB is undefined | ADR-003 §3.4 | ADR-007 §3.6 (fail fast, never create an empty file) | T-07 |
| C-11 | `server-only` throws under Vitest; 100% branch coverage needs a coverage provider not listed in the dependencies | ADR-000 §4, ADR-002 TAC-002-01, ADR-004 §3.1 | ADR-007 §3.7 | T-04 |
| C-12 | Per-case `businessDate` in the eval set vs one configured date | ADR-006 §5.2 vs ADR-000 §7, PRD AC-20 | ADR-007 §3.8 | T-23, T-28 |
| C-13 | Integration tests seed into `tests/.tmp/` but `db:setup` writes to `app/data` | ADR-006 §3 vs ADR-003 §3.2 | ADR-007 §3.7 | T-04, T-07 |
| C-14 | AC-80 needs Chrome, Edge, Firefox; E2E covers Chromium only | PRD AC-80 vs ADR-006 §6 | **D-3** (ADR-007 S-3) | T-29 |
| C-15 | Retry re-runs rules though AC-71 says "only the failed step and later" | ADR-002 §3.1 vs PRD AC-71 | ADR-007 S-4 (accepted refinement) | — |
| C-16 | Progress card on the case URL instead of the form URL | ADR-000 §8 vs PRD §9.1 | Already accepted in ADR-000 as a deliberate refinement | — |
| C-17 | `retry` on a closed case; product label when no product resolved | ADR-001 §5, PRD AC-67 | ADR-007 S-1, S-2 | T-23, T-25 |
| C-18 | APIs the ADRs themselves mark unverified: v7 per-step `toolChoice` option names, starting a stream with `regenerate` on an assistant-less history, AI Elements registry names, `create-next-app` flags, `shadcn init` flags | ADR-001 §3.3, §5; ADR-004 §3.1 | T-01 research before T-03, T-21, T-26 | T-03, T-21, T-26 |
| C-19 | PRD open questions (business date in UI, Phase 3 scope, auto vs human UI difference) | PRD §12 | ADR defaults adopted: config only, app cases only, badge + panel only. Changing them is a PRD change | — |
| C-20 | The specification is untracked, so "approved" exists only in the conversation | `git status` | T-00 commits PRD, ADRs, ADR-007 and this plan after approval | everything |
| C-21 | The app needs `OPENROUTER_API_KEY` in `app/.env`, but agents may not read `.env*` (settings deny). Recordings, eval and E2E cost money | ADR-000 §7, `.claude/settings.json` | Human prerequisite H-1 (key in `app/.env`) and spend approval **D-5** | T-19…T-22, T-29, T-30 |
| C-22 | `AGENTS.md` test table names roles `be-dev`, `fe-dev`, `qa-engineer`; none exist (the course examples are inert) | AGENTS.md | Ad hoc subagents per row (§6); no role files | — |
| C-23 | PRD §12 proposes ≥ 90% decision match on non-hard-rule cases but leaves it unconfirmed | PRD §12, ADR-006 §5.3 | **D-4**: confirm or change the target | T-30 |
| C-24 | The branch diverged from `main` on `.agents/skills/**` and `skills-lock.json` (see §1 "Branches") | Git history | **D-6**: T-00 merges `main` and keeps `main`'s side (skills tracked, the `.agents/skills/` ignore line removed) | T-00, every PR |
| C-25 | ADR-004 keeps all Polish strings in one `pl.ts`; this plan's parallel UI rows would collide on it | ADR-004 §3.6 | ADR-007 S-7 (one file per namespace + re-export) | T-06, T-24…T-26, T-44 |
| C-26 | `db-setup`, `eval`, `eval:tune` and `record:fixtures` run `src/server/**` code outside Next, where `server-only` throws and `@/*` does not resolve; no runner is named | ADR-003 §3.2, ADR-006 §4–5, ADR-000 §4 | ADR-007 §3.9 (`tsx --conditions=react-server`); T-01 verifies it | T-01, T-04, T-07, T-19, T-28 |
| C-27 | The analytics worker (`.mjs`, outside the bundle) cannot import the TypeScript authorizer | ADR-005 §3.3, ADR-003 §3.5 | ADR-007 §3.10 (`db/authorizer.mjs`) | T-07, T-42 |
| C-28 | Retry with no failed step has no error code; the status during a retry is unspecified | ADR-002 §8, ADR-001 §5 | ADR-007 S-8 | T-23, T-26 |
| C-29 | A case stays `analyzing` forever after a server restart mid-run, and the page polls indefinitely | ADR-001 §5, ADR-004 §3.4 | ADR-007 S-9 | T-07 (startup), T-23 |
| C-30 | TAC-003-02's keyword grep would fail on the Phase 2 SQL guard's deny-list | ADR-003 TAC-003-02 vs ADR-005 §3.2 | ADR-007 S-10 | T-17, T-41 |
| C-31 | Manual QA on `npm run dev` vs gate row 6 "`npm run start` + Manual QA" | ADR-006 §7 vs §8 | ADR-007 S-11 | every runtime row, T-30 |
| C-32 | `AGENTS.md` requires DB mocks to come from a real captured query; the ADRs only define LLM/Jev recordings | AGENTS.md "TDD Rules" vs ADR-006 §4 | ADR-007 S-12 (`tests/fixtures/db/*.json` captured by script) | T-16, T-22, T-24 |
| C-33 | Several rows need new `package.json` scripts (`db:*`, `record:fixtures`, `eval*`), but `package.json` is an Opus-only hotspot | ADR-004 §3.1 step 11, §5 below | T-03 adds all script names from ADR-004 step 11 at once, each pointing at its future file. Running one before its row exists fails with "file not found", which is expected | T-03, T-07, T-19, T-28 |

---

## 3. Phases and gates

| Phase | Goal | Exit gate |
|---|---|---|
| **P0 Foundations** | Approved spec committed, research answers, policy documents, scaffold, test harness, config, shared contracts, DB | G-0: spec + ADR-007 approved. G-2: policies approved. G-P0: empty app builds, starts, renders the branded shell; DB seeded; harness green |
| **P1 MVP** (PRD Phase 1, AC-01…AC-80) | Form → pipeline → first message → chat → confirm/override → case list; eval set and runner; E2E | G-P1: §10 DoD for Phase 1, independent review, PR 1 merged by the human |
| **P2 Analytics** (AC-81…AC-89) | Guarded text-to-SQL chat with audit | G-P2: Phase 2 eval ≥ 9/10, DROP E2E green, review, PR 2 merged |
| **P3 Override statistics** (AC-90, AC-91) | Stats page | G-P3: integration + manual QA, review, PR 3 merged; plan DoD (§10) |

---

## 4. Dependency matrix (authoritative)

Legend — **Owner/model:** `Opus` = orchestrator (Claude Opus 5.5, this session); `Sonnet` / `Haiku` = Claude Code ad hoc subagent on Sonnet 5.5 / Haiku 5.5; `Luna` = OpenCode headless with `openrouter/openai/gpt-6-luna`; `Free` = OpenCode free model (check `opencode models` at dispatch). `Human` = product owner. **Status:** `todo` · `blocked` · `in-progress` · `review` · `done`.

Every implementation row follows TDD ([AGENTS.md](../../AGENTS.md) "TDD Rules"): the first step of its brief writes the failing behavioral test(s) named in the Verification column, runs them, and records the expected failure. Every row ends in exactly one commit made by the orchestrator (`Area: summary`, named paths only).

### P0 — Foundations

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| **T-00** Approve, sync with `main` and commit the specification | `main` is merged into `app-implementation` (D-6); PRD, ADR-000…007 and this plan are in Git; `docs/.agent-briefs/` is committable; app runtime folders are ignored | [ADR-007](../ADR/007-implementation-clarifications.md); C-08, C-20, C-24 | G-0: product owner approves the plan and ADR-007 (incl. §3.9, §3.10, S-7…S-12) | Opus (decision recording and merge, no code) | Merge: `.gitignore`, `skills-lock.json` (take `main`'s side, then re-add only the app ignore lines). Commit: `docs/PRD.md`, `docs/ADR/*.md` (ADR-007 status → Accepted), this plan, `.gitignore` (`!docs/.agent-briefs/`, `.agent-logs/`, `app/data/`, `app/eval/reports/*` except `tuned/`, `app/tests/.tmp/`) | Untracked docs are stashed or left untouched during the merge (they are not in either side). `GIT_EDITOR=true git merge main`; `git ls-files .agents \| wc -l` = 201; `git diff main --stat` shows only this branch's own changes. Then link check of `docs/**` (scratchpad script); `git check-ignore -v docs/.agent-briefs/x.md` prints nothing. Two commits: the merge, then `Docs: PRD, ADRs and implementation plan for the decision copilot` | review |
| **T-01** Verify unconfirmed APIs and CLI flags | `docs/.agent-briefs/decision-copilot-research-notes.md` answers each C-18 question with source, version and a minimal snippet | ADR-001 §3.3, §5; ADR-004 §3.1 steps 2, 8, 9; ADR-002 §2 | T-00 | 3 × Luna in parallel (cheap, reads many docs): (a) AI SDK 7.0.188 `prepareStep`/`toolChoice` and per-step `providerOptions` (reasoning effort per step), `regenerate` vs custom transport, `MockLanguageModelV4`, `createUIMessageStream` merge and server-side `consumeStream` for the pipeline (S-9); (b) `create-next-app@16.5.0 --help`, `shadcn@4.24` init/add, AI Elements registry names, `tsx --conditions` + tsconfig paths and `server-only` in `instrumentation.ts` (ADR-007 §3.9), Next.js Vitest guide on `server-only`; (c) OpenRouter Decisions API shape, provider 3.1 options. Opus merges and checks each claim against Context7 | Workers write only `.agent-logs/T-01-*.md`; Opus writes the notes file | Each answer cites a Context7 ID or `--help` output; any doc-vs-ADR difference is listed. Escalate a question to a Sonnet subagent if Luna's answer lacks a source. Commit `Docs: research notes for unverified APIs` | todo |
| **T-02** Draft the two policy documents | `docs/policies/returns-policy.md` and `complaints-policy.md`, Polish, with numbered sections (e.g. `Z-1`, `R-1`) that the eval reasons and prompts can cite | PRD §8 Business, [AC-48](../PRD.md#agent-decision-proposal-and-first-message-phase-1), [AC-74](../PRD.md#evaluation-set-phase-1); ADR-002 §3.3 | T-00 | Sonnet (Polish legal-style wording from PRD §8 and the 12 cards; must not invent rules) | `docs/policies/*.md` | Opus checks every rule in PRD §8 appears once and nothing else is added; **G-2: Human approves the wording.** Commit `Docs: returns and complaints policies` | todo |
| **T-03** Scaffold the Next.js app | `npm run dev` serves an empty page at `localhost:3000`; deps pinned; `cacheComponents`/`partialPrefetching` off; Poppins + tokens + logo; nested `app/AGENTS.md` | [ADR-004 §3.1](../ADR/004-frontend.md#31-project-initialization-from-the-empty-app-folder) steps 1–12; [ADR-000 §3](../ADR/000-main-architecture.md#technology-stack); [design guidelines](../design-guidelines.md) | T-01 (flags) | Sonnet (long, mechanical, needs judgment on generator output). Escalate to Opus if the generator output differs from the ADR | `app/**` except `app/src/server/**`; `app/README.md` (merge checklist back) | `npm run typecheck`, `npm run lint`, `npm run build` (each reported separately), `npm run dev` + `playwright-cli` screenshot of `/`; `@types/node` 24.x in lockfile (TAC-004-02); every ADR-004 step 11 script name present (C-33); `tsx` installed (ADR-007 §3.9). Commit `Frontend: scaffold Next.js app with shadcn and brand tokens` | todo |
| **T-04** Test and lint harness | Vitest `unit`/`integration` projects, jsdom for components, `server-only` alias, network-guard global setup, coverage provider, Playwright config (port 3100, `webServer` build+start), ESLint `no-restricted-imports` for `openWriter` and domain purity, secret-scan script; one smoke test per runner | [ADR-006 §3](../ADR/006-testing-and-evaluation.md#3-test-layers), §8; [ADR-000 §4](../ADR/000-main-architecture.md#4-module-structure--dependencies) boundaries, TAC-01…04; ADR-007 §3.7 | T-03 | Sonnet | `app/vitest.config.ts`, `app/playwright.config.ts`, `app/eslint.config.mjs`, `app/tests/setup/**`, `app/tests/unit/smoke.test.ts`, `app/scripts/scan-secrets.mjs`, `app/package.json` (scripts + `@vitest/coverage-v8` only) | Red: an ESLint fixture importing `openWriter` from `ai/tools` fails lint; a test calling `fetch('https://example.com')` throws. Then all four commands green with counts. Commit `Tooling: Vitest, Playwright and lint boundaries` | todo |
| **T-05** Config module and env | `src/server/config` validates env (fails fast without `OPENROUTER_API_KEY`), loads thresholds JSON, exposes `businessDate`; `app/.env.example`; `config/decision-thresholds.json` | [ADR-000 §7](../ADR/000-main-architecture.md#7-environment-variables); [ADR-002 §4.4](../ADR/002-decision-pipeline-and-jev.md#44-threshold-configuration-appconfigdecision-thresholdsjson); ADR-001 §9 "Provider config" | T-04 | Haiku (small, fully specified) | `app/src/server/config/**`, `app/config/decision-thresholds.json`, `app/.env.example`, `app/tests/unit/config/**` | Unit tests: missing key → error; empty `IMAGE_MODEL` → `LLM_MODEL`; threshold 0.4 → startup error. Commit `Backend: validated configuration` | todo |
| **T-06** Shared contracts and labels | `src/lib`: `CaseUIMessage` and data-part types, `CaseView`, `CaseListItem`, enums, `categories.ts`, `i18n/pl/<namespace>.ts` + `i18n/pl.ts` re-export with every PRD-given string, `schemas/case-form.ts`, `order-mismatch.ts` | [ADR-001 §3.6](../ADR/001-ai-integration.md#36-streaming-protocol-and-typed-ui-message), §4; [ADR-004 §3.3](../ADR/004-frontend.md#33-intake-form-componentsform), §3.6, §4; ADR-007 S-7; [AC-01…AC-07, AC-11](../PRD.md#form-phase-1), [AC-78](../PRD.md#general-phase-1) | T-04 | Sonnet (contract design; the orchestrator reviews every type before others start) | `app/src/lib/**`, `app/tests/unit/lib/**` | Unit tests from ADR-004 §8 (form schema, mismatch, every enum has a Polish label). **Contract freeze:** after this commit, changes to `src/lib/case-ui-message.ts` and `src/lib/types/**` go through Opus only. Commit `Frontend: shared case contracts, schemas and Polish labels` | todo |
| **T-07** Database layer | `npm run db:setup` seeds via the course loader + migrations 001/002; connections (writer, read-only + authorizer); migration runner with checksums; startup check incl. stale-`analyzing` recovery (S-9); `db:plans` | [ADR-003 §3.1–3.6](../ADR/003-database.md#32-seeding-npm-run-dbsetup), [§4](../ADR/003-database.md#4-data-structures-app-tables-conceptual); ADR-007 §3.6, §3.7, §3.9, §3.10, S-9 | T-05 | Sonnet | `app/src/server/db/{connection,migrate}.ts`, `app/src/server/db/authorizer.mjs`, `app/migrations/001-indexes.sql`, `002-app-tables.sql`, `app/scripts/db-setup.ts`, `db-plans.ts`, `app/src/instrumentation.ts`, `app/tests/integration/db/**`, `app/tests/setup/global-db.ts` | Integration tests of ADR-003 §8 rows "Seed counts", "Migration checksum", "Read-only connection", "Indexes used"; a seeded `analyzing` case older than the limit is reopened with `SERVER_RESTARTED`; TAC-003-01/04/05; TAC-06 (ADR-000). Commit `Backend: SQLite setup, migrations and read-only connections` | todo |
| **T-08** Branded app shell | `AppHeader` (logo, nav, "Data biznesowa: …"), favicon, empty pages `/`, `/cases`, feature-flagged nav | [ADR-004 §3.2](../ADR/004-frontend.md#32-pages-and-layout); [AC-79](../PRD.md#general-phase-1); [design guidelines](../design-guidelines.md) "Components" | T-03, T-05, T-06 | Sonnet | `app/src/app/layout.tsx`, `app/src/components/layout/**`, `app/src/app/globals.css`, `app/tests/unit/components/layout/**` | Component test: header shows the configured business date; nav hides Analityka/Statystyki when flags are off. Manual QA screenshot vs `assets/homepage.png`. Commit `Frontend: branded layout and header` | todo |

**Parallel windows in P0:** T-01 ∥ T-02 (disjoint files). T-05 ∥ T-06 after T-04 (disjoint folders; T-06 must not touch `src/server`). T-07 ∥ T-08 after T-05/T-06.

### P1 — MVP

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| **T-10** Calendar arithmetic | `domain/dates`: days between ISO dates, "+24 calendar months" with month-end clamp, "X mies. Y dni" | [AC-20…AC-23, AC-28](../PRD.md#rules-in-code-phase-1); [ADR-002 §3.2](../ADR/002-decision-pipeline-and-jev.md#32-rules-in-code-domainrules) | T-04 | Sonnet (boundary-critical; Haiku is too risky here) | `app/src/server/domain/dates.ts`, `app/tests/unit/domain/dates.test.ts` | ADR-002 §8 rows "Days since purchase", "24-month boundary" incl. 2024-02-29; TAC-000-05 with business date 2026-07-02. Commit `Backend: calendar date rules` | todo |
| **T-11** Knowledge base and known-issue metadata | `config/known-issues.json` (12 entries, `issueTextPl` verbatim); `kb/` loads 12 cards, maps "ID w bazie", searches sections | [ADR-002 §3.3](../ADR/002-decision-pipeline-and-jev.md#33-known-issue-metadata-appconfigknown-issuesjson); [ADR-003 §3.7](../ADR/003-database.md#37-knowledge-base-12-product-cards); [AC-25, AC-26](../PRD.md#rules-in-code-phase-1) | T-05 | Sonnet. Optional Luna pre-pass to extract the 12 "Znane problemy" sentences into `.agent-logs/` (cheap reading); Sonnet writes the JSON | `app/config/known-issues.json`, `app/src/server/kb/**`, `app/tests/unit/kb/**` | Unit: "Metadata integrity", "KB load", "KB search" (ADR-002 §8, ADR-003 §8). Commit `Backend: product cards and known-issue metadata` | todo |
| **T-12** Rules R-01…R-08 | `evaluateRules()` returns 8 results in stable order with Polish values | [AC-21…AC-27](../PRD.md#rules-in-code-phase-1); ADR-002 §3.2; ADR-007 §3.4 | T-10, T-11 | Sonnet | `app/src/server/domain/rules/**`, `app/tests/unit/domain/rules/**` | ADR-002 §8 "Order rules", "Known issue + batch"; 100% branch coverage for the folder (TAC-002-01). Commit `Backend: decision rules R-01 to R-08` | todo |
| **T-13** Routing matrix and thresholds | `route()` → `CodeProposal` per matrix, conflicts and precedence | [AC-29…AC-46](../PRD.md#decision-logic-phase-1); [ADR-002 §3.5](../ADR/002-decision-pipeline-and-jev.md#35-routing-domainrouting), §4.3; ADR-007 §3.1–3.3 (D-1, D-2) | T-12 | Sonnet implements; **Opus reviews the table test row by row** (highest policy risk) | `app/src/server/domain/routing/**`, `app/tests/unit/domain/routing/**` | Table-driven test, one row per AC-29…AC-41, AC-45, AC-46, each naming its AC (TAC-002-03); threshold − 0.001 and exactly at threshold; refusal; 100% branches. Commit `Backend: routing matrix and confidence thresholds` | todo |
| **T-14** Injection heuristic | `domain/injection` flags the listed PL/EN patterns only | [AC-54](../PRD.md#agent-decision-proposal-and-first-message-phase-1); [ADR-001 §3.8](../ADR/001-ai-integration.md#38-prompt-injection-handling-prd-ac-54-114) | T-04 | Haiku (small pattern list, test-first) | `app/src/server/domain/injection.ts`, `app/tests/unit/domain/injection.test.ts` | Unit: pattern list + 20 benign Polish descriptions (ADR-001 §9). Commit `Backend: prompt-injection heuristic` | todo |
| **T-15** Image validation and compression | `images/` detects real format, rejects > 10 MB / other formats, rotates, resizes ≤ 1568 px, JPEG q82, strips metadata, saves to `UPLOADS_DIR` | [AC-13, AC-14, AC-16](../PRD.md#image-upload-and-analysis-phase-1); ADR-000 §9.2; ADR-001 TAC-001-06 | T-05 | Sonnet | `app/src/server/images/**`, `app/tests/integration/images/**` | Integration with `assets/example-images/*` (incl. `laptop-1.png` JPEG-in-PNG), an 11 MB synthetic file, a GIF, non-image bytes. Commit `Backend: photo validation and compression` | todo |
| **T-16** Orders repository and lookup route | `GET /api/orders/{id}` < 2 s with lines and history; 404 `ORDER_NOT_FOUND` | [AC-08, AC-12](../PRD.md#form-phase-1); [ADR-000 §6](../ADR/000-main-architecture.md#6-api--interface-contracts); ADR-003 §5 | T-07 | Sonnet | `app/src/server/db/repositories/orders.ts`, `app/src/app/api/orders/**`, `app/scripts/capture-db-fixtures.ts`, `app/tests/fixtures/db/**`, `app/tests/integration/orders/**` | ADR-003 §8 "Order lookup", "Customer history" (no `decision` field). Writes `scripts/capture-db-fixtures.ts` and captures real rows for orders 1234, an unknown id, a cancelled and a multi-line order into `tests/fixtures/db/` (S-12); later unit tests stub the repository only from these files. Commit `Backend: order lookup` | todo |
| **T-17** Cases repository (the only writer) | create, saveStep, appendMessages (idempotent), close, list, get | [AC-61…AC-67](../PRD.md#confirm--override-and-persistence-phase-1); [ADR-003 §4–5](../ADR/003-database.md#4-data-structures-app-tables-conceptual) | T-07, T-06 | Sonnet | `app/src/server/db/repositories/cases.ts`, `app/tests/integration/cases-repo/**` | ADR-003 §8 "Closed case integrity", "Case persistence" (partial); TAC-003-02 grep test in the ADR-007 S-10 form (SQL literals in `prepare(`/`exec(` only, `sql-guard.ts` exempt); TAC-003-03 counts unchanged. Commit `Backend: case repository` | todo |
| **T-18** Case intake API | `POST /api/cases` (multipart, server validation, photo, order snapshot, warnings, `analysis_pending`), `GET /api/cases`, `GET /api/cases/{id}`, `GET /api/cases/{id}/photo` | ADR-000 §6; [AC-04…AC-14, AC-65, AC-72](../PRD.md#form-phase-1); ADR-001 §3.8 step 3 | T-14, T-15, T-16, T-17 | Sonnet | `app/src/app/api/cases/route.ts`, `app/src/app/api/cases/[id]/route.ts`, `app/src/app/api/cases/[id]/photo/**`, `app/src/server/cases/intake.ts`, `app/tests/integration/api-cases/**` | Route handlers called with `Request` objects: 400 per field (Polish), 413, 415, 201; storage error → 500 `STORAGE_ERROR`; injection warning stored. Commit `Backend: case intake endpoints` | todo |
| **T-19** Providers, prompts, image analysis + real recordings | `ai/providers`, `prompts/image-*.md`, `analyzeImage()`; `record:fixtures` script; recordings for return/complaint with `phone-1.jpg`, `laptop-1.png` and one unusable photo | [ADR-001 §3.1–3.2](../ADR/001-ai-integration.md#31-provider-setup-aiproviders), §3.7; [ADR-006 §4](../ADR/006-testing-and-evaluation.md#4-recording-and-replaying-real-responses); [AC-17…AC-19](../PRD.md#image-upload-and-analysis-phase-1); ADR-007 §3.2 | T-15, T-05, H-1, D-5 | Sonnet writes code; **Opus runs the paid capture** and inspects each recording | `app/src/server/ai/providers.ts`, `app/src/server/ai/image-analysis/**`, `app/prompts/image-*.md`, `app/scripts/record-fixtures.ts`, `app/tests/fixtures/recordings/image/**`, `app/tests/integration/ai/image/**` | Capture first, then tests replay it (AGENTS.md mock rule); TAC-006-04 (no `sk-or-`, metadata present); TAC-001-01, TAC-001-06. Commit `Backend: image analysis with recorded responses` | todo |
| **T-20** Jev client, state builder, policy bullets + recordings | `buildJevState()` ≤ 8 KB; `callJev()` with retry, pin check, refusal; `config/policy-bullets.json` | [AC-42…AC-44, AC-47](../PRD.md#jev-judgments-and-thresholds-phase-1); [ADR-002 §3.4](../ADR/002-decision-pipeline-and-jev.md#34-jev-client-aijev), [§4](../ADR/002-decision-pipeline-and-jev.md#4-data-structures); ADR-007 §3.5 | T-12, T-19 (record script), G-2 | Sonnet; Opus runs the capture | `app/src/server/ai/jev/**`, `app/config/policy-bullets.json`, `app/tests/fixtures/recordings/jev/**`, `app/tests/unit/ai/jev/**`, `app/tests/integration/ai/jev/**` | ADR-002 §8 "Jev state builder", "Jev parser", "Jev errors"; TAC-002-04/05/06. Commit `Backend: Jev decisions client` | todo |
| **T-21** Decision agent (two-step) + recordings | `record_proposal` merged with `CodeProposal` in code; streamed Polish first message; fixed system message on failure; dossier builder | [AC-48…AC-54](../PRD.md#agent-decision-proposal-and-first-message-phase-1); PRD §11; [ADR-001 §3.3](../ADR/001-ai-integration.md#33-decision-agent-aiagent-first-message), §3.8; T-01 answers | T-13, T-20, T-02 (G-2) | Sonnet; **Opus reviews prompts** against PRD §11 | `app/src/server/ai/agent/{decision,dossier,record-proposal,fixed-message}.ts`, `app/prompts/agent-*.md`, `app/tests/fixtures/recordings/agent/**`, `app/tests/{unit,integration}/ai/agent/**` | ADR-001 §9 rows "Hard rule override", "Agent conflict", "Two-step stream", "Agent step failure"; TAC-001-02/03/04; measure first-text latency (ADR-007 S-6). Commit `Backend: decision agent proposal and first message` | todo |
| **T-22** Chat agent and read-only tools + recordings | `lookupOrder`, `getCustomerHistory`, `searchProductCards`; chat turn with server-side history; chat photo → analysis text | [AC-55…AC-59](../PRD.md#chat-phase-1); [ADR-001 §3.4–3.5](../ADR/001-ai-integration.md#34-chat-agent-intent-message) | T-11, T-16, T-19, T-21 (dossier) | Sonnet | `app/src/server/ai/tools/**`, `app/src/server/ai/agent/chat.ts`, `app/prompts/chat.md`, `app/tests/fixtures/recordings/chat/**`, `app/tests/integration/ai/chat/**` | ADR-001 §9 "Chat uses server history", "Tools read-only", "Chat photo"; TAC-001-05. Commit `Backend: case chat with read-only tools` | todo |
| **T-23** Pipeline, chat route and decision route | `runPipeline` (progress parts, persistence, retry, per-case `businessDate` option); `POST /api/cases/{id}/chat` (start/retry/message); `POST /api/cases/{id}/decision` | [ADR-002 §3.1](../ADR/002-decision-pipeline-and-jev.md#31-pipeline-orchestrator-serverpipeline), §5; [ADR-001 §5](../ADR/001-ai-integration.md#5-interface-contracts); [AC-61…AC-65, AC-70, AC-71](../PRD.md#failures-and-loading-phase-1); ADR-007 §3.8, S-1, S-8, S-9 | T-18, T-20, T-21, T-22 | Sonnet; Opus reviews stream ordering and error paths | `app/src/server/pipeline/**`, `app/src/app/api/cases/[id]/chat/**`, `app/src/app/api/cases/[id]/decision/**`, `app/tests/integration/pipeline/**`, `app/tests/integration/api-chat/**` | Integration per scenario with recordings: happy return, qualifying complaint, Jev timeout → retry, agent failure, closed case 409, double `start` 409, retry without a failed step → 409 `NOTHING_TO_RETRY`, client abort mid-pipeline → case still reaches `open`; "Case persistence" row (all AC-65 columns). Commit `Backend: decision pipeline and case endpoints` | todo |
| **T-24** Intake form UI | `NewCaseForm`, `OrderLookup`, `PhotoDropzone`, `WarningBox`; submit → `/cases/{id}` | [AC-01…AC-15, AC-72](../PRD.md#form-phase-1); PRD [§9.1](../PRD.md#9-ui-description-wireframe-level); [ADR-004 §3.3](../ADR/004-frontend.md#33-intake-form-componentsform) | T-06, T-08; T-16/T-18 for live QA | Sonnet | `app/src/components/form/**`, `app/src/app/page.tsx`, `app/src/lib/i18n/pl/form.ts`, `app/tests/unit/components/form/**` | ADR-004 §8 component tests (reason list by type, prefill, dropzone); Manual QA with a single-line and a multi-line order, unknown order, cancelled order. Commit `Frontend: case intake form` | todo |
| **T-25** Case list UI | `/cases` table, filters, empty state, skeleton | [AC-67…AC-69](../PRD.md#case-list-phase-1); [ADR-004 §3.5](../ADR/004-frontend.md#35-case-list-componentscasescasetable); ADR-007 S-2 | T-08, T-17 | Haiku (small server-rendered table; escalate to Sonnet if filters misbehave) | `app/src/app/cases/page.tsx`, `app/src/app/cases/loading.tsx`, `app/src/lib/i18n/pl/cases.ts`, `app/src/components/cases/**`, `app/tests/unit/components/cases/**` | Component test for empty state and row mapping; Manual QA screenshot. Commit `Frontend: case list` | todo |
| **T-26** Case workspace UI | Progress card → chat + panel; decision frame; tool source lines; panel sections; header, Zatwierdź, override dialog, Ponów; reload during analysis | [AC-47, AC-49, AC-56, AC-58…AC-64, AC-70, AC-71](../PRD.md#chat-phase-1); PRD [§9.2](../PRD.md#9-ui-description-wireframe-level); [ADR-004 §3.4](../ADR/004-frontend.md#34-case-workspace-componentscase); T-01 answers (AI Elements, `regenerate`) | T-23, T-24 (navigation) | Sonnet; Opus does the brand comparison | `app/src/app/cases/[id]/**`, `app/src/lib/i18n/pl/case.ts`, `app/src/components/case/**`, `app/src/components/ai-elements/**` (Polish strings only), `app/tests/unit/components/case/**` | ADR-004 §8 "Panel reducer"; override dialog validation test; Manual QA of a full complaint and return with screenshots; TAC-004-04/05. Commit `Frontend: case workspace with chat and decision panel` | todo |
| **T-27** Evaluation set | `eval/cases.jsonl` (32 cases) with orders picked from the seeded DB, `eval/images/`, reasons citing policy sections | [AC-73…AC-75](../PRD.md#evaluation-set-phase-1); [ADR-006 §5.1–5.2](../ADR/006-testing-and-evaluation.md#5-evaluation-set-appeval) | T-07, G-2 | Luna picks candidate orders by SQL against a scratch DB copy (reads lots of rows cheaply) → Sonnet writes the cases → **Human reviews expected decisions** (G-3) | `app/eval/cases.jsonl`, `app/eval/images/**`, `app/tests/unit/eval/cases-schema.test.ts` | TAC-006-01/02 unit tests; Opus spot-checks every boundary case date. Commit `Tests: labelled evaluation set` | todo |
| **T-28** Eval runner and tuning | `npm run eval` (report per category/decision, mismatches, message checks, cost); `eval:tune` replay grid | [AC-76, AC-77](../PRD.md#evaluation-set-phase-1); [ADR-006 §5.3–5.4](../ADR/006-testing-and-evaluation.md#5-evaluation-set-appeval) | T-23, T-27 | Sonnet | `app/scripts/eval.ts`, `app/scripts/eval-tune.ts`, `app/tests/unit/eval/**` | Unit tests for report aggregation with synthetic results; dry run on 2 cases with recordings. Commit `Tests: evaluation runner and threshold tuning` | todo |
| **T-29** E2E suite | `complaint.spec.ts`, `return.spec.ts`, browser smoke per D-3; Polish-text allowlist check | [ADR-006 §6](../ADR/006-testing-and-evaluation.md#6-e2e-suite-appe2e); [AC-80](../PRD.md#general-phase-1); TAC-004-03; ADR-007 S-3 | T-24, T-25, T-26 | Sonnet | `app/e2e/**`, `app/playwright.config.ts` (projects only) | Real stack, nothing mocked; TAC-006-06 (two green runs in a row). Commit `Tests: end-to-end flows` | todo |
| **T-30** Phase 1 acceptance | Full gate, eval run, tuning decision, manual QA, independent review, PR 1 | [ADR-006 §7–8](../ADR/006-testing-and-evaluation.md#8-verification-gate-before-every-commit-touching-app); §10 DoD below | T-28, T-29, D-4, D-5 | Opus runs the gate; **fresh Opus-model reviewer subagent** reviews the diff against the PRD/ADRs without this plan's conclusions; Human merges | `app/config/decision-thresholds.json` (only via `eval:tune --write`), `app/eval/reports/tuned/**`, `app/AGENTS.md` | `npm run eval -- --repeat 3 --only hard_rule,prompt_injection` exits 0 (TAC-006-03); zero wrong `ready_for_confirmation`; ≥ 90% match on the other cases (D-4); Manual QA of both flows on `npm run build && npm run start` (S-11); `git merge main` is clean before the push; review findings fixed or accepted by the human; push + `gh pr create --repo AdamAdamczuk/jsystems-claude-code-2026-12 --base main` **after explicit go-ahead** | todo |

**Parallel windows in P1** (disjoint files, announced to each worker):
- After T-04/T-05: T-10 ∥ T-11 ∥ T-14 ∥ T-15.
- After T-07: T-16 ∥ T-17 (different repository files); both ∥ the domain chain T-12 → T-13.
- UI T-24 ∥ T-25 can run while the AI chain T-19 → T-20 → T-21 → T-22 runs (UI uses only frozen `src/lib` contracts).
- T-27 can start after T-07 and G-2, in parallel with everything in the AI chain.
- Serialized: T-18 (joins four modules), T-23 (integration), T-26 (needs the stream), T-28, T-29, T-30.

### P2 — Manager analytics (starts after G-P1)

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| **T-40** Analytics schema, audit writer, period resolution | Migration 003 (log table + views); `analytics-audit` repo (one INSERT); `resolvePeriod` | [ADR-005 §3.4–3.5](../ADR/005-analytics.md#34-audit-log-analyticsaudit), §4; [AC-82, AC-87, AC-89](../PRD.md#manager-analytics-phase-2) | G-P1 | Sonnet | `app/migrations/003-analytics.sql`, `app/src/server/db/repositories/analytics-audit.ts`, `app/src/server/domain/dates.ts` (add `resolvePeriod` only), `app/eslint.config.mjs` (writer allowlist line), tests | ADR-005 §8 "Period resolution", "Audit"; TAC-003-02 updated allowlist. Commit `Backend: analytics views, audit log and period resolution` | todo |
| **T-41** SQL guard | `guardSql()` pure lexer-based guard | [AC-84](../PRD.md#manager-analytics-phase-2); [ADR-005 §3.2](../ADR/005-analytics.md#32-sql-guard-analyticssql-guard-pure-and-unit-tested) | G-P1 | Sonnet (security-critical; not Haiku) | `app/src/server/analytics/sql-guard.ts`, `app/tests/unit/analytics/sql-guard.test.ts` | ADR-005 §8 "Guard allows", "Guard rejects" incl. comment and literal edge cases. Commit `Backend: SQL guard for analytics` | todo |
| **T-42** Worker executor | Worker-thread read-only executor with table allowlist, row cap by iteration, terminate-on-timeout | [AC-85, AC-86](../PRD.md#manager-analytics-phase-2); [ADR-005 §3.3](../ADR/005-analytics.md#33-executor-analyticsexecutor--analyticsworkermjs) | T-40 | Sonnet | `app/src/server/analytics/{executor.ts,worker.mjs}`, `app/src/server/db/authorizer.mjs` (add the analytics table allowlist only), `app/tests/integration/analytics/executor/**` | ADR-005 §8 "Authorizer allowlist", "Row cap", "Timeout"; ADR-007 §3.10 shared-authorizer test; TAC-005-01/03; `next build && next start` smoke that the worker loads. Commit `Backend: analytics query executor` | todo |
| **T-43** Analytics agent and route + recordings | `POST /api/analytics/chat` with `resolvePeriod`/`runSql` tools, correction cap, clarifying question | [AC-81…AC-88](../PRD.md#manager-analytics-phase-2); PRD §11.9; [ADR-005 §3.1](../ADR/005-analytics.md#31-analytics-agent-analyticsagent) | T-41, T-42, D-5 | Sonnet; Opus runs the capture | `app/src/server/analytics/agent.ts`, `app/prompts/analytics.md`, `app/src/app/api/analytics/**`, recordings, tests | ADR-005 §8 "Correction cap" (mock model from recordings); TAC-005-02. Commit `Backend: analytics chat agent` | todo |
| **T-44** Analytics page | `/analytics` chat, example chips, table from tool output, SQL block on request, notices; behind `FEATURE_ANALYTICS` | PRD [§9.4](../PRD.md#9-ui-description-wireframe-level); ADR-004 §3.2; ADR-005 §3.1 "Answer rendering" | T-43 | Sonnet | `app/src/app/analytics/**`, `app/src/components/analytics/**`, `app/src/lib/i18n/pl/analytics.ts`, tests | Component test: table rendered from tool output, truncation note; Manual QA. Commit `Frontend: analytics chat page` | todo |
| **T-45** Phase 2 acceptance | 10-question reference eval ≥ 9/10, ambiguity eval, DROP E2E, review, PR 2 | ADR-005 §8 "Reference questions", "Ambiguity", "Blocked DROP"; TAC-005-04 | T-44 | Luna drafts the 10 questions + hand-written reference SQL (reads schema and data) → Opus verifies each SQL result; Opus runs gate; fresh reviewer subagent; Human merges | `app/eval/analytics-questions.jsonl`, `app/scripts/eval-analytics.ts`, `app/e2e/analytics-drop.spec.ts` | Full gate (ADR-006 §8) + eval + E2E; Manual QA on `npm run build && npm run start` (S-11). Commit `Tests: analytics evaluation and DROP E2E`; push/PR after explicit go-ahead | todo |

### P3 — Override statistics (starts after G-P2)

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| **T-50** Override statistics page | `/stats` totals, by category, by product, reasons with links; empty state; behind `FEATURE_STATS` | [AC-90, AC-91](../PRD.md#override-statistics-phase-3); PRD [§9.5](../PRD.md#9-ui-description-wireframe-level); [ADR-005 §3.6](../ADR/005-analytics.md#36-override-statistics-phase-3) | G-P2 | Haiku (fixed SQL + table; escalate to Sonnet on any failing aggregate) | `app/src/app/stats/**`, `app/src/lib/i18n/pl/stats.ts`, `app/src/server/db/repositories/stats.ts` (read-only), tests | ADR-005 §8 "Override stats"; Manual QA. Commit `Frontend: override statistics` | todo |
| **T-51** Phase 3 acceptance and plan closure | Gate, review, PR 3; after merge the plan and briefs are deleted | §10 DoD | T-50 | Opus; fresh reviewer subagent; Human merges | this plan, `docs/.agent-briefs/**` (delete) | Gate + review; commit `Docs: remove completed implementation plan and briefs` after the merge | todo |

---

## 5. Critical path, hotspots, rollback

**Critical path (P1):** T-00 → T-01 → T-03 → T-04 → T-05 → T-07 → T-17 → T-18 → T-23 → T-26 → T-29 → T-30. The AI chain T-19 → T-20 → T-21 → T-22 must finish before T-23, and it depends on H-1 (API key) and D-5 (spend), so it is the most likely delay. Start T-19 as soon as T-15 and T-05 are done.

**Shared-file hotspots and their owner:**

| File(s) | Rule |
|---|---|
| `app/package.json`, `app/package-lock.json` | Only T-03, T-04 and Opus change them. T-03 adds every script name of ADR-004 step 11 up front (C-33). A worker that needs a dependency reports it; Opus installs it and commits it separately (`Tooling: add <pkg>`) |
| `app/src/lib/case-ui-message.ts`, `app/src/lib/types/**` | Frozen after T-06; changes only through Opus, announced to every running worker |
| `app/src/lib/i18n/pl/<namespace>.ts` | ADR-007 S-7. Each UI row owns its namespace file (T-24 `form.ts`, T-25 `cases.ts`, T-26 `case.ts`, T-44 `analytics.ts`, T-50 `stats.ts`); `common.ts`, `errors.ts` and the `pl.ts` re-export are edited by Opus only |
| `app/src/server/db/authorizer.mjs` | T-07 owns; T-42 adds the analytics allowlist after P1 is merged |
| `app/eslint.config.mjs`, `app/vitest.config.ts`, `app/playwright.config.ts` | T-04 owns; later edits are single-line changes by Opus (T-29 adds projects, T-40 adds the writer allowlist line) |
| `app/migrations/*.sql` | Applied migrations are never edited (ADR-003 §3.4); new ones only in T-07 and T-40 |
| `app/src/server/db/repositories/cases.ts` | T-17 owns; T-23 may request additions through Opus |
| `app/src/server/domain/dates.ts` | T-10 owns; T-40 adds `resolvePeriod` after P1 is merged |
| `app/AGENTS.md`, this plan | Opus only |

**Failure and rollback:**
- A worker's result is accepted only after Opus reads the diff and reproduces the row's checks. If it fails, Opus restores the assigned files (`git restore -- <paths>`), records the failure in the Status column (`blocked: <reason>`), and re-dispatches with a sharper brief or escalates the model (Haiku → Sonnet → Opus).
- Escalate after two failed attempts on the same row, or immediately when the worker reports a contradiction it cannot resolve within its files.
- A committed task that later proves wrong is undone with `git revert <sha>` (never `reset --hard`, which is denied).
- Database: `npm run db:reset` rebuilds `lab.db` (with a backup). Migrations are forward-only.
- Paid steps (recordings, eval, E2E) are run by Opus only, one at a time, and each run's cost (`usage.cost`) is reported.
- Provider outage or credits exhausted: integration tests keep running on recordings; the failed-step path (AC-71) is the designed degraded mode; E2E and eval are reported as blocked, not skipped silently.

**Smaller fallback if time, tools or model access run out** (in this order of dropping):
1. Phase 3, then Phase 2 (the MVP stands alone).
2. In P1: chat photo upload (AC-58), case-list filters, `eval:tune` (keep the default 0.80 thresholds), the Firefox/Edge smoke.
3. If Jev is unavailable: ship with the Jev step failing gracefully (every case `needs_human`, AC-71), and record that AC-42…AC-47 are unmet.
4. If subagents or OpenCode are unavailable: Opus executes the same matrix sequentially, row by row, with the same verification.
- Never dropped: rules and routing with their tests, hard-rule guarantees, confirm/override, persistence, Polish UI, manual QA.

---

## 6. Workers and models

| Worker | Mechanism (verified in this session) | Use it for | Not for |
|---|---|---|---|
| Opus 5.5 orchestrator | This Claude Code session | Decisions, contract design, briefs, diff review, paid runs, commits, PRs | Bulk reading |
| Sonnet 5.5 | Claude Code `Agent` tool, ad hoc `general-purpose` subagent, `model: "sonnet"` | Most implementation rows | Accepting its own work |
| Haiku 5.5 | Same, `model: "haiku"` | Small, fully specified rows (T-05, T-14, T-25, T-50) | Date arithmetic, routing, security code |
| GPT-6 Luna | `opencode run` (v2.2.5), `openrouter/openai/gpt-6-luna` | Research reading many docs/rows: T-01, T-11 pre-pass, T-27 order picking, T-45 question drafting | Editing repository files |
| OpenCode free model | `opencode run -m opencode/<free-model>` (list changes; run `opencode models`) | Optional second opinions on non-sensitive text (e.g. Polish wording check of UI strings) | Anything with data or decisions |
| Fresh reviewer | `Agent` tool subagent on the Opus model, given the diff and the specification, not this plan's conclusions | T-30, T-45, T-51 independent review | — |

**No custom role files are planned.** Every row is a one-off with an exact brief. If the same reviewer brief is used three times without change, consider a short `.claude/agents/phase-reviewer.md` (read-only tools) at that point.

**Docs lookup rule for every worker:** Context7 first (`npx ctx7` CLI or the Context7 MCP: `resolve-library-id`, then `query-docs`), matched to the version in `app/package-lock.json`; then the tool's own help (`npx create-next-app@16.5.0 --help`, `gh <cmd> --help`, `opencode run --help`); web search only as a last resort. Research results return as conclusions with sources, not page dumps.

### OpenCode headless runs (how to)

```powershell
New-Item -ItemType Directory -Force .agent-logs | Out-Null
opencode run --model openrouter/openai/gpt-6-luna --title "T-01a" --format json --file docs/.agent-briefs/decision-copilot-T-01a.md "Follow the attached brief. Do not edit any file in the repository. Write your answer only to .agent-logs/T-01a-answer.md." *> .agent-logs/T-01a.jsonl
```

Flags checked with `opencode run --help` (v2.2.5, 2026-12-04): `--model/-m provider/model#variant`, `--file/-f`, `--format default|json`, `--title`, `--auto`, `--agent`, `--standalone`. Parallel workers (T-01 a/b/c) are three separate `opencode run` processes started with `Start-Process` or three background shells, each with its own `--title` and log file. Opus waits for all three before merging.

- **Model flag:** `--model provider/model` (`-m`). Free models: `opencode/<name>` from `opencode models`, e.g. `opencode/mimo-v2.6-flash-free` or `opencode/deepseek-v4.1-flash-free` (list checked 2026-12-04; check again at dispatch).
- **Brief:** passed as an attached file with `--file`, plus a one-line message pointing at it.
- **Permissions:** `--auto` auto-approves everything not explicitly denied, so it is **not** used by default. Research workers run without `--auto`; if a run stalls on a permission request, Opus adds a project `opencode.json` permission block that denies `edit` outside `.agent-logs/` and denies `bash` except read commands (verify the current schema with Context7 / OpenCode docs first; ask the human before committing that file).
- **Output and logs:** JSON event stream redirected to `.agent-logs/<task>.jsonl` (gitignored by T-00); OpenCode's own logs are in `%USERPROFILE%\.local\share\opencode\log`. Only the conclusions file is read by Opus.
- **Credentials:** OpenCode has both a stored OpenRouter credential and the `OPENROUTER_API_KEY` environment variable (`opencode auth list`). Never paste a key into a brief.
- **Escalation:** a Luna answer without a source (Context7 ID, `--help` output or vendor URL), or two answers that contradict each other, goes to a Sonnet subagent with the same brief.

### Dispatch rules

- Briefs are compiled **just before dispatch** into `docs/.agent-briefs/decision-copilot-<task>.md` and committed. Each contains: goal and observable outcome; the relevant excerpts of the PRD/ADR rows and current contracts (actual source excerpts of `src/lib` types it consumes); predecessor outputs; exact editable files; ordered steps starting with the failing test; test inputs and expected results; commands to run; the concurrent tasks and their files; a "report, do not decide" rule for contradictions.
- Workers edit only their listed files and return a summary of the diff and the observed command output. They never stage, commit, switch branches or touch the Git index.
- Opus reads the diff, re-runs the row's checks itself, then commits. A worker cannot accept its own work or change scope.
- One checkout by default. A worktree is requested (with the human's approval, per `AGENTS.md`) only if two workers must edit the same file at the same time, which this matrix avoids. Worktrees are removed with `git worktree remove` and `git worktree prune` afterwards.
- Harness check: the `Agent` tool with a `model` parameter is available in this session. If it becomes unavailable, Opus runs the rows sequentially.

---

## 7. Human prerequisites and gates

| ID | What | When |
|---|---|---|
| G-0 | Approve this plan and ADR-007, including the additions of revision 2 (§3.9, §3.10, S-7…S-12). D-1…D-6 are answered | Before T-00 |
| H-1 | Confirm which OpenRouter key the app spends from. The shell already exports `OPENROUTER_API_KEY`, which wins over `app/.env`. Either confirm that key, or put another one into `app/.env` yourself and unset the variable for the app's terminal. Agents cannot read `.env*` | Before T-19 |
| G-2 | Approve the policy documents (T-02) | Before T-20, T-21, T-27 |
| G-3 | Approve the eval set's expected decisions (T-27) | Before T-28 |
| G-P1…G-P3 | Approve each push and PR; merge PRs yourself | T-30, T-45, T-51 |

---

## 8. Verification standard for every row

Each row's handoff reports these separately, with counts and skips (ADR-006 §8): typecheck, lint, unit, integration, build (+ secret scan) and, for runtime changes, startup on `npm run dev` + manual QA (phase acceptance: `npm run build && npm run start`, ADR-007 S-11) with `npx playwright-cli` screenshots saved to `app/test-results/manual-qa/` and compared against `assets/homepage.png` and the design guidelines. E2E runs for rows touching covered flows; eval runs for rows touching prompts, models, rules, routing or thresholds. A green build or E2E alone never proves the flow works. Documentation-only rows use diff, link and consistency checks.

Mocks: unit tests mock everything outside the unit, and a stubbed repository returns only rows captured from the seeded DB (`tests/fixtures/db/`, ADR-007 S-12); integration tests mock only OpenRouter (Chat Completions and Decisions) using recordings captured fresh by `record:fixtures` with synthetic data; E2E, eval and manual QA use the real app, real endpoints and real model calls.

---

## 9. Open decisions for the product owner

| ID | Question | Recommendation | Answer (2026-12-04) |
|---|---|---|---|
| D-1 | Hard-rule cases vs AC-46 (ADR-007 §3.1) | Option A: keep ADR-002 precedence | Accepted |
| D-2 | In-time transport complaint whose photo does not show transport damage (ADR-007 §3.3) | As proposed in ADR-007 | Accepted |
| D-3 | Browser coverage for AC-80 (ADR-007 S-3) | Chromium full E2E + Firefox/Edge smoke | Accepted |
| D-4 | Eval target for non-hard-rule cases (PRD §12) | ≥ 90% decision match, enforced only after you confirm | Accepted: ≥ 90% is enforced in T-30 |
| D-5 | Spend budget for recordings, eval runs and E2E against OpenRouter | Set a ceiling (e.g. USD per phase); Opus stops and asks when 80% is used | **10 USD per phase.** Opus sums `usage.cost` per run in the Status column and stops to ask at 8 USD |
| D-6 | The branch has diverged from `main` on `.agents/skills/**` (C-24) | Merge `main` in T-00 and keep `main`'s side | Accepted (2026-12-04) |

---

## 10. Definition of Done

**Per phase:** every row of the phase is `done`; every PRD criterion in the phase's range is traced to a passing test, an eval check, or a manual QA screenshot; the ADR-006 §8 gate passes with zero errors and zero warnings; TACs of the touched ADRs pass; manual QA on the running app with screenshots matches the brand reference; an independent reviewer's findings are fixed or explicitly accepted by the human; the phase PR is merged by the human.

**Whole plan:** Phases 1–3 merged into the fork's `main`; `npm run db:setup && npm run build && npm run start` works on a clean checkout of `main` with only `app/.env` added; Phase 1 eval meets AC-77 and the D-4 target; Phase 2 eval ≥ 9/10; then this plan and `docs/.agent-briefs/` are deleted in a final commit (Git history keeps them).

---

## 11. Status tracking

The Status column in §4 is the single source of truth and is updated by Opus in the same commit as the task's work (or in a `Docs: plan status` commit for state changes without code). The session task list mirrors the `T-xx` IDs.

## 12. Review gate (what happens next)

1. The product owner reviews this draft and [ADR-007](../ADR/007-implementation-clarifications.md). D-1…D-6 are answered (2026-12-04). Still open for review: ADR-007 §3.9 (`tsx` as script runner, a new dev dependency), §3.10 and S-7…S-12.
2. After an explicit "approved, run T-00", Opus runs T-00. Nothing before that writes to Git.
3. First bounded task: **T-00** (merge `main`, commit the specification, the plan and the `.gitignore` change). Then T-01 ∥ T-02, then T-03. Each dispatch first compiles its brief in `docs/.agent-briefs/decision-copilot-<task>.md`.
