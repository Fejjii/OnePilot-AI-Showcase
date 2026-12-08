# OnePilot AI: architecture

A closer look at the agent graph, the knowledge pipeline, approvals and tenancy.
Back to the [README](../README.md).

## The agent graph

The agent is a LangGraph graph with 20 nodes. Five run on every message, then one of 12 routes, then three closing steps.

```mermaid
flowchart TD
  A["classify message<br/>stage 1: 8 message classes"] --> B["resolve language<br/>EN · FR · DE · ES"]
  B --> C["classify intent<br/>stage 2: 15 intents"]
  C --> D["recall memory"]
  D --> R{"route"}
  R --> K["knowledge search"]
  R --> W["web search"]
  R --> WK["web and knowledge"]
  R --> EM["email assistant"]
  R --> CA["calendar assistant"]
  R --> CE["calendar and email"]
  R --> CW["compound workflow"]
  R --> WI["workspace insights"]
  R --> LE["lead assistant"]
  R --> GC["general chat"]
  R --> CL["clarification"]
  R --> OS["out of scope"]
  K & W & WK & EM & CA & CE & CW & WI & LE & GC & CL & OS --> G["guardrail"]
  G --> PM["persist memory"]
  PM --> F["finalize response"]
```

- **Two-stage, rule-based routing.** Stage 1 sorts the message into a broad class. Stage 2 picks the intent. Several intents share a route: a document summary goes to knowledge search, and both calendar intents go to the calendar assistant.
- **Tools through a registry.** Routes call tools from a registry of 10: knowledge answers, web search, email drafting, four calendar tools, lead support, workspace insights and general chat.
- **Guardrail before every answer.** With weak evidence, a knowledge answer is replaced by a localized "not enough evidence" message. A low-confidence request for an outside action becomes an approval request.
- **Traces without secrets.** Each request returns its trace steps to the UI, so a user can see which route and steps produced the answer.

## Knowledge pipeline

```mermaid
flowchart LR
  U(["Upload"]) --> V["File checks"]
  V --> CH["Chunk by section<br/>800 chars, 100 overlap"]
  CH --> EM["Embed<br/>text-embedding-3-small"]
  EM --> Q[("Qdrant<br/>one collection per company")]
  Q --> RR["Rerank<br/>vector · title · keyword · filename · section · type"]
  RR --> TK["Top 5"]
  TK --> WE{"Evidence strong enough?"}
  WE -->|yes| ANS["Answer with document and section citations"]
  WE -->|no| NO["No model call<br/>the user is told there is not enough to answer"]
```

- For questions with several parts, retrieval asks for twice as many candidates, then balances the result across the parts.
- Non-English questions also get English search variants, because the documents are in English.

## Approvals

An email or a meeting request becomes an approval request with a proposed payload. Only an Owner or Admin can decide it, and only while it is pending. On approval, the Gmail or Calendar adapter runs the action and the result is stored with the request. An approved email becomes a Gmail draft; real sending needs a separate switch that is off by default and refused outright on a public demo host.

## Tenancy and access

- Every tenant table carries an organisation id through a shared mixin. Repositories filter by it, and a guard refuses a record from another organisation.
- Each organisation gets its own Qdrant collection.
- Four roles with levels: Owner, Admin, Member, Viewer. Route handlers check the minimum role they need.
- 48 API route handlers in 17 router modules, 15 tables, 3 Alembic migrations.

## Providers

| Provider type | Real adapter | Offline twin |
| --- | --- | --- |
| Chat model | OpenAI | Deterministic offline model |
| Embeddings | OpenAI | Token-hash fallback |
| Vector store | Qdrant | In-memory |
| Web search | Serper | Mock results |
| Email | Gmail | Mock |
| Calendar | Google Calendar | Mock |
| CRM | Not built yet (stub) | Mock |
| Billing | Not built yet (stub) | Mock |
| Speech | OpenAI | None |

The public demo host refuses to start in production unless Gmail and Calendar are set to their mocks, and refuses real email sending.
