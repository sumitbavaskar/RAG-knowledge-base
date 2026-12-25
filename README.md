# RAG Knowledge Base

Chat with your PDF documents using Retrieval-Augmented Generation (RAG). Upload one or more PDFs, ask questions in plain English, and get answers grounded in your documents, with the source file and page number shown for every answer.

**Live demo:** [ADD YOUR STREAMLIT LINK HERE]

![App screenshot](assets/screenshots/chat.png)
<!-- Add 2-3 screenshots to assets/screenshots/ (upload page, chat with sources, document library) and update the paths. -->

## Why this project

Large language models do not know the contents of your private documents, and they can make up answers. RAG fixes this by first **retrieving** the most relevant passages from your own files and then asking the model to answer **using only that context**. This project is a working end-to-end implementation of that idea, built to learn and demonstrate the RAG pipeline.

## Features

- **Multi-PDF upload** with a file size limit (10 MB per file) and a processing progress bar
- **Page-aware chunking:** text is extracted page by page, so every chunk keeps its filename and page number
- **Semantic search** over a persistent ChromaDB vector store (cosine similarity, top 4 chunks per question)
- **Grounded answers with citations:** each answer lists the source file and page it came from
- **"Not in the documents" handling:** if nothing relevant is retrieved, the app says so instead of guessing
- **Conversation memory:** earlier questions and answers are passed back into the prompt
- **Streaming responses** shown as the model generates them
- **Reasoning view:** the prompt asks the model to think step by step inside `<thinking>` tags, and the app shows that reasoning in a separate section
- **Document "X-Ray":** when a PDF is processed, the LLM reads the first pages and extracts topics, document type, a one-line summary and 5 suggested questions, shown as clickable questions in the UI
- **Document library** in the sidebar: page counts, topic tags, delete one document or clear all, vector store chunk count
- **Provider fallback:** OpenRouter is the primary LLM when its key is set, with Google Gemini as the fallback (and Gemini alone works too)
- **Embedding fallback:** Google embeddings first, with a local sentence-transformers model if the API fails or the rate limit is hit
- Light and dark theme toggle

## How it works

```mermaid
flowchart TD
    A[Upload PDF] --> B[Extract text page by page]
    B --> C[Split into chunks<br/>1000 chars, 200 overlap]
    B --> X[LLM X-Ray: topics, summary, suggested questions]
    C --> D[Create embeddings]
    D --> E[(ChromaDB vector store)]
    F[User question] --> G[Embed the question]
    G --> H[Search top 4 similar chunks]
    E --> H
    H --> I[Build prompt:<br/>context + chat history + question]
    I --> J[LLM answers using only the context]
    J --> K[Answer + reasoning + sources with page numbers]
```

**Ingestion:** PDF, then text per page (PyPDF2), then chunks (LangChain `RecursiveCharacterTextSplitter`), then embeddings, then ChromaDB.

**Question answering:** the question is embedded, the 4 most similar chunks are retrieved, and the LLM answers from those chunks. Sources are de-duplicated by file and page.

## Tech stack

| Part | Technology |
|---|---|
| Interface | Streamlit |
| Orchestration | LangChain |
| LLM | OpenRouter (primary, if key set) with Google Gemini fallback |
| Embeddings | Google Gemini embeddings, with local `sentence-transformers/all-mpnet-base-v2` fallback |
| Vector database | ChromaDB (local, persistent) |
| PDF text extraction | PyPDF2 |
| Language | Python 3.9+ |

## Getting started

### Prerequisites

- Python 3.9 or higher
- At least one API key: a [Google AI Studio](https://aistudio.google.com/app/apikey) key (free tier available) and/or an [OpenRouter](https://openrouter.ai/) key

### Installation

```bash
git clone https://github.com/sumitbavaskar/RAG-knowledge-base.git
cd RAG-knowledge-base

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### Configuration

Create a file named `.env` in the project root (it is already in `.gitignore`, never commit it):

```
GOOGLE_API_KEY=your_google_api_key_here
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

You need at least one of the two. Model names, chunk size, overlap and the number of retrieved chunks can be changed in `src/utils/config.py`:

| Setting | Default |
|---|---|
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | 1000 / 200 characters |
| `TOP_K_RESULTS` | 4 |
| `MAX_FILE_SIZE_MB` | 10 |
| `COLLECTION_NAME` | `rag_documents` |

### Run

```bash
streamlit run app.py
```

Open `http://localhost:8501`, upload a PDF, click **Process Documents**, then start asking questions. On Windows you can also double-click `start.bat`.

## Deploying to Streamlit Community Cloud

1. Push the repository to GitHub (without `.env`).
2. On [share.streamlit.io](https://share.streamlit.io), create a new app and select `app.py`.
3. In the app's **Secrets** settings, add `GOOGLE_API_KEY` and/or `OPENROUTER_API_KEY`.
4. Deploy, then add the URL to the **Live demo** line at the top of this README.

See `DEPLOYMENT.md` for more detail.

## Project structure

```
RAG-knowledge-base/
├── app.py                      # Streamlit entry point
├── requirements.txt
├── config.toml                 # Streamlit theme and server settings
├── start.bat                   # Windows quick-start script
├── DEPLOYMENT.md
├── assets/
│   └── styles.py               # Custom CSS and theme
└── src/
    ├── components/
    │   ├── pdf_uploader.py     # Upload and processing UI
    │   ├── chat_interface.py   # Chat, reasoning and sources UI
    │   └── sidebar.py          # Document library, FAQs, controls
    ├── core/
    │   ├── pdf_processor.py    # Page-wise extraction, chunking, X-Ray metadata
    │   ├── embeddings.py       # Cloud embeddings with local fallback
    │   ├── vector_store.py     # ChromaDB: add, search, delete
    │   └── rag_pipeline.py     # Retrieval, prompt, LLM call, source formatting
    └── utils/
        ├── config.py           # Settings and API key loading
        └── session_state.py    # Streamlit session state helpers
```

## Limitations

This is a learning project and a working prototype, not a production system.

- **Text-based PDFs only.** Scanned PDFs (images) are not supported because there is no OCR step.
- **No automated evaluation yet.** Answer quality has been checked by hand but not measured with a test set.
- **Free-tier limits.** Provider rate limits and quotas apply, and answer quality depends on the model used.
- **Mixed embedding models.** If the app falls back to the local embedding model partway through, embeddings in one collection can come from different models, which can reduce search quality. Clearing the library and re-processing the documents with one provider avoids this.
- **Single shared conversation.** Chat history is kept in one cached pipeline object, so it is not isolated per user in a multi-user deployment.

## Possible improvements

- OCR support for scanned PDFs
- A small evaluation set to measure retrieval and answer quality
- Hybrid search (keyword plus semantic) and re-ranking
- Per-user sessions and authentication
- Support for DOCX and web pages

## Author

**Sumit Bavaskar**
[GitHub](https://github.com/sumitbavaskar) | [LinkedIn](https://www.linkedin.com/in/sumit-bavaskar-50a10725b/)
