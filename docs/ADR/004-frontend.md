# ADR-004: Frontend, Project Initialization and Chat UI

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** `docs/ADR/000-main-architecture.md`

---

## 1. Scope

Covers:
- how the agent initializes the Next.js project in the empty `app/` folder;
- the UI component stack (shadcn/ui + AI Elements);
- pages and components, and how they map to the PRD screens (§9);
- client state and how the UI consumes the pipeline/chat stream;
- branding and Polish texts.

Not covered: server-side AI ([001](001-ai-integration.md)), the pipeline ([002](002-decision-pipeline-and-jev.md)), the analytics page internals ([005](005-analytics.md)).

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| Next.js 16.5 | https://nextjs.org/docs; `create-next-app` CLI https://nextjs.org/docs/app/api-reference/cli/create-next-app | App Router, pages, route handlers |
| `@ai-sdk/react` 4.0.x | `/vercel/ai`; https://ai-sdk.dev/docs/ai-sdk-ui/chatbot | `useChat`, `DefaultChatTransport`, typed data parts |
| shadcn/ui CLI 4.24 | https://ui.shadcn.com/docs/installation/next; https://ui.shadcn.com/docs/cli | Base components (Button, Select, Input, Textarea, Dialog, Badge, Table, Card, Collapsible, Alert, Skeleton) |
| AI Elements | https://ui.shadcn.com/docs/ai-elements (moved from https://elements.ai-sdk.dev, which announced the move at the end of Nov 2026) | Conversation, Message + MessageResponse (Streamdown), PromptInput, Attachments, Tool, Loader/Shimmer |
| Tailwind CSS 4.3 | https://tailwindcss.com/docs/theme | `@theme` tokens from `assets/design-tokens.json` |
| `next/font` | https://nextjs.org/docs/app/api-reference/components/font | Poppins (Google Fonts, OFL) |
| Brand reference | `docs/design-guidelines.md`, `assets/design-tokens.json`, `assets/homepage.png`, `assets/logo.svg`, `assets/favicon.png` | Colors, type, spacing, logo |

---

## 3. Component Design

### 3.1 Project initialization (from the empty `app/` folder)

Verified behavior of `create-next-app` 16.5.0 on this VM:
- It **refuses a non-empty folder**: `app/` holds only README.md, and it exits with "contains files that could conflict: README.md".
- Turbopack is the default bundler.
- `--agents-md` is on by default and generates an `AGENTS.md`.
- It sets `cacheComponents: true` and `partialPrefetching: true` in `next.config.ts` even without the flag.
- It installs `@types/node@^20`, which lacks `node:sqlite` types.

Steps for the implementing agent (PowerShell, from the repo root):

1. **Move** `app/README.md` to the scratchpad (keep its checklist content).
2. **Scaffold:** `npx create-next-app@16.5.0 app --ts --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm --disable-git --no-react-compiler --no-agent-feedback --yes`
   - `--src-dir` gives `app/src/app/…` instead of `app/app/…`.
   - `--disable-git` keeps the existing repo untouched.
3. **Merge** the saved README back into the generated `app/README.md`: replace the generator's text with the course checklist plus the app's run commands.
4. **Keep and shorten** the generated `app/AGENTS.md`. It becomes the nested, stack-specific instruction file: commands, `node:sqlite` notes, "use `@types/node@24`", "no `runtime` export". The root `AGENTS.md` stays general.
5. **`next.config.ts`:** set `cacheComponents: false` and `partialPrefetching: false` (decision §6).
6. **Runtime dependencies** (exact versions pinned in `package.json`; commit `package-lock.json`):
   - `ai@7.0.188`
   - `@ai-sdk/react@4.0.193`
   - `@openrouter/ai-sdk-provider@3.1.0`
   - `zod@4`
   - `sharp@0.35.6`
   - `server-only`
7. **Dev dependencies:**
   - `@types/node@24`
   - `vitest@5` `@vitejs/plugin-react` `jsdom` `@testing-library/react` `@testing-library/dom` `vite-tsconfig-paths`
   - `@playwright/test@1.65` `@playwright/cli`

   Then `npx playwright install chromium`.
