# Release Policy

- We use SemVer.
- All releases update CHANGELOG.md and package metadata in one PR.
- Every release PR includes: summary, migration notes, validation steps.

## Process

1) Run `/make-changelog` to summarize changes since last tag.
2) Run `/bump-version` to propose the next SemVer and open diffs to update version files.
3) Run `/create-pr` to prepare the release PR (title: `release: vX.Y.Z`).
4) Review, test, and merge. Tag the commit and publish artifacts as needed.

Notes:
- Use Conventional Commits to keep history clean and category-friendly.
- Major bumps require a MIGRATIONS section in the PR body and CHANGELOG.

