# Abhiram Putta

**AI and Full-Stack Engineer** | MS in Data Science, Florida Atlantic University

I build production AI features and the systems behind them, from data pipelines and APIs to the React interface. My recent work is on a multi-tenant SaaS platform for marinas, where I merged 150+ pull requests in 15 weeks across backend, frontend, data and infrastructure.

The code is in private company repositories, so here is what I built and how.

## Selected work

### AI assistant and MCP server
- Streams answers over GraphQL WebSockets, with links to the source records
- Uses hybrid search (PostgreSQL full-text and vector search) with reranking
- Enforces tenant permissions, daily token limits and exact usage accounting

### Plain-English alert setup
- Turns a manager's sentence into alert settings with one structured-output LLM call
- Limits the model to options that exist for that customer, then validates every result in code
- Saves nothing until the user reviews and confirms

### Contract platform
- Prepares agreements from customer inquiries for online signature, with manager approval
- Includes a public auto-saving form, live pricing and a self-service pricing editor

### Event-driven data sync
- Publishes record changes to AWS SQS through a transactional outbox
- Handles retries with backoff, large payloads through S3, and resumable backfills

### Multi-tenant platform engineering
- Added CI checks that fail when a GraphQL query skips tenant scoping
- Strengthened sign-in security across SAML, OIDC, passkeys and multi-factor authentication
- Cut backend CI test time by 86% across 8,000+ tests
- Led the design of an AI development workflow plugin for Claude Code, co-developed with and used by the engineering team
- Built real-time React dashboards used by 25 marinas

### AI voice agents
- Worked on agents handling about 3,000 customer calls a month across 15 marinas
- Raised speech-to-text accuracy from 75% to 98% by evaluating providers and managing the migration

## Tech stack

| Area | Tools |
|---|---|
| **AI** | LLM APIs, structured outputs, tool calling, RAG, MCP, Pinecone, Claude Code |
| **Backend** | Python, Django, FastAPI, Node.js, GraphQL, REST, Celery |
| **Frontend** | TypeScript, React, Apollo Client, Tailwind CSS |
| **Data** | PostgreSQL, Redis, event-driven pipelines |
| **Cloud and DevOps** | AWS (Lambda, SQS, S3, ECS, EventBridge), Docker, GitHub Actions |
| **Testing** | pytest, Jest, Playwright |

## How I work

- Validate AI output in code and keep a person in control of important actions
- Measure before and after when improving performance
- Direct AI coding agents under my own design, review and testing

## Contact

[LinkedIn](https://www.linkedin.com/in/abhiram1914)
