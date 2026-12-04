# ADR-001: AI Integration (AI SDK v7 + OpenRouter)

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** `docs/ADR/000-main-architecture.md`

---

## 1. Scope

Covers: how the server calls LLMs through OpenRouter; image analysis; the decision agent (proposal + streamed first message); the chat agent and its read-only tools; the streaming protocol between server and `useChat`; prompt management; prompt-injection handling; and the comparison of the integration options the user asked about.

Not covered: rules, routing and the Jev call ([002](002-decision-pipeline-and-jev.md)); UI components ([004](004-frontend.md)); analytics agent ([005](005-analytics.md)); tests ([006](006-testing-and-evaluation.md)).

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| `ai` 7.0.x, `@ai-sdk/react` 4.0.x | `/vercel/ai`; https://ai-sdk.dev/docs/ai-sdk-ui/chatbot; https://ai-sdk.dev/docs/ai-sdk-ui/streaming-data; https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-message-persistence; https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0 | `streamText`, `generateText` + `Output.object`, `tool`, `createUIMessageStream`, `toUIMessageStream`, `createUIMessageStreamResponse`, `convertToModelMessages`, `validateUIMessages`, `useChat`, `DefaultChatTransport` |
| `@openrouter/ai-sdk-provider` 3.1.x | https://openrouter.ai/docs/guides/community/vercel-ai-sdk; README in https://github.com/OpenRouterTeam/ai-sdk-provider | `createOpenRouter`, `providerOptions.openrouter` (reasoning, provider routing, usage) |
| OpenRouter structured outputs | https://openrouter.ai/docs/guides/features/structured-outputs | `require_parameters`, json_schema support per endpoint |
| OpenRouter images | https://openrouter.ai/docs/guides/overview/multimodal/image-understanding | Accepted formats (png, jpeg, webp, gif), base64 data |
| OpenRouter errors | https://openrouter.ai/docs/api_reference/errors-and-debugging | Status codes, mid-stream SSE errors |
| Zod 4 | https://zod.dev | Schemas |

**AI SDK v7 naming (verified in the 7.0.188 type definitions).** Use the current names. Older tutorials use the left-hand ones:
- `system` → `instructions`
- `onFinish` → `onEnd`, `onStepFinish` → `onStepEnd`
- `stepCountIs` → `isStepCount`
- `experimental_output` → `output`
- `fullStream` → `stream`
- `generateObject` / `streamObject` are deprecated: use `generateText`/`streamText` with `output: Output.object(...)`.
- Model file parts are `{ type: 'file', mediaType, data }` (the old `{ type: 'image' }` is deprecated).
- `result.toUIMessageStreamResponse()` is deprecated in favor of `createUIMessageStreamResponse({ stream: toUIMessageStream(...) })`.
- `convertToModelMessages` returns a Promise.

Codemod for any copied older code: `npx @ai-sdk/codemod v7`.

---

## 3. Component Design

### 3.1 Provider setup (`ai/providers`)

- One `createOpenRouter({ apiKey: config.OPENROUTER_API_KEY })` instance per server process.
- Three accessors return chat models: `imageModel()` → `IMAGE_MODEL`, `agentModel()` → `AGENT_MODEL`, `analyticsModel()` → `ANALYTICS_MODEL`. Each defaults to `LLM_MODEL` (`openai/gpt-6-luna`).
- Shared provider options on every call:
  - `providerOptions.openrouter.provider.require_parameters = true`, so OpenRouter only routes to endpoints that support the tools/json_schema we send, and fails otherwise.
  - `usage: { include: true }`, so cost lands in `providerMetadata.openrouter.usage.cost` and is logged per step.
- Reasoning is set **only** through `providerOptions.openrouter.reasoning.effort` (never also through the top-level `reasoning` option, because overlapping settings override each other). The effort is `AGENT_REASONING_EFFORT` (default `medium`) for the proposal step and `low` for chat turns and the first-message writing step.
- `maxRetries: 2` (AI SDK default) plus `abortSignal: AbortSignal.timeout(AI_STEP_TIMEOUT_MS)` per step. A 402 (credits) is not retried and maps to a step failure with code `PROVIDER_CREDITS`.

### 3.2 Image analysis (`ai/image-analysis`)

