<p align="center"><img src="screenshots/00-banner.png" alt="OnePilot AI: The AI does the work. You approve it." width="100%"></p>

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
<img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-agent-1C3C3C">
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white">
<img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-vector%20search-DC244C">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
<img alt="GitHub Actions" src="https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white">
</p>

<p align="center"><b>One AI assistant for company documents, the CRM, email and calendar.<br>A person approves every Gmail draft and calendar event before it is created.</b></p>

> [!NOTE]
> This is the **showcase** of OnePilot AI: what it does and how it is built. For a code walkthrough in an interview or technical review, reach out on LinkedIn.

---

## What it is

Employees lose time hunting through documents, the CRM, email and calendars. I built OnePilot AI as one assistant for a company's daily questions. An employee asks in chat, in English, French, German or Spanish. The agent answers from company documents with sources, ranks leads from the built-in CRM, researches the web, or prepares an email or a meeting.

Reading and answering stay fast. Anything that touches the outside world waits for a person: a Gmail draft or a calendar event is only created after an Owner or Admin approves it. I built it between May and September 2026.

| | What to look at |
| --- | --- |
| 🧭 **Routing** | A rule-based router picks one of 12 routes in a 20-node LangGraph graph, so routing costs no model call and its tests reproduce offline |
| 📚 **Answers with sources** | Section-aware chunking, one vector collection per company, a reranker, and no model call when the evidence is weak |
| ✋ **Human approval** | Email and meeting requests become approval requests. Only an Owner or Admin can say yes, and sending email is off by default |
| 🧪 **Quality** | 1,160 automated tests green in CI, with no API keys: every outside service has an offline twin |

## Architecture

```mermaid
flowchart LR
  E(["Employee"]) --> WEB["Web app<br/>Next.js · Vercel"]
  subgraph App["OnePilot AI"]
    WEB --> API["API<br/>FastAPI · Railway"]
    API --> AG["AI agent<br/>LangGraph"]
    AG --> T["Tools<br/>knowledge · web · CRM · email · calendar"]
    API --> RD[("Redis<br/>rate limits")]
    API --> PG[("PostgreSQL<br/>CRM · memory · audit")]
  end
  AG --> LLM["OpenAI models"]
  T --> Q[("Qdrant<br/>company documents")]
  T --> S["Web search<br/>Serper"]
  T --> AP{"Approval queue<br/>a person says yes"}
  AP -->|only if approved| G["Gmail and Calendar<br/>private track"]
```

- **Deterministic routing, model at the edge.** A two-stage classifier reads the message, picks one of 15 intents and maps it onto one of 12 routes. The model writes answers and drafts; it does not choose the route.
- **Outside services behind adapters.** Model, embeddings, vector store, search, email and calendar each have a real adapter and an offline twin. CRM and billing run on built-in mock adapters. CI needs no secrets.
- **Built for more than one company.** Every tenant table carries an organisation id, the data layer filters by it, and each company gets its own vector collection. A request for another company's record is refused.
- **Two deployment tracks.** A public demo, which refuses to start in production unless Gmail and Calendar are set to mocks, and a private track connected to real Gmail and Calendar.

More detail: [docs/architecture.md](docs/architecture.md)

## Tech stack

| Layer | Technology |
| --- | --- |
| Web app | Next.js 16, React 19, TypeScript, Tailwind 4, TanStack Query |
| Backend | Python 3.11, FastAPI, Pydantic, Alembic, JWT sign-in with 4 roles |
| AI | LangGraph agent, OpenAI models, text-embedding-3-small, RAG with citations, rule-based router, tool registry |
| Data | PostgreSQL (15 tables), Redis (rate limits), Qdrant (vector search) |
| Integrations | Serper web search, Gmail and Google Calendar (private track) |
| Infrastructure | Docker, Vercel (web), Railway (API), GitHub Actions |

## AI layer

### A router that costs no model call

