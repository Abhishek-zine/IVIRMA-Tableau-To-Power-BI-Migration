# 🏥 IVIRMA – Tableau to Power BI Migration (Microsoft Fabric)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=powerbi&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)
![RLS](https://img.shields.io/badge/Row--Level%20Security-6E40C9?style=for-the-badge)

Enterprise migration of the **US business-intelligence estate of IVIRMA** (a multi-region fertility healthcare network) from **Tableau Server** to **Power BI on Microsoft Fabric**. I owned the end-to-end migration of several production dashboards across Finance, Executive, Practice Administration and Physician Performance — from reverse-engineering Tableau workbooks to delivering secured, pixel-matched Power BI reports published as Power BI Apps.

> **Note:** This repository is a portfolio case study. It contains no client data, credentials, source files or internal system names. Metrics and object names shown are generalised.

## 📸 Dashboard Preview

### Migration overview
![IVIRMA Tableau to Power BI migration – overview](images/ivirma-migration-dashboard.png)

### Finance · FC Metrics
![Finance FC Metrics report](images/finance-fc-metrics.png)

### Prospect to Pregnancy
![Prospect to Pregnancy executive report](images/prospect-to-pregnancy.png)

### Practice Admin
![Practice Admin report](images/practice-admin.png)

### MD Push Metrics
![MD Push Metrics – MD Bonus Report](images/md-push-metrics.png)

<sub>These images use illustrative sample data with generic regions, locations and physician codes. The page structure, KPIs, visual types and modelling techniques reflect the migrated Power BI reports, but no client data, names or figures are shown.</sub>

---

## 🎯 Objective

Retire the legacy Tableau Server estate and move every published view to Power BI with:

- **Identical numbers** – every view reconciled against Tableau, value by value.
- **Identical look and behaviour** – layout, filter order, colours, fonts, titles, tooltips and default selections.
- **A modern data layer** – Alteryx/Tableau extracts and custom SQL replaced by **Microsoft Fabric warehouse** tables and views.
- **Enterprise security** – region/state/physician-group **Row-Level Security** driven by a central access-mapping sheet.
- **Tracked delivery** – each view managed as an **Azure DevOps** work item with business-reviewer sign-off.

---

## 📦 Reports I Migrated

| Report | Domain | Scope | Highlights |
|---|---|---|---|
| **Finance – FC Metrics** | Finance / Financial Counselling | 12 ADO views + NPS Survey Data · 14 tables · 45 measures | NP Volume by Provider, Surgery by FC by Month, Surgery by MD, ET Count by FC, Verification Count, VOB Count by Insurance Company, SuperBill Reconciliation, Authorization Count, Cycles Cleared by Gnd/Srg, Progress Note Count, % Consults Done, NP Financial Consults, NPS Survey Data |
| **Prospect to Pregnancy** | Executive / Patient Funnel | Executive dashboard (4 companion views assessed) | Semantic model built from scratch: 2 dimensions, 4 relationships, **30 DAX measures**, dynamic titles, **16 RLS roles** |
| **Practice Admin** | Operations | ADO 89, 92, 93 merged into the shared report | Available vs Filled NP/RP appointments matrix, VOR YTD by physician, cancelled-reasons view; **18 RLS roles** reviewed and fixed; 21-point audit against 28 Tableau views |
| **MD Push Metrics** | Physician Performance | MD Bonus Report · 70+ table model | Physicians RLS role, canvas & resolution standardisation (Fit to page) |

---

## 🛠️ Technical Architecture

```mermaid
flowchart LR
    A[Tableau Server<br/>.twb workbooks<br/>published data sources] -->|reverse-engineer<br/>calcs, LODs, params| B[Migration Spec<br/>DAX mapping, layout,<br/>RLS map]
    C[Alteryx extracts /<br/>custom SQL] -->|re-platform| D[(Microsoft Fabric<br/>Warehouse<br/>views & tables)]
    D --> E[Power BI Semantic Model<br/>star schema, DAX,<br/>calc tables, RLS roles]
    B --> E
    E --> F[Power BI Report<br/>PBIP / PBIR<br/>pixel-matched pages]
    F --> G[Power BI Service<br/>Apps & Audiences<br/>refresh alerts]
    H[Azure DevOps<br/>work items & reviews] -.tracks.-> F
```

### Technology Stack
- **Power BI Desktop** (PBIP / PBIR project format, report-page tooltips, field parameters)
- **Microsoft Fabric Warehouse** – T-SQL views replacing Tableau custom SQL and Alteryx extracts
- **DAX** – time intelligence, distinct counts, dynamic titles/captions, conditional formatting
- **Power Query (M)** – cleansing, case-sensitive grouping, unions
- **Tabular Object Model (TOM) / TMSL / ADOMD.NET** – scripted model builds and automated DAX validation
- **Row-Level Security** – static & rule-based roles, tested per role
- **Power BI Service** – Apps, Audiences, Build permissions, refresh-failure notifications
- **Azure DevOps** – work-item tracking and reviewer feedback loop
- **Tableau Desktop / Server** – source analysis (workbook XML, REST/Vizportal view inventory)

---

## 🔄 Migration Process

### Phase 1 – Discovery & Scoping
- ✅ Inventoried published views on Tableau Server, with usage counts to prioritise scope
- ✅ Parsed `.twb` workbook XML to extract calculated fields, parameters, LOD expressions, filters and actions
- ✅ Wrote a **migration specification** per report: measure-by-measure DAX mapping, layout, filter order and RLS group→region map

### Phase 2 – Data Layer on Microsoft Fabric
- ✅ Mapped Tableau published data sources / Alteryx extracts to Fabric warehouse tables
- ✅ Wrote **column-gap check SQL** to prove each view's required fields existed before build
- ✅ Created domain views (e.g. Finance views for NP Volume, Surgery Count, ET Count, VOB, SuperBill Reconciliation, Authorization Count, NPS Survey)
- ✅ Logged data gaps (missing columns, partially blank capacity data, truncated history) and raised them with the data-engineering team

### Phase 3 – Semantic Modelling & DAX
- ✅ Built star-schema models with Period and Location dimensions and fact tables
- ✅ **Scripted model builds with TOM** (relationships, measures, display folders) for repeatability
- ✅ Converted Tableau calculations (toggle parameters, `COUNTD`, table calcs, LODs) to DAX
- ✅ Built dynamic title/caption measures that reflect the active slicer selection

### Phase 4 – Pixel-Matched Report Build
- ✅ Recreated Tableau layouts: region/year header bands, combined bar + % label charts, dual-axis distinct counts
- ✅ Matched filter order, fonts, colours and default selections to Tableau
- ✅ Built **report-page tooltips** per bar (including a transparent hover layer for image-based bar matrices)
- ✅ Implemented SVG/image bars in matrices that scale so the largest value in the current selection fills the cell
- ✅ Standardised canvas size and resolution ("Fit to page") across all assigned reports

### Phase 5 – Security (RLS)
- ✅ Implemented **16–18 role RLS models** on DB/region/state keys, including sub-region splits by location
- ✅ Extended security to bridge and calculated axis tables so no values leak across regions
- ✅ Validated every role with scripted ADOMD queries (`Roles=` connection property) against the access-mapping sheet

### Phase 6 – Validation, UAT & Release
- ✅ Reconciled totals against Tableau by region, year and month with scripted DAX queries
- ✅ Worked through business-reviewer comments on Azure DevOps and closed them with evidence
- ✅ Published to Power BI Service as Apps with audiences, Build permission for *Analyze in Excel*, and refresh-failure alerts
- ✅ Wrote owner hand-over documents and step-by-step fix guides

---

## 🧩 Notable Problems Solved

| Challenge | Root cause | Solution |
|---|---|---|
| Insurance company counts merged ("Aetna" vs "AETNA") | Power BI groups text **case-insensitively**, Tableau does not | Made values distinct in Power Query so both companies appear separately, matching Tableau exactly |
| Matrix totals inflated ~32× and slicers ignored | Bridge-table relationships missing after legacy edits | Re-created 5 bridge relationships; totals reconciled to Tableau |
| Some region roles saw half or none of their data | Bi-directional security filter flowing back through a fact-to-fact relationship, non-unique key across databases | Recommended single-direction filter + composite key (DB_ID + pk) |
| Sub-region (e.g. Orange County vs rest of SoCal) roles over-granted | Roles filtered the whole database instead of locations | Location-level RLS rules (`IN` / `NOT IN`) applied to all affected fact tables |
| Tooltips not appearing / grey bands on image-based bar charts | Matrix used as hover layer can't be transparent | Replaced with a 100%-transparent column chart aligned to every bar, accounting for chart padding |
| Bars didn't fill the cell after filtering | Static scale max | Scale max computed from the **current selection** so the largest bar fills the cell across all rows |
| Authorization stacked totals overstated | ~473K rows vs ~111K distinct authorizations | Distinct-count measures and totals instead of row counts |
| Slow page (~17 s visual) and bloated model | Heavy visual + auto date/time | Flagged and documented performance fixes for the owner |

---

## 💡 Sample DAX Patterns (generalised)

```DAX
-- Dynamic title that reflects the active selection
Title Volume =
VAR _period = SELECTEDVALUE ( 'Period'[Year], "All Years" )
VAR _loc    = SELECTEDVALUE ( 'Location'[Region], "All Regions" )
RETURN "NP Volume by Provider · " & _loc & " · " & _period

-- % of cycles cleared prior to surgery
% Cycles Cleared Prior =
DIVIDE (
    CALCULATE ( DISTINCTCOUNT ( Cycles[CycleID] ), Cycles[ClearedPrior] = 1 ),
    DISTINCTCOUNT ( Cycles[CycleID] )
)

-- Bar scale: largest value in the current selection fills the cell
Bar Scale Max =
MAXX (
    ALLSELECTED ( 'Location'[Region], 'Period'[Month] ),
    [Surgery Count]
)
```

```DAX
-- RLS: sub-region split inside one database
[DB_ID] = 3
    && [ApptLocation] IN { "Location A", "Location B", "Location C" }
```

---

## 📈 Business Impact

- ✅ **Like-for-like migration** of production dashboards, validated number-for-number against Tableau
- ✅ **Secured self-service** – region and physician-group RLS across every assigned model
- ✅ **Modern data platform** – reports now sit on Microsoft Fabric instead of extracts and custom SQL
- ✅ **Reduced licensing & maintenance** by consolidating on the Microsoft BI stack
- ✅ **Repeatable delivery** – scripted model builds, scripted validation and documented hand-overs

---

## 🧠 Skills Demonstrated

`Tableau → Power BI migration` · `Microsoft Fabric` · `Data modelling (star schema)` · `Advanced DAX` · `Power Query` · `Row-Level Security` · `Tabular Object Model / TMSL` · `PBIP / PBIR` · `T-SQL` · `Data validation & reconciliation` · `Azure DevOps` · `Stakeholder & UAT management` · `Technical documentation`

---

## 👤 Author

**Abhishek Zine** – Power BI Developer / Data Analyst
🔗 [GitHub](https://github.com/Abhishek-zine)
