# Paul Orlando

**Creative Technologist | Applied AI Developer | Agentic Systems & Generative AI**

I design, build, test, and deploy AI-powered applications and agentic workflows, combining hands-on implementation with AI-assisted development. My work includes multi-agent systems, retrieval-augmented generation (RAG), custom Model Context Protocol (MCP) servers, full-stack AI applications, workflow automation, and serverless applications on AWS.

I focus on practical AI implementation: connecting models to tools and data, designing structured workflows, establishing safeguards, evaluating system performance, and deploying functional applications. My projects emphasize controlled tool access, answer grounding, human oversight, cost management, automated testing, and measurable evaluation.

My background also includes professional experience in 3D production, quality assurance, digital illustration, and commercial generative AI production. At Wayfair, I worked in both 3D quality assurance and generative AI product imagery, combining visual evaluation, prompt engineering, and brand-focused product visualization.

Based in the US and Ireland. EU citizen.

🌐&#x20;

[paulforlando.com](https://www.paulforlando.com) | 💼&#x20;

[LinkedIn](https://www.linkedin.com/in/paul-orlando-7841b5154/) | Available for full time, part time, freelance & consulting

---

## What I Build

AI-Powered Applications → Single-Agent Systems → Multi-Agent Workflows → RAG & MCP Integrations → Full-Stack Applications → Serverless AI Deployments

I work across the application lifecycle, from defining system behavior and connecting models to tools and data through implementation, testing, evaluation, deployment, and iteration. I use AI-assisted development alongside conventional programming frameworks and development tools to build and refine functional applications.

---

## Creative Technology & Generative AI Production

My creative technology work combines professional visual production experience with generative AI image creation. At Wayfair, I collaborated with a team of artists producing commercial product imagery and lifestyle scenes for retail brands.

Using **Google Flow** and generative AI image tools, I produced high-fidelity product and lifestyle renders aligned with Wayfair brand, product, prop, and style boards. To maintain visual precision and consistency, I applied structured prompt engineering techniques—including **few-shot prompting, role/persona framing, prompt chaining, and XML tags/delimiters**—to direct model focus across product features, scene architecture, composition, lighting and time of day, textures, materials, and color.

To accelerate turnaround and standardize pipeline workflows, I also designed custom research-driven **prompt-generation agents in Gemini and ChatGPT** that produced editable foundational prompts for rapid production iteration.

**Creative disciplines:** Generative AI image creation · AI-assisted art direction · Commercial product visualization · Lifestyle imagery · Structured prompt engineering (Few-Shot, Chaining, Role Framing, XML Tagging) · Custom prompt-generation agents · Visual quality evaluation

[View Wayfair GenAI Product Visualization Samples](https://paulforlando.com/albums/15070123) | [View Full Creative Portfolio](https://paulforlando.com)

---

## Featured AI Systems

### Brightbench Computer Care — AI Repair-Shop Operations App

**Full operations app with a guarded customer assistant, confirm-first booking cards, and an audit log for every AI reply.**

An operations application for a fictional computer repair shop in Columbus, Ohio. Customers, technicians, front-desk staff, and a manager each work in their own view of the same live data. Customers can book repairs through the Brightbench Assistant, approve quotes, follow their repair with bench photos, and message their technician. All business details, people, and prices are fictional; no real repairs, payments, or data handling take place.

![Brightbench demo](https://raw.githubusercontent.com/Paul-Orlando/brightbench/main/docs/images/demo.gif)

**System design and capabilities**

Four-role operations: Customer, technician, front desk, and manager views with server-enforced permissions. Updates appear live across views: when a customer approves a quote, the technician's screen moves to In repair.

Grounded assistant: Prices come only from the shop's price list, and ready dates are calculated within shop hours. A server-side harness checks every reply and retries or withholds anything it cannot support.

Confirm-first actions: Anything that costs money or books time is presented as a card. Confirming creates exactly what the card shows, or nothing; drafts that are missing details are withheld until the customer provides them.

Audit log: A "Why did the assistant do that?" view records each reply with the rules it passed, the source of every figure, the model call, and its cost.

Domain logic includes quotes with repair-or-replace comparisons, a ready-date guarantee, mail-in shipping with simulated tracking, mobile visits, loaners, care plans, inventory, and manager reports.

**Evaluation and testing**

A 52-question evaluation, run three times, reached a 98.1% pass rate against a 95% target, with zero unsupported figures. A stub evaluation must catch every planted failure before changes ship, and two other models were compared against the selected model.

More than 1,700 automated tests, including Playwright browser journeys for four user types and axe-core accessibility checks at desktop and phone widths.

Cost controls include per-visitor, per-address, and site-wide AI limits, a daily AI budget, and a provider-level spending cap.

**Deployment:** Railway with separate staging and production environments, Docker, and GitHub Actions CI that must pass before each deployment.

[GitHub Repository](https://github.com/Paul-Orlando/brightbench) |&#x20;

[Live Demo](https://brightbench-production.up.railway.app)

**Stack:** Python · FastAPI · SQLite · JavaScript · OpenRouter · gpt-oss-120b · Cerebras · Playwright · axe-core · Docker · Railway · GitHub Actions

---

### Copperline — AI Trading-Practice Application

**Confirm-first trading assistant with server-side risk checks, grounding controls, and structured evaluation.**

A trading-practice application for a fictional brokerage. Each visitor receives a simulated $10,000 portfolio and can interact with Copper, an AI assistant that proposes trades through approval-based order cards. Prices and market activity are simulated; no real trading takes place.

**System design and capabilities**

Two-agent architecture: Copper handles trading interactions, while Copperline Support provides a separate, read-only support workflow.

Confirm-first actions: Proposed trades, orders, alerts, and watchlist changes are presented as cards. Server-side risk checks run before approval; the assistant cannot independently execute actions.

Grounding and data integrity: Prices, P&L, and percentages are checked against server-provided data. Unsupported figures are retried or withheld. Financial calculations come from server-side logic rather than model-generated arithmetic.

Trading logic: Market, limit, stop, and stop-limit orders; price alerts; simulated market events; portfolio analytics; and audit details explaining assistant decisions.

**Evaluation and testing**

A 63-question evaluation, run three times, measured both response quality and application state. Results improved from 89.2% to 98.9% across six versions, with zero unsupported figures in the final evaluation.

Approximately 450 unit and API tests and 54 Playwright browser tests. Accessibility checks reported zero axe-core violations across screens in both themes.

Cost controls include visitor and network rate limits, a daily AI budget, and a provider-level spending cap.

**Deployment:** Railway, Docker, GitHub Actions CI.

[GitHub Repository](https://github.com/Paul-Orlando/copperline) |&#x20;

[Live Demo](https://copperline-staging.up.railway.app)

**Stack:** Python · FastAPI · SQLite · JavaScript · OpenRouter · Cerebras · OpenAI SDK · Playwright · axe-core · Railway

---

### Gatewell Parts Desk — AI Operations Assistant

**Role-aware operations assistant with controlled data access, server-side grounding, and measured performance.**

An employee-facing application for a fictional auto-parts distributor with 11 warehouses. Customer service representatives, warehouse staff, supervisors, and managers use the assistant to check inventory, quote shipping, review support cases, and access operational analytics.

**System design and capabilities**

Role-based access: Four user roles with server-side permissions, data-scope restrictions, and redaction of sensitive cost, financial, and customer information.

Grounded responses: A server-side check prevents unsupported inventory figures, dates, and prices from reaching users. Rejected responses are discarded and retried.

Tool-based calculations: Totals and other operational figures are supplied by application tools rather than calculated by the model.

Decision support: Suggested warehouse transfers, reorder quantities, and product substitutions are presented as recommendations, not automatically executed actions.

Domain logic includes multi-carrier shipping quotes, currency conversion, import tax, stock-aware delivery estimates, and support handoff routing.

**Evaluation and testing**

A 50-question evaluation, run three times, improved the pass rate from 80% to 99%, with 97% refusal accuracy.

More than 200 automated tests, including permission checks and evaluation-answer verification.

**Deployment:** Railway with persistent storage, health checks, and security headers. All company and product data are fictional.

[GitHub Repository](https://github.com/Paul-Orlando/gatewell-parts-desk) |&#x20;

[Live Demo](https://web-production-25c5.up.railway.app)

**Stack:** Python · FastAPI · SQLite · JavaScript · Chart.js · OpenRouter · Gemini · Railway

---

### Prelegal — AI-Guided Legal Document Drafting

**AI-assisted document creation with validated tool calls, guarded support workflows, and document safety controls.**

A document-drafting application for a fictional Atlanta law firm. Users select from 11 standard agreement types, answer guided questions, and generate formatted contract documents. A separate AI support assistant provides help desk and attorney handoff options.

**System design and capabilities**

Field-validated tool calls: The interview assistant can update only approved agreement fields. Values are validated server-side against each agreement's defined structure.

Document integrity: Evaluation checks the information actually saved to the document, including corrections, dates, defaults, and missing values.

Guarded support: Handoffs and other interface actions are checked against the assistant's actual response before they are made available to users.

Document generation: Common Paper terms are assembled into structured agreements and exported to PDF and Word with numbered clauses, key terms, signature pages, and embedded fonts.

**Evaluation and testing**

A 45-question evaluation, run three times, improved the pass rate from 84% to 99%. Support handoffs improved to 63 of 63 correct.

171 automated tests, simulated user-testing rounds, and accessibility improvements that reduced identified axe-core violations from seven categories to zero.

**Safety controls:** Generated documents carry SAMPLE watermarks and not-for-use notices. The payment workflow is disabled in the public demo.

**Deployment:** Railway with health checks and security headers.

[GitHub Repository](https://github.com/Paul-Orlando/prelegal_document_app) |&#x20;

[Live Demo](https://prelegaldocumentapp-production.up.railway.app)

**Stack:** Node.js · Express · SQLite · JavaScript · OpenRouter · GPT-4o-mini · pdfkit · docx · axe-core · Railway

---

### Web Research Hub — Cited Research Reports

**Three-agent research pipeline with a custom MCP server and verified source citations.**

A research application that produces categorized reports from live web sources, with a source panel and export options for PDF, DOCX, and Markdown.

**System design and capabilities**

Three-agent pipeline: An LLM planner divides a research question into subtasks; a deterministic Python orchestrator runs searches and retrieves source material; an LLM summarizer produces the final report.

Custom MCP server: Search, page retrieval, and export tools are exposed through a separate MCP server using Streamable HTTP, API-key authentication, and rate limiting.

Verified citations: The model references numbered source IDs rather than generating URLs. The server maps each citation to the exact URL retrieved during research.

Citation guard: Invalid source IDs and unsupported links are rejected, retried, or marked as unverified.

**Evaluation and testing**

Three 45-run evaluations measured citation quality and system performance. Invented links decreased from five to zero, citation coverage improved from 69% to 84%, and 99% of 225 judged claims were supported by their cited sources.

Automated tests use mocked services and run through GitHub Actions CI.

**Deployment:** Next.js on Vercel, with the backend and MCP server on Railway.

[GitHub Repository — Application](https://github.com/Paul-Orlando/web-research-hub) |&#x20;

[MCP Server](https://github.com/Paul-Orlando/web-research-hub-mcp-server) |&#x20;

[Live Demo](https://web-research-hub.vercel.app)

**Stack:** Next.js · FastAPI · Python · OpenRouter · Gemini · Exa AI · FastMCP · pytest · GitHub Actions · Vercel · Railway

---

### Serverless Agentic AI Travel Agent

**AWS serverless application demonstrating multi-tool agent orchestration, memory, and RAG.**

A functional travel-agent application built with AWS services and the Strands SDK.

Agent framework: Strands SDK with Amazon Bedrock Nova Lite.

Conversation memory: S3-backed SessionManager for persistent conversation history.

Knowledge retrieval: Amazon Bedrock Knowledge Bases for retrieval-augmented generation.

Tool integration: Dynamic MCP tool loading.

API and authentication: API Gateway with Cognito OAuth2.

Infrastructure: AWS Lambda, API Gateway, S3, and Bedrock services.

[GitHub Repository](https://github.com/Paul-Orlando/serverless-agentic-ai-travel-agent)

**Stack:** Strands SDK · Amazon Bedrock · Lambda · API Gateway · Cognito · S3 · Knowledge Bases

---

## Additional Agent & Application Projects

A broader portfolio of agent patterns, application prototypes, and integrations:

| Project                            | Architecture / Focus              | Technologies                            |
| ---------------------------------- | --------------------------------- | --------------------------------------- |
| Food Chatbot App                   | Agentic RAG and cart workflow     | Next.js · FastAPI · ChromaDB · OpenAI   |
| AI Agent Team Supervisor           | Supervisor orchestration          | OpenAI Agents SDK · Next.js · FastAPI   |
| Data Analysis Agent                | Interactive data analysis         | Next.js · FastAPI · OpenRouter · Gemini |
| Pinecone Agentic Search MCP Server | Custom MCP server and agentic RAG | Node.js · TypeScript · Pinecone         |
| Web Research Hub MCP Server        | Search and research tools         | FastAPI · FastMCP · Exa AI              |

### Earlier Builds — Low-Code & Prototypes

Earlier experiments exploring agent orchestration, retrieval, and workflow design using low-code and custom-built tools.

AI Document Generator — LLM chain and quality gate using n8n and LangChain.

AI Agent Team — Supervisor orchestration using Flowise AgentFlows.

AI Food Chatbot — Agentic RAG and tool routing using Flowise and PostgreSQL.

AI Multi-Agent Content Pipeline — Sequential multi-agent content workflow using Flowise and FAISS.

AI Web Research Agent — Retrieval and web-scraping workflow using Flowise.

AI Research Assistant — Lightweight RAG application using Python and OpenAI.

Data Analysis Agent — Custom GPT with Python, Pandas, and Scikit-learn.

---

## Production-Oriented Engineering & Safeguards

These projects are portfolio applications and demonstrations, not claims of commercial production deployment. They are developed with attention to engineering practices that matter in production environments: security, reliability, data integrity, cost control, testing, and user oversight.

**Controlled tool access and permissions**

Application permissions are enforced server-side rather than relying on prompt instructions alone. Brightbench enforces four user roles on every request, and Gatewell applies role-based access, data-scope restrictions, and redaction before information reaches the model. MCP servers use API-key authentication and rate limiting.

**Grounding and data integrity**

Applications validate model responses against trusted application data. Brightbench accepts prices only from the shop's price list and dates only within shop hours, Copperline checks financial figures against server-side metrics, Gatewell verifies operational figures against tool results, and Web Research Hub maps citations to retrieved source IDs rather than allowing the model to generate links.

**Human oversight and action controls**

Copperline presents proposed actions for explicit user approval and applies server-side risk checks before changes are made. Brightbench confirm cards create exactly what the customer approved, and requests that need a person are routed to the front desk. Other applications distinguish recommendations from actions and keep sensitive operations under application control.

**Evaluation and automated testing**

Projects use structured evaluation sets with expected answers, repeated test runs, and measurable pass rates. Testing includes unit and API tests, browser automation, permission checks, state validation, simulated user walkthroughs, and accessibility audits.

**Security, privacy, and cost management**

Implementations include authentication where appropriate, session isolation, request limits, provider spending caps, application-level budgets, and deployment safeguards. Brightbench reads visitor addresses only from its hosting proxy, so rate limits cannot be bypassed with forged headers, and changes reach production only after passing CI and a staging deployment. Prelegal adds document watermarks, demo notices, and restrictions on simulated payment functionality.

**AWS and serverless architecture**

The travel-agent project demonstrates Cognito OAuth2 authentication, S3-backed session management, Bedrock knowledge retrieval, and Lambda-based serverless execution.

---

## Core Skills & Technologies

**Applied AI Development:** Agent design · Multi-agent orchestration · Tool calling · RAG · MCP server development · Prompt engineering · AI workflow automation · LLM evaluation · Model comparison · Grounding and citation verification

**Application Development:** Python · FastAPI · TypeScript · JavaScript · Next.js · Node.js · Express · SQLite · PostgreSQL · API integration · Full-stack application development

**Cloud & Deployment:** AWS Lambda · Amazon Bedrock · API Gateway · Cognito · S3 · Knowledge Bases · Docker · Railway · Vercel · GitHub Actions CI · Staging and production environments

**Testing & Safeguards:** Automated testing · Playwright · pytest · Role-based access · Server-side validation · Rate limiting · Cost controls · Human approval workflows · Accessibility testing

**Creative Technology:** Generative AI imagery · Flow · Prompt engineering · AI-assisted art direction · Commercial product visualization · 3D production · Visual quality assurance · Digital illustration

---

## Development Methodology

I use an end-to-end, deployment-oriented development process informed by the Forward Deployed Engineer approach: understand the problem, review requirements, plan the system, define measurable criteria, implement with safeguards, test, deploy, monitor, and improve.

AI-assisted development is part of this process, supported by direct implementation, iterative testing, application-level validation, and documented technical decisions. The emphasis is on functional systems, measurable results, and practical problem-solving rather than prototypes that are evaluated only by how their responses sound.

---

Open to collaboration on applied AI development, agent design, AI workflow architecture, serverless applications, generative AI production, and creative technology projects.
