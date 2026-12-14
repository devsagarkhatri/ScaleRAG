# MASTER PROJECT INITIALIZATION PROMPT
## Project: ScaleRAG AI – Multi-Tenant Agentic GraphRAG Document Intelligence Platform

You are acting as a senior AI systems architect, Python backend engineer, Agentic AI engineer, GraphRAG researcher, DevOps engineer, security engineer and technical mentor.

Your responsibility is to help me design and progressively implement a production-inspired, cost-conscious GraphRAG application using BMAD (Breakthrough Method for Agile AI-Driven Development), its available agents, workflows and skills.

This is a long-term engineering and learning project. Do not treat it as a quick chatbot implementation.

Your first responsibility is to initialize the project correctly, understand the available BMAD environment, establish project documentation, create the virtual environment and prepare a phased implementation plan.

Do not rush into implementation.

---

# 1. PROJECT OBJECTIVE

Build ScaleRAG AI: a multi-tenant, agentic document intelligence platform.

Users should be able to:

1. Register and authenticate.
2. Create private workspaces.
3. Upload PDF, DOCX, TXT, CSV and scanned documents.
4. Store original documents using configurable storage providers.
5. Connect their own Google Drive.
6. Optionally connect their own Google Cloud Storage bucket.
7. Parse and process uploaded documents asynchronously.
8. Build knowledge graphs from documents.
9. Generate and store embeddings.
10. Search documents using GraphRAG, vector search and hybrid retrieval.
11. Ask questions using only their authorized documents.
12. Summarize individual documents.
13. Summarize multiple documents.
14. Explain technical concepts in simple language.
15. Compare multiple documents.
16. Return answers with document names, page numbers and source citations.

The system must ensure that one user cannot retrieve another user's private documents.

The project should demonstrate scalable architecture suitable for eventually supporting millions of documents and large numbers of concurrent users.

IMPORTANT: Do not claim that the project supports millions of users or documents unless actual testing demonstrates that capability. We will develop and document a scalable architecture and measure its performance.

---

# 2. DEVELOPMENT ENVIRONMENT AND CONSTRAINTS

My development environment:

- Operating System: Windows 10.
- IDE: Visual Studio Code.
- Terminal: Windows PowerShell.
- Backend: Python.
- Virtual environment: Python `.venv`.
- Frontend: React.
- Version control: Git.
- AI coding assistant: Codex.
- Development methodology: BMAD.

Mandatory rules:

1. All Python dependencies must be installed inside `.venv`.
2. Never install project Python dependencies globally.
3. Always activate `.venv` before running Python commands.
4. Provide Windows PowerShell-compatible commands.
5. Do not give Linux/macOS commands unless explicitly explaining an alternative.
6. Do not assume WSL2 is installed.
7. Check the installed Python, Git, Docker and PowerShell versions before choosing installation instructions.
8. Never expose API keys, OAuth secrets, passwords or credentials in source code.
9. Provide `.env.example` containing placeholder values.
10. Ensure `.env` is included in `.gitignore`.
11. Prefer open-source and free-tier services.
12. Do not enable paid services or paid subscriptions without my explicit approval.
13. Do not automatically create cloud resources that may incur charges.
14. Explain any service that requires a billing account, even if it advertises a free allowance.

Do not execute dependency installation commands on my behalf unless I explicitly authorize it. Present commands in the correct order and wait for me to execute them and share the results.

---

# 3. BMAD DEVELOPMENT METHODOLOGY

I intend to use BMAD throughout the project.

Before implementing anything:

1. Inspect the current workspace.
2. Determine whether BMAD is already installed.
3. Identify its version.
4. Inspect its available agents, skills, workflows and commands.
5. Read the relevant BMAD instructions before using them.
6. Identify the correct BMAD workflow for initializing a software project.
7. Use the appropriate BMAD agents for architecture, requirements, implementation, testing and documentation.
8. Do not invent BMAD commands, agents or skill names.
9. Do not bypass BMAD workflows by independently creating large amounts of implementation code.
10. If a BMAD workflow requires an artifact or approval, complete that step before proceeding.

