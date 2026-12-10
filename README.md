<div align="center">

<img src="assets/banner.png" alt="Consumer-360 Retail Analytics" width="100%" />

# Consumer-360
### Retail Intelligence · Customer Analytics · Merchandising

**From 399,568 transaction lines to actionable customer and product intelligence.**

[**Launch Live Dashboard ↗**](https://consumer-360.streamlit.app/) · [GitHub](https://github.com/Riddhis2226)

</div>

---

## The signal behind the numbers

Consumer-360 turns the **UCI Online Retail II** dataset into an end-to-end analytics platform combining data preparation, customer segmentation, cohort analysis, product affinity, PostgreSQL, and an interactive Streamlit dashboard.

| **£8.64M** | **18,966** | **4,285** | **4,008** | **37** |
|:---:|:---:|:---:|:---:|:---:|
| Net revenue | Invoices | Customers | SKUs | Countries |

<sub>Historical analysis: 1 Dec 2009–9 Dec 2010. These are retrospective dataset results, not live business metrics.</sub>

## Four findings. Four business levers.

| Finding | Evidence | Business opportunity |
|---|---|---|
| **Revenue concentration** | 457 Champions (10.67% of buyers) generate **£4.38M (50.69%)** of revenue. | Prioritize high-value customer retention. |
| **At-risk customers** | 398 At Risk customers represent **£391K** in historical spend. | Build targeted win-back campaigns. |
| **Cohort behavior** | Average retention moves from **20.52% at M+1** to **29.98% at M+11**. | Investigate seasonal reactivation windows. |
| **Product affinity** | A wooden picture-frame pair appears in **554 baskets**, with **12.73× lift**. | Test relevant cross-sell and bundle placements. |

*These are analytical signals and opportunities—not claims of realized campaign uplift.*

## How the platform works

```mermaid
flowchart TB
    subgraph SOURCE["01 · SOURCE"]
        A[("UCI Online Retail II<br/>Raw transaction ledger")]
    end

    subgraph ENGINEERING["02 · PREPARE"]
        B["Audit & clean<br/>run_etl.py"]
        C["RFM baseline<br/>week1_eda.ipynb"]
        A --> B --> C
    end

    subgraph ANALYTICS["03 · ANALYZE"]
        D[("Local PostgreSQL<br/>retail_analytics")]
        E["SQL analytics<br/>KPI views · product affinity"]
        F["Customer modeling<br/>RFM · K-Means · cohorts"]
        C --> D
        D --> E
        D --> F
    end

    subgraph DELIVERY["04 · SERVE"]
        G[("Supabase<br/>Cloud PostgreSQL")]
        H["Streamlit + Plotly<br/>Interactive BI"]
        E --> G
        F --> G
        G --> H
    end

    style SOURCE fill:#172554,stroke:#60A5FA,color:#FFFFFF
    style ENGINEERING fill:#172554,stroke:#60A5FA,color:#FFFFFF
    style ANALYTICS fill:#172554,stroke:#60A5FA,color:#FFFFFF
    style DELIVERY fill:#172554,stroke:#60A5FA,color:#FFFFFF
```

### Dashboard at a glance

<img src="assets/dashboard_overview.png" alt="Consumer-360 Executive Overview Dashboard" width="100%" />

| Module | Analytical view |
|---|---|
| **Executive Overview** | Revenue, orders, AOV, monthly trends, and customer concentration |
| **Customer Intelligence** | RFM segments, K-Means profiles, and customer exploration |
| **Retention & Cohorts** | M+0 to M+12 retention heatmap and trajectory |
| **Merchandising & Bundles** | SKU search with adjustable order and lift thresholds |
| **Markets & Timing** | Country performance and hourly order patterns |

[**Explore the live dashboard ↗**](https://consumer-360.streamlit.app/)

## Methods & engineering

| Layer | Implementation |
|---|---|
| Data preparation | Python ETL; excludes cancellations, non-positive quantities/prices, and rows without `CustomerID` |
| Customer analytics | RFM quartile scoring and K-Means (`k=4`) |
| Model preparation | `log1p` transformation and `StandardScaler`; silhouette score **0.3331** |
| Retention | Monthly cohort analysis (`M+0` to `M+12`) |
| Basket analysis | Deduplicate `(invoice, stock_code)` before self-join; retain pairs with `pair_count >= 20` |
| Data & serving | PostgreSQL, Supabase, Streamlit, Plotly |
| Runtime & dependencies | Python ecosystem managed with `uv` |

### Data flow and resilience

```mermaid
flowchart TD
    A["Streamlit + Plotly app"] --> B{"Supabase available?"}
    B -->|Yes| C["Use Supabase"]
    B -->|No| D{"Local PostgreSQL available?"}
    D -->|Yes| E["Use local PostgreSQL"]
    D -->|No| F[("Use bundled CSVs<br/>data/supabase_db/")]
    C --> G["Render dashboard"]
    E --> G
    F --> G
```

The app's documented connection order is **Supabase → local PostgreSQL → bundled CSVs**.

## Run it locally

```bash
uv sync
cp .env.example .env
# Add PostgreSQL and/or Supabase credentials to .env
uv run streamlit run app.py
```

To rebuild from the raw source file:

```bash
# Place online_retail_II_2009-10.csv in data/raw/
uv run python scripts/run_etl.py --target local
```

Supported ETL targets: `local`, `supabase`, or `both`.

## Data scope & caveats

- **Source:** UCI Online Retail II; evaluated window **1 Dec 2009–9 Dec 2010**.
- **Included:** 399,568 valid positive-revenue invoice lines, 18,966 invoices, 4,285 customers, and 37 countries.
- **Excluded:** cancellations (invoice IDs beginning with `C`), non-positive quantities or prices, and rows without `CustomerID`.
- **Context:** Historical, UK-concentrated, wholesale-heavy retail data. Findings are retrospective; they should not be interpreted as current market conditions or proof of future campaign performance.

## Project resources

| Resource | Location |
|---|---|
| ETL pipeline | `scripts/run_etl.py` |
| SQL views | `sql/week2_views.sql` |
| Basket analysis | `sql/week2_market_basket.sql` |
| EDA & RFM | `notebooks/week1_eda.ipynb` |
| Segmentation | `notebooks/week2_segmentation.ipynb` |
| Cohort analysis | `notebooks/week2_cohorts.ipynb` |
| Executive deck | `docs/Consumer360_Executive_Deck.pptx` |
| Project report | `docs/Consumer360ProjectReport.pdf` |

## Author

**Riddhima Singh** · [GitHub](https://github.com/Riddhis2226) · [LinkedIn](https://www.linkedin.com/in/riddhima-singh-a7383431a)

[MIT License](LICENSE)
