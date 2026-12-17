# RAG API

A local Retrieval-Augmented Generation (RAG) API built with FastAPI, ChromaDB, and Ollama. It indexes a text document (profile) into a vector database and answers questions by retrieving relevant context and generating a response with a local LLM.

## Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com) running locally at `http://localhost:11434`
- The following Ollama models pulled:
  - `nomic-embed-text` (for embeddings)
  - `qwen2.5-coder:3b` (for chat/completion)

Pull the models before running:

```bash
ollama pull nomic-embed-text
ollama pull qwen2.5-coder:3b
```

## Setup

Clone the repo and create a virtual environment:

```bash
git clone <your-repo-url>
cd rag-api
python -m venv venv
```

Activate the virtual environment:

```powershell
# PowerShell (Windows)
.\venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

### 1. Build the knowledge base

Reads `profile.txt`, splits it into chunks, generates embeddings, and stores them in ChromaDB:

```bash
python build_knowledge_base.py
```

### 2. Start the API server

```bash
uvicorn main:app --reload
```

The server will run at `http://127.0.0.1:8000`.

### 3. Ask a question

```bash
curl "http://127.0.0.1:8000/ask?question=your question here"
```

Example response:

```json
{
  "question": "your question here",
  "answer": "...",
  "context_used": ["chunk 1 text", "chunk 2 text"]
}
```

## Project Structure

| File | Description |
|------|-------------|
| `main.py` | FastAPI application with the `/ask` endpoint |
| `build_knowledge_base.py` | Script to index `profile.txt` into ChromaDB |
| `profile.txt` | Source document for the knowledge base |
| `chroma_db/` | Persistent ChromaDB storage (created at runtime, gitignored) |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Git ignore rules |

## Notes

- `chroma_db/`, `venv/`, `__pycache__/`, and `*.log` are gitignored and not committed.
- Update `profile.txt` with your own content before building the knowledge base.