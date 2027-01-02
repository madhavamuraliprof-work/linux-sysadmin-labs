# SysAdmin & NOC Operations Lab

By Madhavamurali P A

Hands-on Linux system administration practice on a 2-node virtual testbed (**Rocky Linux 9.9** + **Kali Linux**). AI helped write these notes; the raw captures are from commands I ran.

## Topology
```text
[Kali Linux 192.168.116.129] --(SSH / Git)--> [Rocky Linux 9.9 192.168.116.133]
     (Control / Repo)                             (Nginx / Permissions / Logs / SELinux)
```

## What's Here
- **Linux labs (start here):** `L01` server orientation, `L02` filesystem, `L07` permissions, `L08` web root ownership, `L11` log search, `R16` SELinux web root.
- **Git labs (`G01`–`G07`):** config, staging, branching, fast-forward merge, history cleanup (amend, revert, reset) and tags. Reflog in `git-basics`.
- `INCIDENT_NOTES.md` — short root-cause note from a Git history mistake.
- `RUNBOOKS.md` — short "symptom -> check -> fix" notes I can repeat without help.
- **In progress:** L16 user onboarding (`labs/L16-user-onboarding/`) — users, groups, password expiry, `/etc/skel`, and SSH key authentication verified (solo redo pending).

## Proof & Verification
Each lab folder has `README.md` and `output/` with dated terminal captures from my runs.
