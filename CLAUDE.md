# Claude Code — Project Instructions

This repository is a template for building Hex notebooks and data apps with the Hex CLI.

## Operating Principles

- **Hex is the source of truth for projects.** Notebook cells, layout, and app state live in the Hex workspace, not on disk. This repo holds *specs, SQL drafts, Python helpers, and data/source docs* — the inputs you use to build and update Hex projects via the CLI.
- **Prefer the CLI over the UI** for anything scriptable: creating projects, adding/updating cells, triggering runs, inspecting runs. Use `--json` for any command whose output you need to parse or act on.
- **Use the installed Hex agent skill** for command syntax and workflows. If you are unsure of a command shape, run `hex <command> --help` rather than guessing.
- **Confirm before destructive operations** (deleting projects, cells, connections, or collections). Listing and reading are safe to do freely.

## Typical Task Shapes

- *"Build a notebook that answers X"* — read `specs/` for the brief, draft SQL in `sql/` and Python in `scripts/`, then create the Hex project and cells via the CLI.
- *"Update the existing <project> notebook"* — list/get the project, find the relevant cells, and update them. Keep local drafts in sync.
- *"Run and summarize"* — trigger `hex run`, poll `hex runs status --json`, summarize results.

## Conventions

- One subfolder per notebook under `specs/`, `sql/`, `scripts/` when the repo holds multiple projects. Name them consistently (e.g. `specs/churn-analysis/`, `sql/churn-analysis/`).
- Never commit data extracts, credentials, or `.env` files. Data sources should be described in `docs/` by name and connection, not by contents.
- When creating cells via the CLI, source their content from the files in `sql/` and `scripts/` so local drafts stay canonical.

## Useful Commands

```bash
hex auth status
hex projects list --json
hex projects get <id> --json
hex projects open <id>
hex cells list <project-id> --json
hex cells create <project-id> --type sql --source-file sql/foo.sql
hex run <project-id>
hex runs status <run-id> --json
```
