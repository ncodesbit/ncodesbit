## Software engineer: backend, AI and full-stack

I build product features end to end: APIs and data models, background jobs and third-party integrations, LLM features with retrieval and tool calling, and the web and mobile apps on top. I work mainly in **Python** and **TypeScript**.

Most of my professional work lives in private client codebases, so it is summarised below without names or details. The public projects show how I build.

### What I work on

- **Backend services and APIs**: data modelling, auth and role-based access, payments, integrations with external platforms, scheduled sync and reconciliation jobs.
- **LLM features in real products**: retrieval pipelines over company knowledge, tool calling and MCP servers, image checks with vision models, usage and cost tracking.
- **Web and mobile apps**: React and Next.js frontends and React Native apps on top of those APIs.
- **Engineering practice**: typed code, automated tests, CI/CD and containerised deployments.

### Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [**rag-service**](https://github.com/ncodesbit/rag-service) | Retrieval-augmented generation service: background ingestion workers on a Postgres job queue, hybrid keyword + vector search, answers with citations streamed over SSE, retrieval evaluation | Python, FastAPI, PostgreSQL + pgvector, Redis, Claude API, Docker |
| [**rag-web**](https://github.com/ncodesbit/rag-web) | Frontend for rag-service: document upload with live ingestion status, streaming answers with inline citations, a side-by-side retrieval playground | Next.js, TypeScript, TanStack Query, zod, Playwright |
| [**voice-agent**](https://github.com/ncodesbit/voice-agent) | Real-time voice receptionist that books appointments through tool calls to a scheduling API | Python, LiveKit Agents, Claude API, FastAPI |

### Professional work (private)

- **Operations and finance platform for a rental-management business.** Booking sync and reconciliation with third-party marketplaces on scheduled jobs, owner statements and payout calculations, role-based access control. Added an MCP server that gives AI assistants read-only tools, and an LLM-powered customer assistant with per-call usage tracking.
  <sub>NestJS · Prisma · PostgreSQL · React · Anthropic API · MCP</sub>
- **AI-assisted field-service platform.** FastAPI backend with a pgvector retrieval pipeline over the company's repair knowledge, vision-model checks on technicians' photos, admin-reviewed job scoring, a React web app and a React Native technician app.
  <sub>FastAPI · PostgreSQL + pgvector · LangChain · Anthropic and OpenAI APIs · React · React Native</sub>
- **Health and fitness subscription apps.** REST APIs in Express and later NestJS (auth, Stripe subscriptions, workout and nutrition features), a React web app and React Native mobile apps with HealthKit and Google sign-in, and Dockerised CI/CD to AWS.
  <sub>Node.js · NestJS · MongoDB · Stripe · React · React Native · Jest · GitHub Actions</sub>
- **Property and document management platform.** Next.js app for entities, properties and documents, with a document explorer, multi-step onboarding and member invitations.
  <sub>Next.js · Drizzle · Supabase · Tailwind CSS</sub>

### Skills

| | |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL |
| **Backend** | FastAPI, Node.js, NestJS, Express, REST and OpenAPI, SQLAlchemy, Prisma, Drizzle |
| **AI and LLM** | Anthropic API, retrieval-augmented generation, pgvector, hybrid search, tool calling, MCP, LangChain, LiveKit Agents |
| **Frontend and mobile** | React, Next.js, React Native, TanStack Query, Tailwind CSS |
| **Data and infrastructure** | PostgreSQL, MongoDB, Redis, Supabase, Docker, AWS (EC2, S3), GitHub Actions |
| **Testing** | pytest, Jest, Vitest, Playwright, Supertest |

### Contact

Open to Python backend, AI engineering and full-stack roles.