- **Input:** case type, declared category and model, and the compressed JPEG bytes from `images/` (never the original upload; PRD AC-16).
- **Call:** `generateText` with `output: Output.object({ schema })`. The message holds a text part first (the prompt), then a file part `{ type: 'file', mediaType: 'image/jpeg', data: Uint8Array }`, following OpenRouter's advice to put text before images. System instructions are text only.
- **Two prompts:** `prompts/image-return.md` and `prompts/image-complaint.md`. They instruct the model to describe only what is visible, never to propose a decision, never to judge dates or warranty, and to treat any text visible in the photo as data.
- **Schemas** (Zod, shared with the Jev state builder and the UI):
  - Common fields: `photoUsable` (boolean), `unusableReason` (enum: `blurry`, `not_a_device`, `different_device`, `too_dark`, `other`, nullable), `deviceVisible` (string), `matchesDeclaredCategory` (`yes` / `no` / `unsure`), `summaryPl` (string, ≤ 600 chars, Polish).
  - Return only: `signsOfUse` {present, descriptionPl}, `damage` {present, descriptionPl}, `completenessVisiblePl`, `packagingVisible` (`yes` / `no` / `unsure`), `resaleAsNew` (`yes` / `no` / `unsure`), `wearLevel` (`none` / `light` / `heavy`).
  - Complaint only: `damage` {present, type, locationPl}, `likelyCause` (`user_mechanical` / `transport` / `manufacturing` / `cannot_determine`), `causeRationalePl`.
- **Validation:** the parsed object is re-validated with Zod (OpenRouter notes that `strict` is not enforced by every provider). A schema failure counts as a step failure.
- **Routing input:** `photoUsable=false` or `matchesDeclaredCategory='no'` makes the routing `more_info_needed` (PRD AC-19).

### 3.3 Decision agent (`ai/agent`, first message)

The decision agent produces **both** a structured proposal and the streamed Polish message in **one `streamText` call with two steps**:

1. **Step 1 – proposal (tool required).** The model must call `record_proposal`. Inputs:
   - `decision` (`accept` / `reject` / `partial_refund`)
   - `agreesWithCodeProposal` (boolean)
   - `conflict` {present, descriptionPl}
   - `citedRuleIds` (string[])
   - `citedKnownIssue` (boolean)
   - `missingInfoQuestionsPl` (string[])
   - `injectionDetected` (boolean)

   The tool's `execute` runs **in code**, without a model:
   - it merges the agent's input with the `CodeProposal` from `domain/routing`;
   - a failed hard rule overrides the agent's decision, and the override is recorded as a conflict;
   - it computes the final `routingOutcome` with the agent's conflict flag;
   - it persists the result and returns the **validated proposal** to the model.
2. **Step 2 – message.** No tools. Using the validated proposal returned by the tool, the model writes the first message in the fixed section order of PRD AC-49 and §11.5. It ends with the mandatory notice of PRD §11.6.

Mechanics:
- `stopWhen: isStepCount(2)`.
- Use the AI SDK per-step settings to force the tool on step 1 and disable tools on step 2 (`prepareStep` with `toolChoice: { type: 'tool', toolName: 'record_proposal' }`, then `toolChoice: 'none'`; verify the exact v7 option names against `/vercel/ai` before implementing).
- `toUIMessageStream({ sendReasoning: false })`: reasoning is never shown to users.
- The `record_proposal` tool part is not rendered as a visible tool card. The panel renders the `data-proposal` part instead ([004](004-frontend.md)).

**Instructions sent to the agent** (`prompts/agent-return.md` / `prompts/agent-complaint.md`, assembled by a builder):
- role and rules (PRD §11.2–11.4, 11.7, 11.8);
- the full text of the matching policy document from `docs/policies/`;
- a **case dossier**: form data, order snapshot and warnings, image analysis, rule results with computed values, Jev judgments with probability and threshold verdict, the `CodeProposal` (decision, decisive rule, dependent judgments, routing reasons), customer history (count, categories, dates);
- the product card text when one exists.

The customer's description sits inside a delimited block labelled as untrusted customer text.

