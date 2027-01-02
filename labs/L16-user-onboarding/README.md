# L16 — User onboarding (in progress)

I practiced basic Linux user onboarding on my Rocky Linux VM and saved terminal captures in `output/`.

## What I did (proven in captures)
- Created a test user (`arun`) with a comment using `useradd` and verified the account with `getent passwd`. (`output/L16-redo-2027-01-01.txt`)
- Set a password for the user with `passwd` and forced a password change on next login with `chage -d 0`; verified the password-aging state with `chage -l`. (`output/L16-redo-2027-01-01.txt`, `output/L16-verify.txt`)
- Added the user to a supplemental group (`webdevs`) with `usermod -aG` and verified group membership with `id` / `getent group`. (`output/L16-redo-2027-01-01.txt`, `output/L16-verify.txt`)
- Confirmed `/etc/skel` defaults were applied to a new home directory (including a `welcome.txt` file in `/etc/skel`) and compared a new user's home contents. (`output/L16-skel-verify.txt`, `output/L16-redo-2027-01-01.txt`)
- Verified key-based SSH login for a test user (`ravi`) with `ssh -i ... "whoami && id && ls -ld ~/.ssh ~/.ssh/authorized_keys"`, confirming `~/.ssh` and `authorized_keys` permissions/ownership. (`output/ssh-key-verify-2026-12-31.txt`)

## Evidence (output/)
- `output/L16-redo-2027-01-01.txt` — `script` capture (user creation, passwd, group add, chage, id, skel check; pager tail trimmed).
- `output/L16-verify.txt` — `script` capture verifying `id`, `getent passwd`, `getent group`, and `chage -l`.
- `output/L16-skel-verify.txt` — `script` capture verifying `/etc/skel` contents and new-home file layout.
- `output/L16-skel-2027-01-02.txt`: copied a skel file to an existing user and fixed its ownership.
- `output/ssh-key-verify-2026-12-31.txt` — `script` capture verifying key-based SSH login and `~/.ssh` permissions.

## Status
In progress — solo redo pending.
