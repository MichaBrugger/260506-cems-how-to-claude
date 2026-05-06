# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A teaching vault for a ~2h CEMS lecture introducing students to Claude and the AI tooling ecosystem (skills, agents, tools, MCP, context, knowledge bases). It is not an application — it is a Markdown content repository structured as an **Obsidian vault**. Students clone it during the lecture and open the folder in Obsidian.

## Audience assumption

Smart but semi-technical (CEMS / business master's). Avoid assuming terminal, git, or CS fluency. Concepts > stack. The lecture's goal is conceptual literacy ("teach a man to fish"), not forcing a particular tool stack.

## Layout

- `README.md` — student-facing entry point.
- `lecture/` — slide-by-slide lecture content (`part-N-slug.md`).
- `examples/` — worked examples students can reference.
- `skills/` — example/demo skills used during the lecture.
- `sources.md` — reference links and further reading.
- `plugins.md` — recommended plugins / integrations.

Files are plain Markdown. Cross-link with Obsidian-style `[[wikilinks]]` where it improves navigation in the vault view. Top-level files use lowercase kebab-case (`flow.md`, `tools.md`).

## Working in this repo

- No build, no tests, no lint — content only.
- Default branch is `dev`; `main` is the published baseline.
- To publish: merge `dev` into `main`.
- Keep prose plain and readable in both Obsidian's reading view and on GitHub.
