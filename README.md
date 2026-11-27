# MemoryMesh AI — Personal Knowledge Intelligence System

MemoryMesh AI organizes your notes, PDFs, Markdown files, and Word documents into a searchable **semantic vector index + NetworkX knowledge graph**. Ask natural-language questions and receive ranked passages with highlighted snippets, grounded RAG citations, and non-obvious related notes discovered via 1-hop graph expansion.

## Architecture

1. **Ingestion (`ingest.py`)** — Extracts text from `.pdf` (`pypdf` + `pdfplumber`), `.docx` (`python-docx`), `.md`, and `.txt`, cleans line-break artifacts, preserves page numbers, and splits into overlapping **200–400 word chunks**.
2. **Embeddings & Vector Index (`embed.py`)** — Encodes chunks with `sentence-transformers` (`all-MiniLM-L6-v2`, L2-normalized) and indexes them via `FAISS IndexFlatIP` (with an automatic exact cosine inner-product NumPy fallback on Python 3.15+). Supports optional `cross-encoder/ms-marco-MiniLM-L-6-v2` re-ranking and a TF-IDF baseline.
3. **Knowledge Graph & NER (`graph.py`)** — Extracts named entities & technical concepts (`spaCy` + domain concept extractor) and builds a `NetworkX` graph linking chunks by cosine similarity (`> 0.60`) and shared entities. Includes interactive `vis-network` exploration and standalone PyVis export (`/pyvis`).
4. **Grounded RAG & Flask API (`app.py`, `rag.py`)** — Serves the full-stack web UI and REST API (`/upload`, `/search`, `/graph`, `/pyvis`, `/evaluate`, `/documents`).
5. **Evaluation Lab (`evaluate.py`)** — Runs a 20-question benchmark measuring `Precision@5`, `Recall@5`, Semantic vs TF-IDF baseline improvement, and Graph Expansion recall lift.

## Quick Start (Local)

```powershell
# 1. Activate the virtual environment
.\.venv\Scripts\Activate.ps1

# 2. Run the server
python app.py
```

Or double-click / run `.\start.ps1`. Then open **http://127.0.0.1:5050** in your browser.

## Running Tests

```powershell
.\.venv\Scripts\pytest.exe -v
```