8. **shadcn/ui:** `npx shadcn@latest init -t next -b radix -y`, then `npx shadcn@latest add` the base components listed in §2.
9. **AI Elements:** add Conversation, Message, Prompt Input, Attachments, Tool and Loader/Shimmer through the shadcn registry, using the names given on https://ui.shadcn.com/docs/ai-elements (look them up; the registry names are not verified here). The files land in `src/components/ai-elements/` and are project-owned: translate any built-in English strings to Polish there.
10. **Branding:**
    - copy `assets/logo.svg` and `assets/favicon.png` to `app/public/`;
    - map the tokens from `assets/design-tokens.json` to Tailwind v4 `@theme` CSS variables in `src/app/globals.css`, and point shadcn's `--primary` at `brand.primary` `#800000`;
    - load Poppins with `next/font/google` (weights 400/500/700).
11. **Scripts in `package.json`:**
    - existing: `dev`, `build`, `start`, `lint`
    - `typecheck` (`tsc --noEmit`)
    - tests: `test` (unit + integration), `test:unit`, `test:integration`, `test:e2e`
    - evaluation: `eval`, `eval:tune`, `record:fixtures`
    - database: `db:setup`, `db:reset`, `db:migrate`, `db:plans`
12. **Env and data:** create `app/.env.example` (keys from 000 §7), then run `npm run db:setup` and `npm run dev`. Verify the empty start page renders before any feature work.

Never create config files by hand when the generator or shadcn provides them (per `app/README.md`).

### 3.2 Pages and layout

| Route | Type | PRD screen | Content |
|---|---|---|---|
| `src/app/layout.tsx` | Server | common layout | `AppHeader`: logo, product name, nav (Nowe zgłoszenie, Zgłoszenia; Analityka and Statystyki only when the phase is enabled via `FEATURE_ANALYTICS` / `FEATURE_STATS` env flags, default off in Phase 1), "Data biznesowa: 2026-07-01" (AC-79) |
| `/` → `src/app/page.tsx` | Server shell + client `NewCaseForm` | 9.1 Intake form | Passes `businessDate`, categories and reason lists to the form |
| `/cases` → `src/app/cases/page.tsx` | Server (reads repo directly) | 9.3 Case list | Table, filters as `searchParams`, empty state |
| `/cases/[id]` → `src/app/cases/[id]/page.tsx` | Server loads `CaseView` → client `CaseWorkspace` | 9.2 Case screen | Progress card or chat + panel |
| `/analytics` | Server shell + client chat (Phase 2) | 9.4 | [005](005-analytics.md) |
| `/stats` | Server (Phase 3) | 9.5 | Tables from aggregate queries |

Pages read the DB in server components through the repositories (read-only connection). They do not call their own API over HTTP. The API routes exist for client components.

### 3.3 Intake form (`components/form/*`)

- **`NewCaseForm`** (client) holds the form state in `useState`, plus a per-field `source` flag (`user` / `order`) that implements "prefill only empty fields, never overwrite user input" (AC-09/10) and the "z zamówienia" label.
- **Validation:** a shared Zod schema in `src/lib/schemas/case-form.ts` (Polish messages) validates on submit (AC-04…AC-07). The server re-validates the same schema in `POST /api/cases`.
- **`OrderLookup`:** text input + "Wczytaj" button; fetches on blur and on click from `GET /api/orders/{id}`. It shows the order summary box, the order-line select (only when there are > 1 lines, AC-10), and the warnings (`WarningBox`, amber) for not found / cancelled / pending (AC-12) and mismatches (AC-11). The mismatch check is a pure function in `src/lib/order-mismatch.ts`, also used by the server to store the warnings.
- **Case type:** a segmented control. Changing it clears the reason category (AC-03) and toggles "(wymagane)" on the description.
- **Date of purchase:** native `<input type="date">` with `max = businessDate`. It is accessible, has no extra dependency, and displays in the browser locale.
- **Description:** `maxLength=2000` + live counter (AC-06).
- **`PhotoDropzone`:** one file, accepts `image/jpeg, image/png, image/webp` up to 10 MB on the client (AC-13). Shows a thumbnail through an object URL, the file name, the size, and "Usuń" (AC-15). The real format check is on the server (AC-14).
- **Submit:** `fetch('/api/cases', { method: 'POST', body: FormData })`. On 201, `router.push('/cases/{id}')`. On a validation error, map the per-field server errors onto the fields. On `STORAGE_ERROR`, show a banner above the button and keep all fields (AC-72). The button is disabled while submitting.

