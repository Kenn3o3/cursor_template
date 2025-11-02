# Make Changelog
Goal: Update CHANGELOG.md with entries since the last tag using Conventional Commit categories.

Context to include:
- @Git (recent commits, merged PRs)
- @Files CHANGELOG.md
- @Cursor Rules (release-process)

Steps:
1) Summarize commits since the last tag into Added/Changed/Fixed/Deprecated/Removed/Security.
2) Cross-check against merged PRs and issues. Include PR #s.
3) Open a diff to update CHANGELOG.md. Ask before applying.
4) Propose next semantic version and rationale.

