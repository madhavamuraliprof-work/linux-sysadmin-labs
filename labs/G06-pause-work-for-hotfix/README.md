# G06 — Hotfix commit and staged edit

Raw checks: `output/checks-2026-12-22.txt`.

`git log --format=%h %s -4` shows `0bea344 added nginx status` above `015faea`; `show --stat HEAD` shows 1 insertion in `incident-notes.md`. `grep -F 'df -h'` against `git show HEAD:incident-notes.md` printed `df -h not in hotfix commit (expected)`, and `git show HEAD:incident-notes.md` ends with `use systemctl status nginx for seeing it state`. The working `incident-notes.md` also has `use df -h to seee free space in human readable`; `status --short` shows `M  incident-notes.md` (staged) and `?? scratch.txt`, and `diff --cached --stat` shows 3 insertions.

The [practice-repo reflog](../git-basics/output/G-practice-reflog-2027-01-02.txt) shows that after this capture (commit 0bea344), I reset to 015faea and committed again as 93e1656 `added nginx status`.
