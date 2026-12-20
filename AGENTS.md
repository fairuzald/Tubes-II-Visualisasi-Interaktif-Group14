# AGENTS.md — Ketahanan Pangan Indonesia Dashboard

## Commands

```bash
pip install -r dashboard/requirements.txt   # install deps
streamlit run dashboard/Home.py             # run dashboard (port 8501)
python dashboard/data/preprocess.py         # re-generate processed CSVs from Sumber Data/
```

## Project structure

```
dashboard/
├── Home.py                  # entrypoint (sys.path hack: inserts parent dir)
├── pages/
│   ├── 1_Overview.py        # numbered prefix controls Streamlit sidebar order
│   ├── 2_Clustering.py
│   ├── 3_Price_Trend.py
│   ├── 4_ARIMA.py
│   ├── 5_Pareto.py
│   └── 6_MPP_GINI.py
├── utils/
│   ├── charts.py            # Plotly chart factory (one function → one figure)
│   ├── colors.py            # design tokens, island groups, Plotly template
│   └── data_loader.py       # cached CSV loaders + derived helpers
├── data/
│   ├── preprocess.py        # standalone; reads Sumber Data/, writes data/processed/*.csv
│   └── processed/           # consumed by the dashboard at runtime
├── assets/
│   ├── style.css            # injected via st.markdown unsafe_allow_html
│   ├── indonesia.geojson    # map geometry for choropleth
│   └── icons/               # nav card images (overview.png, clustering.png, …)
└── requirements.txt
```

## Architecture notes

- **Entrypoint**: `dashboard/Home.py` prepends its parent dir to `sys.path` so `from utils.xxx` works without a package install.
- **Page routing**: Nav cards in `Home.py` use anchor hrefs like `/Overview`, `/Clustering`, etc. — these match the Streamlit file convention (`1_Overview.py` → `/Overview`).
- **Data**: All data loaders are `@st.cache_data` functions in `utils/data_loader.py`. Processed CSVs live in `dashboard/data/processed/`. The preprocess script reads from the `Sumber Data/` directory at the repo root.
- **Theme**: Design tokens live in `utils/colors.py` — includes a custom Plotly layout template, choropleth colorscale (crimson→green), cluster colors, island-group province lists (all uppercase), and kerentanan category colors.
- **Province names**: Stored **UPPERCASE** in data. `colors.py` ISLAND_GROUPS and `data_loader.py` loads assume uppercase.
- **Streamlit config**: `.streamlit/config.toml` sets `toolbarMode = "minimal"`. Devcontainer runs on Python 3.11, forwards port 8501.

## Constraints

- `st.set_page_config()` **must** be the first Streamlit call — `Home.py` line 27.
- No test suite exists. No CI workflows.
- Province name normalisation in `data/preprocess.py` maps variants (e.g., `DI YOGYAKARTA` → `DAERAH ISTIMEWA YOGYAKARTA`) — use `normalise_province()` when adding new data sources.
