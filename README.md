<div align="center">

# Qaiser Mehmood

### Principal AI & Enterprise .NET Architect · Published Author · Founder of 92 Logics

**21+ years architecting mission-critical enterprise systems for teams like Walmart, The New York Times, and Moore Belgium. Today I build production Agentic AI, MCP servers, LLM security gateways, and automated .NET 10 modernization pipelines.**

*Build things that matter. Open source what you can. Label maturity honestly.*

<br />

[![Book Consultation](https://img.shields.io/badge/Book_Consultation-1%3A1_Session_%28First_15m_Free%29-10B981?style=for-the-badge&logo=codementor&logoColor=white)](https://www.codementor.io/@qaisermughal)
[![Hire Me on Upwork](https://img.shields.io/badge/Hire_Me-Upwork_100%25_JSS-14A800?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~018378ac4612fbc3d6)
[![Hire a Team](https://img.shields.io/badge/Hire_a_Team-92_Logics_%2848h_Kickoff%29-4F46E5?style=for-the-badge&logo=rocket&logoColor=white)](https://www.92logics.com/contact-us/)
[![Website](https://img.shields.io/badge/Website-qaisermehmood.info-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.qaisermehmood.info)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge)](https://pk.linkedin.com/in/qaisermehmood)

<br />

![21+ Years Enterprise Architecture](https://img.shields.io/badge/21%2B_Years-Enterprise_Architecture-1E293B?style=flat-square)
![Upwork 100% JSS | 56+ Projects](https://img.shields.io/badge/Upwork-100%25_JSS_%7C_56%2B_Projects-14A800?style=flat-square)
![Codementor 5.0★ Mentor](https://img.shields.io/badge/Codementor-5.0%E2%98%85_Mentor-003648?style=flat-square)
![Author 6+ AI & .NET Books](https://img.shields.io/badge/Author-6%2B_AI_%26_.NET_Books-7C3AED?style=flat-square)
![Available for Hire](https://img.shields.io/badge/Status-Available_for_Hire-brightgreen?style=flat-square)
[![GitHub followers](https://img.shields.io/github/followers/qmmughal?style=flat-square&logo=github&color=0d1117)](https://github.com/qmmughal?tab=followers)

</div>

---

## 💼 Hire Me & Book a Consultation

| Engagement Path | Best For | Action |
| :--- | :--- | :--- |
| **⚡ 1:1 Architecture & Live Debugging Consultation** | Stuck on AI agents, MCP servers, RAG evals, Claude Code workflows, or Blazor/.NET performance? Hands-on root-cause session *(first 15 mins free on Codementor)*. | **[Book a Consultation →](https://www.codementor.io/@qaisermughal)** |
| **🎯 Principal Architect / Direct Contract** | Production Agentic AI systems, LLM security/observability gateways, ASP.NET Zero / ABP / .NET 10 upgrades, and Claude Code review workflows *(100% Upwork JSS · 56+ Top-Rated projects)*. | **[Hire on Upwork →](https://www.upwork.com/freelancers/~018378ac4612fbc3d6)** · **[Direct Inquiry →](https://www.qaisermehmood.info)** |
| **🚀 Dedicated Enterprise .NET & AI Squad** | Modernization & embedded senior .NET / Python / AI engineers via **92 Logics** (27 engineers · first commit in 48 hours · Jira/Slack transparency · EU/AU/US overlap). | **[Schedule Scoping Call →](https://www.92logics.com/contact-us/)** |

> **Anthropic Certified (2026):** Building with Claude API · Model Context Protocol · Agent Skills · Sub-Agents · **Shipped Software:** [CASE-STUDIES.md](CASE-STUDIES.md)

---

## 🧭 Public Repository Directory (28 Repos by Trending Category)

<div align="center">

[🤖 Agentic AI & Modernization](#agentic-ai) · [📡 LLMOps, Observability & FinOps](#llmops) · [🔌 MCP Servers & Claude Code Skills](#mcp-skills) · [🛡️ AI Security & Cyber Defense](#ai-security) · [🏢 Enterprise .NET 10, Blazor & SQL](#enterprise-dotnet) · [🧰 Local-First Ops & Apps](#local-first-apps) · [📚 Books & System Design](#books) · [🏷️ Top-Talent Search Tags](#talent-tags)

</div>

<a id="agentic-ai"></a>
### 🤖 Agentic AI & Autonomous Modernization

| Repository | What It Solves | Proof & Links | Stack |
| :--- | :--- | :--- | :--- |
| **[upgradepilot-core](https://github.com/qmmughal/upgradepilot-core)** | 20-agent Roslyn AST & codemod upgrade pipeline for ASP.NET Zero, ABP, .NET, React & Next.js without silently overwriting custom code | `19/20 agents · 179 tests · Apache-2.0` · [Website](https://upgradepilot.ai/) | `C#` `.NET 10` `Roslyn` `React` `Next.js` `MCP` |
| **[dotnet-agent-framework](https://github.com/qmmughal/dotnet-agent-framework)** | Lightweight, idiomatic C# multi-agent orchestration, tool calling & RAG workflows (OpenAI, Semantic Kernel, Ollama) | `12★ · 2 forks · MIT · NuGet-ready` | `C#` `.NET 8/9` `RAG` `Semantic Kernel` |
| **[legacy-dotnet-modernization-ai](https://github.com/qmmughal/legacy-dotnet-modernization-ai)** | End-to-end blueprint migrating .NET Framework 4.8 (Web Forms/WCF/EF6) → .NET 10 Blazor + CoreWCF + YARP strangler-fig using AI agent contracts | `614 golden-master tests · BenchmarkDotNet · MIT` · [Book](https://mughalicious404.gumroad.com/l/modernizing-legacy-dotnet) | `C#` `.NET 10` `Blazor` `CoreWCF` `YARP` |

<details>
<summary><strong>Deep Dive: UpgradePilot — Architecture & Honest Maturity</strong></summary>

**Status:** 19/20 agents implemented, 179 tests passing. Every agent runs real toolchains (`dotnet build` / `dotnet test` / `dotnet ef` / `npm install` / `npm run build`), real `git` / `gh` operations, real Roslyn AST diff/merge, verified `react-codemod` / `@next/codemod` transforms, and NuGet/npm vulnerability scans. Open-core — this repo is Apache-2.0; the hosted multi-tenant product is closed-source.

| Pain | Direction |
| :--- | :--- |
| Manual framework upgrades take weeks and risk breaking custom code | Roslyn-based semantic three-way merge: auto-propagates safe template changes, flags everything else as an explicit conflict |
| AI code tools that rewrite everything and hope | Every agent returns a confidence score and citations — nothing overwrites without evidence |
| Mixed .NET + React/Next.js repos need coordinated upgrades, not two disconnected runs | Backend upgrades and validates first, then the frontend runs through the same real pipeline |
| No visibility into what an upgrade actually changed | Real build/test/security validation, then a generated PR with the full upgrade report |

</details>

---

<a id="llmops"></a>
### 📡 LLMOps, Observability & AI FinOps

| Repository | What It Solves | Proof & Links | Stack |
| :--- | :--- | :--- | :--- |
| **[AgentWire](https://github.com/qmmughal/AgentWire)** | OpenTelemetry + Wireshark + Cloudflare for AI Agents, LLMs & MCP: trace ingest, replay engine, prompt-injection & Luhn PII scanner, JWT RBAC, OIDC + SAML 2.0 SSO, audit logs & cost analytics | `6★ · 3 forks · 57 tests · 100% FOSS Apache-2.0` | `C#` `.NET 10` `ASP.NET Core` `OIDC` `SAML2` |
| **[costwire](https://github.com/qmmughal/costwire)** | One-container, drop-in OpenAI-compatible proxy for OpenAI, Anthropic & Ollama showing real-time AI spend (sibling to AgentWire) | `16 tests · 100% Free · Apache-2.0` | `TypeScript` `Node.js` `Docker` |
| **[smart-slm-router](https://github.com/qmmughal/smart-slm-router)** | Sub-15ms local prompt complexity classifier & fallback proxy routing simple queries to SLMs (Ollama/mini) and escalating complex prompts to frontier models — cutting API spend up to 80% | `SSE streaming · /metrics · MIT` | `Python` `FastAPI` `OpenAI` `Ollama` |
| **[langchain-supabase-ingestor](https://github.com/qmmughal/langchain-supabase-ingestor)** | Privacy-first RAG ingestion: REST → LangChain + local Ollama → Supabase `pgvector` & Realtime alerts with Next.js dashboard | `2★ · Docker Compose · MIT` | `Python` `LangChain` `Supabase` `pgvector` `Ollama` `Next.js` |

<details>
<summary><strong>Deep Dive: AgentWire — Live Capabilities & Honest Caveats</strong></summary>

**Status:** 100% Free & Open Source (Apache-2.0), 57 automated tests. Working ASP.NET Core API (SQLite/EF Core, real migrations) with trace ingestion, regex + Luhn security scanner, live replay against any OpenAI-compatible provider, JWT-claims RBAC, and real OIDC + SAML 2.0 SSO.  
**Honest caveat:** SAML is verified via hand-signed test assertions against a local fake IdP (not a live Okta/Entra/Keycloak tenant); one self-hosted instance currently supports one organization + one upstream IdP; distributed ClickHouse/PostgreSQL/Redis scale-out remains on the [roadmap](https://github.com/qmmughal/AgentWire/blob/main/docs/roadmap.md).

| Pain | AgentWire Capability | Status |
| :--- | :--- | :--- |
| 💸 Unattributed LLM spend | **Cost Intelligence** — cost rollups by model | ✅ live |
| 🌫️ Opaque agent traces | **Packet Inspector** — trace ingest, packet list & replay | ✅ live |
| 🔓 Prompt injection & PII leaks | **Security Scanner** — regex + Luhn-checked PII, inline on ingest/replay | ✅ live |
| 🏢 Multi-tenant compliance | **Governance** — RBAC, SSO (OIDC + SAML), immutable audit log | ✅ live |

</details>

---

<a id="mcp-skills"></a>
### 🔌 Model Context Protocol (MCP) & Claude Code Skills

| Repository | What It Solves | Proof & Links | Stack |
| :--- | :--- | :--- | :--- |
| **[titan-email-mcp](https://github.com/qmmughal/titan-email-mcp)** | Connects Claude & MCP clients to Titan Email (incl. GoDaddy-resold mailboxes) over IMAP/SMTP with 10 tools, `test_connection` diagnostics & `TITAN_ALLOW_SEND` safety gate | `v1.0.5 · npm & Official MCP Registry · MIT` · [npm](https://www.npmjs.com/package/titan-email-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.qmmughal/titan-email-mcp) · [Smithery](https://smithery.ai/servers/qmmughal/titan-email-mcp) | `TypeScript` `MCP` `Node.js` `IMAP/SMTP` |
| **[tarigrisurgical-mcp-server](https://github.com/qmmughal/tarigrisurgical-mcp-server)** | B2B wholesale catalog MCP server letting Claude search surgical instruments, price quantities & draft inquiries over stdio/HTTP | `24 protocol tests · MCP Inspector verified · MIT` · [Live Endpoint](https://tarigri-surgical-mcp-server.vercel.app) | `TypeScript` `MCP` `Vercel` |
| **[mcp-server-template](https://github.com/qmmughal/mcp-server-template)** | Enterprise-grade TypeScript starter for production MCP servers with Zod validation, Vitest, esbuild & Pino structured logs | `4★ · 1 fork · MIT` | `TypeScript` `MCP` `Zod` `Vitest` `Pino` |
| **[aspnetzero-blazor-telerik.skill](https://github.com/qmmughal/aspnetzero-blazor-telerik.skill)** | Claude Code Agent Skill for grafting & reviewing Blazor + Telerik UI into ASP.NET Zero / ABP (.NET 10+, circuit DI, UoW, Metronic seams) | `2★ · MIT` | `Claude Code` `C#` `Blazor` `Telerik` `ABP` |
| **[blazor-crud-standards.skill](https://github.com/qmmughal/blazor-crud-standards.skill)** | Claude Code Agent Skill scaffolding & reviewing Blazor CRUD interfaces (Web App, Server, WASM, Hybrid) against official Microsoft patterns | `2★ · MIT` | `Claude Code` `Blazor` `.NET` `EF Core` |

<details>
<summary><strong>Deep Dive: Titan Email MCP — Registry Listing & GoDaddy End-to-End Verification</strong></summary>

Titan Email has no public REST API, so `titan-email-mcp` (`npx titan-email-mcp`) speaks directly to IMAP/SMTP endpoints across 10 focused tools (list/search/read/send/reply/draft/move/flag + `test_connection`). Every tool registers unconditionally so directory crawlers can introspect capabilities without credentials. Built-in provider presets allow GoDaddy-resold Titan mailboxes to work with a single env var — tested end-to-end against a live GoDaddy-hosted mailbox, with sending safely gated behind `TITAN_ALLOW_SEND`.

[![Titan Email MCP server](https://mcprush.com/badge/titan-email-mcp/card.svg)](https://mcprush.com/to/titan-email-mcp?ref=badge)

</details>

---

<a id="ai-security"></a>
### 🛡️ AI Security, Privacy & Cyber Defense

| Repository | What It Solves | Proof & Links | Stack |
| :--- | :--- | :--- | :--- |
| **[egressveil](https://github.com/qmmughal/egressveil)** | Local-first privacy & DLP gateway for AI coding agents (Claude Code, Aider, OpenAI/Anthropic SDKs): blocks or redacts secrets, PII & internal hostnames before traffic leaves `localhost` (`egressveil run -- claude`) | `v0.7.0 on PyPI · 318+ tests · OpenSSF Scorecard · MIT` · [PyPI](https://pypi.org/project/egressveil/) · [Security Design](https://github.com/qmmughal/egressveil/blob/main/docs/security-design.md) | `Python` `aiohttp` `DLP` `Claude Code` |
| **[secure-by-default-dotnet-agents](https://github.com/qmmughal/secure-by-default-dotnet-agents)** | Chapter-by-chapter defense suite for .NET 10 AI agents & MCP servers: quarantine, taint-tracked memory, audience-checked JWTs & step-up scopes, 14-attack red-team release gate & CycloneDX/SPDX SBOMs | `231 tests · 14-attack red-team corpus · MIT` *(Book companion)* | `C#` `.NET 10` `MCP` `Blazor` `SBOM` |
| **[iisguard](https://github.com/qmmughal/iisguard)** | Stdlib-only Python web-server defense toolkit: audit, detect password spraying/scanners, block & share WAF rules across IIS, nginx, Apache & PHP (dry-run by default) | `Zero external deps · CISA KEV aware · MIT` | `Python` `IIS` `nginx` `Apache` `WAF` |

<details>
<summary><strong>Deep Dive: EgressVeil — Verification & Security Boundaries</strong></summary>

`pipx install egressveil` ships a loopback-only gateway for the Anthropic Messages API and OpenAI-compatible APIs with policy packs, digest-based allowlists, fail-closed inspection, CI across Python 3.11–3.14 (Windows/Linux/macOS), and signed release provenance. Verified against live APIs (with dummy keys) using Claude Code, Aider, and official OpenAI/Anthropic SDKs.  
**Honest caveats:** detection is heuristic; it inspects only API traffic routed through the gateway (not shell, web, or MCP traffic); Cursor cannot be protected locally because it sends model requests from its own servers; OpenClaw setup is documented but not yet verified end-to-end.

</details>

---

<a id="enterprise-dotnet"></a>
### 🏢 Enterprise .NET 10, Blazor & SQL Server Resilience

| Repository | What It Solves | Proof & Links | Stack |
| :--- | :--- | :--- | :--- |
| **[enterprise-starter-kit-v2](https://github.com/qmmughal/enterprise-starter-kit-v2)** | Preferred .NET 10 production starter: Clean Architecture, CQRS, MediatR, Transactional Outbox, ABP Framework 10.4 & Docker | `4★ · 1 fork · MIT` | `C#` `.NET 10` `ABP` `MediatR` `Docker` |
| **[enterprise-starter-kit](https://github.com/qmmughal/enterprise-starter-kit)** | .NET 8 LTS track with the same Clean Architecture, CQRS, Outbox, PostgreSQL & Redis patterns for LTS teams | `4★ · MIT` | `C#` `.NET 8` `ABP` `PostgreSQL` `Redis` |
| **[sql-recyclebin](https://github.com/qmmughal/sql-recyclebin)** | Recycle bin for SQL Server: undo accidental `DELETE`/`UPDATE` in one command with no restore & zero downtime (JSON trigger capture + 13 PowerShell cmdlets) | `SQL Server 2017+ · Source-available` · [Site & Pricing](https://sqlrecyclebin.com) · [PowerShell Gallery](https://www.powershellgallery.com/packages/SqlRecycleBin) | `T-SQL` `SQL Server` `PowerShell` |
| **[ckeditor5-blazor](https://github.com/qmmughal/ckeditor5-blazor)** | Ready-to-use CKEditor 5 WYSIWYG editor + custom upload adapter for Blazor Server & WebAssembly | `19★ · 3 forks · MIT` *(most-starred)* | `Blazor` `CKEditor5` `JavaScript` |
| **[blazor-into-asp-net-core](https://github.com/qmmughal/blazor-into-asp-net-core)** | Guide & boilerplate for embedding Blazor Server UI incrementally into existing ASP.NET Core / MVC apps | `5★ · 1 fork · MIT` | `C#` `ASP.NET Core` `Blazor` |
| **[filestack-blazor](https://github.com/qmmughal/filestack-blazor)** | Secure Filestack file uploads for Blazor with policy/signature generation and auth | `5★ · 1 fork · MIT` | `Blazor` `C#` `JavaScript` |
| **[blazor-pdf-generator](https://github.com/qmmughal/blazor-pdf-generator)** | Dynamic styled PDF generation in Blazor Server & WASM via PdfSharp & MigraDoc | `4★ · 2 forks · MIT` | `Blazor` `C#` `PdfSharp` `MigraDoc` |

---

<a id="local-first-apps"></a>
### 🧰 Local-First Network Ops, Automation & Mobile

| Repository | What It Solves | Proof & Links | Stack |
| :--- | :--- | :--- | :--- |
| **[internet-monitor](https://github.com/qmmughal/internet-monitor)** | Local-first network monitor & home-network security scanner: per-app bandwidth, Wi-Fi analyzer, device discovery, open-port/UPnP audits, ISP outage black box, Prometheus & Home Assistant/MQTT | `v2.0.0 · 3★ · 2 forks · MIT` · [Website](https://qmmughal.github.io/internet-monitor/) · [Live Demo](https://qmmughal.github.io/internet-monitor/demo/) | `Python` `JavaScript` `WinRT` `Prometheus` `MQTT` |
| **[media-qa-bot](https://github.com/qmmughal/media-qa-bot)** | Read-only AdTech reconciliation bot comparing Asana (source of truth) against Google Ads & Meta to catch budget/date errors before spend leaks | `2★ · MIT` | `TypeScript` `Asana` `Google Ads` `Meta` |
| **[car-maintenance](https://github.com/qmmughal/car-maintenance)** | Cross-platform native .NET MAUI iOS/Android reference app for tracking oil changes and service schedules | `3★ · MIT` | `C#` `.NET MAUI` `iOS` `Android` |

<details>
<summary><strong>Deep Dive: Internet Monitor v2.0.0 — Evidence-Tagged Telemetry & OS Maturity</strong></summary>

Built around strict telemetry honesty: every metric is explicitly tagged *measured*, *estimated*, or *simulated* — missing readings are never invented. Includes per-app data usage on Windows without admin rights (via WinRT records), a staged connection troubleshooter (`link → router → DNS → HTTPS → latency`), UPnP/open-port security scans, ISP outage black box reports, and optional redacted Claude/local-LLM explanations.  
**Honest maturity:** CI-tested across Windows, Linux, and macOS; verified on real Windows 11 hardware over Ethernet and Wi-Fi (Linux/macOS run on captured OS output fixtures in CI). See [Usage Guide](https://github.com/qmmughal/internet-monitor/blob/main/docs/USAGE.md) & [OS Capabilities](https://github.com/qmmughal/internet-monitor/blob/main/docs/CAPABILITIES.md).

</details>

---

<a id="books"></a>
### 📚 AI System Design & Published Engineering Books

- **[ai-system-design-primer](https://github.com/qmmughal/ai-system-design-primer)** — Living 125-page book + repository for engineers shipping production LLM features, studying real failure postmortems (`mechanism → detection → fix → eval`), and preparing for 18+ AI system design interviews. `v1.0.0 · CC BY-SA 4.0 / MIT` · **[Read PDF →](https://raw.githubusercontent.com/qmmughal/ai-system-design-primer/main/book/The-AI-System-Design-Primer.pdf)**

| Published Title | Focus | Link & Companion Code |
| :--- | :--- | :--- |
| **Building AI Agents with C# and .NET** | Designing, tooling, and orchestrating AI agents in C# on .NET | [Amazon →](https://www.amazon.com/dp/B0HR12GJ3W) |
| **Building AI Agents with Python** | Production agent patterns and workflows in Python | [Amazon →](https://www.amazon.com/dp/B0HR1SQCXL) |
| **Evaluating and Shipping AI Agents** | Testing, evaluation harnesses, and operations for agent systems | [Amazon →](https://www.amazon.com/dp/B0HRRP265M) |
| **Local vs Cloud LLMs for Business** | Architectural cost, latency, and privacy trade-offs | [Amazon →](https://www.amazon.com/dp/B0HRRTZCYJ) |
| **Sovereign AI vs Cloud AI vs Offline AI** | Deployment models for control, privacy, and connectivity | [Amazon →](https://www.amazon.com/dp/B0HSL5SXZ4) |
| **Modernizing Legacy .NET with AI Agents** | Migrating .NET Framework 4.8 systems to .NET 10 with AI agents | [Gumroad →](https://mughalicious404.gumroad.com/l/modernizing-legacy-dotnet) · [Companion Repo](https://github.com/qmmughal/legacy-dotnet-modernization-ai) |
| **Secure by Default: Defending .NET AI Agents, MCP Servers and APIs** *(2026)* | Defense-in-depth for .NET 10 AI agents, MCP servers, and red-team gates | [Companion Repo](https://github.com/qmmughal/secure-by-default-dotnet-agents) |

---

> **Also public (Meta & Upstream OSS):** [`qmmughal`](https://github.com/qmmughal/qmmughal) (profile configuration & [`CASE-STUDIES.md`](CASE-STUDIES.md) · `3★`) · [`aspnetboilerplate`](https://github.com/qmmughal/aspnetboilerplate) (upstream OSS fork · `2★`)

---

## ⚙️ Core Tech Stack

**AI, Agents & Protocols**  
![Anthropic Claude](https://img.shields.io/badge/Claude_%2F_Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-0F172A?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Semantic Kernel](https://img.shields.io/badge/Semantic_Kernel-512BD4?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge)

**Enterprise Backend & UI**  
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge)
![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=for-the-badge&logo=blazor&logoColor=white)
![ABP Framework](https://img.shields.io/badge/ABP_Framework-1B2A4A?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

**Data, Cloud & Security**  
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
![SQL Server](https://img.shields.io/badge/SQL_Server_%2F_T--SQL-CC2927?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white)

---

## 📊 GitHub Activity

<div align="center">

<a href="https://github.com/qmmughal">
  <img height="165" src="https://github-readme-stats-anuraghazra1.vercel.app/api?username=qmmughal&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&cache_seconds=86400" alt="Qaiser Mehmood GitHub Stats" />
</a>
<a href="https://github.com/qmmughal">
  <img height="165" src="https://github-readme-stats-anuraghazra1.vercel.app/api/top-langs/?username=qmmughal&layout=compact&theme=tokyonight&hide_border=true&cache_seconds=86400" alt="Qaiser Mehmood Top Languages" />
</a>

</div>

---

<a id="talent-tags"></a>
## 🏷️ Top-Talent Search & Recruiter Tags

- **Executive & Principal Roles:** `Principal Software Architect` · `Enterprise AI Architect` · `Staff .NET Architect` · `AI Engineering Lead` · `Fractional CTO` · `Legacy Modernization Architect` · `MCP & Agentic Systems Consultant` · `Technical Mentor` · `Published Technical Author`
- **Trending AI & Agentic Keywords:** `#agentic-ai` `#ai-agents` `#multi-agent-systems` `#model-context-protocol` `#mcp-server` `#claude-code` `#claude-agent-sdk` `#openai-agents-sdk` `#langgraph` `#langchain` `#semantic-kernel` `#rag` `#pgvector` `#llmops` `#ai-observability` `#ai-security` `#prompt-injection-defense` `#llm-dlp` `#ai-finops` `#slm-routing` `#local-first-ai` `#sovereign-ai` `#ollama` `#ai-evals`
- **Enterprise .NET, Web & Cloud Keywords:** `#dotnet` `#dotnet-10` `#csharp` `#aspnet-core` `#blazor` `#blazor-server` `#blazor-wasm` `#abp-framework` `#aspnet-zero` `#roslyn` `#clean-architecture` `#cqrs` `#ddd` `#mediatr` `#ef-core` `#yarp` `#corewcf` `#sql-server` `#postgresql` `#redis` `#azure` `#azure-ai-foundry` `#docker` `#python` `#fastapi` `#typescript` `#react` `#nextjs`
- **Engagement & Availability:** `#available-for-hire` `#top-talent` `#contract-architect` `#enterprise-consulting` `#book-consultation` `#1-on-1-mentorship` `#staff-augmentation` `#remote-global` `#us-eu-au-gcc`

---

<div align="center">

### Ready to Ship Production AI or Modernize Enterprise .NET?

[![Book Consultation](https://img.shields.io/badge/Book_Consultation-1%3A1_Session_%28First_15m_Free%29-10B981?style=for-the-badge&logo=codementor&logoColor=white)](https://www.codementor.io/@qaisermughal)
[![Hire Me on Upwork](https://img.shields.io/badge/Hire_Me-Upwork_100%25_JSS-14A800?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~018378ac4612fbc3d6)
[![Hire a Team](https://img.shields.io/badge/Hire_a_Team-92_Logics_%2848h_Kickoff%29-4F46E5?style=for-the-badge&logo=rocket&logoColor=white)](https://www.92logics.com/contact-us/)
[![Website](https://img.shields.io/badge/Website-qaisermehmood.info-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.qaisermehmood.info)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge)](https://pk.linkedin.com/in/qaisermehmood)

*If any of these open-source tools saved you hours, a ⭐ star helps other engineers find them.*

</div>
