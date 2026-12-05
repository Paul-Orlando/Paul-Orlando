# Paul Orlando

**Creative Technologist | Applied AI Developer | Agentic Systems & Generative AI**

I design, build, test, and deploy AI-powered applications and agentic workflows, combining hands-on implementation with AI-assisted development. My work includes multi-agent systems, retrieval-augmented generation (RAG), custom MCP servers, full-stack AI applications, workflow automation, and serverless applications on AWS.

I focus on practical AI implementation: connecting models to tools and data, designing structured workflows, establishing safeguards, evaluating system performance, and deploying functional applications. My projects incorporate role-based access, answer grounding, human approval, cost controls, automated testing, and measurable evaluation frameworks.

My background also includes professional experience in 3D production, quality assurance, digital illustration, and generative AI creative production. At Wayfair, I worked in both 3D quality assurance and commercial AI image production, combining visual evaluation, prompt engineering, and brand-focused product visualization.

Based in the US and Ireland. EU citizen.

🌐 [paulforlando.com](https://www.paulforlando.com)  |  💼 [LinkedIn](https://www.linkedin.com/in/paul-orlando-7841b5154/)  |  📧 Available for freelance & consulting

---

## What I Build

AI-Powered Applications → Single-Agent Systems → Multi-Agent Workflows → RAG & MCP Integrations → Full-Stack Applications → Serverless AI Deployments

I approach AI development with an emphasis on reliability, measurable performance, and practical safeguards. I configure agents with explicit instructions and controlled tool access, account for failure conditions, implement cost and rate limits, and evaluate behavior against defined criteria.

---

## Featured AI Systems

### Copperline — AI Trading-Practice App with a Confirm-First Assistant
**Two AI agents inside a tested harness, built from an empty repo and measured by a 63-question evaluation**

A trading-practice demo for a fictional brokerage: a virtual $10,000 portfolio per visitor, simulated prices, and Copper, an AI assistant that proposes trades as order cards the visitor approves. Built end to end as Forward Deployed Engineer work: **review → plan → measure → build with guardrails → test → deploy → operate → improve → explain**.

- **Confirm-First Order Cards:** Every trade, order, alert or watchlist change Copper proposes becomes a card with a server-side Risk check; nothing changes until the visitor presses Approve. Auto-execute is off by default and capped ($2,500 per order, 3 per message)
- **Harness Around One AI Call:** gpt-oss-120b on Cerebras only, fallbacks off, one system message with the visitor's live data, strict JSON replies, a 1,500-token cap and a 30 s timeout; if the provider refuses, a scripted assistant answers and says nothing was traded
- **Grounding Check:** Every price, P&L and percentage in a reply is compared with the data the model was given; a mismatch gets one retry, then the figure is withheld. All numbers come from one server-side metrics module, never the model's own arithmetic
- **Two Agents:** Copper for trading; Copperline Support, read-only, opens cases and hands off to a (fictional) team, with server checks that a handoff gives the real support line and names the right person
- **Domain Logic:** Market, limit, stop and stop-limit orders; price alerts; simulated market events; analytics against a simulated benchmark with "You vs the AI"; "Why did Copper do that?" audit details on every reply
- **Evaluation:** 63 questions × 3 runs, graded on state (cards proposed, fills, watchlist, cases) as well as wording — **89.2% → 98.9%** across six versions, **0 unsupported figures**, about **$0.30 per full run** with replies in about **0.44 s**
- **Model Comparison:** The same 63 questions on three models — gpt-5.4-mini scored 100% but replied 5× slower; gpt-oss-20b was 7× cheaper but missed the refusal and grounding targets; gpt-oss-120b kept as the default on evidence
- **Built from Lessons:** Rebuilt from scratch after measuring an earlier trading demo at 67% on its live route, where a provider fallback silently dropped the portfolio from the prompt
- **Testing:** About 450 unit and API tests and 54 browser tests (Playwright) on every push, **axe-core 0 violations** on every screen in both themes, and a simulated user test with three personas that found and fixed 7 problems
- **Cost Protection:** 10 AI messages per visitor per hour, 30 per network address, a **$0.50 daily AI budget** that switches both agents to scripted answers when reached, + $5 monthly provider cap
- **Deployment:** Railway from a Dockerfile, deployed only from GitHub after CI passes; demo only, with simulated prices and a fictional company

**Pattern:** Live data in one system message → Structured proposals → Server-side Risk → Human approval → Grounding check → Audit log → Measured by evaluation and model comparison

**GitHub:** [copperline](https://github.com/Paul-Orlando/copperline)  
**Live:** [copperline-staging.up.railway.app](https://copperline-staging.up.railway.app)

**Stack:** FastAPI · Python · SQLite · JavaScript · Lightweight Charts · OpenRouter · gpt-oss-120b (Cerebras) · OpenAI SDK · Playwright · axe-core · Railway

---

### Gatewell Parts Desk — AI Operations Assistant for Auto Parts Distribution
**Role-aware AI assistant with server-side guardrails, measured by a 50-question evaluation**

An employee-facing operations app for a fictional U.S. auto parts distributor (11 warehouses, domestic and international orders). Customer service, warehouse staff and managers check stock, quote shipping and currency, work support cases and read analytics — with an AI assistant that answers only from company data:

- **Role-Based Tool Access:** 4 roles (warehouse, customer service, CS supervisor, manager) with server-side redaction of costs, money and customer fields, plus warehouse/region/company data scope
- **Grounding Check:** Server-side guard blocks any stock figure, date or price not backed by a tool call; rejected drafts are discarded and retried, never shown to the user
- **Tool-Supplied Totals:** The model never does its own arithmetic — every total comes from the tools, after an evaluation caught summing errors
- **Decision Support:** Read-only suggested actions — warehouse transfers, reorder quantities and in-stock substitutes — labeled as suggestions, never executed
- **Domain Logic:** Multi-carrier shipping quotes, CAD/MXN/GBP pricing with import tax, stock-aware delivery dates, time-zone-labeled ETAs, live-person handoff routing with team hours
- **Evaluation:** 50 questions × 3 runs scored on facts, tool choice, handoffs and refusals — pass rate raised from **80% to 99%**, refusal accuracy **97%**, about **$0.003 per question** (~$2 for the whole evaluation)
- **Testing:** 200+ automated tests, including permission tests and a check that re-verifies every evaluation answer against the database
- **Cost Protection:** Dual-layer limits (5 questions per visitor, 25 per network address, support-case caps at code level + $5 monthly provider cap)
- **Deployment:** Railway with a persistent volume, health checks and security headers; all company, vehicle, brand and carrier names are fictional

**Pattern:** Role-scoped tools → Server-side redaction → LLM tool loop with round and size caps → Grounding check → Audit log → Measured by evaluation

**GitHub:** [gatewell-parts-desk](https://github.com/Paul-Orlando/gatewell-parts-desk)  
**Live:** [web-production-25c5.up.railway.app](https://web-production-25c5.up.railway.app)

**Stack:** FastAPI · Python · SQLite · JavaScript · Chart.js · OpenRouter · Gemini 3.1 Flash-Lite · Railway

---

### Prelegal — AI-Guided Legal Document Drafting
**Two AI assistants with server-side guards, graded on what they actually save, measured by a 45-question evaluation**

A legal document app for a fictional Atlanta law firm. Pick one of 11 standard agreements built on Common Paper's open terms, answer one plain-language question at a time, and download a professionally typeset contract — with an AI support assistant, the firm's help desk and attorneys a click away:

- **Field-Validated Tool Calls:** The interviewer can only set the agreement type, set that agreement's known fields, and mark it complete; every value is validated on the server against the agreement's field list
- **Graded on Saved State:** The evaluation checks what the interviewer actually wrote to the document, not just how the reply sounds — two answers in one message, defaults, corrections, dates, and never inventing a value
- **Guards on the Support Assistant:** A help desk handoff only counts if the reply actually gives the help desk's number; the View plans button only appears if the reply actually states a price; recommended agreements get a one-click Start button, matched from the reply itself
- **Document Assembly:** Common Paper's Standard Terms parsed into numbered clauses (1. / 1.1 / (a)) and typeset to PDF and Word with letterhead, Key Terms table, signature page and embedded fonts
- **Demo Safeguards:** Every download watermarked SAMPLE and marked not for use; demo notice and first-visit acknowledgment; paywall designed and tested but switched off, with prices always taken from the server
- **Evaluation:** 45 questions × 3 runs on facts, saved state, handoffs, pricing and refusals — pass rate raised from **84% to 99%**, help desk handoffs **47 → 63 of 63** correct, consistency **36 → 44 of 45** questions passing every run, about **$0.07 for the full 135-run evaluation**
- **Found by the eval:** The interviewer passed every run from the start; every failure was the support assistant flagging ordinary answers for handoff, naming the wrong attorney, or writing a poem on request. Clearer rules plus server-side checks fixed all three
- **Testing:** 171 automated tests (no API key needed), a free check that every expected answer exists in the app's own data, and two simulated user-test rounds with six participants that found and fixed 24 problems — automated accessibility violations (axe-core, WCAG 2.1 AA) **7 kinds → 0**
- **Cost Protection:** Dual-layer limits (2 new documents per visitor per hour, 6 per network address, 40 answers per document, 20 support questions per visitor per hour, at code level + monthly provider cap)
- **Deployment:** Railway with health checks and security headers; no sign-in — each browser gets a private guest workspace; the firm, attorneys and prices are fictional

**Pattern:** Plain-language interview → Field-validated tool calls → Document model → Typeset PDF/Word → Guarded support assistant → Measured by evaluation and user walkthroughs

**GitHub:** [prelegal_document_app](https://github.com/Paul-Orlando/prelegal_document_app)  
**Live:** [prelegaldocumentapp-production.up.railway.app](https://prelegaldocumentapp-production.up.railway.app/)

**Stack:** Node.js · Express · SQLite · JavaScript · OpenRouter · GPT-4o-mini · pdfkit · docx · axe-core · Railway

---

### Web Research Hub — Cited Research Reports with Verified Sources
**Three-agent research pipeline with a custom MCP tool server and verified, ID-based citations, measured across three 45-run evaluations**

Ask a research question and get a categorized, cited report built from live web sources, with a live source panel and export to PDF, DOCX and Markdown:

- **Three-Agent Pipeline:** Planner (LLM) splits the question into dated search subtasks → Orchestrator (pure Python, no LLM) runs them → Summarizer (LLM) writes the cited report
- **Custom MCP Tool Server:** Search, page fetch and export run on a separate MCP server over Streamable HTTP, with API key auth and rate limiting, reusable by any MCP client
- **ID-Based Citations:** The summarizer never writes URLs. It cites numbered sources ([S1], [S2]) and the server maps each ID to the exact link the search returned, so a citation can't point anywhere the app didn't actually retrieve
- **Citation Guard:** Server-side backstop: an invalid ID or raw URL gets one retry, and anything still invented is removed and marked (unverified)
- **Evaluation:** 15 questions × 3 runs with an LLM judge, comparing three versions — invented links in reports **5 → 0**, citation coverage **69% → 84%**, **99%** of 225 judged claims supported by their source, **0** guard retries needed, **24% faster** and **7% cheaper** (**$0.029 per query**)
- **Found by the eval:** The original "invented" links were real sources copied with small errors (an extra digit, .com for .org), and a retry asking for more citations made the model invent sources. Moving to ID citations fixed both at the source; an early guard bug (stripping URLs with parentheses) was also caught by replaying stored reports
- **Testing:** Mocked pytest suite (no API keys needed) with GitHub Actions CI on every push
- **Deployment:** Next.js on Vercel; backend and MCP server on Railway

**Pattern:** LLM planner → Deterministic orchestrator → MCP tool server → LLM summarizer with ID citations → Server-side ID-to-URL mapping + guard → Measured by evaluation

**GitHub:** [web-research-hub](https://github.com/Paul-Orlando/web-research-hub) · [web-research-hub-mcp-server](https://github.com/Paul-Orlando/web-research-hub-mcp-server)  
**Live:** [web-research-hub.vercel.app](https://web-research-hub.vercel.app)

**Stack:** Next.js · FastAPI · OpenRouter · Gemini 2.5 Flash · Exa AI · FastMCP · pytest · GitHub Actions · Vercel · Railway

---

### Serverless Agentic AI Travel Agent
**Serverless agentic AI on AWS, built to production standards**

A fully functional travel booking agent demonstrating serverless multi-tool agent orchestration:

- **Agent Framework:** Strands SDK + Bedrock Nova Lite
- **Memory:** S3 SessionManager for persistent conversation history
- **RAG:** Bedrock Knowledge Bases for private data access
- **Extensibility:** Model Context Protocol (MCP) dynamic tool loading
- **API:** Secure HTTP via API Gateway + Cognito OAuth2
- **Scale:** Serverless auto-scaling (Lambda + API Gateway), estimated ~$0.02/request

**Pattern:** Multi-tool orchestration → Persistent memory → RAG integration → Secure API exposure

**GitHub:** [serverless-agentic-ai-travel-agent](https://github.com/Paul-Orlando/serverless-agentic-ai-travel-agent)

**Stack:** Strands SDK · Bedrock · Lambda · API Gateway · Cognito · S3 · Knowledge Bases

---

## Agent Portfolio

| Agent | Pattern | Stack | Demo |
|---|---|---|---|
| [Copperline](https://github.com/Paul-Orlando/copperline) | Confirm-First Agent + Grounding Check + Support Agent + Evaluated | FastAPI · Python · SQLite · OpenRouter · gpt-oss-120b (Cerebras) · Playwright · Railway | [🔗 Live](https://copperline-staging.up.railway.app) |
| [Gatewell Parts Desk](https://github.com/Paul-Orlando/gatewell-parts-desk) | Role-Aware Tool Agent + Grounding Check + Evaluated | FastAPI · Python · SQLite · OpenRouter · Gemini 3.1 Flash-Lite · Railway | [🔗 Live](https://web-production-25c5.up.railway.app) |
| [Prelegal](https://github.com/Paul-Orlando/prelegal_document_app) | AI Interview + Document Assembly + Guarded Assistant + Evaluated | Node.js · Express · SQLite · OpenRouter · GPT-4o-mini · pdfkit · Railway | [🔗 Live](https://prelegaldocumentapp-production.up.railway.app/) |
| [Serverless Agentic AI Travel Agent](https://github.com/Paul-Orlando/serverless-agentic-ai-travel-agent) | Multi-Tool Orchestration + Memory + RAG | Strands SDK · Bedrock · Lambda · API Gateway · Cognito · S3 | [🔗 Repo](https://github.com/Paul-Orlando/serverless-agentic-ai-travel-agent) |
| [Food Chatbot App](https://github.com/Paul-Orlando/food-chatbot-app) | Agentic RAG + Cart | Next.js · FastAPI · ChromaDB · OpenAI | [🔗 Live](https://food-chatbot-app.vercel.app) |
| [AI Agent Team Supervisor App](https://github.com/Paul-Orlando/ai-agent-team-supervisor-app) | Supervisor Pattern | OpenAI Agents SDK · Next.js · FastAPI · ChromaDB | [🔗 Live](https://ai-agent-team-supervisor-app.vercel.app) |
| [Data Analysis Agent App](https://github.com/Paul-Orlando/data-analysis-agent-app) | Interactive Data Agent | Claude Code · Next.js · FastAPI · OpenRouter · Gemini 2.5 Flash · Recharts | [🔗 Live](https://data-analysis-agent-app.vercel.app) |
| [Web Research Hub](https://github.com/Paul-Orlando/web-research-hub) | 3-Agent Pipeline + MCP + Citation Guard + Evaluated | Next.js · FastAPI · OpenRouter · Gemini 2.5 Flash · Exa AI · MCP | [🔗 Live](https://web-research-hub.vercel.app) |
| [Web Research Hub MCP Server](https://github.com/Paul-Orlando/web-research-hub-mcp-server) | Custom MCP Server · Research Tools | FastAPI · FastMCP · Streamable HTTP · Exa AI · Python | — |
| [Pinecone Agentic Search MCP Server](https://github.com/Paul-Orlando/pinecone-mcp-server) | Custom MCP Server · Agentic RAG | Node.js · TypeScript · Pinecone · OpenRouter · MCP Protocol · Railway | — |

### Earlier Builds — Low-Code & Prototypes

| Agent | Pattern | Stack |
|---|---|---|
| [AI Document Generator](https://github.com/Paul-Orlando/ai-n8n-document-generator) | LLM Chain + Quality Gate | n8n · OpenRouter · GPT-4.1 · LangChain |
| [AI Agent Team — Supervisor Pattern](https://github.com/Paul-Orlando/ai-agent-team-supervisor-pattern) | Supervisor Orchestration | Flowise AgentFlows V2/V3 · GPT-4o · LangChain |
| [AI Food Chatbot Agent](https://github.com/Paul-Orlando/ai-food-chatbot-agent) | Agentic RAG + Tool Routing | Flowise · GPT-4o · Postgres · OpenAI Moderation |
| [AI Multi-Agent Content Pipeline](https://github.com/Paul-Orlando/ai-multi-agent-content-pipeline) | Sequential Multi-Agent | Flowise · GPT-4o · FAISS · RAG |
| [AI Web Research Agent](https://github.com/Paul-Orlando/ai-web-research-agent) | RAG + Web Scraping | Flowise · GPT-4o-mini · FAISS · Cheerio |
| [AI Research Assistant RAG](https://github.com/Paul-Orlando/ai-research-assistant-rag) | Lightweight RAG | Python · OpenAI · NumPy · Scikit-learn |
| [Data Analysis Agent (Custom GPT)](https://github.com/Paul-Orlando/data-analysis-agent) | Custom GPT | GPT-4 · Python · Pandas · Scikit-learn |

---

## 🎨 Creative Work — AI Product Visualization

I use generative AI tools with prompt engineering techniques to produce brand imagery for major retail clients across the following disciplines:

- Generative AI Image Creation
- AI Art Direction
- Commercial Product Visualization
- Lifestyle Imagery

🔗 [View Portfolio on ArtStation](https://paulorlando.artstation.com/albums/15070123)  |  [Repository](https://github.com/Paul-Orlando/ai-product-visualization)

---

## Core Skills

**Agent Design** — tool routing, prompt engineering, multi-agent orchestration, supervisor patterns, retrieval-augmented generation, hallucination detection, moderation, memory, full-stack AI applications, MCP server development, serverless agent deployment, real-time streaming systems, role-based tool access, grounding checks, citation verification, LLM evaluation sets, LLM-as-judge scoring, state-based evaluation grading, document generation, accessibility testing (axe-core, WCAG 2.1 AA), simulated user testing, human-approval action cards, model comparison evaluations

**Cloud & Infrastructure** — AWS Lambda, API Gateway, Bedrock, Cognito, S3, Knowledge Bases, CloudWatch, serverless architecture patterns, Railway, Vercel, Docker multi-stage builds, GitHub Actions CI

**Stack** — Flowise · LangChain · OpenAI API · Python · FastAPI · Next.js · n8n · TypeScript · OpenRouter · Exa · Postgres · FAISS · Neon · Supabase · Claude Code · Pinecone · FastMCP · MCP Protocol · Railway · Vercel · Strands SDK · Cerebras · Gemini · Chart.js · Node.js · Express · pdfkit · axe-core · Playwright

**Disciplines** — 3D Visualization · Generative AI · Data Analytics · AI Product Visualization · Serverless Architecture · Real-Time Systems

---

## Approach

Every agent in this portfolio is built with the same standard:

- Explicit, rule-based system prompts — no vague instructions
- Tool descriptions written as policies, not labels
- Temperature tuned to the use case — not left at default
- Failure modes addressed — iteration caps, moderation, fallbacks
- Production considerations documented — memory, security, deployment, cost controls
- Measured, not assumed — evaluation sets with expected answers drawn from real data, rerun after every fix
- Built as Forward Deployed Engineer work — review → plan → measure → build with guardrails → test → deploy → operate → improve → explain
- Tested for people, not just code — user walkthroughs on phones, tablets, keyboards and screen readers, with automated accessibility audits

---

## 🔒 Production Standards

Every live application in this portfolio is built with production-style security and cost controls, even as a demo.

**Human Approval & Real-Time Data**
Copperline streams simulated prices over server-sent events and never lets its AI act on its own: every proposed trade, order or alert becomes a card that a person approves, with a server-side Risk check before any fill. Each visitor gets a private portfolio with no sign-in, every AI call and check is written to an audit log the visitor can open, and a daily AI budget switches the agents to scripted answers before costs can run away.

**Data Access & Answer Grounding**
Gatewell Parts Desk enforces role permissions on the server, not in the prompt: every tool result passes through redaction and data-scope filters before the model sees it, so a warehouse role cannot receive costs even if asked directly. A server-side grounding check withholds any figure the model states without a tool lookup, and every question and tool call is written to an audit log.

**Citation Verification**
Web Research Hub never lets the model write a link. It cites numbered sources, and the server maps each ID to the exact URL the search step returned, with a guard as backstop for anything else. Three 45-run evaluations measured the path there: invented links 5 → 0, citation coverage 69% → 84%, and the final version is faster and cheaper than having no guard at all.

**MCP Server Security**
Custom MCP servers implement API key authentication (`X-API-Key` header, 401 on invalid key) and sliding-window rate limiting (5–10 requests/IP/hour, 429 on exceed) with self-host instructions embedded in every error response. Rate limiting is implemented as pure middleware without third-party auth frameworks — correct IP detection behind Railway's proxy via `X-Forwarded-For` header parsing.

**AWS Lambda Security & Scalability**
The serverless agentic AI system implements Cognito OAuth2 authentication, per-user session isolation, S3-backed state management, and automatic horizontal scaling. Infrastructure costs are controlled through serverless pay-per-use pricing (~$0.02/request), with no idle server overhead.

**Document Safety & Demo Controls**
Prelegal treats its output as something that could be misused. In demo mode every page of every PDF and Word download carries a SAMPLE watermark and a not-for-use notice, and the site requires a first-visit acknowledgment. A paywall is built and tested but switched off by default: when enabled, downloads need a purchased agreement or an active plan, prices are always taken from the server rather than the request, and the simulated payment provider used in testing refuses to run in production. Every safeguard defaults to on, so a missing setting can never switch one off.

**Cost Protection**
Each app has its own LLM API key (OpenAI, OpenRouter), each capped at a hard spend limit, so one app or one evaluation run can't drain another's budget. Exa AI auto-recharge is capped per calendar month. Rate limiting at the infrastructure layer provides the first line of defense; spend caps at the provider level provide a hard ceiling if rate limiting is ever bypassed.

Production AI systems require controls at every layer — request-level rate limiting, infrastructure-level authentication, provider-level spend caps, and cloud-native security. Each application in this portfolio is built with these standards, following the practices real deployments need, where cost, security, reliability, and real-time performance are non-negotiable.

---

*Open to collaboration on agent design, AI workflow architecture, serverless AI systems, real-time applications, and creative technology projects.*
