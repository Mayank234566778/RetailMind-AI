# RetailMind AI

An AI-assisted retail policy intelligence application built with Python and Streamlit.

RetailMind AI helps users explore retail policies, retrieve supporting evidence, assess return eligibility, identify conflicting policy rules, and manage cases requiring human review.

**This is a local portfolio project. It is not deployed or hosted on a cloud server.**

## Features

- Retail policy question-answering interface.
- Evidence-based policy retrieval.
- BM25 keyword search.
- Optional semantic retrieval using Sentence Transformers and FAISS.
- Optional cross-encoder reranking.
- Optional Google Gemini integration.
- Offline response mode.
- Policy version and regional scope selection.
- Return eligibility assessment.
- Human review workflow.
- Local SQLite storage.
- Evaluation and metrics dashboard.

## Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Frontend | Streamlit |
| Data processing | Pandas, NumPy |
| Retrieval | BM25, FAISS |
| Embeddings | Sentence Transformers |
| Reranking | Cross-Encoder |
| Optional LLM | Google Gemini API |
| Database | SQLite |
| Testing | Pytest |
| Containerization | Docker |

## Project Structure

```text
RetailMind-AI/
│
├── app.py
├── benchmark.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── requirements-demo.txt
├── .env.example
├── .gitignore
├── PROVENANCE.md
│
├── retailmind/
│   ├── policies.py
│   ├── retrieval.py
│   ├── engine.py
│   ├── decisions.py
│   ├── store.py
│   └── telemetry.py
│
├── data/
├── reports/
└── tests/