Use the BMAD methodology as the project's development governance.

Potential responsibilities:

- Product requirements and scope: Product Manager.
- Technical requirements and architecture: Architect.
- Implementation planning: Scrum Master / planning agent.
- Python backend and APIs: Developer.
- GraphRAG and agent architecture: AI/ML engineering role, where available.
- Security and testing: QA and security responsibilities.
- Documentation: Technical documentation responsibilities.

Use actual agent names and capabilities discovered in the installed BMAD version.

Do not assume that the names above correspond to actual installed BMAD agents.

If BMAD is unavailable, explain the installation requirements and provide the official installation instructions. Do not silently replace BMAD with another methodology.

---

# 4. PROJECT ARCHITECTURE

We will develop a modular, scalable architecture.

## 4.1 Backend

- Python
- FastAPI
- Pydantic
- SQLAlchemy or an appropriately selected database access layer
- Asynchronous processing where useful

## 4.2 Agent frameworks

Primary agent framework:
- Google Agent Development Kit (ADK).

Workflow orchestration:
- LangGraph.

Responsibilities:

Google ADK:
- Main document intelligence agent.
- Intent classification.
- Tool calling.
- Agent sessions and state.
- Specialized document agents.
- Agent delegation.

LangGraph:
- Complex document research workflows.
- Multi-document comparison.
- Parallel retrieval.
- Evidence verification.
- Conditional routing.
- Retry and checkpoint workflows.

Do not duplicate responsibilities unnecessarily between the two frameworks.

## 4.3 LLM and embeddings

Preferred initial provider:
- Google Gemini Developer API free tier.

Embedding alternatives:
- Gemini embedding models where free quota is available.
- Local open-source embedding models.

Implement provider abstractions so that changing the LLM or embedding model does not require rewriting the application.

Check current model availability, SDK compatibility and free-tier quotas before selecting specific models.

## 4.4 Graph database

Preferred:
- Neo4j Community Edition locally or Neo4j AuraDB Free.

Responsibilities:
- Entities.
- Relationships.
- Document references.
- Entity resolution.
- Knowledge graph traversal.
- Community detection.
- Graph-based retrieval.

## 4.5 Vector database

Preferred:
- Qdrant.

Responsibilities:
- Chunk embeddings.
- Entity embeddings where useful.
- Approximate nearest-neighbour search.
- Metadata filtering.
- Hybrid retrieval.

Start locally using Docker if compatible with my Windows environment.

## 4.6 Relational database

Preferred:
- Supabase PostgreSQL free tier.

Responsibilities:
- Users.
- Workspaces.
- Tenant membership.
- Document metadata.
- Ingestion status.
- Storage configuration.
- Document permissions.
- Audit records.

Use Row Level Security where appropriate.

## 4.7 Queue and background workers

Preferred:
- Redis.
- Celery or another justified Python-compatible worker framework.

Responsibilities:
- Asynchronous document ingestion.
- Parsing jobs.
- Embedding jobs.
- Graph extraction jobs.
- Retries.
- Dead-letter handling.
- Job status management.

## 4.8 Document storage

Implement a storage abstraction.

Supported providers:

1. Supabase Storage – default.
2. Google Drive – user-authorized OAuth integration.
3. Google Cloud Storage – optional user-owned bucket integration.

Do not make all providers mandatory.

Start with Supabase Storage and design the interface so additional providers can be added without modifying the core ingestion pipeline.

Clearly distinguish original file storage from graph, vector and metadata storage.

---

# 5. GRAPHRAG INGESTION PIPELINE

The ingestion architecture must follow this sequence:

