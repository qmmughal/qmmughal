# Hi, I'm Qaiser Mehmood

### Architect of AI-Native & Enterprise Software

**Building AI agents, LLM infrastructure, and scalable .NET systems**  
*Open-source when it helps the community; honest about maturity*

[![GitHub followers](https://img.shields.io/github/followers/qmmughal?style=for-the-badge&logo=github&color=0d1117)](https://github.com/qmmughal?tab=followers)
[![Website](https://img.shields.io/badge/Website-qaisermehmood.info-0A66C2?style=for-the-badge)](http://www.qaisermehmood.info)

---

### Tech Stack

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=for-the-badge&logo=blazor&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

---

## Featured projects

### AI & agents

#### [UpgradePilot](https://github.com/qmmughal/upgradepilot-core) — *AI-powered upgrade pipeline for .NET, React & Next.js*
> 20-agent pipeline that upgrades ASP.NET Zero / ABP Framework / .NET, React, and Next.js apps — including mixed .NET+frontend repos — without silently overwriting customizations

**Status: 19/20 agents implemented, 179 tests passing.** Every agent is real, not an LLM-prompt wrapper: actual `dotnet build`/`dotnet test`/`dotnet ef`/`npm install`/`npm run build` invocations, real `git`/`gh` operations, real Roslyn AST diff/merge, real `react-codemod`/`@next/codemod` transforms (verified against the real transform names, not guessed), real NuGet/npm outdated-package and vulnerability scans. Open-core — this repo is Apache-2.0; the hosted multi-tenant product is closed-source.

| Pain | Direction |
| --- | --- |
| Manual framework upgrades take weeks and risk breaking custom code | Roslyn-based semantic three-way merge: auto-propagates safe template changes, flags everything else as an explicit conflict |
| AI code tools that rewrite everything and hope | Every agent returns a confidence score and citations — nothing overwrites without evidence |
| Mixed .NET + React/Next.js repos need coordinated upgrades, not two disconnected runs | Backend upgrades and validates first, then the frontend runs through the same real pipeline |
| No visibility into what an upgrade actually changed | Real build/test/security validation, then a generated PR with the full upgrade report |

[Website](https://upgradepilot.ai/) · [Source](https://github.com/qmmughal/upgradepilot-core)

`C#` `.NET 10` `React` `Next.js` `Roslyn` `MCP` `ASP.NET Zero` `ABP Framework` `#ai-agents` `#framework-upgrade`

---

#### [AgentWire](https://github.com/qmmughal/AgentWire) — *AI Observability & Security Gateway*
> OpenTelemetry + Wireshark + Cloudflare for AI Agents, LLMs, and MCP servers

**Status: 100% Free & Open Source (Apache 2.0), 57 automated tests.** A working ASP.NET Core API (SQLite/EF Core, real migrations) does trace ingestion, a rule-based security scanner (prompt injection + Luhn-checked PII), a replay engine against any OpenAI-compatible provider, JWT-claims RBAC, and real SSO — both OIDC and SAML 2.0, not stubs. Honest caveat: SAML is verified via a hand-signed test assertion against a locally-generated fake IdP, not a live Okta/Entra/Keycloak tenant, and one self-hosted instance supports a single organization + a single upstream IdP for now. The distributed ClickHouse/PostgreSQL/Redis architecture is still [roadmap](https://github.com/qmmughal/AgentWire/blob/main/docs/roadmap.md), not built. No open-core split planned.

| Pain | AgentWire | Status |
|---|---|---|
| 💸 Unattributed LLM spend | **Cost Intelligence** — cost rollups by model | ✅ live |
| 🌫️ Opaque agent traces | **Packet Inspector** — trace ingest, packet list & replay | ✅ live |
| 🔓 Prompt injection & PII leaks | **Security Scanner** — regex + Luhn-checked PII, inline on ingest/replay | ✅ live |
| 🏢 Multi-tenant compliance | **Governance** — RBAC, SSO (OIDC + SAML), immutable audit log | ✅ live |

`C#` `.NET 10` `ASP.NET Core` `SQLite` `SAML2` `OIDC` `#ai-observability` `#mcp` `#open-source`

---

#### [CostWire](https://github.com/qmmughal/costwire) — *Self-hosted LLM usage & cost dashboard*
> One container, one URL change: a drop-in OpenAI-compatible proxy for OpenAI, Anthropic and Ollama that shows what your AI features actually cost

**Status: Apache-2.0, 100% free (no paid tier), 16 tests covering pricing, storage, the AgentWire contract and an end-to-end proxy run.** Sibling project to AgentWire: CostWire meters the spend, AgentWire inspects the traffic.

[Source](https://github.com/qmmughal/costwire)

`TypeScript` `Node.js` `Docker` `#llm-costs` `#self-hosted`

---

#### [Frame](https://github.com/qmmughal/texttovideo) — *Local AI video studio: idea or photos → narrated, captioned video*
> Storyboards, images, English & Urdu narration, word-synced captions and MP4s for Shorts/Reels/YouTube — all on your own computer, no cloud keys, no GPU required

**Status: v1.2.0 released with a Windows installer, MIT licensed, 43 tests, CI on Windows/Linux/macOS plus Docker and installer builds; verified end to end on a real Windows 11 laptop.** A local Ollama model writes the storyboard (or a vision model narrates your photos), OpenVINO draws scene images on the CPU in ~15 s each, sherpa-onnx speaks English or Urdu offline (only commercially licensed voices), and Whisper or Windows speech times captions word by word before FFmpeg renders every social format in one job. Projects translate between English and Urdu with Urdu script enforced. A setup check reads RAM/GPU and installs models that fit. Honest caveats: Ollama has no text-to-video models, so real AI video clips go through ComfyUI (Wan 2.2 / LTX) and need an NVIDIA GPU — that path is implemented but untested here; Linux, macOS and Docker Compose are CI-verified, not tested on real hardware.

[Source](https://github.com/qmmughal/texttovideo) · [Download](https://github.com/qmmughal/texttovideo/releases/latest) · [Changelog](https://github.com/qmmughal/texttovideo/blob/main/CHANGELOG.md)

`Python` `FastAPI` `Next.js` `TypeScript` `FFmpeg` `Ollama` `OpenVINO` `Whisper` `#text-to-video` `#local-ai` `#urdu`

---

#### [smart-slm-router](https://github.com/qmmughal/smart-slm-router) — *Smart SLM Router & Fallback Proxy*
> Sub-15ms local classifier & cost-optimizing fallback proxy compatible with OpenAI API

Evaluates prompt complexity locally, routes simple queries to SLMs (Ollama/gpt-4o-mini), and automatically escalates complex tasks or errors to Tier-1 models (GPT-4o/Claude 3.5). Reduces API spend by up to 80%.

`Python` `FastAPI` `OpenAI` `Ollama` `#slm-router` `#fallback-proxy`

---

#### [langchain-supabase-ingestor](https://github.com/qmmughal/langchain-supabase-ingestor) — *Privacy-first RAG ingestion*
> REST → LangChain + local Ollama → Supabase Realtime alerts

Production-oriented pipeline with migrations, docker-compose, and a Next.js dashboard.

`Python` `LangChain` `Supabase` `Ollama` `pgvector` `Next.js`

---

#### [dotnet-agent-framework](https://github.com/qmmughal/dotnet-agent-framework) — *Multi-agent orchestration for .NET*
> Lightweight agents, tools, and sequential workflows in idiomatic C#

`C#` `.NET` `RAG` `LLM` `#semantic-kernel`

---

#### [mcp-server-template](https://github.com/qmmughal/mcp-server-template) — *Enterprise MCP server starter*
> TypeScript template with Zod, Vitest, esbuild, and Pino

`TypeScript` `MCP` `Node.js`

---

#### [Titan Email MCP](https://github.com/qmmughal/titan-email-mcp) — *Connect Claude to a Titan Email mailbox over IMAP/SMTP*
> Published on npm and the official MCP Registry — `npx titan-email-mcp` and any MCP client can read, search, triage, and send mail

**Status: published on npm, listed on the official MCP Registry, MIT licensed, CI-tested on Node 18/20/22.** Titan Email has no public REST API, so this talks to its standard IMAP/SMTP endpoints directly. Ten focused tools — list/search/read/send/reply/draft/move/flag, plus a `test_connection` diagnostic for setup. Every tool registers unconditionally (no live credentials needed just to introspect capabilities), so directory crawlers can list the full surface. Built-in provider presets mean a Titan mailbox bought **through GoDaddy** (different hostnames under the hood) works with one env var and a ready-to-paste config block — tested end-to-end against a live GoDaddy-hosted mailbox. Sending is gated behind `TITAN_ALLOW_SEND` so you can run read-only until you trust it.

[npm](https://www.npmjs.com/package/titan-email-mcp) · [Source](https://github.com/qmmughal/titan-email-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.qmmughal/titan-email-mcp) · [Smithery](https://smithery.ai/servers/qmmughal/titan-email-mcp)

[![Titan Email MCP server](https://mcprush.com/badge/titan-email-mcp/card.svg)](https://mcprush.com/to/titan-email-mcp?ref=badge)

`TypeScript` `MCP` `IMAP` `SMTP` `Node.js` `#email` `#claude` `#godaddy`

---

#### [Tarigri Surgical MCP Server](https://github.com/qmmughal/tarigrisurgical-mcp-server) — *A wholesale catalog over MCP*
> Lets Claude and other MCP clients search the Tarigri Surgical Instruments catalog, price quantities and draft inquiries

**Status: MIT licensed, 24 tests including protocol-level tests through a real MCP client; verified with the official MCP Inspector over stdio and HTTP; hosted on Vercel.** Not published to npm yet; run it locally with `node` until then.

[Hosted endpoint](https://tarigri-surgical-mcp-server.vercel.app) · [Source](https://github.com/qmmughal/tarigrisurgical-mcp-server)

`TypeScript` `MCP` `Vercel` `#mcp-server`

---

### Security & privacy

#### [EgressVeil](https://github.com/qmmughal/egressveil) — *The local privacy gateway for AI coding agents*
> Stops secrets, tokens, personal data and internal hostnames from leaving your machine in Claude Code and Aider API traffic: blocked or redacted locally, before the request is sent

**Status: v0.4.0 on PyPI (`pipx install egressveil`), MIT licensed, 318 tests, CI on Python 3.11–3.14 across Windows, Linux and macOS, signed release provenance.** A loopback-only gateway for the Anthropic Messages API and OpenAI-compatible APIs. It inspects every string in each request, applies policy packs and digest-based allowlists, and fails closed on anything it can't inspect. `egressveil run -- claude` sets everything up. Verified against the live APIs (with dummy keys) using Claude Code 2.1.325, Aider 0.86.2 and the official OpenAI and Anthropic SDKs. Honest caveats: detection is heuristic; it only sees API traffic routed through it (not shell, web or MCP traffic); Cursor can't be protected because it sends model requests from its own servers; the OpenClaw setup is documented but not yet verified end to end.

[PyPI](https://pypi.org/project/egressveil/) · [Source](https://github.com/qmmughal/egressveil) · [Security design](https://github.com/qmmughal/egressveil/blob/main/docs/security-design.md)

`Python` `aiohttp` `Claude Code` `Aider` `#ai-security` `#dlp` `#privacy`

---

#### [iisguard](https://github.com/qmmughal/iisguard) — *Web-server defense toolkit*
> Audit, detect, block, fix and share rules for IIS, nginx, Apache and PHP hosts

**Status: 0.x (pre-1.0), MIT licensed, standard-library-only Python 3.11+ core.** Read-only and dry-run by default: file changes need `--apply` and firewall changes need `--live`. No telemetry; it only goes online for checks you run explicitly. Install from a clone (`pip install .`); a PyPI release is planned.

[Source](https://github.com/qmmughal/iisguard)

`Python` `IIS` `nginx` `Apache` `PHP` `#security` `#waf`

---

### Claude Code skills (Blazor)

#### [aspnetzero-blazor-telerik.skill](https://github.com/qmmughal/aspnetzero-blazor-telerik.skill) — *ANZ / ABP + Telerik Blazor*
> Agent skill for grafting Blazor + Telerik into ASP.NET Zero (circuit DI, UoW, Metronic seams)

#### [blazor-crud-standards.skill](https://github.com/qmmughal/blazor-crud-standards.skill) — *Blazor CRUD standards*
> Scaffold/review CRUD against Microsoft Blazor patterns (any hosting model)

---

### Enterprise .NET

#### [enterprise-starter-kit-v2](https://github.com/qmmughal/enterprise-starter-kit-v2) — *.NET 10 starter (preferred)*
> Clean Architecture + CQRS + MediatR + Outbox + ABP patterns + Docker

#### [enterprise-starter-kit](https://github.com/qmmughal/enterprise-starter-kit) — *.NET 8 LTS track*
> Same patterns on .NET 8 for teams staying on LTS

---

### Database & DBA tools

#### [sql-recyclebin](https://github.com/qmmughal/sql-recyclebin) — *A recycle bin for SQL Server*
> Undo an accidental `DELETE`/`UPDATE` with one command — no restore, no downtime

Trigger-based capture with rows stored as JSON, so schema changes never break the safety net. Runs on every SQL Server edition since 2017, including Express. Source-available (PolyForm Noncommercial) with a commercial tier for production use. Also available as a PowerShell module — `Install-Module SqlRecycleBin` gives you 13 cmdlets (`Install-SqlRecycleBin`, `Restore-SqlRecycleBinLast`, etc.) instead of raw T-SQL.

[Live site & pricing](http://sqlrecyclebin.com) · [Demo & docs](https://github.com/qmmughal/sql-recyclebin) · [PowerShell Gallery](https://www.powershellgallery.com/packages/SqlRecycleBin)

`T-SQL` `SQL Server` `PowerShell` `#disaster-recovery` `#dba-tools`

---

### Blazor libraries & demos

#### [ckeditor5-blazor](https://github.com/qmmughal/ckeditor5-blazor) — *CKEditor 5 for Blazor*
> Working CKEditor 5 + custom upload adapter for Blazor Server/WASM — **community reference; maintenance welcome**

`Blazor` `CKEditor5` `JavaScript`

#### Also: [blazor-pdf-generator](https://github.com/qmmughal/blazor-pdf-generator) · [filestack-blazor](https://github.com/qmmughal/filestack-blazor) · [blazor-into-asp-net-core](https://github.com/qmmughal/blazor-into-asp-net-core)

---

### Automation & tools

#### [media-qa-bot](https://github.com/qmmughal/media-qa-bot) — *Ads campaign reconciliation*
> Asana (source of truth) vs Google Ads / Meta — catch budget & date setup errors

#### [Internet Monitor](https://github.com/qmmughal/internet-monitor) — *Local-first internet & Wi-Fi monitor (formerly wifi-monitor)*
> Answers "why is my internet slow?" and "which app is using it?" — any connection (Wi-Fi, Ethernet, VPN), with evidence for every conclusion

**Status: working, MIT licensed, CI-tested on Windows, Linux and macOS (Python 3.9 / 3.12); verified on real Windows 11 hardware over Ethernet and Wi-Fi.** Linux and macOS run on captured command output in CI but haven't been tested on real hardware yet. A Python CLI plus a loopback-only local dashboard. It shows live upload/download for any connection type and per-app data usage. On Windows that needs no admin rights: it reads the system's own usage records. Other features: a staged troubleshooter (link → router → DNS → HTTPS → latency) that explains each finding, history with explainable anomaly alerts, Wi-Fi signal/channel/generation, and device discovery. Optional extras: Claude or local-LLM explanations (off by default, redacted), a token-authenticated multi-machine hub, Prometheus and Home Assistant/MQTT. Every value is tagged *measured*, *estimated* or *simulated* — nothing is invented to fill a gap.

[Source](https://github.com/qmmughal/internet-monitor) · [Usage guide](https://github.com/qmmughal/internet-monitor/blob/main/docs/USAGE.md) · [What each OS can measure](https://github.com/qmmughal/internet-monitor/blob/main/docs/CAPABILITIES.md)

`Python` `JavaScript` `psutil` `WinRT` `Prometheus` `#networking` `#diagnostics` `#privacy`

#### [car-maintenance](https://github.com/qmmughal/car-maintenance) — *.NET MAUI reference app*
> Oil-change tracking on iOS/Android

---

### Books & learning

#### [The AI System Design Primer](https://github.com/qmmughal/ai-system-design-primer) — *Design production AI systems*
> A 125-page book plus repository for engineers shipping LLM features and preparing for AI system design interviews

**Status: v1.0.0, a living document updated as the field moves. Prose is CC BY-SA 4.0; code samples are MIT.**

[Read the PDF](https://raw.githubusercontent.com/qmmughal/ai-system-design-primer/main/book/The-AI-System-Design-Primer.pdf) · [Source](https://github.com/qmmughal/ai-system-design-primer)

`#ai` `#llm` `#rag` `#system-design` `#interview-prep`

---

### All public repositories

Every public repository on this account, A–Z. Descriptions come from each repository.

| Repository | What it is | Language |
| --- | --- | --- |
| [AgentWire](https://github.com/qmmughal/AgentWire) | OpenTelemetry + Wireshark + Cloudflare for AI Agents. Monitor, inspect, secure, replay, and optimize all traffic between Users, AI Agents, LLMs, and MCP Servers. | C# |
| [ai-system-design-primer](https://github.com/qmmughal/ai-system-design-primer) | Learn how to design production AI systems. Prep for the AI system design interview. | Python |
| [aspnetboilerplate](https://github.com/qmmughal/aspnetboilerplate) | Fork of [aspnetboilerplate/aspnetboilerplate](https://github.com/aspnetboilerplate/aspnetboilerplate). ASP.NET Boilerplate is a general purpose web application framework specially designed for new modern web applications. It uses already familiar tools and implements best practices. | C# |
| [aspnetzero-blazor-telerik.skill](https://github.com/qmmughal/aspnetzero-blazor-telerik.skill) | Claude Code Agent Skill for building & reviewing Blazor UI (Telerik) inside ASP.NET Zero / ABP solutions on .NET 10+ | C# |
| [blazor-crud-standards.skill](https://github.com/qmmughal/blazor-crud-standards.skill) | Claude Code skill that scaffolds and reviews Blazor CRUD interfaces (Blazor Web App, Server, WebAssembly, Hybrid) following Microsoft's official architecture and component patterns. | — |
| [blazor-into-asp-net-core](https://github.com/qmmughal/blazor-into-asp-net-core) | A comprehensive guide and boilerplate to seamlessly integrate Blazor Server UI into existing ASP.NET Core applications. | C# |
| [blazor-pdf-generator](https://github.com/qmmughal/blazor-pdf-generator) | A Blazor Server and WebAssembly application designed to generate PDFs using PdfSharp and MigraDoc libraries. It demonstrates how to integrate these libraries to create dynamic PDFs with rich styling. | HTML |
| [car-maintenance](https://github.com/qmmughal/car-maintenance) | A cross-platform mobile app built with .NET MAUI for iPhone and Android to efficiently manage car maintenance activities, track oil changes, and monitor service schedules. | C# |
| [ckeditor5-blazor](https://github.com/qmmughal/ckeditor5-blazor) | A ready-to-use integration of CKEditor 5 with Blazor Server and WebAssembly. Quickly add a powerful WYSIWYG rich text editor to your Blazor applications. | JavaScript |
| [costwire](https://github.com/qmmughal/costwire) | Self-hosted LLM usage & cost dashboard. One Docker container. Drop-in OpenAI-compatible proxy for OpenAI, Anthropic and Ollama. | TypeScript |
| [dotnet-agent-framework](https://github.com/qmmughal/dotnet-agent-framework) | A lightweight, enterprise-ready multi-agent orchestration framework for the .NET ecosystem. Build autonomous AI agents, equip them with tools, and orchestrate complex RAG workflows in C#. | C# |
| [egressveil](https://github.com/qmmughal/egressveil) | The local privacy gateway for AI coding agents. Local-first gateway that detects and prevents sensitive data from leaving via supported AI coding agent API connections. | Python |
| [enterprise-starter-kit](https://github.com/qmmughal/enterprise-starter-kit) | .NET 8 Enterprise Starter Kit — Clean Architecture + CQRS (MediatR) + Transactional Outbox + ABP Framework + PostgreSQL + Redis | C# |
| [enterprise-starter-kit-v2](https://github.com/qmmughal/enterprise-starter-kit-v2) | Production-grade .NET 10 Enterprise Starter Kit built with Clean Architecture, CQRS, MediatR, and ABP Framework 10.4. | C# |
| [filestack-blazor](https://github.com/qmmughal/filestack-blazor) | Integrate Filestack file uploading seamlessly into Blazor applications. Features policy & signature generation, basic authentication, and secure file uploads. | HTML |
| [iisguard](https://github.com/qmmughal/iisguard) | Free MIT-licensed web-server defense toolkit: audit, detect, block, fix, share rules (IIS, nginx, Apache, PHP) | Python |
| [internet-monitor](https://github.com/qmmughal/internet-monitor) | 📡 Open-source, local-first internet monitor: any connection (Wi-Fi, Ethernet, VPN), per-app data usage, connectivity diagnostics, Wi-Fi details, history & alerts — CLI + dashboard | Python |
| [langchain-supabase-ingestor](https://github.com/qmmughal/langchain-supabase-ingestor) | A production-grade system that ingests data from REST APIs, processes it with LangChain and local LLMs (Ollama), and fires intelligent in-app alerts using Supabase Realtime. | Python |
| [mcp-server-template](https://github.com/qmmughal/mcp-server-template) | Enterprise-grade TypeScript template for Model Context Protocol MCP servers with esbuild, zod, vitest, and pino. | TypeScript |
| [media-qa-bot](https://github.com/qmmughal/media-qa-bot) | A read-only reconciliation service that detects human setup errors by comparing Asana (Source of Truth) against live campaign settings in Google Ads and Meta. | TypeScript |
| [smart-slm-router](https://github.com/qmmughal/smart-slm-router) | Production-grade, zero-dependency-bloat Smart LLM Router & Fallback Proxy compatible with OpenAI API specification. | Python |
| [sql-recyclebin](https://github.com/qmmughal/sql-recyclebin) | A recycle bin for SQL Server — undo DELETE/UPDATE with one command | TSQL |
| [tarigrisurgical-mcp-server](https://github.com/qmmughal/tarigrisurgical-mcp-server) | MCP server for the Tarigri Surgical Instruments (tarigrisurgical.com) wholesale catalog | TypeScript |
| [texttovideo](https://github.com/qmmughal/texttovideo) | Frame: local AI video studio. Idea or photos → narrated, captioned videos for Shorts/Reels/YouTube. English & Urdu voices, word-synced captions, CPU image generation. Ollama, OpenVINO, FFmpeg. No cloud, no GPU required. | Python |
| [titan-email-mcp](https://github.com/qmmughal/titan-email-mcp) | MCP server connecting Claude (or any MCP client) to a Titan Email mailbox over IMAP/SMTP — including Titan mailboxes resold through GoDaddy. | TypeScript |
| [upgradepilot-core](https://github.com/qmmughal/upgradepilot-core) | AI-powered software modernization platform that automatically upgrades .NET, ASP.NET Zero, and ABP Framework applications while preserving customizations. Open-source multi-agent pipeline (Roslyn AST analysis, semantic merge, MCP tools). | C# |

---

### GitHub Stats

<a href="https://github.com/qmmughal">
  <img height="165" src="https://github-readme-stats-anuraghazra1.vercel.app/api?username=qmmughal&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&cache_seconds=86400" alt="Qaiser Mehmood GitHub Stats" />
</a>
<a href="https://github.com/qmmughal">
  <img height="165" src="https://github-readme-stats-anuraghazra1.vercel.app/api/top-langs/?username=qmmughal&layout=compact&theme=tokyonight&hide_border=true&cache_seconds=86400" alt="Qaiser Mehmood Top Languages" />
</a>

---

### Let's connect

> *"Build things that matter. Open source what you can. Label maturity honestly."*

**Open to contract work** in Blazor/.NET architecture and AI agent tooling — reach out via the site below.

What that looks like in practice: production ABP/Blazor enterprise architecture (see the starter kits above), paired with Claude Code skills that automate the exact review process this account itself went through — a sharper offer than generic ".NET developer available for hire."

See [shipped work in CASE-STUDIES.md](CASE-STUDIES.md) for working software, not just source.

[![GitHub](https://img.shields.io/badge/GitHub-qmmughal-181717?style=for-the-badge&logo=github)](https://github.com/qmmughal)
[![Website](https://img.shields.io/badge/Site-qaisermehmood.info-0A66C2?style=for-the-badge)](http://www.qaisermehmood.info)

*If a project helped you, a star helps others find it.*