### 3.4 Case workspace (`components/case/*`)

**`CaseWorkspace`** (client) receives `CaseView` (case, steps, rules, judgments, messages) from the server page.
- `useChat<CaseUIMessage>({ id: 'case-{id}', messages: view.messages, transport })`, wired as in [001](001-ai-integration.md) §5.
- **Auto-start:** on mount, if `status === 'analysis_pending'`, trigger the `start` intent. If `status === 'analyzing'` (page reloaded mid-run), poll `GET /api/cases/{id}` every 2 s and show the persisted step states until `open`, then `router.refresh()`.
- **Panel state:** a reducer seeded from `CaseView`, updated from incoming typed data parts (`data-progress`, `data-rules`, `data-jev`, `data-proposal`, `data-routing`, `data-warning`), read from the streaming assistant message's `parts`. When `status` returns to `ready`, call `router.refresh()` so the server state is the source of truth.

Layout states:

| Case state | What renders |
|---|---|
| `analysis_pending` / `analyzing`, agent not started | `PipelineProgressCard` full width: 4 steps (analiza zdjęcia, reguły, Jev, agent) with oczekuje / w toku / gotowe / błąd; `aria-live="polite"` (AC-70) |
| agent step started | Two columns: chat (≈ 2/3) + `DecisionPanel` (≈ 1/3) (PRD 9.2) |
| `open` | Same; Zatwierdź / Zmień decyzję enabled |
| `closed` | Final decision line in the header, input disabled with placeholder "Zgłoszenie zamknięte" (AC-64) |

Components:
- **`CaseHeader`:**
  - case ID, type, product, reason;
  - `RoutingBadge` (green "Gotowe do zatwierdzenia" / amber "Wymaga decyzji człowieka" / blue "Potrzebne dodatkowe informacje");
  - **Zatwierdź** (single click → `POST /api/cases/{id}/decision {confirm}`) and **Zmień decyzję**;
  - the failed-step banner with **Ponów** (triggers the `retry` intent).
- **`OverrideDialog`:** shadcn Dialog with a select of the two other decisions, a reason textarea with min 10 chars and a counter, "Zapisz decyzję" (disabled until valid) and "Anuluj" (AC-61).
- **Chat area:**
  - AI Elements `Conversation` (auto-scroll);
  - `Message` per UI message;
  - text parts rendered by `MessageResponse` (Streamdown: streaming-safe markdown, no raw HTML);
  - the first message (`metadata.kind === 'decision'`) wrapped in `DecisionMessageFrame`: distinct border and a highlighted decision line, with sections as the agent writes them (AC-49);
  - superseded first messages collapsed under "Poprzednia propozycja (zastąpiona)";
  - `record_proposal` tool parts hidden;
  - read-only tool parts rendered compactly as `ToolSourceLine` ("Źródło: zamówienie 1234", "Karta: Nexon X15"), built from the tool output's `sourceLabel` (AC-56);
  - reasoning parts never arrive (`sendReasoning: false`).
- **Chat input:** AI Elements `PromptInput` with one attachment, the same type/size limits as the form, and a send button. Disabled while `status` is `submitted` or `streaming`, and when the case is closed. On `status === 'error'`, show an inline error "Nie udało się uzyskać odpowiedzi" + **Ponów** (`regenerate`) (AC-60).
- **`DecisionPanel`:** shadcn Collapsible sections in this order:
  - **Ostrzeżenia** (hidden when empty)
  - **Zdjęcie:** thumbnail from `/api/cases/{id}/photo`, click to enlarge in a Dialog, plus `summaryPl`
  - **Reguły:** table with ID, Polish name, result icon, value, and a "decydująca" badge
  - **Jev:** four rows with value, a probability bar with the percentage to one decimal, a threshold marker, and "poniżej progu" highlighted (AC-47)
  - **Historia klienta**
  - **Dane zamówienia**

  Sections without data show a skeleton while their step is running, and "Brak danych — krok nie powiódł się" after an error.

### 3.5 Case list (`components/cases/CaseTable`)

Server-rendered table with the AC-67 columns. Filters (type, routing, open/closed) are links that set `searchParams`. A row click navigates. Empty state: "Brak zgłoszeń" + link (AC-69). Loading: `loading.tsx` with a table skeleton.

