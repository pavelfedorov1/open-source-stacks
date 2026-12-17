# Open-source stacks

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25331300.svg)](https://doi.org/10.5281/zenodo.25331300)

What the 200 most-starred open-source **apps and services** on GitHub are built with: their app framework, frontend,
web framework, database, ORM, AI SDKs and runtime, taken from the dependency files in each repository. Every label links
to the file it came from.

Snapshot: **16 December 2026**. Made by [qmetrics.net](https://qmetrics.net), a directory of open-source software and
the paid products it replaces. Licence: [CC BY 4.0](LICENSE).

## Files

| File | What is in it |
|---|---|
| [`data/projects.csv`](data/projects.csv) | One row per project: rank, repository, stars, GitHub language, and one column per category (labels separated by `; `). |
| [`data/projects.json`](data/projects.json) | The same, plus the evidence for every label: manifest file, package name, whether it is a dev dependency, and a link to the file. |
| [`data/summary.csv`](data/summary.csv) | How many of the 200 projects use each label. |

## A few findings

- **Electron still leads on the desktop**: 26 of the 200 declare Electron, 15 declare Tauri (one declares both).
- **React is the default frontend**: 70 projects (35%), then Vue (13) and Svelte (5). Vite is the build tool in 73.
- **SQLite and PostgreSQL are tied**: SQLite in 39 projects, PostgreSQL in 37, Redis in 31, MySQL in 15, MongoDB in 7.
- **AI SDKs are everywhere**: a third of the 200 (67) declare at least one AI or LLM SDK. The Model Context Protocol SDK (28)
  is now as common as the OpenAI SDK (27), ahead of Anthropic's (16), the Vercel AI SDK (15) and Google's Gen AI SDK (14).
- **Terminal UIs are a real category**: Bubble Tea (Go) and Ratatui (Rust) appear in 7 projects each.
- 50 projects declare none of the tracked frameworks. Most are command-line tools and native apps written in C, C++,
  Rust or Go with few dependencies (for example ripgrep, fzf, tmux, neovim).

## How it was made

1. **Projects**: the 200 most-starred GitHub repositories that qmetrics.net lists as an app or a service (libraries,
   frameworks, lists and tutorials are left out). Stars are from qmetrics.net's daily GitHub refresh.
2. **Manifests**: for each repository we read the dependency files on the default branch (`package.json`, `Cargo.toml`,
   `go.mod`, `pyproject.toml`, `requirements.txt`, `setup.py`, `pubspec.yaml`, `composer.json`, `Gemfile`, `pom.xml`,
   `build.gradle`, `mix.exs`, `.csproj`, `Directory.Packages.props`) up to four folders deep. Folders for tests, examples,
   docs, SDKs, plugins, extensions, integrations and build tooling are skipped, so a project's Python SDK or test
   harness does not count as its stack.
3. **Direct dependencies only**: lock files and indirect dependencies are not read. Python optional extras are not
   counted. A dev dependency counts only for app shells, frontend and web frameworks and build tools (Electron or Vite are
   usually dev dependencies); a database driver or AI SDK that is only a dev dependency is ignored.
4. **Labels**: a fixed list of well-known packages maps to labels (for example `@tauri-apps/api`, `tauri` and
   `tauri-build` → Tauri; `pg`, `psycopg`, `asyncpg`, `pgx` → PostgreSQL). Anything not on the list is not labelled.

### What a label means, and what it does not

A label means **the repository declares a direct dependency on that package** in one of its own manifests. It does not
mean that every part of the project uses it, or that it is the main stack: a large repository can contain a desktop app, a
server and a CLI, and Grafana, for example, declares Bubble Tea for a command-line tool. Check the evidence in
`projects.json` before you quote a single project.

Known gaps: build flags and features are not read (Vaultwarden picks MySQL, PostgreSQL or SQLite through Diesel features,
so no database is shown); C and C++ projects mostly have no manifest we can read; a framework a project vendors or
re-implements is not detected.

## Reuse

CC BY 4.0: use, share and adapt it, including commercially, with a credit and a link to
[qmetrics.net](https://qmetrics.net) or this repository. Corrections are welcome as issues or pull requests.