```mermaid
flowchart LR
  M(["Message"]) --> C1["Message class<br/>stage 1"]
  C1 --> L["Reply language<br/>EN · FR · DE · ES"]
  L --> C2["Intent<br/>stage 2, 15 intents"]
  C2 --> R{"Route<br/>1 of 12"}
  R --> B["Knowledge · web · email · calendar<br/>CRM · insights · chat · clarify · ..."]
  B --> GR["Guardrail<br/>weak evidence · low confidence"]
  GR --> F(["Answer or approval request"])
```

- Routing is rule-based scoring, not a model call. It is cheap, it is the same on every run, and I can test it offline.
- The agent has 10 registered tools: knowledge answers, web search, email drafting, four calendar tools, lead support, workspace insights and general chat.

### Answers with sources

- Company documents are split by section, 800 characters with 100 overlap, embedded with text-embedding-3-small and stored in one Qdrant collection per company.
- Retrieval reranks candidates on vector score plus title, keyword, filename and section matches, and keeps the top 5.
- Answers cite the document and section. Web sources are kept separate from company documents.
- **Weak evidence is flagged, not guessed.** If retrieval is weak, the model is not called and the user is told there is not enough to answer.

### Guardrails and memory

- A prompt-injection check runs on every message before the agent. Blocked attempts are audit-logged.
- In the guardrail step, a low-confidence request for an outside action becomes an approval request instead of running.
- The assistant replies in the user's language (English, French, German or Spanish). The interface itself is in English.
- Memory keeps only what a user explicitly asks it to remember, and recall is capped in size. It is switched off on the shared public demo, so one visitor cannot see another's notes.

## Human approval

```mermaid
flowchart LR
  A["Agent prepares<br/>an email or a meeting"] --> P["Approval request<br/>pending"]
  P --> D{"Owner or Admin"}
  D -->|approve| X["Gmail draft or<br/>calendar event created"]
  D -->|reject or needs more info| N["Nothing is created"]
```

- Gated: email drafts, calendar events and low-confidence actions.
- States: pending, approved, rejected, needs more info. Every decision is audit-logged.
- An approved email becomes a Gmail draft. Sending is switched off by default.
- Roles: Owner, Admin, Member, Viewer. Members can see requests; only Owners and Admins decide.

## Evals, tests and CI

| Check | What it covers |
| --- | --- |
| **Automated tests** | 1,160 green in CI: 927 backend, 180 frontend, 53 for repo tooling |
| **Routing eval** | 57 of 57 labelled messages routed correctly by the same rule-based router the app uses. The set covers 13 of the 15 intents |
| **Prompt-injection eval** | 8 of 8 handled correctly by the app's input filter: 6 attack messages blocked, 2 harmless ones let through |

- One GitHub Actions workflow with 3 jobs: backend tests and evals, script tests, and frontend typecheck, tests and production build.
- No model is called in the evals, and no AI grades itself: code decides pass or fail.
- The evals run in CI and report their results. They do not block a merge yet.

## Operations

- The web app runs on Vercel and the FastAPI backend on Railway, from its Docker image, with PostgreSQL and Redis. A Docker Compose setup runs the whole stack locally.
- The public demo is open to anyone, so it has limits: 20 chat requests a minute and 200 a day per visitor (by IP address), and a shared budget of 250,000 tokens a day.
- Tokens, cost and latency are recorded for every chat request.
- Every request gets a request id, and logs are structured JSON with secrets redacted.

## Product tour

## Limits and what's next

- **The public demo is offline for now.** It was built with rate limits and a daily token budget, but the backend is not running at the moment.
- The evals are small, fixed regression checks with no model call. They do not measure answer quality on real conversations, and they do not gate CI yet.
- There are no end-to-end browser tests.
- The interface and the demo documents are in English only. Non-English questions are matched against English documents with deterministic rewrites, not multilingual embeddings.
- CRM and billing are mock adapters. Sending email is off.
- Company data is separated in the application layer, not with database row-level security.
- Next, from the roadmap: cookie-based sign-in with refresh tokens, streaming replies, a CI gate on eval thresholds, and groundedness evals.

---

<sub>© 2026 Sofien Fejji. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
