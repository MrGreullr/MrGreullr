# Hi there, I'm Aimen Sadouki (`MrGreullr`) 👋

**Full-Stack .NET, React / TypeScript & Blazor Engineer** specializing in **Clean Architecture Modular Monoliths**, **dual-provider EF Core (PostgreSQL + SQL Server)**, and **AI-assisted engineering workflows**.

> 📍 **Location & Availability:** Algiers, Algeria (`UTC+1 / CET`) — full EU workday overlap & US Eastern morning overlap for **Remote / B2B** engineering roles.  
> 🎖️ **Accreditation:** Creator of **Colynex**, certified as an **Innovative Project** (*مشروع مبتكر*) by the Algerian Ministry of Knowledge Economy, Startups and Micro-enterprises.

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![EF Core 10](https://img.shields.io/badge/EF_Core_10-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![React 19](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white) ![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Dokploy](https://img.shields.io/badge/Dokploy-000000?style=flat-square) ![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square) ![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white)

---

## 🤖 AI-Assisted Engineering Workflow

I treat AI coding agents (**Claude Code**, **Cursor**, **GitHub Copilot**, **Antigravity**) as force multipliers inside strict architectural guardrails:
- **Custom Agent Skills (`agentskills.io`)**: I author and publish reusable procedural skills so AI agents scaffold migrations, tests, and Minimal APIs without breaking layer boundaries.
- **Automated Verification Gates**: Every workflow is backed by **xUnit**, **NetArchTest** architecture fitness rules, **TypeScript (`tsc -b`)**, and zero-DB EF Core drift assertions rather than manual spot-checks.

---

## 🌐 Public Open-Source Repositories

### 1. Enterprise Showcase & Boilerplate (`Website_Vetrine`) — *Open Source (MIT)*
**Repository:** [github.com/MrGreullr/Website_Vetrine](https://github.com/MrGreullr/Website_Vetrine)  
*Domain-Agnostic .NET 10 + React 19 Full-Stack Foundation*

<p align="center">
  <img src="./Resources/website-vitrine/vitrine-theme-studio.png" width="850" alt="Website_Vetrine Theme Studio" />
</p>

- **Stack:** **.NET 10** Clean Architecture (Minimal APIs), **EF Core 10** (PostgreSQL + SQL Server dual migrations + `InMemory` preview mode), **React 19**, **TypeScript**, **Vite**, **Tailwind CSS v4**, **Zustand**, **SignalR**, **Docker / Dokploy**.
- **Security & Auditing:** FIDO2/WebAuthn passkeys, TOTP 2FA, granular RBAC permissions, RFC 5869 HKDF + AES-256-GCM column encryption, SSRF URL validation, streaming upload quotas, and sequential **SHA-256 hash-chained Security & Data Audit Ledgers**.
- **White-Label Theme Studio & Media Pipeline:** 5 Light/Dark presets with `0ms` FOUC hydration, trilingual **`EN / FR / AR (RTL)`** CMS, and multi-provider media storage (Local, S3/R2, Azure Blob) with background WebP compression & EXIF stripping.
- **Verified Quality:** **205 passing xUnit tests** (including zero-DB dual-provider migration drift checks and `NetArchTest` rules) + `tsc -b && vite build`.

<details>
<summary>📸 <strong>Explore Website_Vetrine Captures</strong></summary>
<br />

| Public Storefront Hero | Backoffice Executive Dashboard |
| :---: | :---: |
| <img src="./Resources/website-vitrine/vitrine-hero.png" alt="Website_Vetrine Storefront Hero" /> | <img src="./Resources/website-vitrine/vitrine-dashboard.png" alt="Backoffice Executive Dashboard" /> |
| *Trilingual (`EN/FR/AR`) public showcase with Dark/Light switching and inquiry modal.* | *Admin dashboard tracking visitor inquiries, catalog items, variants, and storage quotas.* |

| Live Trilingual Site Content CMS | Immutable SHA-256 Security & Data Ledgers |
| :---: | :---: |
| <img src="./Resources/website-vitrine/vitrine-cms.png" alt="Site Content Control Panel CMS" /> | <img src="./Resources/website-vitrine/vitrine-audits.png" alt="Immutable Security and Data Ledgers" /> |
| *Runtime `EN / FR / AR` editor for hero copy, metrics, catalog headers, and SEO metadata.* | *Sequential hash-chained security and entity mutation audit trails with integrity verification.* |

</details>

---

### 2. AI Agent Skills (`agent-skills`) — *Open Source (MIT)*
**Repository:** [github.com/MrGreullr/agent-skills](https://github.com/MrGreullr/agent-skills)  
**Install:** `npx skills add MrGreullr/agent-skills --skill dual-provider-ef-migrations`

- **`dual-provider-ef-migrations`**: Production-tested [`agentskills.io`](https://agentskills.io) skill and deep-dive engineering guide for running **SQL Server and PostgreSQL** EF Core migrations from a single shared `DbContext`:
  - Isolated migration assemblies (`Infrastructure` vs `Migrations.PostgreSql`) with `IDesignTimeDbContextFactory` environment-variable switching.
  - Provider portability (`byte[] RowVersion` vs PostgreSQL `uint xmin`, `[Col]` vs `"Col"` filtered index quoting, C#-side defaults/case normalization, and `UPDLOCK, READPAST` vs `FOR UPDATE SKIP LOCKED`).
  - Zero-DB CI drift tests using `HasPendingModelChanges()` and `IMigrator.GenerateScript()`.

---

## 🏗️ Flagship Live Demo & Production Systems

### 3. Colynex Platform — Sovereign HR & Payroll Suite *(Live Demo | Private Source)*
**Live Demo:** [colynex.runasp.net](https://colynex.runasp.net/) | **Repository:** Private *(IP-Protected — Accredited Innovative Project)*

<p align="center">
  <img src="./Resources/colynex/colynex-landing-hero.png" width="850" alt="Colynex Live Platform Landing & Dashboard Preview" />
</p>

Colynex is a modular monolithic HR, biometric attendance, and statutory payroll suite engineered for Algerian labor law compliance and on-premise/private server deployments.

- **Tech Stack:** **.NET 10** (Minimal APIs, Modular Monolith), **EF Core 10** (SQL Server, PostgreSQL & SQLite), **React 19** (TypeScript, Vite, Tailwind CSS, shadcn/ui), **SignalR**, **Serilog**.
- **Live Payroll Engine Simulator (`POST /api/public/payroll/simulate`):** Real-time **Reverse Net-to-Gross** bisection engine calculating gross base salary, employee CNAS (9%), employer CNAS (26%), progressive IRG tax scales, exempt basket/transport allowances, and the 24,000 DZD SNMG floor.
- **Compliance & Exports:** Enforces Law 90-11, Law 83-11 (CNAS), Decree 97-473 (absence deductions), and 20-digit RIB checksums with ABEF / CSV / TXT / ISO 20022 XML bank wire exports.
- **Biometric Attendance & Security:** Built-in Web & QR Kiosk + adapters for ZKTeco (ADMS), Dahua, and Hikvision (ISAPI); paired with AES-256-GCM column encryption (NIN, CNAS, RIB), FIDO2/WebAuthn keys, RBAC, immutable audit ledgers, and trilingual **`AR (RTL) / FR / EN`** UI.

<details>
<summary>📸 <strong>Explore Colynex Live Captures</strong></summary>
<br />

| Live Net-to-Gross Payroll Simulator | Modular Architecture & Statutory Compliance Ledger |
| :---: | :---: |
| <img src="./Resources/colynex/colynex-payroll-simulator.png" alt="Colynex Live Payroll Engine Simulator" /> | <img src="./Resources/colynex/colynex-modules-compliance.png" alt="Colynex Modules and Statutory Compliance Ledger" /> |
| *Interactive target-net-to-gross calculator on `colynex.runasp.net` computing CNAS, IRG, and employer cost in real time.* | *Modular monolith capabilities alongside Law 90-11, CNAS, Decree 97-473, and ISO 20022 compliance.* |

| Operational HR & Payroll Dashboard | Appointments & Biometric Punch Kiosk |
| :---: | :---: |
| <img src="./Resources/colynex/colynex-dashboard.png" alt="Colynex Operational Dashboard" /> | <img src="./Resources/colynex/colynex-kiosk-appointments.png" alt="Appointments and Punch Kiosk" /> |
| *Executive overview: active headcount, pending dossiers, scheduled HR interviews, gross payroll cycle, and approval queue.* | *HR interview/medical scheduling alongside the integrated self-service attendance kiosk.* |

</details>

<!-- ---

### 4. Additional Shipped & Active Projects

| Project | Status | Stack & Highlights |
| :--- | :--- | :--- |
| **Promotion Immobilière El-Ofok** ([elofokpromotion.com](https://elofokpromotion.com/)) | Live Production *(Private Source)* | **.NET 10 + PostgreSQL + React 19 + Docker/Dokploy**; multi-criteria residence catalog, side-by-side comparator, interactive room-hotspot blueprint inspector, Schema.org JSON-LD SEO. |
| **Monalisa Platform** ([monaliza.runasp.net](http://monaliza.runasp.net/)) | Active Development *(Private Source)* | **.NET 10 + EF Core 10 (SQL Server & PostgreSQL) + React 19**; multi-vendor services marketplace, escrow token wallet, Chargily Pay v2 integration, SignalR notifications, `EN/FR/AR (RTL)`. |
| **Colynex Services HQ** | Internal / Private | **.NET 10 + React 19 + Tailwind v4**; 4-module agency platform with 8-stage inquiry CRM, scope/budget estimator, and CMS. |
| **`MrGreullr/C-HR-Manager`** | Alpha Baseline | Foundational **ASP.NET Core** HR & attendance prototype that evolved into Colynex. | -->

---

## 🛠️ Technical Skills & Tools

| Area | Technologies |
| :--- | :--- |
| **Backend** | **C#**, **.NET 10**, ASP.NET Core Minimal APIs, Clean Architecture, Modular Monolith, Outbox Pattern, SignalR |
| **Frontend** | **React 19**, **TypeScript**, **Blazor**, Vite, **Tailwind CSS 4**, shadcn/ui, Zustand, `react-i18next` (`EN / FR / AR` RTL) |
| **Data & Migrations** | **Entity Framework Core 10**, PostgreSQL (`Npgsql`), SQL Server, SQLite, Dual-Provider Migrations |
| **Security & Testing** | **FIDO2 / WebAuthn**, JWT + HttpOnly Cookies, HKDF AES-256-GCM, SHA-256 Audit Ledgers, **xUnit**, FluentAssertions, `NetArchTest` |
| **AI & DevOps** | **Claude Code**, **Cursor**, **GitHub Copilot**, **Antigravity** (`agentskills.io`), Docker, Dokploy, GitHub Actions, Git |

---

## 📫 Let's Connect

* **LinkedIn:** [Aimen Sadouki](https://www.linkedin.com/in/aimen-sadouki)
* **Email:** [sadoukiaimen@gmail.com](mailto:sadoukiaimen@gmail.com)
* **GitHub:** [github.com/MrGreullr](https://github.com/MrGreullr)