**Why the tool-then-text pattern:** the proposal must be machine-readable and enforced in code (AC-41, AC-51), while the first message must stream within 5 s (AC-53). Tool arguments arrive in the first second of the stream, and the text starts right after the tool result. This avoids a second, separate LLM round trip.

**Agent failure:** the step still saves a proposal derived from `CodeProposal` alone, sets `routingOutcome = needs_human` and `failedStep = agent`, and writes a **fixed system message** (Polish template, no model) as the first bubble (PRD §4.7).

### 3.4 Chat agent (`intent: 'message'`)

- **Server-side context only.** The handler ignores any history sent by the client except the last new user message, which is validated with `validateUIMessages` and Zod. The full history (including the first decision message) and the case dossier are loaded from the DB, so a tampered client cannot change the context (AC-55).
- **Call:** `streamText` with `instructions` = chat prompt + case dossier + policy, `messages` = `await convertToModelMessages(storedHistory + newMessage)`, `tools` = the three read-only tools, `stopWhen: isStepCount(5)`, reasoning effort `low`.
- **Photo in a chat message (AC-58):** `useChat` sends the image as a `FileUIPart` data URL. The server decodes it and runs it through `images/` (same 10 MB / format checks, compression, saved as `uploads/{caseId}-{messageId}.jpg`), then through `ai/image-analysis` with the case-type prompt. The resulting `ImageAnalysis` is added to the user message as a text part (`[Analiza nowego zdjęcia] …`), and the file part is replaced by a reference to the stored file. The agent model therefore does not have to be vision-capable for chat, and the image is never sent uncompressed.
- **Persistence:** `toUIMessageStream({ originalMessages, generateMessageId: createIdGenerator({ prefix: 'msg', size: 16 }), onEnd: saveMessages, sendReasoning: false })`. Call `result.consumeStream()` without awaiting it, so the reply is saved even if the browser disconnects.
- **New recommendation in chat (AC-59):** the chat prompt tells the agent to state any new recommendation and to point to "Zmień decyzję". The chat route has no write tool, so the stored proposal cannot change.
- **Closed case:** `409 CASE_CLOSED` before any model call.

### 3.5 Read-only tools (`ai/tools`)

All tools use the read-only connection and parameterized statements. Each returns compact JSON plus a `sourceLabel` for the UI's "Źródło: …" line (AC-56).

| Tool | Input (Zod) | Output | Limits |
|---|---|---|---|
| `lookupOrder` | `{ orderId: int > 0 }` | order status, date, lines (product, category, price), customerId; or `{ found: false }` | 1 order |
| `getCustomerHistory` | `{ customerId: int > 0 }` | earlier complaints/returns (date, product, type, reason category) from provided data and app cases; provided `decision` values are **omitted** (PRD §11.4: no precedents) | 50 rows, newest first |
| `searchProductCards` | `{ query: string 2..200, productId?: int }` | up to 3 matching card sections (file name, section title, text) | 12 cards in memory ([003](003-database.md) §7) |

There are no write tools. The chat route's tool set is fixed in code, and any other tool name a model emits is rejected by the AI SDK (no dynamic tools).

### 3.6 Streaming protocol and typed UI message

A shared type in `src/lib/case-ui-message.ts`:

- `CaseUIMessage = UIMessage<CaseMetadata, CaseDataParts, CaseTools>`
- `CaseMetadata`: `createdAt`, `model`, `kind` (`decision` | `chat` | `system`), `supersededAt?`
- `CaseDataParts`:
  - `progress`: {step, status, errorCode?}, written with a stable `id` per step so later writes update the same part
  - `rules`: RuleResult[]
  - `jev`: JevJudgmentView[]
  - `proposal`: {decision, decisiveRuleId?, conflict, citedRuleIds}
  - `routing`: {outcome, reasons[]}
  - `warning`: {code, messagePl}
- `CaseTools`: types of the three read-only tools and `record_proposal`.

The pipeline uses `createUIMessageStream<CaseUIMessage>({ execute, originalMessages, onEnd })`:
- writes `start` with the first message's id;
- writes the data parts as each step completes;
- then `writer.merge(toUIMessageStream({ stream: agentResult.stream, sendStart: false, sendReasoning: false }))`.

