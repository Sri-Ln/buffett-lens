# Buffett Lens

By [Srikanth Lakshminarayan](https://github.com/Sri-Ln).

Builds on [Value-Investing-RAG](https://github.com/Sri-Ln/Value-Investing-RAG), a team project for a GenAI course at Northeastern. Everything after that starting point is my independent work.

A Streamlit app with two tabs:

1. **Chatbot**: a RAG pipeline that answers investing questions using Warren Buffett's principles, grounded in a curated Q&A dataset (about 4,400 pairs plus ratio explanations).
2. **Fundamentals dashboard**: enter any ticker to see its income statement, balance sheet, and cash flow statement, with Buffett's 14 financial ratios scored against his rules of thumb (Pass / Fail / N/A).

**Stack:** Python 3.11, Streamlit, LangChain + FAISS, `sentence-transformers/paraphrase-MiniLM-L6-v2` embeddings, Groq (`openai/gpt-oss-20b`), yfinance.

## Setup

Requires Python 3.11. Run everything from the repo root.

```bash
git clone https://github.com/Sri-Ln/buffett-lens.git
cd buffett-lens

python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate

pip install -r requirements-dev.txt
```

`requirements.txt` is what the app needs to run. `requirements-dev.txt` installs everything in `requirements.txt` plus `pytest` and `ruff`.

## Groq API key

The chatbot needs a Groq API key (free at https://console.groq.com/keys).

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env        # macOS/Linux
   copy .env.example .env      # Windows
   ```
2. Fill in the value: `GROQ_API_KEY=your-key-here`

You can put it in `.streamlit/secrets.toml` instead (`GROQ_API_KEY = "your-key-here"`). Both files are gitignored. Never commit a key, paste it in an issue or PR, or print it in code.

## Run

```bash
streamlit run app.py
```

The first chatbot question takes longer while the embedding model downloads and the FAISS index is built. After that, the index stays cached for the life of the server.

## Test

Smoke test for the fundamentals. It must run without errors and print all 14 ratios for every ticker (N/A is fine).

```bash
python -m src.fundamentals.ratios AAPL MSFT KO JPM
```

Unit tests:

```bash
pytest
```

Lint and format (run as two separate commands so they work in every shell, including Windows PowerShell):

```bash
ruff check .
ruff format .
```

## Project layout

```
app.py                  Streamlit entry point, wires the two tabs
src/rag/                Q&A loader, FAISS index, retriever, Groq chain
src/fundamentals/       yfinance fetch, ratio formulas, Buffett's thresholds
src/ui/                 Chatbot and dashboard tabs
data/                   qa_pairs.csv, ratio_qa.csv
notebooks/              Professor's reference notebooks (read-only)
tests/
```

`src/rag` and `src/fundamentals` never import Streamlit, so they run from the command line and in tests. The FAISS index is cached in `src/rag` (built once per server process); yfinance data is cached in `src/ui/dashboard_tab.py`.

