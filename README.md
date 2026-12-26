<div align="center">

<!-- Animated Local SVG Header (commit rajesh-header.svg to your repo root) -->
<img src="./rajesh-header.svg" width="100%" alt="Rajesh S — Hybrid Solutions Engineer" />

<br/>

**Bridging Business Finance, Enterprise Data, and Full-Stack Code**

[LinkedIn](https://www.linkedin.com/in/rajeshsj12/) &nbsp;•&nbsp; [GitHub](https://github.com/rajeshsj12) &nbsp;•&nbsp; [LeetCode](https://leetcode.com/u/rajeshsj12/) &nbsp;•&nbsp; `rajeshsj126@gmail.com`

📍 **Chennai, Tamil Nadu, India** &nbsp;•&nbsp; 🎓 **MBA (Operations & Business Analytics)** &nbsp;•&nbsp; ⚙️ **BE (Mechanical Engineering)**

</div>

---

## 👨‍💻 About Me (Code Mode)

```python
class RajeshS:
    def __init__(self):
        self.role = "Hybrid Solutions Engineer (Business + Data + Code)"
        self.experience = "~6.5 years (3 yrs Operations + ~3.5 yrs Analytics, BI & Software)"
        self.education = [
            "MBA in Operations & Business Analytics (Anna University, CGPA: 7.9)",
            "BE in Mechanical Engineering (Anna University, CGPA: 6.7)",
        ]
        self.core_tracks = [
            "EPM & FP&A Systems (Jedox, OLAP, COA/GL Reconciliation)",
            "BI & Data Engineering (SQL, ETL/ELT, Microsoft Fabric, Power BI)",
            "Full-Stack & AI Automation (Next.js, M365 Graph API, Python FastMCP)",
        ]
        self.currently_exploring = [
            "Model Context Protocol (MCP) Architectures",
            "Metadata-Driven EPM Governance",
            "Agentic AI & Text-to-DAX Workflows",
        ]
```

### 📊 Key Impact Highlights

<div align="center">
  <!-- Animated Local SVG Metrics Strip (commit rajesh-metrics.svg to your repo root) -->
  <img src="./rajesh-metrics.svg" width="100%" alt="Key Impact Metrics" />
</div>

| **35% Faster** | **50% Reduction** | **100% Accuracy** | **20% Cleared** |
| :---: | :---: | :---: | :---: |
| Enterprise ETL data-loading cycles | Ad-hoc reporting turnaround via AI Text-to-DAX | Reconciliation across 50+ GL & CapEx accounts | Aging warehouse inventory at Bosch India |

---

## 🛠️ Core Technical Stack

| Category | Technologies & Capabilities |
| :--- | :--- |
| **Database & SQL** | `MySQL` (Stored Procedures, Triggers, Views, Joins) · `PostgreSQL` · `Oracle SQL` · `SQL Server` · Window Functions · Calendar Spine-Filling · ACID Compliance · 1NF–3NF Normalization · Table Partitioning |
| **ETL, Data & EPM** | `ETL/ELT Pipelines` · `Jedox Web` (ETL Server, UI-Based Transformations, Mapping Tables, OLAP Cubes & Business Rules, Self-Service Templates) · `Jedox OData API` · Dynamic Model Contracts · Role-Based Cube Mapping · `Groovy` Scripting · Metadata-Driven ETL · Multi-Source Ingestion (SFTP, CSV, Excel, SQL) |
| **BI & Analytics** | `Microsoft Fabric` · `Power BI` (Semantic Models, DAX, Power Query, Power Pivot) · `Tableau` · `Tableau Prep` · `Python` (Pandas, SQLAlchemy, Scikit-learn, Matplotlib, Seaborn) · Advanced Excel |
| **AI & GenAI** | `Model Context Protocol (MCP)` · `FastMCP` (Python MCP SDK) · Natural Language-to-OLAP Querying · AI Text-to-DAX Generation · Semantic Model AI Querying · Agentic AI Workflows · Prompt Engineering · AI-Assisted Code Review & QA Automation |
| **Full-Stack Web** | `Next.js` · `React.js` · `Node.js` · `JavaScript` · `HTML5` · `CSS3` · RESTful APIs · `Firebase` · `Supabase` · `WordPress` (Live Page & Blog Deployment) · Web UI/UX |
| **Cloud & Enterprise** | `Microsoft Graph API` · `Office.js Add-in API` · `Power Automate` · `Vercel` · `Docker` · `Linux (Ubuntu)` · `SAP ERP` · `Git/GitHub` · CI/CD Deployment Workflows · `pytest` |
| **Domain & Methods** | Financial Data Reconciliation · Chart of Accounts (COA) & GL/CapEx Mapping · Data Quality & Validation · Gap Analysis · Root Cause Analysis · Agile |

---

## 🌟 Featured Architecture & Case Studies

### 1. Read-Only Multi-Tenant MCP Server for Conversational EPM Analytics
*Enterprise AI & Financial Analytics Architecture*

```mermaid
flowchart LR
    A["💬 Natural Language KPI Query"] --> B["⚡ FastMCP Server (Python 3.11+)"]
    B --> C["🔒 Tenant & User Rights Filter"]
    B --> D["📜 Model Contract & Registry Auto-Reload"]
    B --> E["📅 Period Resolver & Chart Hints"]
    C & D & E --> F["🌐 HTTPS OData Client"]
    F --> G[("🧊 Live OLAP Cubes")]
```

- **Challenge:** Enable business leaders to query multi-dimensional financial KPIs in plain English without duplicating OLAP calculations in application code, breaking when admins rename cubes or dimensions, or exposing sensitive figures in logs.
- **What Was Done:**
  - Architected a strictly **read-only, multi-tenant MCP server** in **Python 3.11+** using the **FastMCP SDK**, integrating with enterprise OLAP cubes via **HTTPS OData APIs** across cleanly separated single-responsibility modules (tenant routing, contract validation, HTTP client, registry, period resolution, query execution, views, presentation, and logging).
  - Engineered a metadata-driven **Model Contract** and **Registry Version** auto-reload layer mapping abstract code roles to live cube/dimension names—absorbing model renames, reordered dimensions, and new metrics automatically with zero code redeployments.
  - Built natural-language term resolution with single-turn ambiguity clarification, fiscal period attribute mapping, automated red/amber health-threshold flagging, and structured chart-hint outputs (`tile`, `bar`, `line`, `waterfall`, `Sankey`).
  - Enforced multi-tenant URL isolation, per-user identity and access-rights filtering, session-scoped caching (zero persistent storage of financial figures), and usage audit logging that excludes all numeric values.
- **Knowledge Gained & Validation:** Mastered MCP tool/resource/prompt design, decoupled enterprise EPM governance, and multi-layered automated testing—implementing server-side registry checks, go-live security/rights health checks, database rename drills, and `pytest` golden-question suites to verify exact accuracy against OLAP source cubes.

### 2. OLAP ETL Modernization & Financial Reconciliation *(UVID Consulting)*
- Refactored legacy ETL pipelines across SQL, CSV, Excel, and SFTP sources into a modular framework using **SQL window functions (calendar spine-filling)** and minimal **Groovy** scripts.
- Built **10+ self-service Jedox Web templates** and optimized OLAP business rules—cutting data-loading cycles by **35%**, accelerating query speeds by **40%**, and reconciling **50+ GL and CapEx accounts** during a COA restructuring with **100% accuracy**.

### 3. AI-Driven Text-to-DAX Analytics Portal *(UVID Consulting)*
- Pioneered a custom **Next.js** portal integrated with **Microsoft Fabric Power BI semantic models** and an AI engine that translates plain-English questions into dynamic **DAX** queries—cutting ad-hoc reporting turnaround by **50%**.

### 4. Enterprise Microsoft 365 Signature Automation *(UVID Consulting)*
- Engineered an internal **Next.js** app deployed on **Vercel** and integrated with **Microsoft Graph API** and **Office.js Add-in API** for dynamic branded Outlook signature injection and profile sync—adopted by **100% of corporate staff**, saving **10+ hours/month** in manual IT updates.

### 5. Real-Time Warehouse BI & Aging Inventory Liquidation *(Bosch India)*
- Automated **Oracle SQL to Power BI** refresh pipelines across **10,000+ SKU locations**, saving **8+ hours/week**, improving high-rack space utilization by **10%**, and clearing **20% of aging stock** within 5 months.

---

## 💼 Career Progression

```mermaid
timeline
    title ~6.5 Years Combined Experience (Operations + Analytics, BI & Software)
    2018 – 2021 : Nova Carbons Pvt Ltd : Production Supervisor (Tirunelveli)
    2021 – 2023 : Anna University : MBA – Operations & Business Analytics (CGPA 7.9)
    Feb – Jul 2023 : Bosch India : Dashboard Developer & Data Analyst Intern
    2023 – 2025 : Reliance Retail Ltd : Senior Executive – Operations (Chennai)
    Sep 2025 – Present : UVID Consulting : Software & Data Solutions Engineer (Chennai)
```

<details>
<summary><b>📋 Expand Detailed Experience Highlights</b></summary>

- **UVID Consulting (Sep 2025 – Present):** Modernized SQL/Groovy OLAP ETL pipelines (-35% load time, 100% GL/CapEx reconciliation); built 10+ Jedox Web self-service templates; pioneered Next.js + Microsoft Fabric Text-to-DAX portal; engineered M365 Graph API / Office.js Outlook add-in; published 40+ WordPress pages and 30+ blog posts (+50% publishing speed, +25% engagement).
- **Reliance Retail Ltd (Oct 2023 – Apr 2025):** Reduced operational bottlenecks by 15% across 5+ core processes via Advanced Excel gap analysis; extracted and reconciled 10,000+ SAP ERP rows for 100% accurate weekly executive KPI reports; cut JioMart order processing delays by 12% across 3 regional hubs.
- **Bosch India (Feb 2023 – Jul 2023):** Automated Oracle SQL to Power BI refresh pipelines (8+ hrs/week saved); improved high-rack utilization by 10% across 10,000+ SKU locations; cleared 20% of aging stock within 5 months.
- **Nova Carbons Pvt Ltd (Jun 2018 – Jun 2021):** Supervised a 15+ member manufacturing team (+12% daily production efficiency); authored 15+ SOPs (-10% onboarding time and defect rates); reduced equipment idle time by 8% across 3 daily shifts.

</details>

---

## 🚀 Technical Projects

| Project | Stack | Key Outcome |
| :--- | :--- | :--- |
| **Full-Stack Enterprise Web Platform & QA** | `Next.js` `React.js` `Node.js` `MySQL` `Firebase` `Supabase` | Built 2 multi-module enterprise apps (approvals, booking, orders); resolved 25+ critical bugs pre-launch. |
| **ACID-Compliant Sales Order Database** | `MySQL` `Stored Procedures` `Triggers` `3NF` | Engineered 8 stored procedures & 18 triggers (`AFTER UPDATE`) for cart validation and 100% rollback readiness. |
| **E-Commerce Pipeline & Low-Stock Alerts** | `PostgreSQL` `3NF ERD` `Power BI` `DAX` | Modeled 10+ normalized tables feeding live Power BI dashboards with `<200` unit low-stock alerts. |
| **Strategic Sales & Profitability Analyzer** | `Power BI` `DAX` `Power Query` `Excel` | Analyzed 2+ years of sales history to isolate margin drivers and top 20% profitable accounts. |
| **Macro-Economic & Health Dashboard** | `Power BI` `Data Modeling` | Interactive multi-page dashboard tracking GDP, inflation, and unemployment across 5+ nations. |

---

## 🎓 Education & Certifications

- **MBA – Operations & Business Analytics** — Anna University, Tirunelveli *(Jun 2021 – Apr 2023)* · CGPA: **7.9**
- **BE – Mechanical Engineering** — Anna University (VOC College of Engineering), Thoothukudi *(Jul 2013 – Apr 2017)* · CGPA: **6.7**

<details>
<summary><b>🏅 Certifications (4)</b></summary>

- **Data Analytics Full Stack (Python, SQL, Power BI)** — SLA Institute *(Jul 2025)*
- **Python 101 for Data Science, Machine Learning & Data Visualization with Python** — IBM *(Jul 2025)*
- **PostgreSQL Database Administration & SQL** — Udemy *(Jul 2023)*
- **Modern UI/UX Dashboard Design in Power BI Desktop** — Udemy *(Jul 2023)*

</details>

---

## 📈 Dynamic GitHub Analytics & Animations

<!--
  Tip from awesome-github-profile-readme:
  - Keep your existing GitHub Stats, Streak, Trophies, and Activity Graph image lines right here.
  - To add the animated Contribution Snake, set up the Platane/snk GitHub Action in this repo.
-->