The response is `createUIMessageStreamResponse({ stream })`. The client reads typed parts with `useChat<CaseUIMessage>()`: data parts update the decision panel, text parts render the bubble.

**Mid-stream errors:** after the first byte the HTTP status is already 200. OpenRouter then reports failures as SSE `error` events and stops failing over. The server catches stream errors, marks the step failed, writes `data-progress` with `status: 'error'`, and ends the stream cleanly. The client shows the error banner from the data part, not from a network error.

### 3.7 Prompt management

- Prompts are Markdown files in `app/prompts/`, loaded at startup, with `{{placeholders}}` filled by typed builders in `ai/*`.
- Every stored step result records `promptVersion` (the Git short hash of the prompt file, computed at startup, or `dev` when the file has uncommitted changes) and the model id returned by OpenRouter, so evaluation reports can be compared.
- Output language: all user-visible model text is Polish. Prompts themselves may be English with explicit "answer in Polish" instructions.

### 3.8 Prompt-injection handling (PRD AC-54, §11.4)

Defense in depth, none of which relies on the model alone:
1. **Decisions are not taken from text.** Rules use form/order data, routing is code, and hard rules override the agent (§3.3). Injected text can at most change wording.
2. **Delimiting:** the description is passed in a fenced block labelled as untrusted customer text in the image, Jev and agent inputs. In Jev state it is the value of `case.customer_description_untrusted`.
3. **Code heuristic:** `domain/injection` flags descriptions matching a small, unit-tested pattern list (Polish and English: "zignoruj", "ignoruj poprzednie", "ignore previous", "system:", "jesteś teraz", "uznaj reklamację bez", role tags, base64 blobs > 200 chars). A match adds a `warning: injection_suspected`.
4. **Agent flag:** `record_proposal.injectionDetected`.
5. Either 3 or 4 triggers the PRD note in the first message and the panel warning. Neither changes the decision.

---

## 4. Data Structures

| Structure | Fields (conceptual) | Notes |
|---|---|---|
| `ImageAnalysis` | see §3.2 | Stored as JSON in `cases.image_analysis_json` and in chat photo messages |
| `CodeProposal` | decision, decisiveRuleId?, routingOutcome, routingReasons[], dependentJudgments[], hardRuleApplied | From `domain/routing` ([002](002-decision-pipeline-and-jev.md)) |
| `RecordProposalInput` | see §3.3 step 1 | Tool input schema |
| `ValidatedProposal` | decision, routingOutcome, decisiveRuleId?, conflict {present, descriptionPl, source: `agent` / `hard_rule_override`}, citedRuleIds, injectionDetected | Tool output, persisted |
| `CaseDossier` | form, order snapshot, warnings, image analysis, rule results, judgments, code proposal, history, card text | Built by `ai/agent/dossier.ts`; same builder for first message and chat |
| `ChatRequest` | id (case chat id = `case-{id}`), messages (last only), intent | Sent by the `DefaultChatTransport` `prepareSendMessagesRequest` |

---

## 5. Interface Contracts

### `POST /api/cases/{id}/chat`

- **Input:** `{ id: string, messages: CaseUIMessage[] (0 or 1 new user message), intent: 'start' | 'retry' | 'message' }`
- **Output:** UI message stream (`text/event-stream`, AI SDK UI message stream protocol)
- **`start`:**
  - allowed only when the case has no first message and status is `analysis_pending`;
  - sets status `analyzing`;
  - streams progress, data parts and the first message.

  A second `start` while analyzing gets `409 ANALYSIS_IN_PROGRESS`, which prevents double runs on page reload. On reload, the page shows the step status from the DB and polls `GET /api/cases/{id}` every 2 s until the status is `open`.
- **`retry`:** allowed only when `failed_step` is set. It re-runs from that step and marks the earlier first message `supersededAt` (the earlier message stays in the stored history).
- **`message`:** allowed when status is `open`. One user message with text (1..4000 chars) and at most one image file part.
- **Errors:**
  - 400 `VALIDATION_ERROR`
  - 404 `CASE_NOT_FOUND`
  - 409 `CASE_CLOSED` / `ALREADY_ANALYZED` / `ANALYSIS_IN_PROGRESS`
  - 413/415 for the photo

  Model and provider errors after the stream has started are reported in-stream (§3.6).

