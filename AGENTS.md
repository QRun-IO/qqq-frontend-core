# qqq-frontend-core

Level: Installed by others

## Before editing

Read [README.md](README.md) for setup and conventions on this branch.
Apply the existing project instructions in [CLAUDE-NOTES.md](CLAUDE-NOTES.md).
Edit the notes when project rules change. Keep `CLAUDE.md` as the single `@AGENTS.md` import.
For vulnerability reports, follow [SECURITY.md](SECURITY.md).

## Where to work

Key files and directories include `src/`, `tests/`, `scripts/`.
Check the exported package entry points as well as the unit tests. Local package linking changes consumer state.

## Checks

For `package.json`, run `npm run lint`, then `npm run test`.
Update `CHANGELOG.md` for user-visible changes.
Run `git diff --check` and report failed or skipped checks, including any missing prerequisites.

## Differences

Check branch-specific tooling and publishing rules before copying a procedure from another branch.
