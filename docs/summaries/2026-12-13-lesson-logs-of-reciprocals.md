# Session: progress entry for the logs of reciprocals lesson

**Branch:** claude/project-thread-7csf4u
**Date:** 2026-12-13

## Prompts
1. "Will these bite lessons trigger PRs in the repo to show that I understand something"
2. "PR per lesson" (asked whether to open one PR per lesson or commit straight to a progress file each day)

## Steps taken
- Read README.md, PLAN.md, PROGRESS.md, the PR template and `scripts/fresh_start.py`.
- Added a PROGRESS.md row and a lesson note in `notes/`.
- Ran `uv run --locked pytest -q`.

## Decisions
- Kept the repo's own log, PROGRESS.md, as the record, with a per-lesson note for the questions and answers.
- Put the note at the top of `notes/` rather than a subfolder, because `fresh_start.py` only clears `notes/*.md`.