### Client wiring

- `useChat<CaseUIMessage>({ id: 'case-{id}', messages: initialMessagesFromServer, transport: new DefaultChatTransport({ api: '/api/cases/{id}/chat', prepareSendMessagesRequest }) })`.
- `prepareSendMessagesRequest` sends only the last message plus `intent`. Normal turns call `sendMessage({ text, files }, { body: { intent: 'message' } })`.
- Triggering `start`/`retry` without adding a user message: use `regenerate({ body: { intent } })` if the v7 hook allows it on an empty or assistant-ended history. Otherwise use a small custom `ChatTransport` method that posts the intent and returns the stream. Confirm against `/vercel/ai` during implementation and record the outcome in the app's `AGENTS.md`.
- Error state (AC-60): `status === 'error'` shows "Nie udało się uzyskać odpowiedzi" with **Ponów**, which calls `regenerate()` for chat turns. The input is disabled while `status` is `submitted` or `streaming`.

---

## 6. Technical Decisions

### AI SDK v7 + `@openrouter/ai-sdk-provider` over Chat Completions
**Status:** Accepted
**Date:** 2026-12-03
**Context:** We need streaming chat with `useChat`, tools, image input and structured output against OpenRouter, using the `OPENROUTER_API_KEY` / `LLM_MODEL` keys from `.env.example`.
**Decision:** Use `ai@7` + `@ai-sdk/react@4` + `@openrouter/ai-sdk-provider@3.1`. The provider targets OpenRouter Chat Completions, which OpenRouter describes as having full support for streaming, tools, structured outputs and vision. Pin exact versions in `package.json` (provider 3.1.x matches `ai` 7.x; its 2.x line is for AI SDK 6, so a mismatch is the most likely install break).
**Rejected alternatives:**
- **OpenRouter Responses API directly** (`POST /api/v1/responses`): stateless, with reasoning, tools, web search and image input. But the AI SDK provider does not use it, so we would hand-write the SSE-to-UI-message mapping for `useChat`, tool loops and structured output. Its extra features (web search, encrypted reasoning) are not needed by the PRD.
- **`@ai-sdk/openai-compatible` / `@ai-sdk/openai` with the OpenRouter base URL:** works, but OpenRouter-specific options (`provider.require_parameters`, `reasoning`, `usage`, `models` fallbacks) become untyped extra fields, and the OpenAI SDK can silently fall back to `OPENAI_API_KEY`. Kept only as a fallback if the provider breaks.
- **Chat SDK (chat-sdk.dev):** today a library for Slack/Teams/Discord/WhatsApp bots, not a web chat template. Not relevant.
**Consequences:**
- (+) No custom stream code. Typed provider options. `ai/test` mocks work.
- (-) OpenRouter-only Responses features stay unavailable.
- (-) `ai@7` is ESM-only and needs Node ≥ 22 (satisfied: Node 24.22.1).
**Review trigger:** A need for built-in web search, or the provider lagging behind an `ai` major release.

### One model per role via env, default `openai/gpt-6-luna`
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Three LLM roles (image, agent, analytics) with different needs. `openai/gpt-6-luna` exists on OpenRouter with image input, tools, structured outputs and reasoning, at $0.10/$0.50 per M tokens, served by OpenAI, Vertex and Bedrock.
**Decision:** Use `IMAGE_MODEL`, `AGENT_MODEL` and `ANALYTICS_MODEL`, each defaulting to `LLM_MODEL`, with `require_parameters: true` on every call.
**Rejected alternatives:**
- One hard-wired model: blocks swapping in a cheaper vision model (e.g. `openai/gpt-5-nano`) after evaluation.
**Consequences:**
- (+) Models can be swapped per role without code changes. The eval report shows which model ran.
- (-) More configuration to document.
**Review trigger:** The evaluation shows a role failing its target with the default model.