### 3.6 Polish texts

All UI strings and enum labels live in `src/lib/i18n/pl.ts`: case types, 7 equipment categories, 9 reason categories, decisions, routing outcomes, rule names, step names, warning messages, error messages. The Polish strings are taken from the PRD where it gives them. There is no i18n library; the PRD requires Polish only (AC-78).

---

## 4. Data Structures

| Structure | Fields | Notes |
|---|---|---|
| `CaseFormState` | caseType, orderId, orderItemId, category, model, purchaseDate, reasonCategory, description, photo (File), `source` map | Client only |
| `CaseView` | case (all display fields), steps[], rules[], judgments[], messages (`CaseUIMessage[]`), warnings[] | Server → client prop and `GET /api/cases/{id}` |
| `PanelState` | progress per step, rules, jev, proposal, routing, warnings | Reducer state; same shapes as the data parts in [001](001-ai-integration.md) §3.6 |
| `CaseListItem` | id, createdAt, caseType, productName, reasonCategory, routingOutcome, finalDecision \| null, decisionSource \| null | Case list |

---

## 5. Interface Contracts

The UI consumes the endpoints of [000](000-main-architecture.md) §6:

| Component | Calls | Expects |
|---|---|---|
| `OrderLookup` | `GET /api/orders/{id}` | 200 order payload or 404 `ORDER_NOT_FOUND` |
| `NewCaseForm` | `POST /api/cases` (multipart) | 201 `{caseId}` / 400 field errors / 413 / 415 / 500 `STORAGE_ERROR` |
| `CaseWorkspace` | `POST /api/cases/{id}/chat` via `useChat` | UI message stream with `CaseUIMessage` parts |
| `CaseWorkspace` (reload during analysis) | `GET /api/cases/{id}` every 2 s | `CaseView` |
| `CaseHeader`, `OverrideDialog` | `POST /api/cases/{id}/decision` | 200 `CaseView` / 409 |
| `DecisionPanel` | `GET /api/cases/{id}/photo` | JPEG |

---

## 6. Technical Decisions

### AI Elements (shadcn registry) + plain `useChat`
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The chat needs streaming markdown, a server-generated first message, typed data parts feeding a side panel, tool source lines, one image attachment, and Polish texts with JSystems branding.
**Decision:** Use AI Elements components copied into `src/components/ai-elements/` via the shadcn CLI, driven by `useChat` from `@ai-sdk/react`.
**Rejected alternatives:**
- **assistant-ui (`@assistant-ui/ai-sdk`):** a full runtime with threads, branching and edit. It adds an abstraction over `useChat`, which makes the pipeline-generated first message and custom data parts less direct, and its strings must be localized through its own components.
- **Hand-built chat components:** reimplements markdown streaming, auto-scroll and attachments that AI Elements already provides.
- **Chat SDK / Chatbot template:** not a fit (see [001](001-ai-integration.md) §7).
**Consequences:**
- (+) Full control over markup and copy. Components follow `useChat` part types.
- (-) Copied components do not auto-update. Updates are re-added with the CLI and reviewed as diffs.
- (-) AI Elements recently moved into shadcn/ui, so registry names must be checked at install time.
**Review trigger:** The product needs multi-thread conversations or message editing.

### Disable `cacheComponents` and `partialPrefetching`
**Status:** Accepted
**Date:** 2026-12-03
**Context:** `create-next-app` 16.5 enables both by default. Every page here reads live per-request data from SQLite. With `cacheComponents`:
- a `runtime` route segment export fails the build;
- dynamic data access needs Suspense/`connection()` boundaries;
- previously visited pages stay hidden in the DOM, which the Next Playwright guide warns makes locators ambiguous.
**Decision:** Set both to `false` in `next.config.ts`. All pages are dynamic. Do not add `export const runtime` (Node.js is the default).
**Rejected alternatives:**
- Keep the defaults and add `use cache` / Suspense everywhere: complexity with no benefit for a single-user local PoC.
**Consequences:**
- (+) Simpler mental model, deterministic E2E locators.
- (-) Gives up caching that the PoC does not need.
**Review trigger:** Performance work for multi-user use.

