<h1 align="center">◈ FinRisk AI — Financial Risk Intelligence Platform</h1>

<p align="center">
  <i>An AI-powered dashboard that unifies credit risk prediction, ESG sustainability intelligence, Monte Carlo portfolio simulation, and market segmentation into a single decision-making interface.</i>
</p>

## Live Preview

[![FinRisk AI Dashboard](./frontend/assets/dashboard-og.png)](https://finriskai.streamlit.app/?nav=dashboard)
*Click the image to open the live dashboard.*

---

## The Problem

Financial institutions face three compounding challenges that legacy tools fail to address:

1. **Opaque Credit Risk** — Static scoring systems miss non-linear relationships between borrower attributes (income, employment length, debt-to-income ratio) and actual default outcomes. This leads to misclassified risk — rejected creditworthy applicants or approved high-risk loans.

2. **ESG Blindness** — Conventional analysis treats Environmental, Social, and Governance factors as afterthoughts. Entities with poor ESG profiles carry hidden long-term risk from regulatory penalties to stranded assets, yet portfolios remain unprotected against these systemic shocks.

3. **Fragmented Tooling** — Analysts juggle between standalone ML notebooks, Excel spreadsheets, and separate ESG databases. No unified platform combines credit risk prediction, ESG scoring, portfolio simulation, and market segmentation into one coherent decision interface.

> According to the World Bank, developing economies lose an estimated **$1.2 trillion annually** due to inadequate financial risk assessment systems.

---

## The Solution

FinRisk AI delivers a **production-grade, SaaS-style dashboard** that unifies four pillars of financial intelligence:

```mermaid
graph LR
    A["Credit Risk<br/>ML Classification"] --> D["Unified<br/>Risk Intelligence"]
    B["ESG Analysis<br/>World Bank Data"] --> D
    C["Monte Carlo<br/>GBM Simulation"] --> D
    E["K-Means<br/>Market Segmentation"] --> D
    D --> F["Smarter<br/>Investment Decisions"]

    style A fill:#3B82F6,color:#fff,stroke:#1E40AF
    style B fill:#10B981,color:#fff,stroke:#047857
    style C fill:#F59E0B,color:#fff,stroke:#B45309
    style E fill:#7C3AED,color:#fff,stroke:#5B21B6
    style D fill:#1E293B,color:#fff,stroke:#0F172A
    style F fill:#059669,color:#fff,stroke:#064E3B
```

### What Makes This Different

| Traditional Approach | FinRisk AI |
|---------------------|------------|
| Static credit scores | **ML-driven risk prediction** with explainable feature importance |
| ESG as a checkbox | **Quantified ESG pillar scores** (Environment, Social, Governance) from real World Bank indicators |
| Separate simulation tools | **Integrated Monte Carlo engine** with GBM, dual-scenario comparison, and 3D surface plots |
| Manual segmentation | **K-Means clustering** that auto-identifies risk-ESG quadrants |
| Weekly PDF reports | **Real-time interactive dashboard** with filters, sorting, and pagination |
| No decision support | **What-If Decision Intelligence Simulator** for real-time credit approval modeling |

---

## System Architecture

```mermaid
graph TD
    subgraph "Data Layer"
        CR["credit_risk_dataset.csv<br/><i>32K loan records</i>"]:::data
        FD["financial_dataset.csv<br/><i>1K entity profiles</i>"]:::data
        ESG["World Bank ESG Data<br/><i>8 sustainability indicators</i>"]:::data
    end

    subgraph "ML Intelligence Layer"
        DP["DataProcessor<br/><i>Encoding, Scaling, Feature Engineering</i>"]:::backend
        RFC["RandomForestClassifier<br/><i>Loan Default Prediction (max_depth=7)</i>"]:::backend
        RFR["RandomForestRegressor<br/><i>Risk Score Projection</i>"]:::backend
        KM["KMeans (k=4)<br/><i>Market Segmentation</i>"]:::backend
    end

    subgraph "Application Layer"
        APP["Streamlit Backend<br/><i>app.py — routing & model loading</i>"]:::server
        DASH["views/dashboard.py<br/><i>Data aggregation & JSON serialization</i>"]:::server
        LAND["views/landing.py<br/><i>Landing page renderer</i>"]:::server
    end

    subgraph "Presentation Layer"
        LP["landing.html + CSS + JS<br/><i>Marketing landing page</i>"]:::frontend
        HTML["dashboard.html + CSS + JS<br/><i>SaaS dashboard (6 modules)</i>"]:::frontend
        CJS["Chart.js 4.4.4<br/><i>Bar, Line, Radar, Doughnut, Gauge</i>"]:::frontend
        PLT["Plotly.js 2.32.0<br/><i>3D Scatter & Surface Plots</i>"]:::frontend
        GBM["GBM Engine<br/><i>Client-side Monte Carlo (JS)</i>"]:::frontend
    end

    CR --> DP
    FD --> DP
    ESG --> DP
    DP --> RFC & RFR & KM
    RFC & RFR & KM --> DASH
    DP --> DASH
    DASH --> APP
    LAND --> APP
    APP -- "?nav=landing" --> LP
    APP -- "DASHBOARD_DATA JSON" --> HTML
    HTML --> CJS & PLT & GBM

    classDef data fill:#F59E0B,stroke:#B45309,color:#fff
    classDef backend fill:#10B981,stroke:#047857,color:#fff
    classDef server fill:#7C3AED,stroke:#5B21B6,color:#fff
    classDef frontend fill:#3B82F6,stroke:#1E40AF,color:#fff
```

### Data Flow

1. **Startup** — `app.py` reads the URL query param `?nav=` to decide the page.
2. **Landing** (`?nav=landing`) — Renders `landing.html` with base64-inlined images, zero model loading for instant display.
3. **Dashboard** (`?nav=dashboard`) — Shows a premium animated loader while `@st.cache_resource` loads all pickled models and datasets. `dashboard.py` builds a `DASHBOARD_DATA` JSON blob from the models + DataFrames, injects it into the HTML, inlines CSS/JS, and renders via `components.html`.
4. **Client-side** — Chart.js and Plotly render all visualizations. The Monte Carlo GBM engine runs entirely in the browser with no backend calls.

---

## Getting Started

### Prerequisites
- **Python** 3.9+
- Modern browser (Chrome, Edge, Firefox, Safari)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Vaibhav-S-Gowda/AI-Driven-Financial-Risk-Analysis.git
cd AI-Driven-Financial-Risk-Analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the application
streamlit run backend/app.py
```

The app opens at `http://localhost:8501` — it will show the **landing page** first. Click "Launch Dashboard" to enter the dashboard.

### Retraining Models (Optional)

If you want to retrain the ML models from scratch:

```bash
cd backend/models
python classification_engine.py   # Trains RandomForestClassifier → classification_model.pkl
python regression_engine.py       # Trains RandomForestRegressor → regression_model.pkl + data_processor.pkl
python clustering_engine.py       # Trains KMeans → clustering_model.pkl + clustering_scaler.pkl
```

---

## Technology Stack

| Layer | Technologies | Purpose |
|-------|-------------|---------|
| **Machine Learning** | Scikit-Learn, Pandas, NumPy, Joblib | Classification, Regression, Clustering, Model Serialization |
| **Backend** | Streamlit, Python, Pillow | ML inference orchestration, data serialization, routing |
| **Frontend** | HTML5, CSS3, Vanilla JS | Zero-dependency SaaS-grade UI with Plus Jakarta Sans typography |
| **Visualization** | Chart.js 4.4.4, Plotly.js 2.32.0 | Interactive charts, 3D scatter/surface plots, animated gauges |
| **Simulation** | Client-side JavaScript (GBM) | Monte Carlo portfolio projection with no backend dependency |
| **Data Sources** | CSV, Excel (World Bank) | Credit risk records, financial profiles, ESG indicators |
| **Deployment** | Streamlit Community Cloud | Production hosting with `@st.cache_resource` for model caching |

---

## Model Performance

| Model | Task | Architecture | Key Metric |
|-------|------|-------------|------------|
| `RandomForestClassifier` | Loan Default Prediction | 100 trees, max_depth=7, min_samples_leaf=5 | AUC > 0.92 |
| `RandomForestRegressor` | Risk Score Projection | 100 trees, default depth | R² > 0.85 |
| `KMeans (k=4)` | Market Segmentation | 4 clusters, 10 initializations | 4 distinct risk-ESG quadrants |

### Features Used

- **Classification/Regression**: person_age, person_income, person_emp_length, loan_amnt, loan_int_rate, loan_percent_income, cb_person_cred_hist_length, person_home_ownership, loan_intent, loan_grade, cb_person_default_on_file
- **Clustering**: Income, Credit Score, Spending Score, Transaction Count, Savings Ratio
- **ESG Scoring**: GDP growth, Inflation, Unemployment, Energy use, CO₂ emissions, Electricity access, FDI, Internet penetration

---

## Deployment

The application is deployed on **Streamlit Community Cloud** and is accessible at:

**[https://finriskai.streamlit.app](https://finriskai.streamlit.app)**

Key deployment details:
- Models are loaded once via `@st.cache_resource` and shared across sessions
- File paths use dynamic `os.path` resolution for cross-platform compatibility
- The ESG data loader auto-detects `.csv` first (faster), falling back to `.xlsx`
- All frontend assets (images, CSS, JS) are inlined into the HTML at render time for iframe compatibility

---