### Proposal through a code-validated tool, then the streamed message
**Status:** Accepted
**Date:** 2026-12-03
**Context:** AC-41/51 (hard rule wins), AC-52 (conflicts → human), AC-53 (stream within 5 s).
**Decision:** One `streamText` with a forced `record_proposal` step whose `execute` enforces code rules, followed by a text step (§3.3).
**Rejected alternatives:**
- `generateText` + `Output.object` for the proposal, then a second `streamText` for the text: two round trips, and the first token arrives later.
- Text only, with the decision parsed from markdown: fragile and unenforceable.
**Consequences:**
- (+) The decision is stored from validated data. The message is written from the validated proposal.
- (-) Depends on correct per-step tool choice support, which is verified in integration tests with recorded streams.
**Review trigger:** The model repeatedly skips the tool (> 2% of eval runs).

### Image analysis as structured output; chat photos converted to text
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Rules, Jev (text-only state) and the panel need structured image facts. Chat photos must be handled with the same prompt (AC-58).
**Decision:** Use `generateText` + `Output.object` with case-type prompts. Chat photos go through the same function, and the text result is added to the chat message.
**Rejected alternatives:**
- Sending the raw image to the chat agent each turn: costs tokens on every turn, and the agent model would have to be vision-capable.
- Sending the image to Jev: Jev images are experimental, switch Jev to slower long-context mode, and accept PNG/JPEG only.
**Consequences:**
- (+) One image analysis per photo, reused everywhere.
- (-) The agent sees a description, not the pixels. Mitigation: the panel shows the photo to the human.
**Review trigger:** The eval shows misjudged damage that the agent could have caught by looking at the photo.

---

## 7. Chat-UI and template options compared

| Option | What it is (verified 2026-12-03) | Fit for this PRD |
|---|---|---|
| **AI SDK UI `useChat` + AI Elements (shadcn registry)** — **chosen** | Copy-in React components (Conversation, Message with Streamdown markdown, Prompt Input, Attachments, Tool, Loader, Shimmer…), presentational, built for `useChat` parts. Moved into shadcn/ui at the end of Nov 2026 | Best fit. The first message comes from our pipeline stream, typed `data-*` parts drive the panel, components live in our repo so Polish texts and the JSystems brand are easy to apply. Details in [004](004-frontend.md) |
| assistant-ui (`@assistant-ui/ai-sdk` for AI SDK v7) | Full chat runtime on top of `useChat` (threads, branching, edit, attachment adapters) | Workable, but adds its own runtime model. Injecting a server-generated first message and typed data parts is less direct. Thread/branching features are not needed |
| Chat SDK (chat-sdk.dev) | TypeScript SDK for bots on Slack, Teams, Discord, Telegram, WhatsApp | Not a web chat UI. Not applicable |
| Vercel "Chatbot" template (former ai-chatbot) | Next 16 + AI SDK 7 app with Auth.js, Drizzle/Neon Postgres, Redis, Vercel Blob, AI Gateway | Poor fit for a local Windows PoC with SQLite and no auth. Useful only as reference code |

---

## 8. Diagrams

### Component diagram

```mermaid
flowchart TB
    subgraph ai["src/server/ai"]
      P[providers: createOpenRouter, imageModel, agentModel, analyticsModel]
      IA[image-analysis: return/complaint prompts, Output.object]
      AG[agent: dossier builder, decision agent, chat agent]
      T[tools: lookupOrder, getCustomerHistory, searchProductCards]
      RP[record_proposal tool → domain/routing validation]
    end
    PR[[prompts/*.md]] --> IA & AG
    POL[[docs/policies/*.md]] --> AG
    P --> IA & AG
    AG --> T & RP
    T --> ORD[(orders repo read-only)]
    T --> KB[kb]
    RP --> DOM[domain/routing]
    IA --> ORAPI[(OpenRouter Chat Completions)]
    AG --> ORAPI
```

### First message stream (two-step agent)

```mermaid
sequenceDiagram
    autonumber
    participant PL as pipeline (createUIMessageStream)
    participant AG as decision agent (streamText)
    participant OR as OpenRouter
    participant RP as record_proposal.execute (code)
    participant DB as cases repo
    participant C as useChat client

    PL->>AG: dossier + policy, stopWhen isStepCount(2)
    AG->>OR: step 1, toolChoice = record_proposal
    OR-->>AG: tool-call args (streamed)
    AG->>RP: execute(args)
    RP->>RP: merge with CodeProposal; hard rule wins; routing
    RP->>DB: save ValidatedProposal
    RP-->>AG: ValidatedProposal
    PL-->>C: data-proposal, data-routing
    AG->>OR: step 2, toolChoice = none, tool result in context
    OR-->>AG: text deltas
    AG-->>C: text deltas merged into stream (first bubble)
    AG-->>PL: onEnd(messages)
    PL->>DB: save first message, step agent=done, status=open
```

