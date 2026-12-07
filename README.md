# Hi there, I'm SADOUKI Aimen (Mr.Greullr) 👋

I am a **Full-Stack .NET & React Developer** focused on building **Clean Architecture Modular Monoliths**, enterprise SaaS platforms, and production-grade web applications across **.NET 10 / C#** and **React 19 / TypeScript**.

> 🎖️ **Accreditation:** Author of **Colynex**, officially certified as an **Innovative Project** (*مشروع مبتكر*) by the Algerian Ministry of Knowledge Economy, Startups and Micro-enterprises.

---

## 🚀 Featured Projects

### 1. Colynex Platform — Sovereign ERP & HCM Suite *(In Active Development)*
**Live Demo:** [colynex.runasp.net](https://colynex.runasp.net/) | **Repository:** `MrGreullr/Colynex_Project` *(evolved from `MrGreullr/C-HR-Manager`)*  
*Accredited Innovative Project — Algerian Ministry of Knowledge Economy, Startups & Micro-enterprises*

<p align="center">
  <img src="./Resources/colynex/colynex-hero.png" width="850" alt="Colynex Platform Hero Preview" />
</p>

Colynex is a production-grade, modular monolithic ERP and Human Capital Management suite engineered to modernize workforce operations, biometric attendance, and statutory Algerian payroll compliance.

* **Tech Stack:** **.NET 10** (C# 14 Minimal APIs), **Entity Framework Core 10** (schema-isolated bounded contexts across SQL Server, PostgreSQL & SQLite), **React 19** (TypeScript, Vite, Tailwind CSS 4, shadcn/ui), **SignalR**, **Serilog**.
* **Modular Monolith & Edge Hardware:** Separated into isolated modules (`Hr`, `Attendance`, `Payroll`, `Approvals`, `Inquiries`, `Core`) communicating via `IColynexModule`, cross-module provider contracts, and `IEventBus` integration events—paired with **`Colynex.Hardware`**, a Python 3.11 Raspberry Pi Zero 2 W biometric kiosk daemon (Waveshare 2.13" E-Paper display, AS608 optical fingerprint reader, M803D barcode scanner, offline SQLite spooling).
* **Algerian Payroll & Labor Compliance:** Enforces Loi 90-11, CNAS (9% / 26%), progressive Article 104 CIDTA IRG scales, SNMG minimum wage floors, ABEF interbank wire batch exports, and a bisection **Reverse Net-to-Gross Salary Calculator** (`IReverseSalaryCalculator`) converging in $\le 25$ iterations ($<0.5\text{ DZD}$ margin).
* **Security & Quality:** FIDO2/WebAuthn hardware keys, RFC 5869 HKDF-SHA256 + AES-256-GCM authenticated column encryption, Outbox Pattern auditing, $O(1)$ `CancellationTokenSource` prefix cache invalidation, trilingual `EN / FR / AR (RTL)` UI, and **854 passing xUnit tests**.

<details>
<summary>📸 <strong>Explore Colynex Feature Captures (1920×1080 Viewport)</strong></summary>
<br />

| Overview & Operational Dashboard | Appointments & Biometric Punch Kiosk |
| :---: | :---: |
| <img src="./Resources/colynex/colynex-dashboard.png" alt="Colynex Dashboard" /> | <img src="./Resources/colynex/colynex-kiosk-appointments.png" alt="Appointments and Punch Kiosk" /> |
| *Unified executive dashboard: active headcount, pending dossiers, scheduled HR interviews, gross payroll cycle, and approval queue.* | *HR interview/medical scheduling alongside the integrated self-service biometric attendance kiosk (Fingerprint, QR Badge, Web Kiosk).* |

| Employee Onboarding & Reverse Salary Calculator | Statutory Contract Generator & Clauses |
| :---: | :---: |
| <img src="./Resources/colynex/colynex-reverse-salary.png" alt="Reverse Net-to-Gross Salary Calculator" /> | <img src="./Resources/colynex/colynex-contracts.png" alt="Law 90-11 Contract Generator" /> |
| *Real-time Net-to-Gross bisection engine calculating exact gross base salary, CNAS, IRG tax, and exempt allowances from a target net wage.* | *Loi 90-11 compliant CDI/CDD contract drafting with statutory bonuses, probation periods, and customizable legal clauses.* |

| Key Implemented Modules |
| :---: |
| <img src="./Resources/colynex/colynex-modules.png" width="700" alt="Colynex Core Modules" /> |
| *Loans & Salary Advances, Leave & RTT ledgers, Shift Simulations, Appointments, Official Printables (payslips/certificates/ABEF), and Mobile ESS roadmap.* |

</details>

---

### 2. Promotion Immobilière El-Ofok (`Ofouk`) *(Live Production)*
**Live Production Website:** [elofokpromotion.com](https://elofokpromotion.com/) | **Repository:** `Digital-Smile-Agency/Ofouk`  
*Luxury Architectural Showcase & Residence Explorer*

<p align="center">
  <img src="./Resources/ofok/ofok-hero.png" width="850" alt="Promotion Immobilière El-Ofok Production Homepage" />
</p>

The live production digital platform for **Promotion Immobilière El-Ofok** (premier real estate developer in Algiers), engineered to showcase high-standing residential developments (*Résidence Oumniya*, *Résidence Amira*) for local buyers and diaspora investors.

* **Tech Stack:** **.NET 10** (Minimal APIs), **Entity Framework Core 10**, **PostgreSQL**, **React 19** (TypeScript, Vite 6, Tailwind CSS 4, Zustand), **Docker / Dokploy**.
* **Interactive Architectural Explorer:** Multi-criteria catalog search (`Localisation`, `Typologie`, `Avancement`), side-by-side **Comparateur de Résidences** drawer, and an interactive **Floor-Plan & Room Hotspot Inspector** (`#plans`) with numbered room pins (`Chambre parentale`, `Séjour / cuisine`, `Salle d'eau`, `Hall`), m² breakdowns, 1:50 fullscreen plan lightbox, and printable `Fiche du lot`.
* **Commercial Concierge & Compliance:** Pre-populated WhatsApp quote requests per apartment lot, showroom booking, visitor document upload dropzone, Algerian **Loi 11-04 (VSP)** & **FGCMPI** guarantees, Schema.org `RealEstateAgent` / `RealEstateListing` JSON-LD SEO, and a dedicated Client/Admin portal (`/login`).
* **Testing:** Backed by **153+ automated xUnit tests** covering catalog queries, domain rules, and security policies.

<details>
<summary>📸 <strong>Explore El-Ofok Production Feature Captures (1920×1080 Viewport)</strong></summary>
<br />

| Residences Catalog & Filter Engine | Side-by-Side Residence Comparator |
| :---: | :---: |
| <img src="./Resources/ofok/ofok-catalog.png" alt="Ofok Residences Catalog" /> | <img src="./Resources/ofok/ofok-comparator.png" alt="Ofok Residence Comparator" /> |
| *Database-driven multi-criteria filtering and live showcase cards for Résidence Amira and Résidence Oumniya.* | *Floating comparator drawer comparing status, lot count, delivery timeline, and Loi 11-04 VSP guarantees side by side.* |

| Interactive Blueprint & Room Hotspot Inspector | Fullscreen 1:50 Architectural Plan Lightbox |
| :---: | :---: |
| <img src="./Resources/ofok/ofok-blueprint-inspector.png" alt="Ofok Interactive Blueprint Inspector" /> | <img src="./Resources/ofok/ofok-fullscreen-plan.png" alt="Ofok Fullscreen Architectural Plan" /> |
| *Floor-level slicer and clickable room hotspots synced with live surface breakdowns, Fiche du lot printing, and WhatsApp quotes.* | *High-resolution fullscreen modal displaying the 1:50 architectural plan for F4 Grand Standing apartments (`106.36 m²`).* |

</details>

---

### 3. Web-Vitrines Boilerplate (`Website_Vetrine`)
**Live Demo:** [website-vetrine.runasp.net](https://website-vetrine.runasp.net/) | **Repository:** `MrGreullr/Website_Vetrine`  
*Domain-Agnostic Enterprise Showcase, CMS & Governance Foundation*

<p align="center">
  <img src="./Resources/website-vitrine/vitrine-theme-studio.png" width="850" alt="Web-Vitrines Branding and Theme Studio" />
</p>

A reusable, domain-agnostic full-stack foundation built for rapidly shipping **Enterprise Showcases**, white-label digital storefronts, and governance backoffice portals while preserving full Clean Architecture separation.

* **Tech Stack:** **.NET 10** Clean Architecture (Minimal APIs), **Entity Framework Core** (PostgreSQL / SQL Server), **React 19** (TypeScript, Vite, Tailwind CSS 4, Zustand, `react-i18next`), **SignalR**, **MailKit**.
* **Dynamic White-Label Theme Studio & CMS:** Includes live curated theme presets (*Onyx Minimal*, *Executive Slate*, *Emerald Luxury*, *Champagne Warm*, *Sapphire Tech*) with instant CSS variable injection (`0ms` FOUC hydration), paired with a **Site Content Control Panel** editing storefront copy and media in **EN / FR / AR (native RTL)** without redeploying.
* **Media Optimization Pipeline:** Multi-provider storage abstraction (Local Disk, Azure Blob, AWS S3 / Cloudflare R2) with automated background WebP compression (`Q=78`), EXIF/GPS stripping, responsive `srcset` generation, and real-time disk quota telemetry.
* **Verified PageSpeed & Production Performance:** Audited across all 6 production routes (`/`, `/catalog`, `/catalog/sample-project-alpha`, `/about`, `/actualites`, `/contact`) achieving **100 Desktop Performance** (`0.2–0.6s` LCP, `0–30ms` TBT), **96–100 Mobile Performance** (`0.9s` FCP, `0.001` CLS via SSR pre-hydration hero shell & WebP `Q=78` `srcset`), **100 Best Practices** (HTTPS + HSTS + COOP + strict `script-src 'self'`), and **100 SEO & Agentic** (SSR Meta + Schema.org), with bundle payload reduced **71%** (`165.3 KB → 47.4 KB gz`) via on-demand locale chunks & lazy auth SignalR.
* **Cryptographic Security & Testing:** FIDO2/WebAuthn passkeys, TOTP 2FA, granular RBAC matrix, HKDF AES-256-GCM column encryption, dual sequential **SHA-256 hash-chained Security & Data Audit Ledgers** with integrity verification, and **205 automated xUnit / NetArchTest tests**.

<p align="center">
  <img src="./Resources/website-vitrine/linkedin-pagespeed-showcase.png" width="850" alt="Enterprise Showcase PageSpeed Performance Benchmark" />
</p>

<details>
<summary>📸 <strong>Explore Web-Vitrines Storefront & Backoffice Captures (1920×1080 Viewport)</strong></summary>
<br />

| Public Storefront Hero | Solutions Catalog & Multi-Criteria Filter |
| :---: | :---: |
| <img src="./Resources/website-vitrine/vitrine-hero.png" alt="Web-Vitrines Storefront Hero" /> | <img src="./Resources/website-vitrine/vitrine-catalog.png" alt="Web-Vitrines Catalog" /> |
| *Trilingual (`EN/FR/AR`) public vitrine with Dark/Light switching, management drawer, and inquiry modal.* | *Filterable catalog with Grid/List modes and configurable solution tiers.* |

| Solution Detail & Architecture KPIs | Backoffice Executive Dashboard |
| :---: | :---: |
| <img src="./Resources/website-vitrine/vitrine-detail.png" alt="Solution Detail KPIs" /> | <img src="./Resources/website-vitrine/vitrine-dashboard.png" alt="Backoffice Executive Dashboard" /> |
| *Performance metrics, technical specifications, and 8 modular pricing variants wired to direct inquiry forms.* | *Operational overview tracking visitor inquiries, active catalog items, variants, and media storage quotas.* |

| Live Trilingual Site Content CMS | Media Library & WebP Pipeline |
| :---: | :---: |
| <img src="./Resources/website-vitrine/vitrine-cms.png" alt="Site Content Control Panel CMS" /> | <img src="./Resources/website-vitrine/vitrine-media.png" alt="Media Library and Digital Pipeline" /> |
| *No-code `EN / FR / AR` editor for hero copy, metrics, catalog headers, regions, news, and SEO metadata.* | *Real-time host storage telemetry, category quota breakdown, and WebP asset management.* |

| Immutable SHA-256 Security & Data Ledgers |
| :---: |
| <img src="./Resources/website-vitrine/vitrine-audits.png" width="700" alt="Immutable Security and Data Ledgers" /> |
| *Sequential hash-chained security and entity mutation audit trails with one-click cryptographic ledger verification.* |

</details>

---

### 4. Colynex Service — Agency Platform & Headquarters (`Colynex_Services`)
**Repository:** `MrGreullr/Colynex_Services` | **Verification:** Executed locally on `.NET 10` (SQLite) + `React 19` (`Vite` via `SpaProxy`)  
*Creative, Branding & Enterprise Digital Solutions Agency HQ*

<p align="center">
  <img src="./Resources/colynex-service/agency-hero.png" width="850" alt="Colynex Service Agency Hero" />
</p>

An agency communication platform and internal operations headquarters built on a **60-25-10 brand design system** (Deep Navy `#0D2226`, Warm Cream `#F4F1E8`, Electric Blue `#169CDC`) with hardware-calibrated animations tuned for low-spec hardware and slow connections.

* **Tech Stack:** **.NET 10** (C# 14 Minimal APIs, EF Core 10), **React 19** (TypeScript, Tailwind CSS v4, `Motion`, `Lenis` smooth scrolling, `Space Grotesk` & `Outfit` typography).
* **4 Modular Monolith Agency Modules:**
  * `Inquiries`: 8-stage sales pipeline CRM (`New` → `Won`/`Lost`), executive consultation booking, and interactive **Project Scope & Budget Estimator**.
  * `Portfolio` & `AgencyCms`: Case studies, KPI metrics, and live CMS sections with instant cache eviction.
  * `Clients`: Enterprise client registry (`CLI-YYYY-XXX`) and project milestone tracker (`PRJ-YYYY-XXX`).
* **Interactive Engineering Sandbox & Testing:** Live vector geometry rotation/palette playground, LCP speed benchmark showcase, 4-discipline filterable services, and **141 passing xUnit tests**.

<details>
<summary>📸 <strong>Explore Colynex Service Local Demo Captures (1920×1080 Viewport)</strong></summary>
<br />

| Filtered 4-Discipline Services Explorer | Interactive Engineering Sandbox |
| :---: | :---: |
| <img src="./Resources/colynex-service/agency-services.png" alt="Colynex Service Disciplines" /> | <img src="./Resources/colynex-service/agency-sandbox.png" alt="Interactive Engineering Sandbox" /> |
| *Filterable service breakdown across Branding & Creative, Digital & Marketing, Technology & Digital Solutions, and Business & Management.* | *Interactive vector mark rotation & palette switcher alongside LCP benchmark and sovereign cloud architecture tabs.* |

| Interactive Project Scope & Budget Estimator |
| :---: |
| <img src="./Resources/colynex-service/agency-estimator.png" width="700" alt="Project Scope and Budget Estimator" /> |
| *Multi-service scope selector with budget range, project timeline, and direct estimate submission wired to the 8-stage CRM API.* |

</details>

---

### 5. Monalisa Platform — Multi-Vendor Creative & Services Marketplace *(In Active Development)*
**Live Demo:** [monaliza.runasp.net](http://monaliza.runasp.net/) | **Repository:** `MrGreullr/Monalisa`  
*Algeria's Multi-Vendor Creative Directory, Escrow Token Economy & Enterprise Admin Workbench*

<p align="center">
  <img src="./Resources/monalisa/monalisa-hero.png" width="850" alt="Monalisa Marketplace Hero Preview" />
</p>

Monalisa is a modular monolithic multi-vendor services marketplace and creative directory tailored for Algeria's 69 Wilayas, combining geo-targeted vendor storefronts with an escrow-backed token economy, Chargily e-Pay v2 integration, and enterprise governance.

* **Tech Stack:** **.NET 10** Clean Architecture (Minimal APIs, Modular Monolith), **Entity Framework Core 10** (SQL Server & PostgreSQL), **React 19** (TypeScript 6, Vite, Tailwind CSS v4, Zustand, `react-i18next`), **SignalR**, **Serilog**.
* **Escrow Token Economy & Sponsorship Governance:** Vendors purchase DZD Token Packs via **Chargily Pay v2 (EDAHABIA / CIB)** or Bank/CCP transfer, spend tokens on Listing/Portfolio Slot Extensions, and submit tiered **Sponsorships** (`Bronze`, `Silver`, `Gold`, `Platinum`) and **Super Deals** using an escrow-on-approval ledger (`AvailableBalance` + `HeldBalance`) reviewed by Admins and Moderators.
* **Admin Monetization, Sales Campaigns & Notifications:** Dedicated `/admin/monetization` workbench for configuring Token DZD rates, boost costs over period, automated/promo-code sales campaigns with immutable checkout snapshots, bulk vendor token giveaways, and real-time role/permission-targeted SignalR notifications.
* **Enterprise CMS, Media & Security:** Trilingual `EN / FR / AR (RTL)` **Site Content Control Panel**, SuperAdmin Payment Gateways configuration (`/admin/settings?tab=payments`), Cloudflare R2/S3 direct presigned media pipeline with WebP conversion, RBAC permissions matrix, TOTP 2FA, and **SHA-256 SIEM & Data Audit Ledgers** backed by automated xUnit and Vitest test suites.

<details>
<summary>📸 <strong>Explore Monalisa Feature Captures (1920×1080 Viewport)</strong></summary>
<br />

| Multi-Vendor Creative Marketplace | Vendor Token Wallet & Escrow Promotions |
| :---: | :---: |
| <img src="./Resources/monalisa/monalisa-marketplace.png" alt="Monalisa Marketplace Catalog" /> | <img src="./Resources/monalisa/monalisa-vendor-tokens.png" alt="Vendor Token Wallet and Promotions" /> |
| *Geo-targeted creative directory across Algeria's 69 Wilayas with category filtering and priority-ranked sponsored listings.* | *Vendor dashboard displaying Token Wallet balances (Available, Held in Escrow, Lifetime Spent), Token Packs, Sponsorships, and Slot Extensions.* |

| Admin Token Pricing & Tiered Boost Governance | SuperAdmin Chargily e-Pay & Bank Transfer Config |
| :---: | :---: |
| <img src="./Resources/monalisa/monalisa-admin-monetization.png" alt="Admin Token Prices and Tiered Boost Costs" /> | <img src="./Resources/monalisa/monalisa-admin-payments.png" alt="SuperAdmin Payment Gateways Configuration" /> |
| *Granular control over DZD-to-Token pack pricing, Sponsorship tier costs over period, priority boosts, campaigns, and giveaways.* | *Encrypted runtime configuration for Chargily Pay (Sandbox/Live + Webhook Secret) and Algerian CCP / Bank Transfer instructions.* |

| Live Trilingual Site Content CMS (`EN / FR / AR`) |
| :---: |
| <img src="./Resources/monalisa/monalisa-admin-cms.png" width="700" alt="Monalisa Trilingual Site Content CMS" /> |
| *Zero-redeploy storefront editor supporting native Arabic RTL, French, and English copy alongside the WebP media library.* |

</details>

---

## 📦 Additional Engineering Repositories

| Repository | Domain | Tech Stack & Highlights |
| :--- | :--- | :--- |
| **`MrGreullr/fruit-distribution`** *(Verified locally)* | Wholesale Agricultural ERP & Tablet POS | **.NET 10 + React 19 + shadcn/ui**; tablet PIN & admin auth, purchase/sales tickets, basket tare & net weight engine, lot accumulation, customer/supplier debt ledgers (`53` xUnit test methods). |
| **`MrGreullr/C-HR-Manager`** | HR & Attendance Alpha Baseline | Foundational **ASP.NET Core** labor compliance prototype implementing Algerian shift patterns, leave accruals, RTT ledgers, and attendance processing that evolved into Colynex. |

---

## 🛠️ Technical Skills & Tools

| Area | Technologies |
| :--- | :--- |
| **Backend Development** | **C#**, **.NET 10**, ASP.NET Core (Minimal APIs), Modular Monolith & Clean Architecture, Outbox Pattern, SignalR |
| **Frontend Development** | **React 19**, **TypeScript**, Vite, **Tailwind CSS 4**, shadcn/ui, Zustand, Motion, Lenis, Multilingual / RTL (`AR`, `FR`, `EN`) |
| **Data & Databases** | **Entity Framework Core 10**, PostgreSQL, SQL Server, SQLite |
| **Security & Quality** | **FIDO2 / WebAuthn**, JWT + HttpOnly Cookies, HKDF AES-256-GCM Encryption, SHA-256 Audit Ledgers, **xUnit**, FluentAssertions, NetArchTest |
| **Tools & Deployment** | Git, GitHub, Docker, Dokploy, IIS / MonsterASP, PowerShell |

---

## 📫 Let's Connect

* **LinkedIn:** [Aimen Sadouki](https://www.linkedin.com/in/aimen-sadouki)
* **Email:** [sadoukiaimen@gmail.com](mailto:sadoukiaimen@gmail.com)
* **Resume:** [Download Resume PDF 📥](https://drive.google.com/file/d/1M3RgCHnetHVsHkqHzkhQd6NGlnrpXSwj/view?usp=sharing)
