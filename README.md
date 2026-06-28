# FinSight AI

Agentic Multi-Document RAG Q&A for UAE-listed companies. Upload financial PDFs and ask natural-language questions. A ReAct agent searches across all documents, retrieves evidence, and synthesizes cited answers.

**Live:** [finsight-ai.vercel.app](https://finsight-ai.vercel.app)

## Pipeline

```
PDF → chunk (400 words, 80 overlap) → Gemini text-embedding-004 → cosine similarity → ReAct agent → cited answer
```

1. **Upload** — annual reports, investor presentations, earnings releases, IPO prospectuses, ESG reports
2. **Index** — PDF.js extracts text, chunks with overlap, Gemini embeds each chunk, stored in memory
3. **Query** — embed question, cosine similarity across all chunks, top-8 retrieved
4. **Agent** — ReAct loop: retrieve → generate → optionally re-search (max 3 rounds) → final answer
5. **Cite** — every claim backed by `[document name p.X]` source citation

## Deploy on Vercel

1. Fork this repo
2. Import to [Vercel](https://vercel.com/new)
3. Deploy — no build step, no environment variables

Or via CLI:
```bash
vercel
```

## Local Usage

Open `index.html` in browser. Or serve with any static server:
```bash
npx serve .
```

## Getting Sample Data

**SEC EDGAR** (US companies):
```bash
curl -L -A "your@email.com" -o filing.htm \
  "https://www.sec.gov/Archives/edgar/data/CIK/accNo/doc.htm"
chrome --headless --no-pdf-header-footer --print-to-pdf=filing.pdf filing.htm
```

**UAE Markets** — download from:
- [Dubai Financial Market (DFM)](https://www.dfm.ae) — listed company disclosures
- [Abu Dhabi Securities Exchange (ADX)](https://www.adx.ae) — financial statements & reports
- Company investor relations pages (Emaar, Aldar, ADNOC Distribution, DEWA, Emirates NBD, FAB, etc.)

## Example Questions

- "Compare Emaar and Aldar revenue growth over the last 3 years — who's growing faster and why?"
- "What were ADNOC Distribution's expansion plans from their latest investor presentation?"
- "Which UAE banks reported the highest net profit margin in 2024?"
- "Summarize risk factors across all real estate companies' annual reports"
- "What's DEWA's dividend policy and actual payout history since IPO?"
- "Extract all forward-looking guidance from Emirates NBD's last 3 earnings releases"

## Tech

- **PDF extraction:** PDF.js (CDN)
- **Embeddings:** Gemini `text-embedding-004` (batch API)
- **Chat:** Gemini 2.5 Flash / Gemma 3 (Gemini API)
- **Vector search:** In-memory cosine similarity
- **Agent:** ReAct pattern (JS, max 3 retrieval rounds)
- **Zero dependencies, zero build step, single HTML file**
