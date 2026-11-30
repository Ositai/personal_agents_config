# AGENTS.md

## What this repository is

`personal_agents_config` stores personal configuration and guidance for AI coding
agents. As of 2026-11-30 it holds one file, `README.md`, whose only content is the
project title. Expect Markdown documents here, not source code.

## Commands

None exist. There is no build, test, lint, or formatting setup: no package manifest
(`package.json`, `pyproject.toml`, `requirements.txt`), no `Makefile`, no CI workflow,
no pre-commit config. Do not invent commands; check the tree for tooling before
assuming any exists.

## Style

- Markdown only; keep each agent-config document short enough to read in one sitting.
- Prefer plain, verifiable statements over aspirational rules.

## Workflow

- Default branch: `main`. Work lands through pull requests into `main`.
- Verify changes by reading the files: there is nothing executable to run.

## Gotchas

- Content here is guidance an agent reads before working elsewhere, so inaccuracies
  propagate. Only record facts you have just checked against the repository.
