# Legal Saathi — AI-Powered Indian Legal Research Assistant

Legal Saathi helps researchers search Indian statutes and judgments, inspect
the passages behind an answer and compare outcomes in similar cases. It runs
as a FastAPI application with a plain HTML, CSS and JavaScript frontend.

**For research use only.** Coverage is limited to the indexed material and
documents you supply. Check the original sources and current law before
relying on an answer. Similar cases cannot predict a court's decision.

## Research modes

| Mode | What you can do |
| --- | --- |
| Research | Ask a question, follow inline citations to retrieved passages and review quote matches. Without a provider key, review ranked passages directly. |
| Outcomes | Describe a matter to compare labelled judgments or bail applications. Inspect the distribution of outcomes and the individual cases. |
| Search | Inspect dense and keyword rankings without calling a generative model. Filter by constitution, statutes or judgments. |

Research and Search can also include uploaded PDF, DOCX, TXT and Markdown
files. Scanned pages need OCR before upload. The server keeps the extracted
document index in memory with a default session lifetime of one hour.
Restarting the process clears it.

## Run locally

Use Python 3.12, the version used by the Docker image. From the repository
root on Linux or macOS, run the following commands.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

On Windows, create the environment with `py -3.12 -m venv .venv` and activate
it with `.\.venv\Scripts\Activate.ps1` in PowerShell before installing packages.

Open [Legal Saathi](http://127.0.0.1:8000/) or the
[interactive API documentation](http://127.0.0.1:8000/api/docs). The prebuilt
index is included. FastEmbed downloads the MiniLM model on first use if it
is absent from the local cache. The frontend requires no build step.

### Optional generation providers

Retrieval runs locally on CPU. For generated answers and analysis, configure
a provider using the variables below or enter a key in Settings when the server
allows it. See [.env.example](.env.example) for a sample configuration.

| Provider | Server configuration |
| --- | --- |
| Groq | `GROQ_API_KEY` |
| Google Gemini | `GEMINI_API_KEY` |
| Cloudflare Workers AI | `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` |
| OpenAI | `OPENAI_API_KEY` |
| Hugging Face | `HF_TOKEN` |

[Provider configuration](app/core/config.py) defines the default priority,
model names and overrides. The Deep switch selects the provider's configured
deep model, which can be the same as its fast model.

Keys saved through Settings persist in browser local storage until removed.
The browser sends them to the application with requests. When generation is
enabled, questions and retrieved text, including excerpts from uploads, may
be sent to an external provider. Consider confidentiality before submitting
sensitive material.

### Docker and Render

```bash
docker build -t legal-saathi .
docker run --rm -p 8000:8000 legal-saathi
```

The [Dockerfile](Dockerfile) prepares the embedding model during the image
build. The existing [Render blueprint](render.yaml) defines the hosted service.
Use `/api/health` for health checks and `/api/status` for index and provider status.

## How retrieval and verification work

1. For Research, an optional routing step prepares a search query. Document
   type suggestions affect ranking. User-selected filters restrict results.
2. Local MiniLM embeddings and BM25 keyword scores produce separate rankings.
   Reciprocal rank fusion combines them.
3. When a provider is available, the application requests an answer grounded
   in retrieved passages. It falls back to retrieval if synthesis fails.
4. The verifier checks citation identifiers against retrieved chunks and
   compares quoted text with the passage. A match confirms textual overlap.
   It cannot establish that a legal interpretation is correct or up to date.

## Corpus and index

The [index manifest](data/index/manifest.json) records **19,144 passages
from 1,411 documents**.

| Material | Passages |
| --- | ---: |
| Judgments | 19,023 |
| Statutes | 116 |
| Constitution | 5 |

The outcome subsets include 9,580 judgment passages and 739 bail passages.
The bail material is in Hindi, so English descriptions may retrieve less
relevant matches. The original project credits
[IL-TUR](https://huggingface.co/datasets/Exploration-Lab/IL-TUR) for judgment data.

The index uses memory-mapped vectors, SQLite passage records, a sparse BM25
matrix and its vocabulary. Rebuilding is only necessary when preparing a new
index from the original Chroma database.

```bash
python scripts/build_index.py --source /path/to/chroma.sqlite3
```

## Verification

With the local server running, execute the smoke test from the repository root.

```bash
python scripts/smoke_test.py --base http://127.0.0.1:8000
```

The suite exercises health and status reporting, retrieval, answers, uploads,
outcome analysis, input validation and static assets. Checks depend on provider
availability. Configured providers may receive test requests.

## Attribution

Legal Saathi builds on [Legal-RAG](https://github.com/shorya077/Legal-RAG).
The original [Nyaya project by spearb0lt](https://github.com/spearb0lt/Legal-RAG)
was built for the **ILTN Vibeathon**. This edition
updates the branding and interface colours while retaining the original
FastAPI application, retrieval pipeline and bundled index.
