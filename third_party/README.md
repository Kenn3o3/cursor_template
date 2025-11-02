# External Repositories (third_party)

Use this directory for external code you depend on. Recommended approaches:

## Options

- Git submodules (recommended): pin to a specific commit; easy to update explicitly.
- Git subtree: vendor history into your repo; simpler for consumers, heavier diffs.
- Local clone (not tracked): for quick experiments; document commit and URL in `docs/pm/DECISIONS_LOG.md`.

## Guidelines

- Treat external repos as read-only; add adapters in your main `src/` instead of editing internals.
- Exclude heavy artifacts from Cursor context via `.cursorignore` (`models/`, `data/`, `experiments/`, etc.).
- Record the source URL and commit SHA in a short `README.md` inside each subfolder.

## Submodule Quickstart

```
git submodule add <repo-url> third_party/<name>
git submodule update --init --recursive
```

To update:

```
cd third_party/<name>
git fetch && git checkout <new-sha>
cd - && git add third_party/<name> && git commit -m "chore(submodule): update <name>"
```

Document breaking changes or adapter adjustments in `docs/pm/DECISIONS_LOG.md`.

