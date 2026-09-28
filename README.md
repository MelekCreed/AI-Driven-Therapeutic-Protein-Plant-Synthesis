<div align="center">

# AI-Driven Therapeutic Protein Plant Synthesis

### Surrogate ML pipeline and interactive decision intelligence for plant-host-aware therapeutic protein DNA optimization

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Gradient_Boosting-006400?style=for-the-badge)](https://xgboost.readthedocs.io/)
[![LightGBM](https://img.shields.io/badge/LightGBM-Optional_Model-9ACD32?style=for-the-badge)](https://lightgbm.readthedocs.io/)
[![SHAP](https://img.shields.io/badge/Explainability-SHAP-111111?style=for-the-badge)](https://shap.readthedocs.io/)
[![Tests](https://img.shields.io/badge/Tests-26_Passing-0A7E3B?style=for-the-badge)](#-installation)
[![GitHub Repo](https://img.shields.io/badge/GitHub-MoallaMelek%2FAI--Driven--Therapeutic--Protein--Plant--Synthesis-181717?style=for-the-badge&logo=github)](https://github.com/MoallaMelek/AI-Driven-Therapeutic-Protein-Plant-Synthesis)

</div>

> A portfolio-grade AI/ML application that builds a simulated protein-expression dataset from UniProt, optimizes DNA sequences for multiple plant hosts, trains leakage-controlled surrogate models, and exposes the full workflow through a multi-tab Streamlit decision dashboard.

---

## 🔭 Overview

This project explores a realistic AI engineering workflow for therapeutic protein design under plant-host constraints. It does **not** claim wet-lab biological validation. Instead, it creates a deterministic and reproducible **proxy-learning environment** where DNA design, codon optimization, structural descriptors, and plant-specific priors are combined into a simulated expression target.

The repository is built like a compact production prototype:

- a backend pipeline for dataset generation and model training
- a modular feature engineering and grouped evaluation stack
- an interactive Streamlit application for dataset analysis, 3D structure views, DNA comparison, metrics, and decision support
- automated tests covering pipeline behavior, artifact loading, dashboard helpers, and training protocol safety

---

## ✨ Core Capabilities

| Capability | What it does | Why it matters |
| --- | --- | --- |
| UniProt ingestion | Fetches proteins by keyword with retry-aware API handling | Creates a reproducible biological starting point |
| Host-aware DNA optimization | Generates optimized coding sequences for multiple plant hosts | Simulates design adaptation across production contexts |
| Feature engineering | Extracts codon, nucleotide, protein, and structure-derived descriptors | Builds an interpretable feature space for surrogate learning |
| Proxy target simulation | Combines host priors, codon fitness, GC compatibility, structure, and deterministic variability | Produces a stable comparative ML objective |
| Grouped model training | Uses protein-grouped train/validation/test splits | Reduces accession leakage and improves evaluation credibility |
| Model lab | Compares baseline, linear, tree-based, and boosted regressors | Supports speed vs accuracy vs interpretability tradeoffs |
| Explainability | Exposes permutation importance, SHAP views, residuals, and prediction diagnostics | Makes the model behavior auditable |
| Decision dashboard | Ranks plant hosts by efficiency, feasibility, cost, and time proxies | Connects ML outputs to an operations-style view |

---

## 🧩 Features & Modules

| Module | Responsibility | Key files |
| --- | --- | --- |
| CLI pipeline | Run artifact generation from the command line | [`main.py`](main.py) |
| Dataset orchestration | Fetch, validate, optimize, featurize, export, and optionally train | [`dataset_builder/dataset_builder.py`](dataset_builder/dataset_builder.py) |
| Training engine | Leakage-aware grouped training, selection logic, ablations, diagnostics | [`dataset_builder/grouped_training.py`](dataset_builder/grouped_training.py) |
| Feature engineering | CAI, GC, codon diversity, rare codons, derived descriptors | [`dataset_builder/feature_engineering.py`](dataset_builder/feature_engineering.py) |
| DNA optimization | Host-biased codon generation and deterministic design sampling | [`dataset_builder/dna_generator.py`](dataset_builder/dna_generator.py) |
| Structure utilities | AlphaFold retrieval, mock PDB fallback, structural heuristics | [`dataset_builder/protein_structure.py`](dataset_builder/protein_structure.py) |
| Streamlit UI | End-to-end product surface for analysis and decision support | [`app/streamlit_app.py`](app/streamlit_app.py) |
| Metrics dashboard helpers | Model lab, plots, SHAP logic, metric summaries | [`app/internal/metrics_dashboard.py`](app/internal/metrics_dashboard.py) |
| Tests | Unit tests for training, artifacts, dashboard logic, and codon analysis | [`tests/`](tests/) |

---

## 🏗️ Architecture

### System Flow

```mermaid
flowchart LR
    A[UniProt Query] --> B[Protein QC]
    B --> C[Naive DNA Translation]
    B --> D[Host-Aware DNA Optimization]
    B --> E[Structure Annotation]
    C --> F[Feature Engineering]
    D --> F
    E --> F
    F --> G[Proxy Target Simulation]
    F --> H[Grouped ML Training]
    G --> H
    H --> I[Model Lab and Explainability]
    H --> J[Artifacts: CSV / JSON / Metrics / Models]
    J --> K[Streamlit Analytics Dashboard]
    I --> K
```

### Runtime Architecture

| Layer | Components | Notes |
| --- | --- | --- |
| Data acquisition | `UniprotFetcher`, API pagination, retry logic | Pulls proteins from UniProt REST |
| Scientific preprocessing | DNA generator, codon analysis, feature engineering, protein validation | Converts raw proteins into learning-ready rows |
| Structure enrichment | AlphaFold lookup plus deterministic mock fallback | Keeps the app runnable even when remote structure lookup is unavailable |
| Surrogate target layer | Proxy expression synthesis using codon, host, and structure signals | Explicitly simulated, not wet-lab measured |
| ML layer | Dummy baseline, Linear Regression, Ridge, Random Forest, XGBoost, optional LightGBM | Compared under grouped holdout evaluation |
| Explainability layer | Permutation importance, SHAP local explanations, residual analysis | Improves interpretability for portfolio review |
| Product layer | Streamlit multi-tab dashboard | Turns the pipeline into a browsable AI product |

### Architecture Diagram

![System architecture](assets/architecture/system-architecture.png)

---

## 🛠️ Tech Stack

### AI / ML

| Category | Technologies |
| --- | --- |
| Modeling | scikit-learn, XGBoost, LightGBM |
| Explainability | SHAP, permutation importance |
| Evaluation | GroupShuffleSplit, GroupKFold, RMSE/MAE/R², ablation studies |

### Data / Scientific Computing

| Category | Technologies |
| --- | --- |
| Dataframes | pandas |
| Numerical computing | NumPy |
| Biological utilities | custom codon analysis, host-aware DNA generation |
| External data | UniProt REST API, AlphaFold-derived structure retrieval |

### App / Visualization

| Category | Technologies |
| --- | --- |
| App framework | Streamlit |
| Visualization | Plotly, py3Dmol |
| Dashboard helpers | modular `app/internal/*` utilities |

### Engineering

| Category | Technologies |
| --- | --- |
| Language | Python 3.13 |
| Serialization | JSON, CSV, Joblib |
| Testing | `unittest` |
| Version control | Git, GitHub CLI workflow |

---

## 🔌 API Endpoints

This repository currently ships as a **CLI + Streamlit application**, not as a deployed REST API.

### Current Interfaces

| Interface | Command | Purpose |
| --- | --- | --- |
| Streamlit app | `streamlit run app/streamlit_app.py` | Interactive dashboard for execution, analysis, metrics, and decision support |
| Backend pipeline | `python main.py --keyword receptor --protein-limit 180 --train` | Generate datasets and training artifacts from the command line |
| Test suite | `python -m unittest discover -s tests` | Validate training logic, artifact loading, and dashboard utilities |

### Planned Service Endpoints

| Endpoint | Planned purpose | Status |
| --- | --- | --- |
| `GET /health` | Service health check | Planned |
| `GET /models` | Supported model catalog and metadata | Planned |
| `POST /run-pipeline` | Trigger backend pipeline execution | Planned |
| `GET /latest-results` | Retrieve latest artifact manifest and metrics | Planned |
| `GET /suggestions` | Return keyword suggestions for UI assist | Planned |

---

## 🗂️ Directory Structure

```text
AI-Driven-Therapeutic-Protein-Plant-Synthesis/
├── app/
│   ├── internal/
│   └── streamlit_app.py
├── assets/
│   ├── architecture/
│   │   └── system-architecture.png
│   └── screenshots/
├── data/
│   └── codon_tables/
├── dataset_builder/
│   ├── config.py
│   ├── dataset_builder.py
│   ├── dna_generator.py
│   ├── feature_engineering.py
│   ├── grouped_training.py
│   ├── model_lab.py
│   ├── protein_structure.py
│   ├── schema.py
│   ├── uniprot_fetcher.py
│   ├── utils.py
│   └── validation.py
├── src/
│   └── codon_analysis.py
├── tests/
├── main.py
├── requirements.txt
└── README.md
```

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/MoallaMelek/AI-Driven-Therapeutic-Protein-Plant-Synthesis.git
cd AI-Driven-Therapeutic-Protein-Plant-Synthesis
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate it

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch the dashboard

```bash
streamlit run app/streamlit_app.py
```

### 6. Optional: regenerate artifacts from scratch

```bash
python main.py --keyword insulin --protein-limit 180 --train
```

### 7. Run tests

```bash
python -m unittest discover -s tests
```

---

## 🔐 Environment Variables

No environment variables are required for the current local workflow.

| Variable | Required | Description |
| --- | --- | --- |
| `N/A` | No | The project runs from local configuration defaults in code |

Notes:

- UniProt and AlphaFold access rely on network connectivity when fresh data retrieval is enabled.
- The app can still run from previously generated artifacts in `outputs/datasets`.

---

## 🖼️ Screenshots

| Pipeline Execution | Dataset Analysis |
| --- | --- |
| ![Pipeline execution](assets/screenshots/01-pipeline-execution.jpg) | ![Dataset analysis](assets/screenshots/02-cai-vs-proxy-target-scatter.jpg) |

| DNA Optimization View | Model Pipeline Logic |
| --- | --- |
| ![DNA flow](assets/screenshots/05-dna-protein-visual-flow.jpg) | ![Pipeline logic](assets/screenshots/06-ml-pipeline-logic-map.jpg) |

| Metrics & Explainability | Production Decision Dashboard |
| --- | --- |
| ![SHAP explanation](assets/screenshots/08-shap-local-explanation.jpg) | ![Production dashboard](assets/screenshots/10-production-ranking-dashboard.jpg) |

Additional visuals are available in [`assets/screenshots/`](assets/screenshots/), including residual plots, model comparison charts, metadata snapshots, and cost-vs-efficiency views.

---

## 🧪 Execution Status

| Check | Result |
| --- | --- |
| Unit tests | `26/26 passing` |
| Streamlit startup | Verified locally |
| Dependency audit | Python packages required by the code are installed |
| External tooling | Git available, GitHub CLI required for automated repo creation |

---

## 🧭 Roadmap

- Replace the simulated proxy target with experimentally grounded expression labels
- Add a service layer with real HTTP endpoints for programmatic orchestration
- Introduce background jobs for long-running pipeline runs
- Expand the model catalog with neural surrogates and sequence-native architectures
- Harden reproducibility with environment pinning and CI automation
- Improve artifact lineage and experiment tracking

---

## 🙏 Acknowledgments

- **UniProt** for accessible protein sequence metadata
- **AlphaFold ecosystem** for structure-centric inspiration and fallback-compatible workflows
- **Streamlit** for rapid AI product prototyping
- **scikit-learn, XGBoost, LightGBM, SHAP, Plotly** for the ML and interpretability stack

---

## 📌 Repository Description

Portfolio-grade AI/ML project for plant-host-aware therapeutic protein DNA optimization, grouped surrogate modeling, explainability, and Streamlit-based decision intelligence.
