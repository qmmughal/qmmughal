# Case Studies

Real systems shipped across AI security, autonomous modernization, MCP infrastructure, enterprise .NET, SQL Server resilience, and local-first tools — focusing on **complex problems solved**, **real bugs caught by fuzzing, raw-socket tests, and hardware**, **community issues resolved**, and **honest maturity boundaries**.

**Contents**
- [Community Issues & Maintenance Resolutions](#community-issues--maintenance-resolutions)
- [EgressVeil — Catching DLP Bypasses & HTTP Smuggling Before AI Agents Leave Localhost](#egressveil--catching-dlp-bypasses--http-smuggling-before-ai-agents-leave-localhost)
- [UpgradePilot — Semantic Three-Way AST Upgrades Without Overwriting Custom Code](#upgradepilot--semantic-three-way-ast-upgrades-without-overwriting-custom-code)
- [AgentWire — Open-Source AI Agent Observability, Replay & SSO](#agentwire--open-source-ai-agent-observability-replay--sso)
- [Legacy .NET 4.8 to .NET 10 Modernization with Golden-Master Guardrails](#legacy-net-48-to-net-10-modernization-with-golden-master-guardrails)
- [Secure by Default — Deterministic Red-Team Testing for .NET AI Agents & MCP](#secure-by-default--deterministic-red-team-testing-for-net-ai-agents--mcp)
- [SQL RecycleBin — Schema-Safe Undo for Accidental SQL Server Deletes & Updates](#sql-recyclebin--schema-safe-undo-for-accidental-sql-server-deletes--updates)
- [Titan Email MCP — Bridging a No-API Provider & Knowing When to Revert Complexity](#titan-email-mcp--bridging-a-no-api-provider--knowing-when-to-revert-complexity)
- [iisguard — Zero-Dependency Web-Server Defense & CISA KEV Triage](#iisguard--zero-dependency-web-server-defense--cisa-kev-triage)
- [Internet Monitor — Evidence-Tagged Telemetry, Network Black Box & Verified Repairs](#internet-monitor--evidence-tagged-telemetry-network-black-box--verified-repairs)
- [Frame — Local AI Video Studio on CPU-Only Laptops](#frame--local-ai-video-studio-on-cpu-only-laptops)
- [car-maintenance — Cross-Platform .NET MAUI Reference App](#car-maintenance--cross-platform-net-maui-reference-app)

---

## Community Issues & Maintenance Resolutions

Open-source maintainers earn trust when developers hit real blockers and get root-cause fixes instead of silence or hand-waving.

### CKEditor 5 + Blazor Upload Contract & Community Triage (`ckeditor5-blazor` · 19★, 3 forks)

**Community blockers reported:**
- Developers cloning the sample hit `Could not Upload File` out of the box ([#2](https://github.com/qmmughal/ckeditor5-blazor/issues/2)) and asked for the exact ASP.NET Core upload controller contract ([#5](https://github.com/qmmughal/ckeditor5-blazor/issues/5)).
- Users trying to enable a `Strikethrough` toolbar button couldn't figure out why the editor ignored it ([#3](https://github.com/qmmughal/ckeditor5-blazor/issues/3)).
- Another developer saw Base64 images in editor output and asked how `Base64UploadAdapter` was wired ([#1](https://github.com/qmmughal/ckeditor5-blazor/issues/1)).
- Teams asked whether the solution worked on Blazor WebAssembly ([#4](https://github.com/qmmughal/ckeditor5-blazor/issues/4)).

**How each issue was resolved:**
- **Shipped a working server-side upload endpoint ([PR #7](https://github.com/qmmughal/ckeditor5-blazor/pull/7)):** Added `ckeditor5blazor/Controllers/UploadController.cs` (`POST /api/Upload`) matching the exact contract expected by `wwwroot/js/CKEditorInterop.js` (multipart form field `upload` returning `{ "url": "..." }`) and pointed the demo page's `UrlToPostImage` directly at `/api/Upload` so clones run end-to-end without guesswork.
- **Root-caused bundled JS vs. toolbar config ([#3](https://github.com/qmmughal/ckeditor5-blazor/issues/3)):** Audited the bundled `wwwroot/js/ckeditor.js` ClassicEditor build, confirmed `Strikethrough` wasn't compiled into it, and gave step-by-step instructions to rebuild via CKEditor's builder or webpack/Vite and register the toolbar item.
- **Clarified paste fallback vs. upload adapter ([#1](https://github.com/qmmughal/ckeditor5-blazor/issues/1)):** Explained that `MyUploadAdapter` uses XHR uploads rather than `Base64UploadAdapter`, and that Base64 strings appear from paste/fallback behavior when uploads fail or aren't configured.
- **Corrected scope honestly ([#4](https://github.com/qmmughal/ckeditor5-blazor/issues/4), [PR #6](https://github.com/qmmughal/ckeditor5-blazor/pull/6)):** Instead of leaving vague WASM claims in the docs, updated the README with an explicit **Known gaps** section stating the solution ships Blazor Server only while explaining how the browser-side JS interop can be adapted for WASM.

### Turning Recurring Enterprise .NET & Blazor Seams into Reusable Community Assets

Across enterprise consulting and mentorship, the same integration blockers come up repeatedly — incrementally adopting Blazor inside legacy ASP.NET Core/MVC apps, wiring secure signed file uploads, generating styled PDFs without brittle browser hacks, and integrating Telerik UI into ASP.NET Zero/ABP without breaking circuit DI or Unit of Work boundaries. Those recurring problems were distilled into runnable, MIT-licensed reference repositories and Claude Code review skills:
- [blazor-into-asp-net-core](https://github.com/qmmughal/blazor-into-asp-net-core) (`5★`) · [filestack-blazor](https://github.com/qmmughal/filestack-blazor) (`5★`) · [blazor-pdf-generator](https://github.com/qmmughal/blazor-pdf-generator) (`4★`)
- [aspnetzero-blazor-telerik.skill](https://github.com/qmmughal/aspnetzero-blazor-telerik.skill) (`2★`) · [blazor-crud-standards.skill](https://github.com/qmmughal/blazor-crud-standards.skill) (`2★`)

### Community Safety & Transparency Standard

Across newer repositories (`egressveil`, `AgentWire`, `sql-recyclebin`, `iisguard`, `internet-monitor`), every tool follows the same maintenance rules: **safe dry-run defaults** (`iisguard` requires `--apply`/`--live`, `titan-email-mcp` gates sending behind `TITAN_ALLOW_SEND`, `internet-monitor` gates repairs behind 5-minute confirmations), **reproducible tests for every bug fix**, and **explicit Known Limitations** so engineers can evaluate fit before deploying.

---

## EgressVeil — Catching DLP Bypasses & HTTP Smuggling Before AI Agents Leave Localhost

**Problem:** AI coding agents (Claude Code, Aider, OpenAI/Anthropic SDKs) can silently send API keys, PII, and internal hostnames to cloud endpoints. Naive regex proxies are either too slow for streaming, noisy on real source code, or bypassable with malformed JSON and HTTP edge cases.

**Hard engineering issues caught and resolved:**
- **Fuzzing-discovered inspection bypass (v0.7.0, [PR #10](https://github.com/qmmughal/egressveil/pull/10)):** Hypothesis property-based fuzzing exposed that sensitive text could hide from inspection inside structures that merely *looked like* provider blobs — an object nested under `signature` or `encrypted_content`, extra fields inside a `redacted_thinking` block, or sibling fields beside a base64 `data` string. Fixed so only the blob *string* itself is skipped while every surrounding field is inspected, locked down with regression tests for each shape.
- **Raw-socket path divergence & HTTP smuggling hardening (v0.8.0, [PR #11](https://github.com/qmmughal/egressveil/pull/11)):** Raw-socket tests caught that an absolute-form request target (`POST http://other.host/v1/messages`) was inspected as `/v1/messages` but forwarded as `/http://other.host/v1/messages`. Fixed so the upstream URL is built strictly from the normalized inspected path, rejecting encoded `/`, `.`, `\`, mismatched routes, or cross-origin paths with `ambiguous_path`. Added raw-socket tests covering CL+TE smuggling, conflicting `Content-Length`, invalid chunk sizes, HTTP/1.0 without `Host`, pipelining, and short bodies.
- **Measured detection quality & 5× speedup:** Benchmarked on 29 MB of real Python code (Python stdlib plus `aiohttp`, `PyYAML`, `Typer`, `Rich`, `pip`, `jsonschema`, `mypy`, `pytest`): **100% recall** across 93 labelled cases (27 rules), **0 secret/token false positives**, internal-hostname false positives cut from 17 to 4 by skipping Python import paths, and decimal phone false positives eliminated. Substring pre-checks, character-class-first regexes, and case-folded matching lifted throughput ~5× (`0.9 → 4.3 MB/s`, ~1 ms added latency at 1 KB, ~1 MB peak memory while streaming 134 MB).
- **Admin-free background services & supply-chain hardening:** Added `egressveil service install|uninstall|status` using Windows Task Scheduler XML (supporting long virtualenv paths via `pythonw` with no console flash), macOS `launchd`, and Linux `systemd --user` — plus CodeQL (`security-extended`), OpenSSF Scorecard, and signed CycloneDX SBOMs on releases.

**Maturity, labelled honestly:** v0.8.0, 380 tests passing across Python 3.11–3.14 (Windows/Linux/macOS), verified against live APIs (with dummy keys) via Claude Code, Aider, and official SDKs. *Limits:* detection is heuristic; inspects only API traffic routed through the gateway (not shell, web, or MCP); Cursor routes requests from its own servers and cannot be intercepted locally; macOS `launchd` install isn't tested in CI because it requires a logged-in desktop session.

Repo: [github.com/qmmughal/egressveil](https://github.com/qmmughal/egressveil) · [PyPI](https://pypi.org/project/egressveil/)

---

## UpgradePilot — Semantic Three-Way AST Upgrades Without Overwriting Custom Code

**Problem:** Teams running ASP.NET Zero, ABP Framework, .NET, React, and Next.js stay stuck on years-old framework versions because manual upgrades take weeks and single-prompt AI tools silently overwrite custom business logic.

**How it was solved:**
- **Real toolchains instead of LLM guesswork:** Target package versions come from `dotnet list package --outdated` and `npm outdated` and are verified via real `dotnet restore` and `npm install`. Frontend transforms invoke real `react-codemod` and `@next/codemod` CLIs using transform names verified against those frameworks' own repositories and release notes.
- **Roslyn semantic three-way merge:** Instead of fragile text diffs, C# template and custom code are compared at the Roslyn syntax-tree level. Safe upstream template updates propagate automatically; any member touched by custom code becomes an explicit, human-reviewable conflict with confidence scores and citations.
- **Coordinated full-stack & database upgrades:** Mixed `.NET + React/Next.js` repos upgrade and validate the backend first, then run the frontend through the same pipeline (flagging ambiguous frontends for manual review instead of guessing). EF Core migrations flag destructive operations rather than silently applying them.

**Maturity, labelled honestly:** 19 of 20 agents implemented and covered by 179 automated tests, backed by SQLite session persistence, a MassTransit saga, and a real MCP server (`UpgradePilot.Core.Mcp`). Open-core: `upgradepilot-core` is Apache-2.0; the hosted multi-tenant SaaS is closed-source.

Repo: [github.com/qmmughal/upgradepilot-core](https://github.com/qmmughal/upgradepilot-core) · [upgradepilot.ai](https://upgradepilot.ai/)

---

## AgentWire — Open-Source AI Agent Observability, Replay & SSO

**Problem:** Teams running AI agents, LLMs, and MCP servers need trace inspection, replay, prompt-injection/PII scanning, RBAC, and enterprise SSO — features typically gated behind commercial paywalls.

**How it was solved:**
- **Privacy-preserving security scanning:** Every ingested and replayed packet runs through prompt-injection and Luhn-validated PII detection, and **findings are masked before persistence** so raw sensitive text is never stored in the findings table.
- **Honest replay & structural audit immutability:** `POST /v1/packets/{id}/replay` replays stored prompts against any OpenAI-compatible or local Ollama endpoint and returns an explicit `422` when unconfigured rather than faking success. Audit-log immutability is enforced structurally by exposing no `PUT`/`PATCH`/`DELETE` routes under `/v1/audit-log`.
- **Real OIDC + SAML 2.0 SSO without enterprise paywalls:** Uses standard ASP.NET Core OpenID Connect middleware and `ITfoxtec.Identity.Saml2` for SP-side metadata/login/ACS with first-run SP certificate generation, paired with JWT-claims RBAC.

**Maturity, labelled honestly:** 100% FOSS (Apache-2.0), 57 automated tests on .NET 10 / ASP.NET Core + SQLite/EF Core. *Limits:* single organization and single upstream IdP per self-hosted instance; SAML is verified via hand-signed test assertions against a local fake IdP (not live Okta/Entra/Keycloak interop); ClickHouse/PostgreSQL/Redis scale-out and custom rule authoring remain on the [roadmap](https://github.com/qmmughal/AgentWire/blob/main/docs/roadmap.md).

Repo: [github.com/qmmughal/AgentWire](https://github.com/qmmughal/AgentWire)

---

## Legacy .NET 4.8 to .NET 10 Modernization with Golden-Master Guardrails

**Problem:** Migrating legacy ASP.NET Web Forms, WCF, and EF6 portals with AI agents risks silent business-logic drift, broken SOAP clients, and unreviewable AI-generated pull requests.

**How it was solved:**
- **614-case golden-master parity harness:** Linked the legacy pricing source *unchanged* into `netstandard2.0` (`Meridian.Legacy.Pricing`) to run a 614-case characterization test suite, mutation guards, and BenchmarkDotNet comparisons directly against the modernized .NET 10 implementation (`Meridian.Domain`).
- **Wire-compatible incremental strangler-fig:** Kept 2014 SOAP clients working via **CoreWCF** (`Meridian.PricingService`), routed traffic incrementally through a **YARP** front door (`Meridian.Gateway`), and tested legacy password rehash, antiforgery, and N+1 query removal.
- **CI guardrails for AI agents:** Added `check-golden-unchanged.sh` (preventing agents from altering human-owned golden files to make tests pass) and `check-diff-budget.sh` (enforcing reviewable PR sizes), alongside explicit `AGENTS.md` / `CLAUDE.md` contracts.

**Maturity, labelled honestly:** Companion reference codebase (MIT) for *Modernizing Legacy .NET with AI Agents* (fictional company/data, verified on .NET SDK 10.0.404 / CoreWCF 1.9.1 / YARP 2.3.0). *Limits:* `legacy/` projects require Windows + .NET Framework 4.8 to build; automated tests run on in-memory SQLite rather than live SQL Server; `System.Web` RemoteApp wiring compiles but requires a live .NET Framework host to exercise.

Repo: [github.com/qmmughal/legacy-dotnet-modernization-ai](https://github.com/qmmughal/legacy-dotnet-modernization-ai) · [Book](https://mughalicious404.gumroad.com/l/modernizing-legacy-dotnet)

---

## Secure by Default — Deterministic Red-Team Testing for .NET AI Agents & MCP

**Problem:** Testing security controls for AI agents and MCP servers against live LLMs is non-deterministic, slow, and requires API keys — so red-team gates rarely run reliably on every PR.

**How it was solved:**
- **Deterministic worst-case fixture (`FooledModelChatClient`):** Assumes the model *has already been prompt-injected* and tests whether application-layer defenses hold without any API key or external network call.
- **Defense-in-depth across 231 tests & 14 red-team attacks:** Implements quarantine, argument policies, taint-tracked memory, signed agent messages, streaming budgets, tool pinning, path guards, audience-checked JWTs with pinned algorithms, `403 insufficient_scope` step-up challenges, `Mcp-Name` header cross-checks, SSRF-safe fetching, and a 14-attack red-team release gate (`Halden.RedTeam`).
- **Operational hygiene in CI:** Ships CycloneDX 1.6 and SPDX 2.2 SBOMs, locked NuGet restores with vulnerable-package checks (`security.yml`), and a self-expiring `security.txt` test that fails 30 days before expiry as a renewal reminder.

**Maturity, labelled honestly:** Companion reference suite (MIT) for *Secure by Default: Defending .NET AI Agents, MCP Servers and APIs* (2026); `security.yml` passes on GitHub Actions. *Limits:* `FooledModelChatClient` is a regex worst-case fixture, not a measurement of real LLM behavior; `release.yml` provenance attestation has not yet been exercised by a `v*` tag; container/K8s/Azure snippets validate arguments/credentials without calling Docker or Azure.

Repo: [github.com/qmmughal/secure-by-default-dotnet-agents](https://github.com/qmmughal/secure-by-default-dotnet-agents)

---

## SQL RecycleBin — Schema-Safe Undo for Accidental SQL Server Deletes & Updates

**Problem:** Unlike Oracle's Flashback Query, recovering from an accidental `DELETE` or `UPDATE` without a `WHERE` clause in SQL Server usually requires slow point-in-time restores (losing subsequent transactions) or expensive commercial log-reader forensics.

**How it was solved:**
- **Schema-change-resilient JSON capture:** `rb.Enable` installs a lightweight `AFTER UPDATE, DELETE` trigger storing changed rows as compressed JSON in `rb.ChangeLog` — so subsequent `ALTER TABLE` changes never break historical capture or recovery.
- **Typed projection & one-command restore:** `rb.Deleted` and `rb.Updated` project captured JSON back into real typed columns via `OPENJSON` using the table's *current* schema. `rb.UndoLast`, `rb.UndoTransaction`, and `rb.Restore` handle `IDENTITY_INSERT`, skip PK collisions, and persist across restarts/failovers.
- **DBA-friendly ergonomics:** Includes `rb.BypassOn`/`rb.BypassOff` for ETL and bulk maintenance sessions, plus a published PowerShell Gallery module (`Install-Module SqlRecycleBin`) with 13 cmdlets wrapping the T-SQL procedures.

**Maturity, labelled honestly:** Works on SQL Server 2017+ including Express; source-available (PolyForm Noncommercial + commercial tier). *Limits:* `TRUNCATE TABLE`, `DROP TABLE`, and minimally-logged bulk ops do not fire triggers (backups remain mandatory); tables require a primary key; trigger capture adds write overhead that must be measured on hot tables; restores must respect foreign-key parent-before-child ordering.

Repo: [github.com/qmmughal/sql-recyclebin](https://github.com/qmmughal/sql-recyclebin) · [sqlrecyclebin.com](https://sqlrecyclebin.com) · [PowerShell Gallery](https://www.powershellgallery.com/packages/SqlRecycleBin)

---

## Titan Email MCP — Bridging a No-API Provider & Knowing When to Revert Complexity

**Problem:** Titan Email — bundled with domain registrars including GoDaddy — has no public REST API, preventing Claude and MCP clients from reading, triaging, or drafting mail. GoDaddy-resold accounts also use different hostnames (`imap.secureserver.net` / `smtpout.secureserver.net`).

**Hard engineering & architectural decisions:**
- **Direct IMAP/SMTP bridge with zero middleman:** Speaks directly from the user's local MCP client to Titan's TLS endpoints across 10 focused tools (`test_connection` diagnostics, list/search/read/send/reply/draft/move/flag) with sending gated behind `TITAN_ALLOW_SEND`. Built-in `TITAN_PROVIDER=godaddy` preset eliminates hostname hunting and was tested end-to-end against a live GoDaddy-hosted Titan mailbox.
- **Registry-friendly introspection:** Every tool registers unconditionally so the Official MCP Registry and Smithery can introspect capabilities without requiring credentials.
- **Reverting unnecessary hosted complexity ([PR #4](https://github.com/qmmughal/titan-email-mcp/pull/4)):** After prototyping a hosted Streamable HTTP + OAuth 2.1 remote-connector mode ([PR #2](https://github.com/qmmughal/titan-email-mcp/pull/2)) and Fly.io deployment ([PR #3](https://github.com/qmmughal/titan-email-mcp/pull/3)), intentionally reverted the hosted layer back to pure local stdio so mailbox credentials never touch a third-party server.

**Maturity, labelled honestly:** v1.0.5, MIT licensed, published on npm (`npx titan-email-mcp`), the Official MCP Registry, and Smithery; verified against a live GoDaddy-hosted Titan mailbox.

Repo: [github.com/qmmughal/titan-email-mcp](https://github.com/qmmughal/titan-email-mcp) · [npm](https://www.npmjs.com/package/titan-email-mcp)

---

## iisguard — Zero-Dependency Web-Server Defense & CISA KEV Triage

**Problem:** Administrators maintaining IIS, nginx, Apache, and PHP servers need fast exposure auditing against actively exploited CVEs, web-shell hunting, and reversible config hardening — without installing heavy third-party agents or risking broken production configs.

**How it was solved:**
- **Stdlib-only core + single-file Windows bundle:** Runs on Python 3.11+ with zero external core dependencies (and ships a `.pyz` Windows bundle for locked-down servers).
- **Threat → detection → reversible fix:** Maps CISA KEV and NVD advisories (PHP session upload RCEs, WordPress upgrade-window RCEs, ASP.NET Core decompression DoS, HTTP.sys/IIS builds, SharePoint/Exchange probes, ViewState/`machineKey` abuse, and disguised web-shells) to `audit`, log/file `hunt`, dry-run diff, backup, `--apply`, and rollback — plus rule export to Sigma, YARA, CrowdSec, and ModSecurity/CRS.
- **Never guesses unpatched advisories:** Where a vendor has not yet published a fixed version, `iisguard` says so explicitly and points to temporary config mitigations (such as disabling `session.upload_progress.enabled` in `php.ini` / FPM pool rather than `.user.ini`).

**Maturity, labelled honestly:** Pre-1.0 (`0.x`), MIT licensed, read-only/dry-run by default with no telemetry; firewall blocking (`--live`) and file edits (`--apply`) require explicit opt-in.

Repo: [github.com/qmmughal/iisguard](https://github.com/qmmughal/iisguard)

---

## Internet Monitor — Evidence-Tagged Telemetry, Network Black Box & Verified Repairs

Started as a browser Wi-Fi dashboard that was honest about simulating most of its data, then rebuilt around one rule: every number is tagged *measured*, *estimated*, or *simulated*, and a missing reading is shown as missing — never invented.

**What it does today (v2.0.0):**
- **Per-app & per-interface bandwidth without admin rights:** Live upload/download across Wi-Fi, Ethernet, VPN, and mobile, plus per-app usage on Windows via WinRT OS usage records (a 20 MB test download attributed to the right process within ~1%).
- **Network Black Box (v2.0.0):** Local SQLite store (7 days detail, up to 1 year summaries, 500 MB cap) that groups outages, DNS failures, captive portals, and slow VPNs into single incidents, separates observed facts from suspected causes, treats sleep/shutdown as monitoring gaps rather than outages, and exports redacted ISP-ready reports (PDF, HTML, Markdown, CSV, OIIF JSON).
- **Application Readiness & Verified Repairs (v2.0.0):** 18 service profiles (Teams, Zoom, GitHub, Docker, PyPI, npm, OpenAI, Anthropic, etc.) scored 0–100 across DNS → TCP → TLS → HTTP, plus 5-minute confirmation-gated repairs (DNS flush, address renewal, adapter restart) that measure before/after impact; admin-only steps are printed for the user rather than elevated silently.
- **Optional local extras:** Staged troubleshooter (`link → router → DNS → HTTPS → latency`), UPnP/open-port security audits (honestly labelled *configured* rather than overclaiming external reachability), redacted Claude/local-LLM explanations, Prometheus, and Home Assistant via MQTT.

**Real hardware bugs caught and fixed:** A failed internal Wi-Fi adapter now reports its Device Manager code instead of "no Wi-Fi"; a USB adapter's stale scan list led to requesting fresh scans via the Windows WLAN API; channel advice learned to recognize the user's own access points instead of recommending a jump onto another of their own channels.

**Maturity, labelled honestly:** v2.0.0, MIT licensed. Full test suite passes on Windows 11 and Linux (Python 3.9 / 3.12), and readiness/history DB ran on real Windows 11 Ethernet/Wi-Fi hardware; Linux/macOS run on captured OS output fixtures in CI, and the new v2.0.0 background service installer and active repair commands have not yet been verified on real machines.

Repo: [github.com/qmmughal/internet-monitor](https://github.com/qmmughal/internet-monitor) · [Live Demo](https://qmmughal.github.io/internet-monitor/demo/) · [Usage Guide](https://github.com/qmmughal/internet-monitor/blob/main/docs/USAGE.md)

---

## Frame — Local AI Video Studio on CPU-Only Laptops

Turns an idea, a script, or a folder of photos into a narrated, captioned video for Shorts, Reels, or YouTube without a cloud account or GPU. Design rule: every step must run on an ordinary laptop, and the app must say plainly what it cannot do.

**What it does:**
- **Local storyboarding & photo narration:** Ollama drafts scene-by-scene storyboards or narrates user photos; a setup check inspects RAM/GPU and picks models that fit (`qwen3:1.7b` up to 8B).
- **CPU image generation:** OpenVINO runs an int8 latent consistency model on CPU (~15 s per 512×768 image measured on a laptop), skipping unused 1.2 GB safety-checker weights to halve the download.
- **Offline English & Urdu voices + word-synced captions:** Piper voices via `sherpa-onnx` (commercially usable licenses only), exact word timings via Windows speech events or Whisper alignment preserving script spelling, with right-to-left Urdu shaping that never splits mid-word.
- **Product-grade packaging:** Single-process server, per-user Windows installer, Linux/macOS scripts, Docker, and CI smoke-testing each target.

**Real bugs caught by running it for real:** A 1B model leaving captions empty, Urdu translations returning Roman script, PyAV 19 breaking `faster-whisper`, an em dash breaking Windows PowerShell 5.1 script parsing, and PowerShell 5.1 stripping quotes from native arguments causing the installer to miss an existing Python installation — each now backed by a guard or test.

Repo: [github.com/qmmughal/texttovideo](https://github.com/qmmughal/texttovideo) · [Releases](https://github.com/qmmughal/texttovideo/releases/tag/v1.2.0)

---

## car-maintenance — Cross-Platform .NET MAUI Reference App

A native .NET MAUI reference application for iOS and Android tracking oil changes and vehicle maintenance schedules. Demonstrates a real cross-platform native build (not a web wrapper), a working local data model, and troubleshooting documentation written directly from real build issues hit along the way.

Repo: [github.com/qmmughal/car-maintenance](https://github.com/qmmughal/car-maintenance)
