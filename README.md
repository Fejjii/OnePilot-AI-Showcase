# OnePilot AI

Company knowledge, lead follow-ups and scheduling in one workspace, with human approval for Gmail and Calendar writes.

![Original showcase banner](screenshots/00-banner.png)

## What it is

OnePilot is an internal chat app for small and midsize businesses. During onboarding, teams upload their company knowledge and policies. Chat retrieves relevant passages and links to the source. In a signed-in workspace it recalls saved context and preferences, uses CRM records to help prioritize leads, and prepares emails and meetings for approval.

## The problem

Teams move between documents, CRM, email and calendars to finish routine work. OnePilot brings the steps into the same workspace, so a team can go from looking up a policy or researching a lead to drafting a follow-up and proposing a meeting.

## Key features

| Feature | What it does |
| --- | --- |
| Company knowledge | Upload policies and documents. Chat retrieves relevant passages, links to the original sources and flags weak evidence. |
| Saved context | Authenticated workspaces can recall user preferences and company context from earlier conversations. |
| Lead prioritization | Uses CRM records to rank leads and provide context for follow-ups. |
| Web research | Shows web citations separately from company sources. |
| Email and meeting preparation | Checks availability, drafts follow-ups and proposes calendar slots. Owners and Admins review proposed writes. |
| Execution history | Shows which tools ran and records approval decisions. |

## Results / highlights

- **1,160 automated tests** cover the backend, frontend and repository tooling.
- **79 deterministic evaluation cases** cover routing, company-document retrieval and citations, and safety.
- **9 provider interfaces** include email, calendar, CRM and billing.
- **Every external write waits for human approval.** The workspace records approval decisions.

## How it works

### From company onboarding to an approved action

1. **Onboard.** Add company documents and policies to the workspace.
2. **Ask.** Chat routes the request and recalls saved context in authenticated workspaces.
3. **Find context.** Retrieve company sources, lead records or web research.
4. **Answer or prepare.** Cite sources, draft an email or propose a calendar slot.
5. **Approve.** An authorized person reviews the proposed write.

## Architecture

```mermaid
flowchart LR
  subgraph group0["OnePilot AI"]
    web["Web app<br/>Workspace UI<br/>Next.js, Vercel"]
    api["API<br/>Accounts and teams<br/>FastAPI, Railway"]
    agent["AI agent<br/>Routes the request<br/>LangGraph"]
    cache[("Cache<br/>Rate limits<br/>Redis")]
    data[("Company data<br/>CRM, memory, audit<br/>PostgreSQL")]
    tools["Tools<br/>Knowledge, web, CRM,<br/>email, calendar"]
  end
  employee["Employee<br/>Asks in chat"]
  model["AI model<br/>Answers and drafts<br/>OpenAI"]
  knowledge[("Knowledge<br/>Company documents<br/>Qdrant vectors")]
  search["Web search<br/>Live research<br/>Serper"]
  approval["Approval<br/>A person says yes<br/>Approval queue"]
  google["Google apps<br/>Gmail and Calendar<br/>Private track"]

  employee -->|"asks"| web
  web --> api
  api -->|"routes"| agent
  agent -->|"thinks"| model
  api --> cache
  api -->|"stores"| data
  agent -->|"uses"| tools
  tools -->|"searches"| knowledge
  tools -->|"researches"| search
  tools -->|"drafts action"| approval
  approval -->|"only if approved"| google
```

- **Workspace and API.** The Next.js frontend on Vercel sends requests to the FastAPI service on Railway. The API handles accounts and teams, uses Redis for rate limits, and stores CRM records, memory and audit data in PostgreSQL.
- **Routing and retrieval.** A rule-based router classifies the request before LangGraph selects tools. OpenAI generates answers and drafts. Company documents are split by section, embedded in company-scoped Qdrant collections and reranked when retrieved. Serper powers web research.
- **Approval queue.** Tools submit proposed writes to the queue. Both deployment tracks use this boundary. The demo simulates writes, and the private integration can create a Gmail draft or Calendar event after approval.

## Security and human control

- Owners and Admins can approve, reject or request more information on a proposed write. Decisions are recorded in the audit log. Gmail sending is off by default.
- Database queries and vector searches are scoped to the organization. Workspace roles control access to documents, memory and approvals.
- A prompt-injection check runs before the agent. Rate limits and a daily token budget bound public demo usage.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS, TanStack Query |
| Backend | Python, FastAPI, Pydantic, Redis |
| AI | LangGraph, OpenAI, RAG with citations |
| Data | PostgreSQL, Alembic, Qdrant |
| Delivery and integrations | Vercel, Railway, Docker, Serper, Gmail, Google Calendar |

## Status / honest scope

**Public demo.** A fictional company provides the knowledge base and leads. The demo supports Qdrant retrieval, CRM logic, web research and approval flows with simulated Gmail and Calendar writes.

**Private integration track.** Authenticated workspaces support voice input and persistent memory. Connected Google accounts enable approved Gmail drafts and Calendar events. HubSpot and Stripe use mock adapters, and Twilio is simulated.

## About

A personal project designed, built and run end to end by [Sofien Fejji](https://sofienfejji.com).

## Source code available on request

Contact Sofien Fejji to request access.
