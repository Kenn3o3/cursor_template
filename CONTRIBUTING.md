# Contributing

Thanks for contributing! This repo is optimized for development in Cursor.

## Getting Started

1) Clone and open in Cursor.
2) Enable Codebase Indexing (Settings → Indexing & Docs).
3) Review `.cursorignore`, `.cursor/rules/`, and `.cursor/commands/`.

## Branching & PRs

- Create feature branches from `main`.
- Open PRs early; use the PR body template from `/create-pr`.

## Commit Style

- Use Conventional Commits (examples):
  - `feat: add data loader`
  - `fix: correct off-by-one in tokenizer`
  - `chore: update dependencies`

## Code, Style, and Tests

- Follow `.cursor/rules/10-style-and-architecture.mdc`.
- Prefer small, focused changes with clear names.
- Add/maintain tests; seed randomness.
- Keep notebooks read-only; export results to Markdown when needed.

## Using Cursor Effectively

- Use Inline Edit for surgical edits; escalate to Agent for multi-file changes.
- Ground prompts with `@Files/@Folders/@Git/@Cursor Rules`.
- For large edits, ask the model to propose a step-by-step plan before execution.
- Review diffs before applying; rely on checkpoints and Git.

## Release Flow

- Use `/make-changelog`, `/bump-version`, `/create-pr` to prepare releases.
- See `RELEASE_POLICY.md` for details.

