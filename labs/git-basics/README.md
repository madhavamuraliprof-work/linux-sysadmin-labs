# Git basics

Raw `script` capture recorded 2026-12-25 from my practice repo `~/labex-work/Git` on Kali Linux.

## Commands in the capture
- `git --no-pager log --graph --all --date=short --format='%h %ad %an <%ae> %d %s'`
- `git --no-pager tag -n`
- `git --no-pager reflog --date=short`
- `git config --show-origin user.email`

## What the capture shows
- Six commits dated 2026-12-19 to 2026-12-22, all authored by `Madhavamurali <madhav-prof@gmail.com>`, from `9ca826c git 1 is done` to `93e1656 added nginx status` (`HEAD -> master`, `tag: v1.0.0`).
- Four tags: `v0.7.0` (`branch for testing`), `v0.8.0` (`ports and process incident report`), `v0.9.0` (`logs checking  incident report fixed`), `v1.0.0` (`hotfix`).
- The reflog records checkouts between `master` and `fix-incident-note`, `merge fix-incident-note: Fast-forward`, `reset: moving to ...` entries, `commit (amend)` entries, and a `revert:` entry.
- `git config --show-origin user.email` printed `file:.git/config madhav-prof@gmail.com`.

**Proof:** `output/G-git-history-2026-12-25.txt` (raw `script` capture).
