# Cursor Template Repository

A ready-to-use template for projects developed in the Cursor AI editor. It provides:
- A predictable project layout
- Cursor Rules and Slash Commands
- Research and PM docs in Markdown
- Release and contribution conventions

Use this template to bootstrap any project quickly and adapt it with minimal changes.

---

## Quick Start

1) Create a new repo from this template (or copy this folder).
2) Open in Cursor and enable Codebase Indexing (Settings → Indexing & Docs).
3) Review `.cursorignore`, `.cursor/rules/`, and `.cursor/commands/`.
4) Commit the initial state.
5) Optional: install pre-commit hook (see Pre-commit below).

---

## Repository Structure

```
.cursor/
  commands/           # Reusable slash commands ("/")
  rules/              # Always/Auto/Manual rules for Agent and Inline Edit
.cursorignore         # Indexing + context control for Cursor

docs/
  pm/                 # Project management artifacts (charter, backlog, decisions)
  research/           # Research templates and guides

third_party/          # External repos (submodules, subtree, or local clones)

CHANGELOG.md          # Human-first changelog
CONTRIBUTING.md       # Contribution guidelines
README.md             # You are here
RELEASE_POLICY.md     # SemVer + release process
```

Common directories you may add (not included by default):
- `src/`, `packages/`, or `apps/` for source code
- `tests/` for test suites
- `scripts/` for CLI utilities and automation
- `experiments/`, `models/`, `data/` (kept out of Cursor context via `.cursorignore`)

---

## Best Practices in Cursor

- Use Inline Edit (Cmd/Ctrl+K) for small, scoped changes; escalate to Agent when changes span files.
- Ground prompts with `@Files`, `@Folders`, `@Git`, `@Cursor Rules` to keep runs deterministic.
- Keep `.cursorignore` tight; exclude large/generated assets to improve model focus and performance.
- Treat `.cursor/rules` as your enforcement layer: guardrails, protected paths, release policy.
- Review diffs before applying; rely on Cursor checkpoints and Git history for safety.
- Prefer minimal, reversible edits; request a plan for bigger changes.

---

## External Repositories (third_party/)

- Place external repos in `third_party/`.
- Prefer Git submodules (pinned refs) or subtree; avoid copying large trees directly into the main repo.
- Mark heavy artifacts (checkpoints, datasets) read-only and excluded via `.cursorignore`.
- Keep external repos logically read-only; add adapters in your main `src/` if needed rather than forking internals.

See `docs/research/RESEARCHERS_GUIDE.md` for detailed options, pros/cons, and workflows.

---

## Environments and Dependencies

- Isolate environments per subrepo when needed (e.g., conda/uv/poetry). Use `direnv` to auto-activate per folder.
- Pin versions and lockfiles for reproducibility.
- Provide a top-level `scripts/` or `Makefile` for common tasks to unify ergonomics across diverse subrepos.

---

## Releases and Changelogs

- Conventional Commits + SemVer
- Maintain `CHANGELOG.md` as a human-first artifact.
- Use the included slash commands: `/make-changelog`, `/bump-version`, `/create-pr`.
- See `RELEASE_POLICY.md` for precise steps.

---

## Project Management in Markdown

- `docs/pm/PROJECT_CHARTER.md` — objectives, scope, risks
- `docs/pm/DECISIONS_LOG.md` — dated decisions with rationale and links
- `docs/pm/TASKS_BACKLOG.md` — prioritized tasks with acceptance criteria
- `docs/pm/WEEKLY_SYNC_TEMPLATE.md` — status ritual template

---

## Research Workflow

- Use `docs/research/REPLICATION_TEMPLATE.md` and `PAPER_NOTES_TEMPLATE.md` for paper-driven work.
- Track each experiment in a dedicated folder (e.g., `docs/research/experiments/EXPERIMENT_<slug>/`).
- Use `/start-replication` to scaffold experiments and `/update-research-log` to append results.

See `docs/research/RESEARCHERS_GUIDE.md` for an end-to-end flow.

---

## Pre-commit (Optional but Recommended)

Add a pre-commit hook to block changes to protected paths:

1) Copy the example from the guide into `.git/hooks/pre-commit` and `chmod +x` it, or
2) Use your preferred pre-commit framework to enforce the same policy.

Protected paths are configured in `.cursor/rules/30-protected-paths.mdc`.

---

## Adapting This Template

- Update `.cursor/rules/10-style-and-architecture.mdc` with your language/framework norms.
- Extend slash commands for your workflows (testing, docs sync, CI scaffolding).
- Add CI pipelines and badges as needed.
- Keep the README and CONTRIBUTING current; they are the first contact for new collaborators.

---

## Support

Open issues or adjust rules/commands as your team’s needs evolve. Cursor evolves quickly; check Cursor’s changelog periodically to keep rules and ignore semantics up to date.

