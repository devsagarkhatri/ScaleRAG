<!-- bmad:context -->
<!-- Verified 2026-12-14 against unborn HEAD (no commits yet). Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## ScaleRAG

Multi-tenant document Q&A platform (GraphRAG, vector search, citations). Python 3.13 backend in `.venv`, React frontend planned. Planning and requirements are in `prompt.md`; the BMAD planning output goes to `_bmad-output/`.

## Policy

- Install Python packages only inside `.venv`, never globally; activate it before running Python.
- Do not install dependencies or tools without the owner's approval; present the commands and wait.
- Do not enable a paid service, subscription or cloud resource without explicit owner approval; check free-tier terms and billing requirements first.
- Never commit, print or hard-code secrets, API keys, OAuth secrets or passwords. `.env` stays git-ignored; `.env.example` holds placeholders only.
- Use BMAD workflows and agents for requirements, architecture and planning; do not write large implementation code outside them.
- Log every meaningful action in `action_steps.md`, marking commands as executed or proposed. Append entries; never overwrite earlier ones.
- Give Windows PowerShell commands. Give Linux or macOS commands only when explaining an alternative.
- Do not claim support for millions of users or documents without measured test results.

## Where things are

- Requirements and phases: `prompt.md`
- Engineering log: `action_steps.md`; setup and product docs: `readme.md`
- BMAD configuration: `_bmad/config.toml`; BMAD output: `_bmad-output/`
- Design system placeholder: `DESIGN.md` (empty for now)

## Running and verifying

- Python for this project is `.venv\Scripts\python.exe` (3.13.14, per `.venv\pyvenv.cfg`). After `.\.venv\Scripts\Activate.ps1`, `python` resolves to it.
- The `py` launcher is not on PATH in this environment; do not use `py -m venv`.

## Conventions that differ from defaults

- Storage keys and document identifiers are server-generated, never taken from the client.

## Known pitfalls

<!-- none observed yet -->

<!-- /bmad:context -->
