# G03 — Staging incident notes

Raw checks: `output/verify-2026-12-21.txt`.

`git status --short` shows `A  incident-notes.md` and `?? scratch.txt`. The staged diff adds two lines to `incident-notes.md` (nginx restart / `journalctl tail -n 15`, and `uptime -p`); `git diff --stat` is empty and `git log --oneline -3` still shows `9ca826c git 1 is done`. `scratch.txt` contains `sdfsfsfs`.
