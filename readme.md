# ScaleRAG AI – Multi-Tenant Agentic GraphRAG Document Intelligence Platform

> **Status: Phase 0 (initialization).** Only documentation and the Python virtual environment exist. No application code, services or dependencies are installed yet. Sections marked **[PLANNED]** describe the target design and are not implemented.

This is the developer reference. The chronological history of decisions and actions is in [action_steps.md](action_steps.md). The source brief is [prompt.md](prompt.md).

---

## 1. Project overview

ScaleRAG AI is a multi-tenant document intelligence application. Users sign in, create private workspaces, upload documents, and ask questions. Answers are based only on the user's authorized documents and cite document name, page and excerpt.

## 2. Problem statement

Basic RAG chatbots retrieve similar text, answer without citations, and do not isolate one user's documents from another's. This project aims to address those gaps and to demonstrate how the engineering is done.

## 3. Project goals

- Private, tenant-isolated document Q&A with verifiable citations.
- Asynchronous, idempotent ingestion.
- Cost-conscious design: zero recurring spend by default, free tiers only, with explicit owner approval for anything paid.
- A measured, honest performance report. No scale claims without test evidence.
- Clear architecture that the author can explain in interviews.

## 4. Functional requirements

Taken from brief section 1. Status is per requirement.

| # | Requirement | Status |
|---|---|---|
| 1 | Register and authenticate | [PLANNED] Phase 9 |
| 2 | Private workspaces | [PLANNED] Phase 9 |
| 3 | Upload PDF, DOCX, TXT, CSV, scanned documents | [PLANNED] Phase 4 |
| 4 | Store originals in configurable storage providers | [PLANNED] Phase 3–4 |
| 5 | Connect Google Drive (user OAuth) | [PLANNED] Phase 9 (optional) |
| 6 | Connect a user-owned Google Cloud Storage bucket | [PLANNED] Phase 9 (optional) |
| 7 | Asynchronous parsing and processing | [PLANNED] Phase 7 |
| 8 | Knowledge graph from documents | [PLANNED] Phase 5 |
| 9 | Embeddings | [PLANNED] Phase 5 |
| 10 | Search: GraphRAG, vector, hybrid | [PLANNED] Phase 8 |
| 11 | Q&A limited to authorized documents | [PLANNED] Phase 6 |
| 12 | Single-document summary | [PLANNED] Phase 6 |
| 13 | Multi-document summary | [PLANNED] Phase 6 |
| 14 | Plain-language concept explanation | [PLANNED] Phase 6 |
| 15 | Multi-document comparison | [PLANNED] Phase 6 |
| 16 | Answers with document name, page and citation | [PLANNED] Phase 6 |

## 5. Non-functional requirements

- **Security first:** authentication, tenant isolation, document ACLs, RLS, server-side filters, OAuth tokens stored securely, upload validation, rate limiting, audit logs.
- **Isolation:** a user must never retrieve another user's documents. Tested with explicit cross-tenant attempts.
- **Idempotency:** retried ingestion jobs create no duplicate records.
- **Cost control:** free tiers only; no paid service without explicit approval; quotas and rate limits before any public deployment.
- **Observability:** structured logs, job status, latency measurement.
- **Scalability:** designed for growth; claims limited to measured results.

## 6. Technology stack

| Layer | Choice | Status |
|---|---|---|
| Language | Python 3.13 | Venv created (Python 3.13.14) |
| Backend | FastAPI, Pydantic, Uvicorn | [PLANNED] Phase 2 |
| Relational DB | Supabase PostgreSQL (free tier) | [PLANNED] Phase 3 |
| Original file storage | Supabase Storage (default); Google Drive and GCS optional | [PLANNED] Phase 3–9 |
| Vector DB | Qdrant (local, Docker) | [PLANNED] Phase 5 |
| Graph DB | Neo4j Community (local) or AuraDB Free | [PLANNED] Phase 5 |
| Queue | Redis + Celery (or justified alternative) | [PLANNED] Phase 7 |
| Agents | Google ADK (main agent); LangGraph (research workflows) | [PLANNED] Phase 6 |
| LLM and embeddings | Gemini Developer API free tier; local embeddings as alternative | [PLANNED] Phase 5–6 |
| Frontend | React, Vite, Tailwind CSS | [PLANNED] Phase 10 |
| Methodology | BMAD Method (project-scoped install) | Not yet installed |

Versions are recorded in `requirements.txt` only after compatibility is verified (Phase 1 onward).

## 7. Architecture overview

A modular monolith with separate background workers and well-defined interfaces. Distributed services are introduced only when measurements justify them.

