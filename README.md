# Shima Maleki

### AI Engineer | Generative AI · Agentic AI · Machine Learning

**MSc Applied Artificial Intelligence — Cranfield University | MBA**

United Kingdom · Open to AI Engineering roles · [LinkedIn](https://www.linkedin.com/in/malekishima/)

I develop AI applications that connect business requirements with LLM workflows, retrieval systems and machine learning. My engineering focus is on grounded responses, reliable workflows, explainable decisions and human oversight.

## Selected projects

**Start here:** [ClaimFlow AI offline demo](https://github.com/shima-maleki/claimflow-ai#quick-start) · [Architecture](https://github.com/shima-maleki/claimflow-ai/blob/main/docs/architecture.md) · [Evaluation evidence](https://github.com/shima-maleki/claimflow-ai/blob/main/docs/evaluation-status.md)

### [ClaimFlow AI](https://github.com/shima-maleki/claimflow-ai) — Agentic insurance claims assistant

[![CI](https://github.com/shima-maleki/claimflow-ai/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/shima-maleki/claimflow-ai/actions)

Supports motor insurance claims handlers with evidence-based coverage recommendations while retaining human control over final decisions.

- LangGraph conditional routing, SQLite checkpoints and human review.
- Claude tool calling, Pydantic structured outputs and clause-level RAG.
- Deterministic validation, bounded retries and auditable decisions.

**Engineering evidence:** 297 documented offline tests, passing CI and a scripted-model demo. Live-model evaluation, real-browser testing and Docker runtime verification remain outstanding for the current version.

**Design trade-off:** deterministic rules handle verifiable facts; the LLM interprets claim evidence; a human retains final authority.

[Try the offline demo (no API key)](https://github.com/shima-maleki/claimflow-ai#quick-start)

[Architecture](https://github.com/shima-maleki/claimflow-ai/blob/main/docs/architecture.md) · [Design decisions](https://github.com/shima-maleki/claimflow-ai/blob/main/docs/decisions-d1-d7.md) · [Evaluation status](https://github.com/shima-maleki/claimflow-ai/blob/main/docs/evaluation-status.md)

### [SupplyChainOracle](https://github.com/shima-maleki/supplychain-oracle) — AI risk intelligence

Combines weather, news and trade signals to support explainable supply chain risk assessment and source-grounded answers.

- Multi-source ingestion, OpenAI embeddings and Qdrant retrieval.
- FastAPI, Supabase and React/TypeScript dashboard.

[Architecture and application previews](https://github.com/shima-maleki/supplychain-oracle)

### [ResearchOps AI](https://github.com/shima-maleki/researchops-rag) — RAG research assistant

Discovers and retrieves AI research papers from arXiv and generates source-grounded responses.

- Paper ingestion, semantic search and Qdrant Cloud.
- LangGraph RAG workflow with conditional routing for non-streaming requests; separate FastAPI streaming path and React/TypeScript interface.

[Architecture and implementation](https://github.com/shima-maleki/researchops-rag)

### [Bike Demand Prediction](https://github.com/shima-maleki/bike-demand-prediction) — ML forecasting and MLOps

Forecasts bike rental demand using time-series features, XGBoost and LightGBM, with MLflow experiment tracking, Airflow pipelines and a Streamlit dashboard.

[Model documentation and dashboard previews](https://github.com/shima-maleki/bike-demand-prediction)

## Application preview

[![SupplyChainOracle risk dashboard](https://raw.githubusercontent.com/shima-maleki/supplychain-oracle/main/static/dashboard.png)](https://github.com/shima-maleki/supplychain-oracle)

*SupplyChainOracle — risk intelligence dashboard. See the project repository for architecture and setup.*

## Technical skills

| Area | Tools and concepts |
|---|---|
| LLM & agentic systems | LangGraph, LangChain, Claude API, OpenAI API, tool calling, structured outputs |
| RAG & evaluation | Embeddings, semantic search, ChromaDB, Qdrant, retrieval metrics, LLM evaluation |
| Machine learning | Scikit-learn, PyTorch, XGBoost, LightGBM, feature engineering, model evaluation |
| Application engineering | Python, FastAPI, Pydantic, REST APIs, Streamlit |
| Engineering & data | Git, Pytest, Docker, GitHub Actions, MLflow, Airflow, SQL, SQLite, Pandas, NumPy |

## Engineering focus

Architecture-first design · Evidence-grounded AI · Deterministic rules where appropriate · Testing and evaluation · Human oversight

