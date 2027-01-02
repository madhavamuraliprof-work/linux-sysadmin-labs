# G04 — Branch and merge

Raw checks: `output/verify-2026-12-21.txt`.

`branch -v` shows `fix-incident-note` and `master` both at `0f9dfc5`; the log graph shows `* 0f9dfc5 (HEAD -> master, fix-incident-note)` above `* 9ca826c`; `merge-base --is-ancestor fix-incident-note master` printed `ancestor exit=0`. `incident-notes.md` has 3 lines, including `use uname -a for kernel and distro details`, and `scratch.txt` is `??`.

The [practice-repo reflog](../git-basics/output/G-practice-reflog-2027-01-02.txt) shows `branch: Created from master`, checkouts between the two branches, and `merge fix-incident-note: Fast-forward` (fast-forward merges).