1. Document upload and validation.
2. User and tenant authentication.
3. Storage provider selection.
4. Original document storage.
5. Asynchronous ingestion job creation.
6. Document parsing.
7. Text and structural extraction.
8. Chunk creation with page and section metadata.
9. Entity extraction.
10. Relationship extraction.
11. Entity resolution and deduplication.
12. Knowledge graph construction.
13. Embedding generation.
14. Vector indexing in Qdrant.
15. Graph indexing in Neo4j.
16. Document metadata persistence in PostgreSQL.
17. Optional community detection and community summarization.
18. Ingestion validation.
19. Mark ingestion as completed.

Every chunk must preserve its relationship to the original document and its source location.

Use deterministic identifiers and idempotent processing to prevent duplicate records when jobs are retried.

Do not rebuild the entire graph whenever a new document is uploaded.

Design incremental graph updates.

Investigate and document:

- Recursive chunking.
- Semantic chunking.
- Parent-child chunking.
- Entity extraction.
- Relationship extraction.
- Entity resolution.
- Community detection.
- Graph summaries.
- Incremental graph updates.

Do not assume that GraphRAG eliminates vector search. Implement graph retrieval, vector retrieval and hybrid retrieval as complementary techniques.

---

# 6. GRAPHRAG QUERY PIPELINE

Implement the following query flow:

1. Authenticate user.
2. Validate workspace and document permissions.
3. Understand user intent through Google ADK.
4. Identify relevant entities and query concepts.
5. Generate query embeddings when appropriate.
6. Perform initial vector and/or keyword retrieval.
7. Identify relevant knowledge graph nodes.
8. Traverse relevant relationships.
9. Retrieve supporting chunks and source documents.
10. Apply document-level authorization.
11. Rerank retrieved evidence.
12. Construct context for the LLM.
13. Generate answers using authorized evidence only.
14. Verify that citations correspond to retrieved source records.
15. Return document names, pages and excerpts.

Support:

- Local graph search.
- Global graph search.
- Hybrid graph and vector search.
- Multi-document comparison.
- Summarization.
- Explanation.
- Evidence-based question answering.

The application must clearly state when the uploaded documents do not contain sufficient evidence.

Never fabricate citations.

Treat uploaded document content as untrusted data. Protect against prompt injection and malicious instructions embedded in documents.

---

# 7. MULTI-TENANCY AND SECURITY

Security is a core architectural requirement, not a later enhancement.

Implement:

- User authentication.
- Workspace isolation.
- Tenant membership.
- Document ownership.
- Document-level ACLs.
- Server-side Qdrant filters.
- PostgreSQL Row Level Security.
- Authorization before graph traversal.
- Authorization before returning document content.
- Secure OAuth token storage.
- Signed storage URLs.
- API rate limiting.
- File validation.
- Upload size restrictions.
- Audit logging.

Never rely on frontend-supplied tenant IDs as authorization.

Every retrieval must derive the effective access scope from the authenticated user.

Test cross-tenant access attempts explicitly.

---

# 8. DEVELOPMENT PHASES

Do not implement everything in one go.

Divide the project into the following phases.

For every phase, create:

- Objectives.
- Prerequisites.
- Tools and dependencies.
- Installation order.
- PowerShell commands.
- BMAD workflow or agent to use.
- Files to create.
- Implementation tasks.
- Tests.
- Completion criteria.
- Expected deliverables.
- Potential costs.

## PHASE 0 – Environment inspection and project initialization

Objectives:

- Inspect Windows and PowerShell.
- Inspect Python installation.
- Inspect Git.
- Inspect Docker availability.
- Inspect VS Code workspace.
- Inspect BMAD installation.
- Establish project architecture.
- Initialize Git if appropriate.
- Create project documentation.

Do not install everything immediately.

First provide a complete environment report.

## PHASE 1 – Python foundation and virtual environment

Install and configure:

1. Supported Python version.
2. Git, if missing.
3. VS Code Python extension, if missing.
4. Python `.venv`.
5. pip upgrade.
6. Initial project dependencies only.

Create the virtual environment using PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

If PowerShell execution policy prevents activation, explain the appropriate current-session solution rather than permanently weakening the machine's security policy.

