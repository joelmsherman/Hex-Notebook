# Hex Notebook Template

A GitHub template for developing and deploying [Hex](https://hex.tech/) polyglot analytics notebooks and data apps with [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).

## Introduction

[Hex](https://hex.tech/) is a collaborative, polyglot (SQL + Python + no-code) analytics workspace for building notebooks and data apps on top of live databases or static flat files. Hex projects are cell-based — each cell is a building block (SQL, Python, chart, input, markdown) that you chain into an analysis or interactive app.

The [Hex CLI](https://hex.tech/product/cli/) exposes that workspace to your terminal: you can authenticate, list and open projects, create and update cells, trigger runs, and manage connections/collections — all with structured JSON output designed for scripting and agents. The CLI is API-backed, so projects live in your Hex workspace rather than as local files; this repository exists to give Claude Code the *context, drafts, and specs* it needs to drive the CLI on your behalf.

The Hex [agent skill](https://github.com/hex-inc/hex-cli) (`hex install agent-skill --claude`) installs a Claude Code skill that teaches the agent the CLI surface — its commands, flags, JSON shapes, and idiomatic workflows — so Claude can create projects, author cells, and run analyses without you memorizing the command reference.

## Requirements

### Claude Code

Install Claude Code per the [official instructions](https://docs.claude.com/en/docs/claude-code/overview).

### Hex License

Requires a Team or Enterprise [license](https://hex.tech/pricing/).

### Hex CLI

Install the CLI:

```bash
# macOS (Homebrew)
brew install hex-inc/hex-cli/hex

# Linux / macOS (shell installer)
curl -fsSL https://hex.tech/install.sh | bash
```

Verify the installation:

```bash
hex --version
```

The Hex CLI will automatically check for updates and prompt you any time an update is available.

## Getting Started

```bash
# Clone from this template
git clone https://github.com/joelmsherman/Hex-Notebook.git my-notebook-project
cd my-notebook-project

# Point the remote at your new repository
git remote remove origin
git remote add origin <your-new-repo-url>

# Install the latest Hex agent skill for Claude Code
hex install agent-skill --claude

# Authenticate with Hex (opens a browser to pick a workspace)
hex auth login

# Verify auth
hex auth status

# Launch Claude Code
claude
```

## Workflow

1. **Describe** — in `specs/`, write a short brief for the notebook: audience, questions to answer, data sources, desired outputs (chart, app, scheduled run).
2. **Draft** — stage SQL in `sql/` and Python helpers in `scripts/`. Iterate locally where feedback loops are fast; Claude can read these directly.
3. **Scaffold** — ask Claude to create the Hex project and cells via the CLI (`hex projects create`, `hex cells create`). The agent skill knows the command shapes.
4. **Run** — trigger runs with `hex run <project-id>` and inspect results via `hex runs status --json`. Claude can parse the JSON and iterate.
5. **Review** — open the project in the browser (`hex projects open <id>`) for visual polish, app layout, and sharing settings.
6. **Ship** — commit specs, SQL, and scripts. Schedule or publish the app from Hex.

## Folder Structure

```
.
├── .claude/              # Claude Code config (skills, settings, commands)
│   └── settings.json
├── CLAUDE.md             # Project-specific instructions for Claude Code
├── README.md
├── .gitignore
├── specs/                # Notebook briefs: goals, audience, questions, outputs
│   └── README.md
├── sql/                  # Reusable SQL drafts and snippets (pre-push to Hex cells)
│   └── README.md
├── scripts/              # Python helpers, EDA scripts, one-off transforms
│   └── README.md
└── docs/                 # Data dictionaries, source system notes, model docs
    └── README.md
```

Hex projects themselves live in your workspace (not on disk) — this repo holds the *context* Claude needs to build them well: what you want, what the data looks like, and drafts of the logic.

## References

- [Hex CLI product page](https://hex.tech/product/cli/)
- [Hex CLI documentation](https://learn.hex.tech/docs/api-integrations/cli)
- [Hex CLI on GitHub](https://github.com/hex-inc/hex-cli)
- [Introducing the Hex CLI (blog)](https://hex.tech/blog/introducing-the-hex-cli/)
