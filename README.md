# Enterprise HR Policy & Employee Support Agentic RAG Copilot

An agentic RAG assistant that answers employee questions from private company documents first, falls back to web search only when that evidence is weak, and shows every decision it made along the way.

**Tech stack:** Python · LangGraph · LangChain · FastAPI · Pinecone · Groq (GPT-OSS 120B) · Hugging Face Embeddings · Tavily · SQLite · Docker

## Why

Employees ask the same policy questions repeatedly because the right document is hard to find, and a generic chatbot may invent an answer. This project checks whether the retrieved evidence is good enough *before* answering, and says so when it is not.

## Features

- **Private knowledge first:** semantic search over company documents in Pinecone
- **Evidence grading:** an LLM grades knowledge base and web evidence as `good` or `weak`
- **Web fallback:** Tavily search runs only when private evidence is weak
- **Query rewriting:** weak queries are rewritten and retried, then the agent stops instead of guessing
- **Citations and trace:** each response returns its sources and the decision path
- **Document ingestion:** PDF, DOCX, TXT and Markdown
- **Audit log:** question, source used and trace are stored in SQLite

## Workflow

```mermaid
flowchart TD
    Q[Question] --> R{Route}
    R -->|Greeting or small talk| D[Direct answer]
    R -->|Company question| K[Retrieve from Pinecone]
    K --> G{Grade KB evidence}
    G -->|Good| A[Answer from KB]
    G -->|Weak| W[Tavily web search]
    W --> H{Grade web evidence}
    H -->|Good| B[Answer from web]
    H -->|Weak, retry left| X[Rewrite query]
    X --> K
    H -->|Weak, no retries left| S[Insufficient evidence]
```

## Tech stack

| Layer | Technology |
|---|---|
| Agent workflow | LangGraph, LangChain |
| LLM | Groq, `openai/gpt-oss-120b` |
| Embeddings | Hugging Face `all-MiniLM-L6-v2` (384 dimensions) |
| Vector database | Pinecone serverless, cosine similarity |
| Web search | Tavily |
| Backend | FastAPI, Uvicorn, Pydantic |
| Frontend | HTML, CSS, JavaScript, Jinja2 |
| Audit log | SQLite |
| Packaging | Docker |

## Getting started

Requires Python 3.11 and API keys for [Groq](https://console.groq.com), [Pinecone](https://www.pinecone.io) and [Tavily](https://tavily.com).

**1. Clone and install**

```bash
git clone https://github.com/parthchaitanya/Enterprise-HR-Policy-Employee-Support-Agentic-RAG-Copilot.git
cd Enterprise-HR-Policy-Employee-Support-Agentic-RAG-Copilot
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install langchain-groq langchain-huggingface sentence-transformers
```

**2. Create a `.env` file in the project root**

```env
GROQ_API_KEY=your_groq_key
PINECONE_API_KEY=your_pinecone_key
TAVILY_API_KEY=your_tavily_key
ADMIN_API_KEY=choose_a_strong_key
```

> **Warning:** if an index with the configured name already exists with a different embedding dimension, the app deletes and recreates it. Set `PINECONE_INDEX_NAME` to a name used only by this project.

**3. Index the sample documents and run**

```bash
python ingest_sample_kb.py
python run.py
```

Open http://127.0.0.1:8080 for the app, or http://127.0.0.1:8080/docs for the API docs.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `POST` | `/api/chat` | Ask a question |
| `POST` | `/api/ingest` | Upload and index a document (needs the `X-Admin-Key` header) |

```bash
curl -X POST http://127.0.0.1:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "How do I connect to the company VPN?"}'
```

The response contains `answer`, `source_used`, `citations`, `trace` and `rewritten_query`.

## Configuration

Optional `.env` settings and their defaults:

| Variable | Default |
|---|---|
| `GROQ_MODEL` | `openai/gpt-oss-120b` |
| `EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` |
| `PINECONE_INDEX_NAME` | `enterprise-hr-policy-agentic-rag-copilot` |
| `PINECONE_NAMESPACE` | `company-it-kit` |
| `TOP_K` | `4` |
| `MAX_RETRIES` | `1` |

## Project structure

```text
├── app/
│   ├── api/routes.py            # REST endpoints
│   ├── core/                    # Settings and logging
│   ├── rag/
│   │   ├── state.py             # Graph state and structured outputs
│   │   ├── vectorstore.py       # Embeddings and Pinecone
│   │   └── workflow.py          # LangGraph workflow
│   ├── services/
│   │   ├── audit.py             # SQLite audit log
│   │   └── ingestion.py         # Loading and chunking
│   └── main.py                  # FastAPI app
├── data/sample_kb/              # Sample documents
├── static/ and templates/       # Web UI
├── ingest_sample_kb.py
├── run.py
├── Dockerfile
└── requirements.txt
```

## Known limitations

- The sample documents, prompts and UI text currently cover IT support; HR content is still to be added.
- `langchain-groq`, `langchain-huggingface` and `sentence-transformers` must be added to `requirements.txt` before the Docker image will run.
- `/api/ingest` reads `settings.upload_dir`, but the setting is named `uploads_dir`, so uploads fail until the name is corrected.
- There is no user authentication on chat, and no automated tests or evaluation set yet.

## License

Apache License 2.0. See [LICENSE](LICENSE).
