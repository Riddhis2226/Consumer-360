<a id="top"></a>

<div align="center">

<img src="assets/banner.png" alt="Consumer-360 Retail Analytics" width="100%" />

<br />

# Consumer-360

### Retail Intelligence  ·  Customer Analytics  ·  Merchandising

**From 399,568 transaction lines to actionable customer and product intelligence.**

<br />

[](https://consumer-360.streamlit.app/)
[](https://github.com/Riddhis2226)










<br />

[**Overview**](#overview)  • 
[**Findings**](#key-findings)  • 
[**Architecture**](#architecture)  • 
[**Dashboard**](#dashboard)  • 
[**Methods**](#methods--engineering)  • 
[**Quick Start**](#quick-start)  • 
[**Caveats**](#data-scope--caveats)

</div>

<br />

---

## Overview

Consumer-360 turns the **UCI Online Retail II** dataset into an end-to-end analytics platform combining **automated Python ETL, RFM & K-Means segmentation, cohort retention, market-basket affinity, PostgreSQL/Supabase, and a live Streamlit BI dashboard**.

<br />

<div align="center">

<table>
  <tr>
    <td align="center" width="20%"><h3>&pound;8.64M</h3><sub>NET REVENUE</sub></td>
    <td align="center" width="20%"><h3>18,966</h3><sub>INVOICES</sub></td>
    <td align="center" width="20%"><h3>4,285</h3><sub>CUSTOMERS</sub></td>
    <td align="center" width="20%"><h3>4,008</h3><sub>SKUs</sub></td>
    <td align="center" width="20%"><h3>37</h3><sub>COUNTRIES</sub></td>
  </tr>
</table>

<sub>Historical baseline: 1 Dec 2009 – 9 Dec 2010  ·  Retrospective dataset analysis, not live business metrics.</sub>

</div>

<br />

---

## Key Findings

**Four empirical findings. Four commercial levers.**

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>&#x1F451; Revenue concentration</h3>
      <b>457 Champions</b> (10.67% of buyers) generate <b>&pound;4.38M (50.69%)</b> of net revenue (7.5d avg recency).
      <br /><br />
      <b>&rarr; Lever:</b> Prioritize VIP retention and Q4 stock allocation.
    </td>
    <td width="50%" valign="top">
      <h3>&#x26A0;&#xFE0F; Churn &amp; inactivity risk</h3>
      <b>398 At Risk</b> buyers hold <b>&pound;391K</b> in spend; overall, <b>&pound;2.16M (25.1%)</b> sits in accounts inactive &gt;45d.
      <br /><br />
      <b>&rarr; Lever:</b> Trigger automated win-back workflows before dormancy.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>&#x1F501; Seasonal cohort rebound</h3>
      Average retention rises from <b>20.52% at M+1</b> to <b>29.98% at M+11</b> (<code>2009-12</code> cohort peaks at <b>49.63%</b>).
      <br /><br />
      <b>&rarr; Lever:</b> Concentrate reactivation spend on Q4 restocking windows.
    </td>
    <td width="50%" valign="top">
      <h3>&#x1F6D2; High-lift product affinity</h3>
      Across <b>51,240</b> co-purchased pairs, a wooden picture-frame pair co-occurs in <b>554 baskets</b> at <b>12.73&times; lift</b>.
      <br /><br />
      <b>&rarr; Lever:</b> Test high-lift pairs as cart add-ons and tiered bundles.
    </td>
  </tr>
</table>

> [!NOTE]
> These figures represent historical analytical signals and strategic opportunities, not claims of realized campaign uplift.

<br />

---

## Architecture

<div align="center">

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 40, "rankSpacing": 65, "padding": 18}}}%%
flowchart LR
    classDef nodeBox fill:#1E293B,stroke:#60A5FA,color:#F8FAFC,stroke-width:1.2px
    classDef dbBox fill:#0F172A,stroke:#3FCF8E,color:#F8FAFC,stroke-width:1.4px

    subgraph SOURCE["01 · SOURCE"]
        A[("UCI Online Retail II<br/>Raw transaction ledger")]:::dbBox
    end

    subgraph ENGINEERING["02 · PREPARE"]
        B["Audit & clean<br/>run_etl.py"]:::nodeBox
        C["RFM baseline<br/>week1_eda.ipynb"]:::nodeBox
        A --> B --> C
    end

    subgraph ANALYTICS["03 · ANALYZE"]
        D[("Local PostgreSQL<br/>retail_analytics")]:::dbBox
        E["SQL views & affinity<br/>week2_views · market_basket"]:::nodeBox
        F["Customer modeling<br/>RFM · K-Means · cohorts"]:::nodeBox
        C --> D
        D --> E
        D --> F
    end

    subgraph DELIVERY["04 · SERVE"]
        G[("Supabase PostgreSQL<br/>IPv4 Session Pooler")]:::dbBox
        H["Streamlit + Plotly<br/>Interactive BI"]:::nodeBox
        E --> G
        F --> G
        G --> H
    end

    style SOURCE fill:#172554,stroke:#60A5FA,color:#FFFFFF
    style ENGINEERING fill:#172554,stroke:#60A5FA,color:#FFFFFF
    style ANALYTICS fill:#172554,stroke:#60A5FA,color:#FFFFFF
    style DELIVERY fill:#172554,stroke:#60A5FA,color:#FFFFFF
```

</div>

<br />

---

## Dashboard

<div align="center">

<a href="https://consumer-360.streamlit.app/">
  <img src="assets/dashboard_overview.png" alt="Consumer-360 Executive Overview Dashboard" width="100%" />
</a>

<sub><i>Executive Overview · click the image to open the live app</i></sub>

</div>

<br />

| View | Module | What it shows |
| :---: | :--- | :--- |
| 📊 | **Executive Overview** | Net revenue, orders, AOV, revenue at risk, monthly trends, and Pareto concentration |
| 🧑‍🤝‍🧑 | **Customer Intelligence** | RFM segments, K-Means profiles, recency-vs-spend scatter, and filtered CSV export |
| 🔄 | **Retention & Cohorts** | Annotated `M+0` to `M+12` retention heatmap and average retention trajectory |
| 🛍️ | **Merchandising & Bundles** | Live SKU keyword search with adjustable `Min Orders Together` and `Min Bundle Lift` sliders |
| 🌍 | **Markets & Timing** | Country revenue ranking across 37 markets (with UK toggle) and hourly order profile |

<div align="center">

[**Explore the live dashboard ↗**](https://consumer-360.streamlit.app/)

</div>

<br />

---

## Methods & Engineering

| Layer | Implementation |
| :--- | :--- |
| 🧹 **Data preparation** | Automated Python ETL (`scripts/run_etl.py`); excludes cancellations, non-positive quantities/prices, and rows without `CustomerID` |
| 👥 **Customer analytics** | RFM quartile scoring (`1–4` per dimension, `12`-point composite) validated against K-Means (`k=4`) |
| ⚙️ **Skew & scaling** | `np.log1p` transformation + `StandardScaler` on right-skewed RFM features; K-Means silhouette score **0.3331** |
| 🔁 **Retention** | Monthly acquisition cohort retention (`91` cohort-month rows, `M+0` to `M+12`) |
| 🧺 **Basket analysis** | SQL CTE deduplicates `(invoice, stock_code)` before self-join; retains **51,240** pairs (`pair_count >= 20`) |
| 🗄️ **Warehouse & serving** | Indexed PostgreSQL/Supabase schema (`5` tables, `3` SQL views) via IPv4 Session Pooler + `@st.cache_data` |
| 📦 **Runtime & tooling** | Reproducible Python environment managed with `uv` |

<details>
<summary><b>Warehouse Schema (<code>retail_analytics</code> &mdash; 5 Tables, 3 Views)</b></summary>

<br />

| Object | Type | Rows | Grain | Role |
| :--- | :--- | ---: | :--- | :--- |
| `cleaned_transactions` | Table | 399,568 | Invoice line | Audited positive-revenue transaction ledger |
| `customer_rfm` | Table | 4,285 | Customer | Recency, frequency, monetary values & quartile scores |
| `customer_segments` | Table | 4,285 | Customer | RFM segment labels & K-Means cluster assignments |
| `cohort_retention` | Table | 91 | Cohort × Month | Monthly acquisition retention (`M+0` to `M+12`) |
| `product_affinity` | Table | 51,240 | SKU pair | Co-purchase counts, support, confidence, and lift |
| `vw_monthly_kpis` | View | 13 | Month | Monthly revenue, orders, customers, and AOV |
| `vw_country_performance` | View | 37 | Country | Geographic revenue and order distribution |
| `vw_rfm_segments` | View | 4,285 | Customer | Rule-based RFM segment rollups |

</details>

### Data flow and resilience

The app resolves data sources in order — **Supabase → local PostgreSQL → bundled CSVs** — so the dashboard renders cleanly even without live database credentials.

<div align="center">

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 40, "rankSpacing": 60, "padding": 15}}}%%
flowchart LR
    classDef nodeBox fill:#1E293B,stroke:#60A5FA,color:#F8FAFC,stroke-width:1.2px
    classDef decisionBox fill:#172554,stroke:#3FCF8E,color:#F8FAFC,stroke-width:1.2px

    A["Streamlit + Plotly app"]:::nodeBox --> B{"Supabase available?"}:::decisionBox
    B -->|Yes| C["Use Supabase"]:::nodeBox
    B -->|No| D{"Local PostgreSQL available?"}:::decisionBox
    D -->|Yes| E["Use local PostgreSQL"]:::nodeBox
    D -->|No| F[("Use bundled CSVs<br/>data/supabase_db/")]:::nodeBox
    C --> G["Display interactive dashboard"]:::nodeBox
    E --> G
    F --> G
```

</div>

<br />

---

## Quick Start

```bash
uv sync
cp .env.example .env
# Optional: add PostgreSQL and/or Supabase credentials to .env
uv run streamlit run app.py
```

### 🔧 Rebuild from the raw source file

```bash
# Place online_retail_II_2009-10.csv in data/raw/
uv run python scripts/run_etl.py --target local
```

Supported ETL targets: `local`, `supabase`, or `both`. For Streamlit Community Cloud, store Supabase credentials in **Settings → Secrets** rather than committing `.env`.

<br />

---

## Data Scope & Caveats

> [!IMPORTANT]
> This is **historical, UK-concentrated, wholesale-heavy** retail data (`£455.53` AOV). Findings are retrospective and should not be interpreted as current market conditions or proof of future campaign performance.

| Dimension | Detail |
| :--- | :--- |
| **Source & Window** | UCI Online Retail II; evaluated window **1 Dec 2009 – 9 Dec 2010** |
| **Included** | `399,568` valid positive-revenue invoice lines, `18,966` invoices, `4,285` customers, and `37` countries |
| **Excluded** | Cancellations (`Invoice` starting with `C`), non-positive quantities/prices, and rows without `CustomerID` |
| **At-Risk Definition** | `At Risk` RFM segment = `398` buyers (`£391K`); dashboard `Revenue at Risk` = all accounts inactive `>45` days (`£2.16M`, `25.1%`) |

<br />

---

## Project Resources

| Resource | Location |
| :--- | :--- |
| ⚙️ ETL pipeline | [scripts/run\_etl.py](https://www.google.com/search?q=scripts/run_etl.py) |
| 🗃️ SQL views | [sql/week2\_views.sql](https://www.google.com/search?q=sql/week2_views.sql) |
| 🧺 Basket analysis | [sql/week2\_market\_basket.sql](https://www.google.com/search?q=sql/week2_market_basket.sql) |
| 📓 EDA & RFM | [notebooks/week1\_eda.ipynb](https://www.google.com/search?q=notebooks/week1_eda.ipynb) |
| 📓 Segmentation | [notebooks/week2\_segmentation.ipynb](https://www.google.com/search?q=notebooks/week2_segmentation.ipynb) |
| 📓 Cohort analysis | [notebooks/week2\_cohorts.ipynb](https://www.google.com/search?q=notebooks/week2_cohorts.ipynb) |
| 🎤 Executive deck | [docs/Consumer360\_Executive\_Deck.pptx](https://www.google.com/search?q=docs/Consumer360_Executive_Deck.pptx) |
| 📄 Project report | [docs/Consumer360ProjectReport.pdf](https://www.google.com/search?q=docs/Consumer360ProjectReport.pdf) |

<br />

---

<div align="center">

### Author

**Riddhima Singh**

[](https://github.com/Riddhis2226)
[](https://www.linkedin.com/in/riddhima-singh-a7383431a)

<sub>Released under the [MIT License](https://www.google.com/search?q=LICENSE)  ·  [↑ Back to top](#top)</sub>

</div>
