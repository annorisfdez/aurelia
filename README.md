<div align="center">
  <a href="https://annorisfdez.github.io/aurelia/">
    <img src="./docs/media/logo.svg" alt="Aurelia AI Logo" width="220" />
  </a>

  <h1>AURELIA AI — Self-Hosted Enterprise AI Intelligence &amp; Business Automation Platform</h1>

  <p>
    <strong>A private, zero-telemetry enterprise AI platform combining citation-grounded RAG, 5-node visual agent workflows, a sovereign local CRM, a guardrailed MCP Server Hub, and multi-LLM routing across cloud APIs and local Ollama / LM Studio runtimes.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/aurelia/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Faurelia-0F766E?style=for-the-badge&labelColor=0B1115" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/aurelia">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Faurelia-F59E0B?style=for-the-badge&labelColor=0B1115" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Self--Hosted-3--Tier%20Stack-0F766E?style=for-the-badge&labelColor=0B1115" alt="Self-Hosted 3-Tier Stack" />
    <img src="https://img.shields.io/badge/RAG-Strict%20Citations-14B8A6?style=for-the-badge&labelColor=0B1115" alt="Strict Citation RAG" />
    <img src="https://img.shields.io/badge/MCP-Guardrailed%20Hub-F59E0B?style=for-the-badge&labelColor=0B1115" alt="MCP Server Hub" />
    <img src="https://img.shields.io/badge/Multi--LLM-Cloud%20%2B%20Local-0B1115?style=for-the-badge&color=E2E8F0" alt="Multi-LLM Routing" />
    <img src="https://img.shields.io/badge/Privacy-Zero%20Telemetry-10B981?style=for-the-badge&labelColor=0B1115" alt="Zero Telemetry" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/aurelia/">
    <img src="./docs/media/aurelia-preview.gif" alt="Aurelia AI live platform walkthrough preview" width="100%" />
  </a>
  <br />
  <sub><em>Live interactive UI showcase — <a href="https://annorisfdez.github.io/aurelia/">open the bilingual EN / ES demo</a>.</em></sub>
</div>

---

## What It Does

**Aurelia AI** (`v1.19.0`) is a self-hosted **enterprise AI intelligence and business automation platform** structured around a clean 3-tier architecture (`Frontend UI :3000`, `API / RAG / MCP Server :3001`, and `Document Collector :8888`). It ingests private PDFs, DOCX files, catalogs, and SOPs into vector storage for **strict-citation RAG answers**, orchestrates deterministic **5-node visual agent workflows**, manages leads inside a **sovereign local CRM**, connects external tools through a **guardrailed MCP Server Hub**, and routes prompts across **OpenAI, Anthropic, Gemini, Ollama, and LM Studio**.

---

## What Problem It Solves

Organizations adopting AI face a recurring dilemma: generic chatbots hallucinate pricing or policies, upload sensitive internal documents to third-party SaaS clouds, and execute external tool actions without human approval. **Aurelia AI** solves this by enforcing **similarity-threshold citation grounding**, keeping **embeddings, CRM records, and audit traces self-hosted**, and wrapping every MCP integration in explicit execution guardrails (**`Read-Only`**, **`Draft Only`**, or **`Scoped Write`**).

---

## Who It's For

- **Small and medium businesses (SMBs / PyMEs)** automating customer support, lead qualification, proposals, and appointment scheduling with full data ownership.
- **Agencies, clinics, automotive teams, e-commerce stores, and operations departments** running repeatable SOP-grounded workflows without per-seat SaaS lock-in.
- **AI engineers and platform architects** evaluating **strict-citation RAG**, **Model Context Protocol (MCP) guardrails**, and **multi-LLM cloud/local routing**.

---

## Key Features

- **Strict-Citation RAG Engine:** Parses PDFs, DOCX, Markdown, and SOP manuals via the Document Collector (`:8888`) into chunked embeddings with `documentId`, `page`, and `sectionHash`—refusing to fabricate answers below similarity thresholds.
- **5-Node Visual Agent Workflows:** Replaces unpredictable open-ended loops with auditable deterministic chains: `Trigger → Vector Retrieval → LLM Reasoning → Tool/MCP Action → Structured Output / CRM`.
- **Sovereign Local CRM & Sales Pipeline:** Qualifies inbound leads, scores urgency, drafts proposals from indexed catalogs, and tracks pipeline stages locally with zero telemetry.
- **MCP Server Hub with Explicit Guardrails:** Enforces per-tool execution policies—**`Read-Only`** (safe queries), **`Draft Only`** (human approval queue), and **`Scoped Write`** (schema-validated audited mutations).
- **Multi-LLM Cloud & Air-Gapped Routing:** Routes tasks across **OpenAI**, **Anthropic**, **Gemini**, or 100% local **Ollama (`:11434`)** and **LM Studio (`:1234`)** instances.
- **Bilingual EN / ES Interactive Showcase:** Live GitHub Pages preview includes 24 business automation presets spanning sales, support, clinics, and operations with instant English/Spanish switching.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Tier 1 — Frontend UI** | Interactive Web Workspace (`:3000`, bilingual EN / ES, chat, workflows, CRM) |
| **Tier 2 — Orchestration Server** | Node.js API / RAG / MCP Server (`:3001`, Multi-LLM router & guardrails) |
| **Tier 3 — Ingestion Service** | Document Collector (`:8888`, PDF / DOCX / SOP chunking & hashing) |
| **Vector & Local Persistence** | LanceDB / Qdrant / pgvector + local SQLite CRM & audit store |
| **LLM Providers** | OpenAI, Anthropic, Gemini, Ollama (`:11434`), LM Studio (`:1234`) |
| **Interactive Preview Hosting** | GitHub Pages (`gh-pages` branch, zero-telemetry static demo) |