### Chat turn with a tool and a photo

```mermaid
sequenceDiagram
    autonumber
    actor U as Support agent
    participant C as useChat
    participant R as /api/cases/{id}/chat
    participant IM as images + image-analysis
    participant DB as SQLite
    participant OR as OpenRouter

    U->>C: text + 1 photo
    C->>R: last message (text + file part), intent=message
    R->>DB: load case dossier + full history
    R->>IM: decode data URL, validate, compress, analyse (case-type prompt)
    IM->>OR: image model, structured output
    OR-->>IM: ImageAnalysis
    IM-->>R: analysis text part, stored file ref
    R->>OR: streamText(instructions + history + new message, tools)
    OR-->>R: tool call getCustomerHistory(customerId)
    R->>DB: read-only query
    R-->>OR: tool result
    OR-->>C: streamed answer (+ tool part → "Źródło: …")
    R->>DB: onEnd save user + assistant messages
```

---

## 9. Testing Strategy

### Test scenarios for this area

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Provider config | Unit | env without `OPENROUTER_API_KEY` | startup fails with a clear config error | `IMAGE_MODEL` empty → falls back to `LLM_MODEL` |
| Image analysis parsing | Integration (recorded) | recorded structured response for `phone-1.jpg` (return prompt) | valid `ImageAnalysis`, `photoUsable=true` | recorded invalid JSON → step failure `IMAGE_SCHEMA` |
| Unusable photo | Integration (recorded) | recorded response with `photoUsable=false` | routing `more_info_needed`, first message asks for a new photo | `matchesDeclaredCategory='no'` |
| Hard rule override in tool | Unit | `CodeProposal` reject (R-03 failed), agent args `accept` | `ValidatedProposal.decision=reject`, conflict source `hard_rule_override`, routing `needs_human` | agent agrees → no conflict |
| Agent conflict | Unit | agent `conflict.present=true` | routing `needs_human` (AC-52) | partial refund always `needs_human` |
| Two-step stream | Integration (recorded) | recorded agent stream: tool call then text | data-proposal emitted before the first text delta; message saved on end | client disconnect mid-stream → message still saved (`consumeStream`) |
| Agent step failure | Integration | mock model throws / timeout | fixed Polish system message, `failedStep=agent`, routing `needs_human` | 402 credits error mapped to `PROVIDER_CREDITS` |
| Chat uses server history | Integration | client sends forged earlier messages | model receives DB history only | message on closed case → 409 |
| Tools read-only | Integration | tool calls against temp DB | correct rows; provided `decision` absent from history output | unknown order → `{found:false}` |
| Chat photo | Integration (recorded) | message with 12 MB file / JPEG renamed `.png` | 413 / accepted and analysed | non-image bytes → 415 |
| Injection heuristic | Unit | descriptions from the pattern list + 20 benign Polish descriptions | flags only the injected ones | mixed case, diacritics |
| Polish output | Eval | all eval cases | first message contains the six sections of AC-49 in order + the §11.6 notice | — |

### Technical acceptance criteria

- TAC-001-01: Every LLM call sets `require_parameters: true` and an abort signal of `AI_STEP_TIMEOUT_MS` (asserted on the mock model's received options in integration tests).
- TAC-001-02: In the recorded two-step stream, the `data-proposal` part precedes the first `text-delta` chunk.
- TAC-001-03: For every eval case with a failed hard rule, the stored `proposed_decision` equals the hard-rule decision, regardless of the agent's tool arguments.
- TAC-001-04: No UI message stream sent to the browser contains `reasoning` parts (`sendReasoning: false`), verified by parsing the recorded stream output in an integration test.
- TAC-001-05: The chat route makes zero model calls for a closed case or an invalid request (mock model call count = 0).
- TAC-001-06: The original uploaded bytes are never passed to any model; the integration test asserts the model received a JPEG with longest side ≤ 1568 px.
