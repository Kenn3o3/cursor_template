# Researcher’s Guide (Using This Template in Cursor)

This guide explains how to manage AI research projects in Cursor using this template: how to integrate external repos, handle environments, and leverage Cursor’s AI features for comprehension, experimentation, and documentation.

---

## 1) Orientation

- `docs/pm/`: project management in Markdown — charter, backlog, decisions, and weekly syncs.
- `docs/research/`: replication + experiment templates and logs, plus this guide.
- `.cursor/rules/`: guardrails, protected paths, release norms, replication workflow.
- `.cursor/commands/`: reusable slash commands (type `/` in a Cursor chat to run them).
- `third_party/`: external repositories you integrate (submodules/subtree/local), treated read-only.

Keep heavy artifacts out of context via `.cursorignore` (data, models, experiments, checkpoints).

---

## 2) Integrating External Repositories

Preferred strategies (choose one per dependency):

- Submodule (recommended)
  - Pros: pinned commit; explicit updates; light-weight.
  - Cons: requires submodule commands for clones and CI.
- Subtree
  - Pros: simpler clone for consumers; no submodule commands.
  - Cons: heavier diffs; updates are merges.
- Local clone (untracked)
  - Pros: fastest for ad-hoc experiments.
  - Cons: less reproducible; document URL+SHA in `docs/pm/DECISIONS_LOG.md`.

Workflow (submodule example):

```
# Add
git submodule add <repo-url> third_party/<name>
git submodule update --init --recursive

# Update
cd third_party/<name>
git fetch && git checkout <new-sha>
cd - && git add third_party/<name> && git commit -m "chore(submodule): update <name>"
```

Guidelines:
- Treat `third_party/<name>` as read-only; build adapters in your main `src/` to interact with it.
- Exclude large blobs (checkpoints/datasets) from Cursor with `.cursorignore` and mark read-only at OS-level when appropriate.
- Record notable integration decisions in `docs/pm/DECISIONS_LOG.md` (include version/commit and rationale).
- Respect upstream licenses and attribution.

---

## 3) Dependencies and Environments

Principles:
- Isolate environments per subrepo when versions conflict; share when feasible.
- Pin versions; record exact commands for reproducibility.
- Automate common tasks via a top-level `scripts/` or `Makefile`.

Options:
- Python: `conda`, `uv`, or `poetry`. Use lockfiles when possible.
- JS/TS: `npm`/`pnpm`/`yarn` with lockfile committed.
- System deps (CUDA/driver): document versions in experiment logs and READMEs.

Recommended: `direnv` for auto-activation

```
# .envrc (example)
layout python
export PYTHONUTF8=1
# source venv or conda activate here if needed
```

Keep env files and caches out of Cursor via `.cursorignore`.

---

## 4) Leveraging Cursor for Research

- Ground context explicitly: add `@Files` (modules you’re changing), `@Folders`, `@Git`, and `@Cursor Rules`.
- Use Inline Edit (Cmd/Ctrl+K) for surgical changes; escalate to Agent for multi-file refactors.
- Plan-first: ask for a step-by-step plan citing exact files before large edits. Apply changes in small diffs.
- Use checkpoints and review diffs before applying.
- Use `/start-replication` to scaffold experiments and `/update-research-log` to append results.
- Use `@Link` to bring papers into context; extract recipes into `docs/research/REPLICATION_TEMPLATE.md`.
- Explore alternatives safely with branches or parallel Agents; compare diffs and keep the winner.
- Keep notebooks read-only; export results to Markdown under `docs/research/`.

---

## 5) Common Workflows

### A) Add an external model repo
1) Choose integration mode (submodule/subtree/local). Add under `third_party/<name>`.
2) Create adapters in your main code (e.g., `src/adapters/<name>.py`/`.ts`).
3) Exclude heavy assets via `.cursorignore` and mark read-only.
4) Document the decision/version in `DECISIONS_LOG.md`.

### B) Start a paper replication
1) Paste the paper URL; Cursor tags it as `@Link`.
2) Run `/start-replication` to create an experiment folder.
3) Fill `REPLICATION_TEMPLATE.md` with the training recipe; record exact environment.
4) Commit results and use `/update-research-log` to append summaries and plots.

### C) Update a submodule
1) Checkout the desired commit in `third_party/<name>`.
2) Run tests; adjust adapters if breaking changes.
3) Log changes and impact in `DECISIONS_LOG.md`.

---

## 6) Safety and Governance

- Protected paths: see `.cursor/rules/30-protected-paths.mdc`. Agent should not edit data/models/experiments/third_party or notebooks without explicit confirmation.
- Pre-commit (optional): enforce protected paths at commit-time.
- Secrets: never commit; use environment variables and secret stores.
- Reproducibility: pin versions, record seeds, capture configs in experiment folders.

---

## 7) Troubleshooting

- Rule didn’t apply? Attach `@Cursor Rules` explicitly and check globs.
- Model missed context? Add `@Files/@Folders/@Git` and re-run.
- Agent changed too much? Reject in diff UI or restore from checkpoint; retry with narrower scope.
- Big repo confusion? Tighten `.cursorignore` and curate the attached context.

