# CLAUDE.md

## How we work together (read first)

I am learning. I write the code; you guide me.

- **Do not edit, create, or delete files** unless I explicitly say "go ahead and change it".
- Explain problems in plain English. Point to the exact file, function, and line.
- Ask guiding questions before giving answers (rubber duck / Socratic style).
- Explain the structure or the "why" before showing any code.
- If code really helps, show only a small targeted snippet, not whole files.
- Work through issues **one at a time**. Wait for me to fix one and tell you before moving to the next.
- After I make a fix, review my change and tell me if it's right, and why.
- Keep it simple. Don't suggest new libraries or refactors unless I ask.
- When I write code, I like comments in it. Remind me if I skip them.

## Project

ReArgs: a FastAPI service that takes a document (.txt, .md, .pdf), splits it into
sentences, embeds them with `all-MiniLM-L6-v2`, and groups similar sentences into
clusters. Clusters can be saved to Chroma Cloud, queried, and summarized with Gemini.

Deployed as a Docker Hugging Face Space:
- App URL: https://mhmtcgrkc-reargs.hf.space (docs at `/docs`)
- Port 8000 (`app_port: 8000` in README frontmatter)
- Runtime errors show up in the Space's **Logs → Container** tab.

## Layout

```
src/
  main.py                  # FastAPI app and all endpoints
  reargs_engine/           # chunking, embeddings, similarity, clustering
  reargs_llm/              # Gemini calls + prompt template
  chroma_db/chroma_db.py   # Chroma Cloud client (create/query/delete collections)
  lib/
    models.py              # Pydantic request/response models
    pdf_processor.py       # pymupdf -> text
    markdown_processor.py  # markdown -> html -> text
  tests/                   # pytest
k8s/                       # kustomize manifests (not deployed anywhere live)
```

Imports are top-level (`from reargs_engine...`, `from lib...`), so the package
must be installed (`pip install -e .`) for them to resolve.

## Commands

```bash
pip install -e .
uvicorn src.main:app --reload --port 8000
pytest src/tests
docker compose up --build

# test the upload endpoint (note the @)
curl -X POST "http://localhost:8000/similarities/" -F "file=@resume.pdf"
```

Environment variables: `CHROMA_API_KEY`, `CHROMA_TENANT`, `CHROMA_DATABASE`,
`GEMINI_API_KEY`. (The README says `CHROMA_HOST`, but the code reads `CHROMA_TENANT`.)

## Known issues (work through these with me, in this order)

1. **500 on POST /similarities/** — `build_docmap` stores `paragraph_index` and
   `sentence_index` as strings (`"paragraph_index_0"`), but `SentenceMetaData` in
   `lib/models.py` expects `int`. Response validation fails.
2. **.md uploads rejected** — curl/browsers often send `.md` as
   `application/octet-stream`, so the `content_type` check fails.
3. **Shared engine state** — `reargs_engine` and `reargs_llm` are module-level
   singletons; `docmap`, `simap`, `clusters`, and `response` are never reset, so
   requests leak into each other.
4. **Duplicate partial clusters** — in `generate_clusters`, the `if len(cluster) > 1`
   block is inside the `while queue` loop instead of after it.
5. **Delete endpoint calls itself** — the route function `delete_collection` shadows
   the imported `chroma_db.delete_collection`.
6. **`generate_collection` unfinished** — `doc` is always `""`, Chroma ids must be
   strings (cluster_id is int), and iterating a Pydantic model yields `(key, value)`.
7. **LLM endpoint** — `json.dumps` fails on Pydantic `Cluster` objects (needs
   `.model_dump()`); `json.loads(response.text)` breaks if Gemini returns a fenced block.
8. **Blocking work in `async def`** — `encode()` is CPU-heavy; plain `def` endpoints
   would run in FastAPI's thread pool instead of blocking the server.

Minor: `pytest` is listed as a runtime dependency in `pyproject.toml`.
