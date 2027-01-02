# G05 — Commit history cleanup

Raw checks: `output/checks-2026-12-22.txt`.

The log shows two commits above `cc94e78`: `a4d5e9d ports and process incident report` (+2 lines in `incident-notes.md`) and `015faea  logs checking  incident report fixed` (+1 line). `rev-list --count cc94e78..HEAD` printed `2`, `merge-base --is-ancestor cc94e78 HEAD` printed `older history intact exit=0`, the note contents are printed, and `status --short` shows `?? scratch.txt`.

The [practice-repo reflog](../git-basics/output/G-practice-reflog-2027-01-02.txt) shows `commit: ports and process incident report`, `commit: added logs checking incident report`, `revert: Revert "added logs checking incident report"`, `commit (amend): Revert "logs checking incident report added"`, resets, and `commit (amend): logs checking incident report fixed`.
