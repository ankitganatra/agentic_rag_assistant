# Free-First Agentic RAG Platform

## Project Overview

This project is a **Retrieval-Augmented Generation (RAG) + Agentic AI system** built using Python.  
It is designed to **teach and explore** modern AI technologies including:

- FastAPI (API service)
- LangChain (LLM orchestration)
- LangGraph (agent workflows)
- LlamaIndex (document ingestion & retrieval)
- FAISS (vector database)
- PyTorch (embeddings, reranking, optional training)
- HuggingFace models (embedding & local LLMs)

The focus is **learning trade-offs, limitations, error scenarios, and debugging AI pipelines**.  
It is initially **free-first**, with local components, and easily extendable to paid APIs (OpenAI, Pinecone, etc.) later.

---

## Features / Learning Goals

- Document ingestion & chunking
- Embedding pipelines (PyTorch)
- FAISS vector store indexing
- RAG pipelines with LangChain
- Agent workflows with LangGraph
- Logging, observability, and metrics
- Experiments on chunking, retrieval, and reranking
- Error handling and failure scenario analysis

---

## Project Structure

project/
├── app/
│ ├── api/ # FastAPI endpoints
│ ├── ingestion/ # Document ingestion & chunking
│ ├── retrieval/ # RAG + LlamaIndex
│ ├── agents/ # LangGraph workflows
│ ├── ml/ # PyTorch embeddings / rerankers
│ └── logging/ # Log & observability utilities
├── data/ # Raw documents
├── experiments/ # Experiment scripts / notebooks
├── logs/ # Log files
├── tests/ # Unit / integration tests
├── venv/ # Virtual environment
└── requirements.txt


---

## Installation

1. Clone the repo:
git clone https://github.com/ankitganatra/agentic_rag_assistant.git
cd agentic_rag_assistant

2. Create virtual environment and activate:
python3 -m venv venv
source venv/bin/activate   # Linux / macOS
# OR
venv\Scripts\activate      # Windows

3. Install dependencies:
pip install -r requirements.txt

How to Run
1. Start FastAPI server:
uvicorn app.api.main:app --reload

2. Open API docs in browser:
http://127.0.0.1:8000/docs

3. Test ingestion, retrieval, and agent endpoints.

Logging
All logs are stored in /logs folder.
Includes:
Prompt inputs
Retrieved documents
Agent states
Latency / token usage

Experiments & Learning
Chunking strategies
Retrieval top-k tuning
Reranking with PyTorch
Agent workflows & failure scenarios
Debugging hallucinations

License
MIT License

---

### ✅ Next Step

1. Save the `.gitignore` in the root.
2. Save the `README.md` in the root.
3. Commit both files:

```bash
git add .gitignore README.md
git commit -m "Add initial README and gitignore"