### Native date input and shared Zod schemas
**Status:** Accepted
**Date:** 2026-12-03
**Context:** AC-04…AC-07 validation must be identical on the client and the server.
**Decision:** One Zod schema module imported by the form and the route handler. Native `<input type="date">` for the purchase date.
**Rejected alternatives:**
- A form library + shadcn Calendar date picker: extra dependencies (react-hook-form, react-day-picker) for one form.
**Consequences:**
- (+) One source of truth for messages.
- (-) The native date picker looks different in each browser.
**Review trigger:** The product owner asks for a custom date picker.

---

## 7. Diagrams

### Component tree

```mermaid
flowchart TD
    L[RootLayout: AppHeader + business date] --> P1[/ page: NewCaseForm/]
    L --> P2[/cases page: CaseTable/]
    L --> P3[/cases/id page → CaseWorkspace/]
    P1 --> OL[OrderLookup]
    P1 --> WB[WarningBox]
    P1 --> PD[PhotoDropzone]
    P3 --> PPC[PipelineProgressCard]
    P3 --> CH[CaseHeader: RoutingBadge, Zatwierdź, Zmień decyzję, Ponów]
    CH --> OD[OverrideDialog]
    P3 --> CV[Conversation AI Elements]
    CV --> DMF[DecisionMessageFrame + MessageResponse]
    CV --> MSG[Message + MessageResponse]
    CV --> TSL[ToolSourceLine]
    P3 --> PI[PromptInput + Attachments]
    P3 --> DP[DecisionPanel: Ostrzeżenia, Zdjęcie, Reguły, Jev, Historia, Zamówienie]
```

### Form submit and hand-over to the case page

```mermaid
sequenceDiagram
    autonumber
    actor U as Support agent
    participant F as NewCaseForm
    participant API as Route handlers
    participant W as CaseWorkspace (useChat)

    U->>F: type order number, blur
    F->>API: GET /api/orders/{id}
    API-->>F: order + lines (or 404)
    F->>F: prefill empty fields, compute mismatch warnings
    U->>F: Analizuj zgłoszenie
    F->>F: Zod validate (client)
    alt invalid
      F-->>U: field errors, no request
    else valid
      F->>API: POST /api/cases (FormData)
      API-->>F: 201 {caseId}
      F->>W: router.push(/cases/{caseId})
      W->>API: chat intent=start
      API-->>W: data-progress … data-rules … data-jev … data-proposal … text
      W-->>U: progress card → chat + panel, first message streams
    end
```

---

## 8. Testing Strategy

### Test scenarios for this area

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Form schema | Unit | missing fields; complaint with blank description; 2001-char description; purchase date > business date | Polish messages from AC-04…AC-07 | return with blank description valid |
| Reason list by type | Unit (component, jsdom) | switch Zwrot ↔ Reklamacja | correct 3/6 categories; selection cleared | — |
| Prefill rules | Unit | single-line order with user-filled model | category + date prefilled, model kept, mismatch warning for model | multi-line: nothing prefilled until a line is chosen |
| Mismatch function | Unit | form vs order line differences in category, model (case/whitespace-insensitive), date | one warning per differing field with both values | identical values → none |
| Photo dropzone | Unit (component) | 11 MB file; GIF; valid JPEG | error message from AC-13; error; thumbnail + Usuń | removing then re-adding |
| Panel reducer | Unit | sequence of data parts incl. repeated `progress` ids | step state updated in place; rules/jev stored | `progress` error → section shows failure text |
| Polish labels | Unit | every enum value | has a non-empty label in `pl.ts` | — |
| Case page flows | E2E | complaint and return ([006](006-testing-and-evaluation.md)) | progress card → chat + panel → confirm → closed | reload during analysis |

### Technical acceptance criteria

- TAC-004-01: `npm run build` succeeds with `cacheComponents: false`, and no file contains `export const runtime`.
- TAC-004-02: `tsconfig.json` has `"strict": true`, and `@types/node` resolves to 24.x in `package-lock.json`.
- TAC-004-03: No English UI string is rendered on the form, case or list pages (an E2E check compares visible texts against an allowlist of product names and codes).
- TAC-004-04: At a 1280 px viewport, the case page shows chat and panel side by side without horizontal scroll (Playwright screenshot + bounding-box assertion).
- TAC-004-05: The primary button color equals `#800000`, and the font family resolves to Poppins (computed style check in E2E), per `docs/design-guidelines.md`.
