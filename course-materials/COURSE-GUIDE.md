---
course: Claude Code - od zera do zespołu agentów AI
organizer: JSystems
organizer_logo: assets/brand/jsystems.svg
logo_surface: light
trainer: Łukasz Matuszewski
hub: https://devpowers.com/szkolenia/jsystems/claude-code-2026-12/
language: pl
tools: [Claude Code, OpenAI Codex CLI, GitHub Copilot]
---

# Przewodnik po materiałach kursu

Mapa materiałów dla Ciebie i dla skilla `course-coach`. Poproś agenta w tym repozytorium, np.:

- "Użyj course-coach: wytłumacz mi, czym hook różni się od reguły w AGENTS.md."
- "Użyj course-coach: gdzie są przykłady recenzji PR w CI?"
- "Użyj course-coach: przygotuj mój plan po szkoleniu i pomóż mi skonfigurować Claude Code."
- "Użyj course-coach: zrób mi 10 fiszek i quiz z dnia 3."

## Od czego zacząć

| Chcę | Otwórz |
|---|---|
| zobaczyć, co doszło po każdym dniu | [README, sekcja UPDATES](../README.md) |
| przejrzeć slajdy, prompty, ćwiczenia, checklisty i słownik | [materiały kursu](https://devpowers.com/szkolenia/jsystems/claude-code-2026-12/) |
| znaleźć pojęcia, narzędzia, badania i osoby do śledzenia | [Course INDEX](Course%20INDEX%20-%20AI%20in%20Programming.md) |
| zdecydować, gdzie umieścić regułę, procedurę albo sekret | [harness checklist z tabelą decyzyjną](references/harness-checklist.md) i [checklisty online](https://devpowers.com/szkolenia/jsystems/claude-code-2026-12/checklisty.html#harness) |
| wdrożyć agentów w nowym lub istniejącym projekcie | [greenfield](references/greenfield-checklist.md), [brownfield](references/brownfield-checklist.md) |
| zobaczyć cały proces od pomysłu do sprawdzonej zmiany | [mapa procesu](references/master-process.md) |
| znaleźć odpowiedź na pytanie z kursu | [pytania i odpowiedzi](https://devpowers.com/szkolenia/jsystems/claude-code-2026-12/pytania.html) |

## Dni kursu

Po każdym dniu w `zoom-summary-chat-history/` pojawia się podsumowanie dnia (`day-N-summary.md`) i historia czatu ze wszystkimi linkami (`day-N-chat-history.md`). Co doszło, znajdziesz też w sekcji UPDATES w [README](../README.md).

## Foldery w `course-materials/`

| Folder | Co zawiera |
|---|---|
| [`Prompt examples/`](Prompt%20examples/) | gotowe prompty: PRD, ADR, plan z subagentami (Claude Code i Codex), przegląd spójności, delegowanie do innych agentów, legacy, dane i SQL |
| [`Research/`](Research/) | notatki z researchu z datami i źródłami: koszty i limity, cache, agenci w chmurze, sandboxy, MCP, CI/CD, menedżery agentów |
| [`references/`](references/) | checklisty (harness, greenfield, brownfield), mapa procesu, moduły o sandboxie i bezpieczeństwie |
| [`agent-configs/`](agent-configs/) | konfiguracje do skopiowania: Claude Code (`settings.jsonc`, statusline, agenci), Codex, Copilot, OpenCode, JetBrains |
| [`hooks-example/`](hooks-example/) | przykładowe hooki dla Claude Code, Codex i Copilot, m.in. blokada sekretów |
| [`cicd-headless/`](cicd-headless/) | agenci w CI/CD: GitHub Actions, GitLab, Azure DevOps, Bitbucket, Jenkins, PR-Agent, token `claude setup-token` |
| [`skills-examples/`](skills-examples/) | przykładowy skill do zadań w trybie headless |
| [`AGENTS.md/`](AGENTS.md/) | przykładowe pliki `AGENTS.md` i `CLAUDE.md` z innych projektów |
| [`exercises/`](exercises/), [`exercise-data/`](exercise-data/) | dodatkowe ćwiczenia i syntetyczne dane do nich |
| [`quizzes/`](quizzes/) | quiz z podstaw AI |
| [`how-to-ralph-wiggum/`](how-to-ralph-wiggum/) | pętla Ralph Wiggum: agent w pętli Bash |
| [`WezTerm/`](WezTerm/) | konfiguracja terminala WezTerm |
| `zoom-summary-chat-history/` | podsumowania dni i historie czatu (pojawiają się w trakcie kursu) |

Przykłady w `course-materials/` to materiał do nauki, a nie wymagania Twojej aplikacji.

## Skille z Agent Toolbox

`course-coach` jest w `skills-lock.json`: instalujesz go po pobraniu zmian poleceniem `npx --yes skills@latest experimental_install`. Pozostałe dodasz poleceniem `npx --yes skills@latest add EdukeyTeam/agent-toolbox --skill <nazwa>`.

| Skill | Do czego |
|---|---|
| `course-coach` | nauka z agentem, szukanie materiałów, plan po szkoleniu, fiszki i quizy |
| `write-prd`, `write-adr` | dokument wymagań (PRD) i decyzje architektoniczne (ADR) |
| `write-agents-md` | krótkie i trwałe pliki `AGENTS.md` |
| `create-design-system` | design system i tokeny z istniejącej strony |
| `respond-to-code-review` | odpowiadanie na komentarze w PR |
| `legacy-codebase-workflows` | praca z dużym, nieznanym kodem legacy |
| `web-performance-audit` | pomiar wydajności strony i raport z poprawkami |
| `agent-usage-analytics` | zużycie tokenów i koszty agentów |
| `atlassian-onprem-safe`, `cloudflare-safe` | bezpieczna praca z Jira/Confluence/Bitbucket on-prem i z Cloudflare |
