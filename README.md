# RAG Chatbot with FAISS and LLaMA

A local Retrieval-Augmented Generation (RAG) chatbot that lets you upload a PDF and ask questions about its content — powered by Llama 3.2 running locally via Ollama, with no cloud API required.

---

## How It Works

1. You upload a PDF file via the Streamlit UI
2. The text is extracted and split into chunks
3. Each chunk is converted into a vector embedding and stored in a FAISS index
4. When you ask a question, FAISS retrieves the most relevant chunks
5. Llama 3.2 reads those chunks and generates an answer

---

## Prerequisites

- macOS or Linux
- Python 3.9+
- Internet connection (for initial model/package downloads only)

---

## Setup

### 1. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### 2. Pull the Llama 3.2 Model

```bash
ollama pull llama3.2
```

### 3. Create the Project Directory and Virtual Environment

```bash
mkdir llama_model
cd llama_model
python3 -m venv env
source env/bin/activate
```

> On Windows, activate with: `env\Scripts\activate`

### 4. Install Dependencies

```bash
pip install streamlit PyPDF2 langchain sentence-transformers faiss-cpu ollama
pip install -U langchain-community
```

### 5. Fix NumPy Compatibility

PyTorch and sentence-transformers require NumPy 1.x. Downgrade it after installation:

```bash
pip install "numpy<2"
```

> **Why?** NumPy 2.0 broke binary compatibility with PyTorch builds. This is a known issue and the downgrade is the recommended fix.

---

## Running the App

```bash
streamlit run app.py
```

The app opens at `http://localhost:8501`.

---

## Package Details

| Package | Version Used | Purpose |
|---|---|---|
| **streamlit** | 1.50.0 | Web UI framework — renders the file uploader, text input, and response output |
| **PyPDF2** | 3.0.1 | Extracts raw text from uploaded PDF files page by page |
| **langchain** | 0.3.30 | Core framework that chains together the retriever, LLM, and QA logic |
| **langchain-community** | 0.3.31 | Community integrations — provides `HuggingFaceEmbeddings`, `FAISS`, and `Ollama` LLM wrappers |
| **sentence-transformers** | 5.1.2 | Loads the `all-MiniLM-L6-v2` model to convert text chunks into vector embeddings |
| **faiss-cpu** | 1.13.0 | Facebook AI Similarity Search — stores and searches embeddings efficiently on CPU |
| **ollama** | 0.6.2 | Python client for the local Ollama server that runs Llama 3.2 |
| **torch** | 2.2.2 | PyTorch — required by sentence-transformers to run the embedding model |
| **transformers** | 4.57.6 | HuggingFace library — used internally by sentence-transformers and LangChain |
| **numpy** | 1.26.4 | Numerical array library — must be pinned to `<2` for PyTorch compatibility |
| **scikit-learn** | 1.6.1 | Used internally by sentence-transformers for similarity utilities |

---

## Project Structure

```
llama_model/
├── app.py            # Main Streamlit application
├── uploaded/         # Uploaded PDFs are saved here (auto-created)
├── faiss_index/      # FAISS vector store saved here (auto-created)
├── env/              # Python virtual environment (not committed)
└── README.md
```

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `RuntimeError: Numpy is not available` | Run `pip install "numpy<2"` |
| `LangChainDeprecationWarning` on imports | Warnings only — app still works. Upgrade imports to `langchain_community` to silence them |
| `ollama: connection refused` | Make sure Ollama is running: `ollama serve` |
| Port 8501 already in use | Run `streamlit run app.py --server.port 8502` |
| PDF text not extracting | Some scanned PDFs need OCR — PyPDF2 only works on text-based PDFs |