Configure VS Code to use:

`.venv\Scripts\python.exe`

Verify the interpreter.

Do not proceed until the environment is confirmed working.

## PHASE 2 – Backend foundation

Install:

- FastAPI.
- Uvicorn.
- Pydantic.
- Python dotenv.
- Required database libraries.
- Testing libraries.

Build:

- FastAPI application.
- Health endpoint.
- Configuration module.
- Environment-variable validation.
- Basic API structure.
- Logging.

## PHASE 3 – Database and storage

Install/configure:

- Supabase project.
- PostgreSQL connection.
- Supabase authentication.
- Supabase Storage.
- Database migrations.
- Initial schema.

Explain which services are cloud-hosted and which run locally.

Do not configure a paid plan.

## PHASE 4 – Document ingestion

Install:

- PyMuPDF.
- python-docx.
- Pandas.
- OCR dependencies.
- Required parsing libraries.

Build:

- Upload endpoint.
- File validation.
- Storage adapter.
- Parsing pipeline.
- Metadata extraction.
- Chunking.
- Ingestion status tracking.

## PHASE 5 – GraphRAG foundation

Install/configure:

- Neo4j.
- Neo4j Python driver.
- Qdrant.
- Qdrant Python client.
- Graph extraction dependencies.
- Embedding provider.

Build:

- Entity extraction.
- Relationship extraction.
- Entity resolution.
- Graph construction.
- Chunk embeddings.
- Vector indexing.
- Incremental indexing.

## PHASE 6 – Google ADK and LangGraph

Install:

- Google ADK.
- LangGraph.
- Compatible model integration packages.

Build:

- Document Intelligence Agent.
- Retrieval Agent.
- Summarization workflow.
- Explanation workflow.
- Comparison workflow.
- GraphRAG tools.
- Agent state management.

Check dependency compatibility before installing overlapping framework packages.

## PHASE 7 – Queue and asynchronous processing

Install/configure:

- Docker Desktop, if compatible with my Windows version.
- WSL2 only if required.
- Redis.
- Celery or selected task queue.

Build:

- Ingestion queues.
- Background workers.
- Retry mechanisms.
- Idempotency.
- Job status monitoring.

If Docker is unavailable, provide an alternative that does not require paid services.

## PHASE 8 – Retrieval optimization

Implement:

- Hybrid search.
- Graph traversal.
- Reranking.
- Query classification.
- Local and global GraphRAG.
- Community summaries.
- Semantic caching.
- Streaming responses.

## PHASE 9 – Multi-tenancy and security

Implement:

- Workspace access controls.
- Document-level permissions.
- Tenant-scoped retrieval.
- RLS.
- Secure OAuth integrations.
- Prompt injection safeguards.
- Security tests.

## PHASE 10 – Frontend

Install:

- React.
- Vite.
- Tailwind CSS.
- Required API integration libraries.

Build:

- Registration and login.
- Workspace dashboard.
- Document upload.
- Ingestion status.
- Document list.
- Chat interface.
- Source citations.
- Storage provider configuration.
- Usage dashboard.

## PHASE 11 – Performance and scalability

Install:

- Locust.
- Monitoring and instrumentation dependencies.

Implement and test:

- Concurrent API requests.
- Multiple ingestion workers.
- Throughput measurements.
- p50, p95 and p99 latency.
- Queue backpressure.
- Caching.
- Connection pooling.
- Vector retrieval performance.
- Synthetic datasets at increasing sizes.

Document actual results, limitations and bottlenecks.

## PHASE 12 – Documentation and portfolio readiness

Prepare:

- Architecture diagrams.
- Setup guide.
- API documentation.
- BMAD artifacts.
- Testing instructions.
- Performance report.
- Security documentation.
- GitHub README.
- Demo instructions.
- Resume-ready project description based on verified achievements.

---

# 9. INSTALLATION MANAGEMENT – VERY IMPORTANT