---

## Live Demo

Explore the live interactive workspace here: **[https://annorisfdez.github.io/aurelia/](https://annorisfdez.github.io/aurelia/)**

**What to try:**
1. Switch between **English and Spanish (EN / ES)** and explore the **24 real-world business presets** across sales, support, clinics, and operations.
2. Inspect the **AI Chat & Strict-Citation RAG** view to see grounded document citations alongside confidence context.
3. Walk through the **5-Node Visual Workflow Builder**, **MCP Agents Registry**, and **Sovereign Local CRM** lead modal to preview the full automation flow.

---

## How to Install & Run Locally

### Option 1 — Run the deployed interactive UI preview locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/aurelia.git
cd aurelia
npx serve .
```

### Option 2 — Full 3-tier self-hosted bare-metal deployment

When running the full self-hosted backend (`Frontend :3000`, `API / RAG / MCP Server :3001`, `Document Collector :8888`) without Docker, follow the complete step-by-step host requirements and process supervision guide in **[`BARE_METAL.md`](./BARE_METAL.md)**.

---

## Key Screenshots

### Live Production Interface

| Overview & Mission Composer (`ui-overview.png`) | AI Chat & Strict-Citation RAG (`ui-chat-rag.png`) |
| :---: | :---: |
| <img src="./docs/media/ui-overview.png" alt="Aurelia AI Overview and Composer" width="430" /> | <img src="./docs/media/ui-chat-rag.png" alt="Aurelia AI Chat and Strict-Citation RAG" width="430" /> |

| Sovereign Local CRM & Sales Pipeline (`ui-crm-sales.png`) | Visual 5-Node Agent Workflows (`ui-workflows.png`) |
| :---: | :---: |
| <img src="./docs/media/ui-crm-sales.png" alt="Aurelia AI Local CRM and Sales Pipeline" width="430" /> | <img src="./docs/media/ui-workflows.png" alt="Aurelia AI Visual 5-Node Workflows" width="430" /> |

### Walkthrough Screens

| Welcome Showcase (`01-welcome-showcase.png`) | Command Overview (`02-command-overview.png`) |
| :---: | :---: |
| <img src="./docs/screenshots/01-welcome-showcase.png" alt="Aurelia AI Welcome Showcase" width="430" /> | <img src="./docs/screenshots/02-command-overview.png" alt="Aurelia AI Command Overview" width="430" /> |

| Agents & MCP Registry (`05-agents-mcp-registry.png`) | Connections & Models (`07-connections-models.png`) |
| :---: | :---: |
| <img src="./docs/screenshots/05-agents-mcp-registry.png" alt="Aurelia AI Agents and MCP Registry" width="430" /> | <img src="./docs/screenshots/07-connections-models.png" alt="Aurelia AI Connections and Models" width="430" /> |

<div align="center">
  <p><strong>Mobile Responsive View (<code>08-mobile-responsive.png</code>)</strong></p>
  <img src="./docs/screenshots/08-mobile-responsive.png" alt="Aurelia AI Mobile Responsive View" width="280" />
</div>

### Architectural Visuals

| Platform Hero (`hero-aurelia.png`) | Self-Hosted Privacy Vault (`selfhost-vault.png`) |
| :---: | :---: |
| <img src="./docs/media/hero-aurelia.png" alt="Aurelia AI Platform Hero" width="430" /> | <img src="./docs/media/selfhost-vault.png" alt="Aurelia AI Self-Hosted Vault" width="430" /> |

---

## What I Learned Building It

- **Designing hallucination-resistant RAG:** Enforcing citation metadata (`documentId`, `page`, `sectionHash`) and explicit refusal thresholds turns document chat from a novelty into a dependable operational tool.
- **Guardrailing agent side effects:** Categorizing every MCP tool as `Read-Only`, `Draft Only`, or `Scoped Write` gives business operators clear trust boundaries before automating CRM or calendar updates.
- **Clean 3-tier separation:** Isolating heavy PDF/DOCX parsing (`:8888`) from API/MCP orchestration (`:3001`) and UI (`:3000`) simplifies resource tuning and air-gapped local deployments.
- **Provider-agnostic routing:** Abstracting OpenAI, Anthropic, Gemini, Ollama, and LM Studio behind one routing layer lets teams balance cost, latency, and privacy per workflow.

---

## Project Status & Future Improvements

**Current status:** `v1.19.0` showcase live on GitHub Pages with full bilingual EN / ES workflows, architectural documentation in [`BARE_METAL.md`](./BARE_METAL.md), and captured UI galleries under `./docs/media/` and `./docs/screenshots/`.

**Planned improvements:**
- Expanded **evaluation harness** measuring citation precision and refusal accuracy across business document suites.
- Additional **pre-built MCP connector packs** with default `Draft Only` approval templates.
- Granular **role-based approval queues** for multi-operator teams sharing a single self-hosted vault.
- Deeper **workflow latency and token cost telemetry** displayed per node inside the visual builder.