Planned architecture decision records go in `docs/architecture/architecture_decisions/`.

## 8. GraphRAG architecture **[PLANNED]**

- Entities, relationships and document references stored in the graph DB.
- Vector retrieval, graph traversal and hybrid retrieval are complementary, not alternatives.
- Local (entity-centred) and global (community summary) graph search.

Details will go in `docs/architecture/graphrag_retrieval.md`.

## 9. Document ingestion architecture **[PLANNED]**

Sequence from brief section 5: upload and validation → authentication → storage → job creation → parsing → chunking with page and section metadata → entity and relation extraction → entity resolution → graph write → embeddings → vector index → metadata persistence → optional community detection → validation → completed.

Deterministic IDs and idempotent writes make retries safe. Incremental graph updates: a new document never triggers a full graph rebuild.

Details will go in `docs/architecture/ingestion_pipeline.md`.

## 10. Query retrieval architecture **[PLANNED]**

Authenticate → resolve workspace and document permissions → intent classification → retrieval (vector, keyword, graph) → authorization applied to every candidate → rerank → context construction → answer generation from authorized evidence only → citation verification against retrieved records → response.

If the evidence is insufficient, the system says so. Citations are never invented.

Uploaded document text is treated as untrusted data, with prompt-injection safeguards.

## 11. Agent responsibilities **[PLANNED]**

- **Google ADK:** main document intelligence agent, intent classification, tool calling, sessions and state, delegation to specialist agents.
- **LangGraph:** multi-step research workflows, multi-document comparison, parallel retrieval, evidence verification, conditional routing, retry and checkpoints.

The two frameworks do not duplicate responsibilities.

## 12. Database responsibilities **[PLANNED]**

- **PostgreSQL (Supabase):** users, workspaces, membership, document metadata, ingestion status, storage configuration, permissions, audit records. Row Level Security enabled.
- **Qdrant:** chunk and entity embeddings with tenant and document metadata filters.
- **Neo4j:** entities, relationships, document references, communities.
- **Redis:** queue broker and job state.

## 13. Storage provider architecture **[PLANNED]**

Original files and derived data are stored separately. Original files go to a storage provider behind one interface: Supabase Storage (default), Google Drive (user OAuth), Google Cloud Storage (user bucket). Adding a provider does not change the ingestion pipeline.

## 14. Multi-tenant security architecture **[PLANNED]**

- Tenant and user identity come only from the authenticated session, never from the client.
- Every retrieval derives its scope from the authenticated user.
- Authorization happens before graph traversal and before returning content.
- OAuth tokens encrypted at rest; signed, short-lived storage URLs.
- Upload size and type limits; per-user rate limits.
- Audit log of access and ingestion events.

Details will go in `docs/architecture/multi_tenancy.md`.

## 15. Folder structure

Current (Phase 0):

```text
ScaleRAG/
├── .venv/              Python virtual environment (not committed)
├── prompt.md           Master initialization brief
├── action_steps.md     Chronological engineering log
├── readme.md           This file
├── .env.example        Environment variable names with placeholder values
└── .gitignore
```

Planned (created only when needed; see brief section 11):

```text
backend/app/…           FastAPI application (Phase 2+)
backend/tests/          Automated tests
frontend/               React application (Phase 10)
docs/architecture/      Architecture documents and ADRs
docs/setup/             Setup guides
docs/development/       Development guidelines
docs/performance/       Load test results
scripts/                Helper scripts
```

## 16. Windows 10/11 prerequisites

- Windows PowerShell 5.1 (built in) or PowerShell 7 (optional).
- Python 3.13.x. The existing venv uses 3.13.14.
- Git for Windows. Installed version here: 2.26.2 (older than current; consider updating).
- VS Code with the Python extension.
- Docker Desktop: **not installed**. Needed in Phase 5 and later. WSL2 is needed only if Docker Desktop requires it; this is checked before installing.
- Node.js (only for Phase 10). Installed here: v24.20.0.

## 17. Python installation

Installed Python used by the venv: 3.13.14 (Microsoft Store distribution, `PythonSoftwareFoundation.Python.3.13`). The `py` launcher is not on PATH.

Verify in PowerShell:

```powershell
python --version
```

## 18. Virtual environment setup

The venv already exists. To recreate it (only if needed; this deletes it):

```powershell
Remove-Item -Recurse -Force .\.venv
python -m venv .venv
```

Recreation is not needed now. Do not run it without a reason.

## 19. PowerShell activation

```powershell
.\.venv\Scripts\Activate.ps1
```

If activation is blocked by execution policy, allow it for the current session only (this does not change the machine policy):

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Verify:

