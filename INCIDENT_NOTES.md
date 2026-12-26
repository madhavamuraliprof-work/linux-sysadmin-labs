# INCIDENT_NOTES

Short root-cause notes from break/fix drills.

## Entries

### G05 Reverted and amended the wrong commit
- Date: 2026-12-22 (reflog dates)
- Symptom: the reflog shows a revert of the logs commit and an amend of that revert (`c8ab6c4`, `e59a4eb`) instead of amending the logs commit itself.
- Timeline: `a4d5e9d` ("ports and process incident report"), `42905da` ("added logs checking incident report"), `c8ab6c4` (`revert: Revert "added logs checking incident report"`), `e59a4eb` (`commit (amend): Revert "logs checking incident report added"`), resets to `e59a4eb` and `42905da`, then `015faea` (`commit (amend): logs checking incident report fixed`).
- Root cause: `revert` plus `amend` created a replacement commit on top of `42905da` rather than changing the logs commit's message in place.
- Fix (as recorded in the reflog): reset back to `42905da` and amend that commit's message in place to `015faea`; the final `git log` shows `015faea` directly above `a4d5e9d` with the message `logs checking  incident report fixed`.
- What I'd check first next time: `git log --oneline -4` and `git reflog --date=short` before and after any history change, so a revert or amend on the wrong `HEAD` is visible immediately.
- Evidence: `labs/git-basics/output/G-git-history-2026-12-25.txt` (`git log` and `git reflog`).