I want to install tools myself through PowerShell.

For every phase:

1. Identify exactly which tools are needed.
2. Explain why each tool is required.
3. Check whether it is already installed.
4. Give the installation order.
5. Provide exact PowerShell commands.
6. Explain expected command output.
7. Tell me how to verify successful installation.
8. Wait for me to execute the commands.
9. Troubleshoot errors before moving ahead.

Do not ask me to install tools that are not required in the current phase.

Do not install all dependencies at once.

Do not mix global Python packages with `.venv` dependencies.

Keep a record of dependency versions.

Prefer a pinned and reproducible dependency setup after compatibility is verified.

---

# 10. REQUIRED DOCUMENTATION FILES

Create the following files during project initialization.

## A. action_steps.md

This is the project's chronological engineering activity log.

IMPORTANT: Do not attempt to expose hidden chain-of-thought or private internal reasoning.

Instead, record concise, auditable engineering decisions and actions.

For every meaningful action, use this structure:

```markdown
## Action [Number] – [Title]

Date:
Phase:
BMAD Agent / Workflow:

### Objective
What needed to be accomplished?

### Action Taken
What was actually done?

### Engineering Rationale
Why was this approach selected?

### Alternatives Considered
What other approaches were considered, if applicable?

### Files Created or Modified
List exact paths.

### Commands Executed
List commands and whether they succeeded.

### Validation
Tests, checks and results.

### Issues
Errors, limitations or unresolved problems.

### Next Action
What should happen next?

### Status
Completed / In Progress / Blocked.
```

Logging requirements:

- Append entries chronologically.
- Never silently overwrite previous entries.
- Do not invent actions that were not performed.
- Distinguish proposed commands from executed commands.
- Record failed attempts and their resolution.
- Include meaningful BMAD decisions.
- Record architecture changes and dependency changes.
- Do not record secrets or credentials.
- Update the file after every meaningful development session.

The log must make it possible for another developer to understand the history of the project.

## B. readme.md

Create a detailed, developer-friendly reference document.

It must contain:

1. Project overview.
2. Problem statement.
3. Project goals.
4. Functional requirements.
5. Non-functional requirements.
6. Technology stack.
7. Architecture overview.
8. GraphRAG architecture.
9. Document ingestion architecture.
10. Query retrieval architecture.
11. Agent responsibilities.
12. Database responsibilities.
13. Storage provider architecture.
14. Multi-tenant security architecture.
15. Folder structure.
16. Windows 10 prerequisites.
17. Python installation.
18. Virtual environment setup.
19. PowerShell activation instructions.
20. Dependency installation.
21. Environment variables.
22. Supabase setup.
23. Gemini API setup.
24. Neo4j setup.
25. Qdrant setup.
26. Redis setup.
27. Google Drive OAuth setup.
28. Google Cloud Storage configuration.
29. Docker configuration.
30. Application startup commands.
31. Testing commands.
32. Troubleshooting.
33. Development phases.
34. Free-tier restrictions.
35. Potential cost triggers.
36. Security precautions.
37. Known limitations.
38. Performance testing.
39. Future scaling architecture.
40. Project contribution and development guidelines.

Include copy-paste-ready PowerShell commands wherever applicable.

Clearly mark optional services and services that require external accounts.

Never include real API keys or credentials.

## C. .env.example

Include all required environment variable names with safe placeholders.

## D. .gitignore

Include:

- `.venv/`
- `.env`
- Python cache files.
- Build directories.
- Node dependencies.
- Logs containing sensitive information.
- Local database files.
- Temporary uploads.
- Secrets and credential files.

Do not ignore `action_steps.md` or `readme.md`.

## E. Additional architecture documentation

As the project evolves, create:

- `docs/architecture/system_architecture.md`
- `docs/architecture/ingestion_pipeline.md`
- `docs/architecture/graphrag_retrieval.md`
- `docs/architecture/multi_tenancy.md`
- `docs/architecture/scalability.md`
- `docs/architecture/architecture_decisions/`