```powershell
python -c "import sys; print(sys.executable)"
```

Expected: a path ending in `ScaleRAG\.venv\Scripts\python.exe`.

## 20. Dependency installation **[PLANNED]**

Dependencies are added only after owner approval, in the phase that needs them. Until then, the venv contains only `pip`.

## 21. Environment variables

Copy `.env.example` to `.env` and replace the placeholders. `.env` is git-ignored and must never be committed. See `.env.example` for the variable list.

## 22. Supabase setup **[PLANNED]** – external account required

Supabase PostgreSQL and Storage. The free tier needs an account. Check the current free-tier terms and whether a billing card is required before creating a project.

## 23. Gemini API setup **[PLANNED]** – external account required

Gemini Developer API key from Google AI Studio. Free tier has rate and daily limits. Verify current limits before Phase 5.

## 24. Neo4j setup **[PLANNED]** – optional

Local Neo4j Community Edition (Docker) or AuraDB Free (external account).

## 25. Qdrant setup **[PLANNED]**

Local Qdrant through Docker. No account needed.

## 26. Redis setup **[PLANNED]**

Local Redis through Docker, or a Windows-compatible alternative if Docker is not used. Decided in Phase 7.

## 27. Google Drive OAuth setup **[PLANNED]** – optional, external account required

Create a Google Cloud OAuth client. Each user authorizes their own Drive. Tokens are stored encrypted.

## 28. Google Cloud Storage configuration **[PLANNED]** – optional, billing may be required

User-owned bucket. Google Cloud may require a billing account, even for free-tier use. Explained and approved before any setup.

## 29. Docker configuration **[PLANNED]**

Docker Desktop is not installed. Installation requires owner approval and a check of Windows compatibility first.

## 30. Application startup **[PLANNED]**

Commands will be added when the backend exists.

## 31. Testing commands **[PLANNED]**

Commands will be added when the test suite exists.

## 32. Troubleshooting

- **Activation blocked:** use the process-scoped `Set-ExecutionPolicy` command in section 19.
- **Wrong Python:** confirm with `python -c "import sys; print(sys.executable)"` after activation.

More entries will be added as issues are encountered and resolved.

## 33. Development phases

| Phase | Scope | Status |
|---|---|---|
| 0 | Environment inspection and documentation | In progress |
| 1 | Python foundation and venv verification | Venv exists; verification pending |
| 2 | Backend foundation (FastAPI, config, logging, health) | Not started |
| 3 | Database and storage (Supabase, schema, migrations) | Not started |
| 4 | Document ingestion (parsing, chunking, status) | Not started |
| 5 | GraphRAG foundation (Neo4j, Qdrant, embeddings) | Not started |
| 6 | Google ADK and LangGraph agents | Not started |
| 7 | Queue and async workers (Redis, Celery) | Not started |
| 8 | Retrieval optimization | Not started |
| 9 | Multi-tenancy and security | Not started |
| 10 | Frontend (React, Vite, Tailwind) | Not started |
| 11 | Performance and scalability testing | Not started |
| 12 | Documentation and portfolio readiness | Not started |

## 34. Free-tier restrictions **[PLANNED]**

To be recorded per service, with the date checked, before each service is used.

## 35. Potential cost triggers **[PLANNED]**

- Google Cloud billing account (required for some Google services).
- Supabase Pro upgrade (storage or database limits).
- Gemini API paid tier, if free quotas are exceeded.
- AuraDB paid tiers.
- Any public deployment without rate limits.

Nothing is enabled without explicit owner approval.

## 36. Security precautions

- Never commit `.env`, API keys, OAuth secrets or credential files.
- `.env.example` holds placeholders only.
- Uploaded documents are untrusted input.
- Tenant identity is never taken from the frontend.

## 37. Known limitations

- Phase 0: nothing is implemented yet.
- The PowerShell tool was unreliable during Phase 0 inspection (see `action_steps.md`, Action 1).

## 38. Performance testing **[PLANNED]**

Phase 11. Results will be documented with actual numbers, limitations and bottlenecks. No scale claims before then.

## 39. Future scaling architecture **[PLANNED]**

Documented in `docs/architecture/scalability.md` when Phase 11 is reached. Options include multiple ingestion workers, queue backpressure, connection pooling and caching.

## 40. Contribution and development guidelines

- Log every meaningful action in `action_steps.md`, with commands marked as executed or proposed.
- Use BMAD workflows for requirements, architecture and planning. Do not bypass them.
- Install dependencies only after owner approval, and record the version.
- Write tests with each feature. Test cross-tenant access explicitly.
- Do not commit secrets.
