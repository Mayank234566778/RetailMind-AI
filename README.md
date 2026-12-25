# RetailMind AI

An AI-assisted retail policy intelligence application built with Python and Streamlit.

RetailMind AI helps users explore retail policies, retrieve supporting evidence, assess return eligibility, identify conflicting policy rules, and manage cases requiring human review.

**This is a local portfolio project. It is not deployed or hosted on a cloud server.**
## System Architecture

RetailMind AI uses a modular architecture combining policy retrieval, evidence-based response generation, rule-based decision assessment, and local case management.

```text
                         USER
                           |
                           v
                  STREAMLIT INTERFACE
                           |
                +----------+----------+
                |                     |
                v                     v
           POLICY QUERY          RETURN REQUEST
                |                     |
                v                     v
          RETRIEVAL ENGINE       DECISION ENGINE
                |                     |
                v                     v
          POLICY SEARCH         RETURN ASSESSMENT
                |
                v
          EVIDENCE SELECTION
                |
                v
          RESPONSE ENGINE
                |
           +----+----+
           |         |
           v         v
        OFFLINE   OPTIONAL
        RESPONSE  GEMINI API
           |         |
           +----+----+
                |
                v
          FINAL RESPONSE
                |
                v
          HUMAN REVIEW
                |
                v
          SQLITE STORAGE
                |
                v
         METRICS & EVALUATION
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Streamlit Interface | Provides the interactive application interface. |
| Retrieval Engine | Retrieves relevant policies using BM25 and optional semantic search. |
| Evidence Selection | Identifies relevant supporting policy passages. |
| Response Engine | Generates responses through offline processing or optional Gemini integration. |
| Decision Engine | Evaluates return eligibility using policy rules and user-provided information. |
| Human Review | Supports cases requiring manual attention. |
| SQLite Storage | Stores application records locally. |
| Metrics & Evaluation | Supports benchmarking, testing, and performance evaluation. |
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


## Getting Started

### Prerequisites

- Python 3.12 (recommended)
- Git
- pip

### Installation

Clone the repository:

```bash
git clone https://github.com/Mayank234566778/RetailMind-AI.git
cd RetailMind-AI
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the Application

Start the Streamlit application locally:

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal, usually:

`http://localhost:8501`

## Optional Gemini Integration

RetailMind AI supports optional Google Gemini integration and an offline response mode.

To configure Gemini:

1. Create a `.env` file using `.env.example` as a template.
2. Add your Gemini API key to the `GEMINI_API` variable.
3. Save the file locally.
4. Never upload your `.env` file or expose your API key publicly.

Gemini API availability and free-tier quotas depend on Google's current policies. Offline mode can be used without a Gemini API key.

## Running Tests

Run the automated test suite using:

```bash
python3 -m pytest tests/ -v
```

The project currently has **42 automated tests passing**.

## Docker (Optional)

Docker can be used to run RetailMind AI locally without deploying it to a cloud server.

Build the Docker image:

```bash
docker build -t retailmind-ai .
```

Run the container:

```bash
docker run --rm -p 8501:8501 retailmind-ai
```

Access the application at `http://localhost:8501`.

## Attribution

This project is adapted and developed with permission from **Subhadeep Bhadra**, the original project developer.

Original project: [NexaCart Intelligence](https://github.com/SubhadeepBhadra/NexaCart-Intelligence)

The project is shared with permission for portfolio and educational purposes. Third-party libraries, dependencies, and models remain subject to their respective licenses.

## Project Status

- Project type: Portfolio and educational demonstration.
- Execution: Local machine.
- Cloud hosting: Not used.
- Cloud server deployment: Not used.
- Gemini integration: Optional.
- Offline functionality: Available.