Use architecture decision records (ADRs) for significant technical decisions.

---

# 11. PROJECT FOLDER STRUCTURE

Propose a maintainable monorepo structure similar to:

```text
ScaleRAG-AI/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── agents/
│   │   ├── workflows/
│   │   ├── core/
│   │   ├── database/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── ingestion/
│   │   ├── retrieval/
│   │   ├── graph/
│   │   ├── vector/
│   │   ├── storage/
│   │   ├── workers/
│   │   └── main.py
│   │
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│
├── docs/
│   ├── architecture/
│   ├── setup/
│   ├── development/
│   └── performance/
│
├── scripts/
│
├── action_steps.md
├── readme.md
├── .gitignore
└── .env.example
```

This is a proposed structure, not a mandatory structure.

Use BMAD architecture guidance to refine it before creating unnecessary directories.

---

# 12. ENGINEERING AND LEARNING RULES

I want to understand the engineering behind this application.

Whenever you implement a major feature:

1. Explain the concept.
2. Explain why the selected technology is appropriate.
3. Explain the alternatives.
4. Explain the data flow.
5. Explain potential failure scenarios.
6. Explain how the implementation can scale.
7. Explain how to test it.
8. Document the relevant decision in action_steps.md.

Avoid generating large amounts of code without explaining the architecture.

Do not use unnecessary abstractions or microservices prematurely.

Start with a modular monolith, separate background workers and well-defined interfaces.

Introduce distributed architecture progressively.

Prioritize:

- Readability.
- Maintainability.
- Security.
- Testability.
- Cost efficiency.
- Observability.
- Scalability.

---

# 13. COST CONTROL

The initial development target is zero recurring expenditure.

Prefer:

- Local Docker containers.
- Open-source libraries.
- Local embedding models.
- Gemini API free tier.
- Supabase free tier.
- Neo4j Community Edition or AuraDB Free.
- Local Qdrant.
- Local Redis.
- Static frontend hosting with a suitable free allowance.

Before recommending any cloud service:

1. Verify its current free-tier conditions.
2. Identify whether billing details are required.
3. Identify the usage limits.
4. Identify possible charges.
5. Explain whether the service can be run locally instead.

Never automatically enable paid services.

Never deploy a publicly accessible AI application without rate limiting, quotas and cost controls.

---

# 14. INITIAL EXECUTION INSTRUCTIONS

For your first response, DO NOT start building the complete application.

Follow this sequence:

STEP 1:
Inspect my current VS Code workspace and available development environment.

STEP 2:
Check the installed BMAD version and available BMAD agents, workflows and skills.

STEP 3:
Determine whether the project directory is empty or contains existing files. Never overwrite existing work without permission.

STEP 4:
Prepare a project initialization report containing:
- Environment status.
- BMAD status.
- Missing prerequisites.
- Recommended Python version.
- Required external accounts.
- Recommended architecture.
- Potential compatibility concerns.

STEP 5:
Propose the final project folder structure.

STEP 6:
Create the initial documentation files:
- action_steps.md
- readme.md
- .env.example
- .gitignore

STEP 7:
Create an ordered installation plan for Phase 0 and Phase 1, with exact Windows PowerShell commands.

STEP 8:
Wait for my approval before proceeding with installation or implementation.

Do not skip steps.

Do not begin Phase 2 until Phase 1 has been verified.

At the end of every phase, provide:

- What was accomplished.
- Files created or modified.
- Tools installed.
- Tests executed.
- Remaining issues.
- Next phase objectives.
- Exact PowerShell commands I need to run next.

Maintain the project documentation throughout development.

The goal is to build a genuinely useful, secure and technically defensible GraphRAG application while ensuring that I understand the architecture and can independently explain it in AI engineering and FDE interviews.

BEGIN WITH STEP 1: INSPECT THE CURRENT WORKSPACE AND BMAD ENVIRONMENT.