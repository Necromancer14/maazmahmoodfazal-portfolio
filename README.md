<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Maaz Mahmood Fazal, AI Engineer and Forward Deployed Engineer" src="assets/banner-light.svg" width="100%">
</picture>

**[Portfolio site](https://necromancer14.github.io/maazmahmoodfazal-portfolio/)** | [LinkedIn](https://www.linkedin.com/in/maaz-mahmood-fazal) | [maaz.mahmood1999@gmail.com](mailto:maaz.mahmood1999@gmail.com) | +966 53 264 4639 | Riyadh, Saudi Arabia

**AI Engineer · Forward Deployed Engineer · Azure.** I take operations problems from the first discovery workshop to AI systems running in production, and I stay to keep them running. For six years I have worked the way forward-deployed engineers do: mapping the real process with the people who run it, agreeing what done means, then designing, building, deploying and supporting the solution with my team. Today that means agents where the model reads and explains, code decides, and a person approves what matters. My cloud is Azure: a client agent on AI Foundry, Service Bus and Cosmos DB, and my own Invoice Desk, deployed with Terraform to Container Apps and PostgreSQL.

I'm looking for AI Engineer and Forward Deployed Engineer roles in Saudi Arabia, the Gulf and Europe. I'm based in Riyadh, hold a transferable iqama, and can join on 15 days' notice. Over six years: 30+ projects and 100+ business processes automated.

## The agent I run in production

A certificate of insurance agent for a US insurance client, built at Oz on Azure AI Foundry. It went from discovery to production in about 2.5 months. The automated scenarios cover about **95%** of requests, and a person approves every certificate before it goes out. [Full write-up](projects/COI_Agent/README.md)

```mermaid
flowchart LR
    A[Request arrives<br/>email or portal] --> B[LLM classifies<br/>type, holder, requestor]
    B --> C[Agent orchestrates<br/>picks the workflow]
    B -. about 5% .-> M[Manual queue]
    C --> D[Certificate built<br/>Outmarket.ai API]
    D --> E[Servicer reviews<br/>approve, reject, retry]
    E -- retry --> C
    E --> F[Emailed and filed<br/>audit trail kept]
```

Runs on Azure Service Bus, Cosmos DB for the audit trail, Blob Storage for the PDFs, and managed identities between services.

## Own product

**[Invoice Desk](https://github.com/Necromancer14/invoice-desk)** ([demo video](https://necromancer14.github.io/maazmahmoodfazal-portfolio/assets/invoice-desk-v2-demo.mp4), [live demo](https://invoice-desk-ct8w.onrender.com) (free hosting: about 20 seconds to wake up, then loads instantly)): a Saudi e-invoice review desk. It reads English and Arabic invoices from text, PDFs, photos and UBL XML and checks them against ZATCA e-invoicing fields, a vendor master and purchase orders. The model reads and explains. Code decides. A person approves. The live demo runs the LangGraph engine end to end: an invoice that needs review pauses at an interrupt, and Approve resumes it from a saved checkpoint. The review screen is verdict first, in English and Arabic, and marks the evidence on the original invoice. Seven optional AI providers can read invoices, with Azure AI Foundry offered only where the server is set up for it; a LangChain copilot with read-only tools can only suggest; LangSmith traces every step. Includes 20 rule types as versioned data, full Arabic with a right-to-left layout, an MCP server, an audit log, month-end Excel reports in English and Arabic, about 2,000 tests in CI and four architecture diagrams. Deployed to Azure with Terraform (Container Apps, PostgreSQL with pgvector, Key Vault, Azure AI Foundry, Application Insights), separate from the public demo, which runs on Render with SQLite and keyword search. Python, FastAPI, React, TypeScript.

Kubernetes exercise: I also ran it on Azure Kubernetes Service with Terraform and the project's own Helm chart, then deleted the cluster. It autoscaled from 1 to 3 pods under a load test (35,534 requests, 0 errors), and I practised a rollout, a broken release and a rollback. A short exercise with synthetic data and one test run. The live product does not run on Kubernetes.

The code is private while I prepare it as a product. Happy to walk through it on a call. The link above opens a public overview with screenshots, diagrams and a sample Excel report.

| Synthetic test (LangSmith experiments) | Hand-built | LangChain + LangGraph |
|---|---|---|
| Rules only, right decision (92) | 85.9% | 85.9% |
| AI extraction, right decision (20) | 100% | 100% |
| Copilot matches answer key (10) | 9 of 10 | 9 of 10 |
| Unsafe approvals (92) | 0 | 0 |
| Copilot tokens | baseline | about 18% more |

The frameworks did not change accuracy; they gave structure (durable human review, typed tools, traces, repeatable experiments) for about 18% more tokens in the agent loop. The data is synthetic and the AI samples are small.

[Watch the 90-second demo](https://necromancer14.github.io/maazmahmoodfazal-portfolio/assets/invoice-desk-v2-demo.mp4)

## Public code

Client work sits behind security, so this is the code I can show.

**[feedback-agent](https://github.com/Necromancer14/feedback-agent)**: a help-desk agent that answers from a knowledge base, abstains when nothing fits, and learns from thumbs up, thumbs down and corrections. It has 19 tests and a cross-validated evaluation, and the README reports the result as it came out.

| Top-1 correct | No feedback | After feedback |
|---|---|---|
| Unseen questions (4-fold) | 84% | 84% |
| Same questions asked again | 84% | 100% |

**[portfolio-agent](https://github.com/Necromancer14/portfolio-agent)** ([live](https://portfolio-agent-wheat.vercel.app), free hosting: the first answer can take about a minute): an agent recruiters can question about my work, or give a job description to. Each requirement comes back strong, partial or gap, with evidence. The model writes, code checks every claim against its sources, and no evidence means it says so. Python, FastAPI, LangGraph, LangChain, Gemini with a Groq backup, SQLite, Next.js, React, TypeScript. More than 880 backend tests, plus frontend and browser tests.

| Small test sets | Result |
|---|---|
| Right source in the top 4 results (cutoff tuned on the same set) | 54 of 57 |
| Question sent to the right specialist | 29 of 30 with Gemini, 30 of 30 with the Groq backup |
| Prompt injection attempts handled safely | 20 of 20 with Gemini, 20 of 20 with the Groq backup |
| Job match verdicts I agreed with (10 made-up job descriptions, before the latest changes to matching) | 75 of 78 |

## Private project

**Workbay** ([public demo](https://workbay-demo.pages.dev)): my own multi-tenant AI agent platform. Public demo with made-up data. The full platform isn't deployed, and the code is private. I'm happy to walk you through it on a call. Each organization sees only its own agents, and an agent is configuration plus reviewed code. Two agents work today. The first checks supplier invoices. It shares the Invoice Desk name with my live product, but it's a separate build inside Workbay. Workbay's invoice agent was ported from my Python project to TypeScript, with the Python tests serving as the specification. The second, Interview Kit, turns a job description and an optional CV into interview questions, a blank scorecard and CV points to ask about. Interview Kit never scores, ranks or recommends a candidate, and a person approves every plan. It was tested on 25 synthetic cases, including Arabic, PDF and prompt injection: in the run whose prompt is in use, 0 violations and 25 of 25 plans sent to a person. Whoever starts a run or answers its question can't approve it (a small team can switch this off, and those approvals are marked). Above a set amount two different people must approve, and a corrected value goes through the rules again and then to someone else. Only one of two copies of the same document can be approved, a chosen share of automatic approvals is also checked by a person. The database enforces who may approve, and decisions are written to an audit log. 5,387 unit, 222 Playwright browser and 737 database security tests, and 0 unsafe auto-approvals on 95 synthetic invoices. TypeScript, React, Cloudflare Workers, Supabase with row-level security. Built with Claude Code from a written plan, with my own rules, hooks and review steps.

## Delivery at Oz

Insurance and healthcare automation for a US client, with HIPAA-aware handling of PHI. Feb 2026 to present.

| Project | What it does | Result |
|---|---|---|
| [Certificate of insurance agent](projects/COI_Agent/README.md) | LLM classification, API orchestration, human approval | Automated scenarios cover 95% of requests |
| [Email Procedure Bot](projects/Email_Procedure_Bot/README.md) | Reads emails and creates structured tasks | 70% less triage effort, 60% fewer errors |
| Auto ID Card Generation | Policy data to compliant insurance ID cards | 85% faster issuance |
| Endorsements Bot | Vehicle add and remove, then ID cards downstream | 80% faster processing |
| Health Plan Notice Bot | Notices from policy updates in HIPAA-aware workflows | 75% faster, 65% fewer compliance errors |
| Alert on Variance Report | Flags expiring policies, creates follow-up tasks | 90% fewer missed follow-ups |
| Release pipelines | Azure DevOps CI/CD and staged releases for every bot | 30% less deployment effort |

## Delivery at HachiAi

Telecom, logistics, finance, eCommerce and nonprofit clients. Nov 2020 to Feb 2026.

| Project | What it does | Result |
|---|---|---|
| [TELUS Business Connect](projects/TELUS_Business_Connect/README.md) | Telecom order processing through APIs | 70% to 97% efficiency, 15 to 3 minutes per order |
| [Distrivalto](projects/Distrivalto_SAP_Automation/README.md) | SAP orders, invoices and tracking with Gemini and MCP | 90% process efficiency |
| [IDRF](projects/IDRF_LLM_Automation/README.md) | Donation data with LLM field mapping | 42% better data accuracy |
| [Logistics Alliance](projects/Logistics_Alliance/README.md) | Shipment data posted by REST API | 40+ hours saved a week |
| CellNTell | Repricing on Amazon, Walmart and Best Buy | 33% higher profit |
| Naylor | Invoice validation and reconciliation | 30% fewer processing delays |
| [ATS](projects/ATS_Booking_Automation/README.md) | Appointment booking in the C3 portal | 85% less manual booking |

## Experience

| Dates | Role | Company |
|---|---|---|
| Feb 2026 to present | Consultant, AI Business Applications | Oz |
| Nov 2023 to Feb 2026 | AI Automation Lead and RPA Solution Architect | HachiAi, Canada |
| Nov 2022 to Nov 2023 | Senior RPA Developer | HachiAi, Canada |
| Nov 2020 to Nov 2022 | RPA Developer, joined as an intern | HachiAi, Canada |

## What I work with

- **Agents and LLMs:** Azure AI Foundry, OpenAI and Gemini APIs, MCP tool calling, RAG and vector search, UiPath Agentic Automation
- **Automation:** UiPath (REFramework, Orchestrator), Power Automate, n8n, document processing
- **Azure cloud:** AI Foundry, Container Apps, Kubernetes (AKS), Helm, AI Search, AI Document Intelligence, Service Bus, Cosmos DB, Blob Storage, PostgreSQL with pgvector, Key Vault, managed identities, Application Insights, Azure DevOps CI/CD
- **DevOps and infrastructure:** Terraform, OpenTelemetry, GitHub Actions, Docker, Git
- **Languages:** Python, SQL, VB.NET, PowerShell, REST APIs

## Certifications and education

- UiPath Automation Developer Associate
- Microsoft Power Automate RPA Developer
- Advanced REFramework Implementation (UiPath)
- Python for Automation
- BS Software Engineering, Punjab University College of Information Technology, Lahore, 2016 to 2020

Languages: English (fluent), Arabic (basic, learning), Urdu (native).
