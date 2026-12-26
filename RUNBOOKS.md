# RUNBOOKS

Short "if X breaks, check Y" notes from labs I ran myself.
I only add an entry after I finish the lab and can repeat it without help.

## Entries

### Amending the wrong commit after a revert (G05)
- I check: `git log --oneline -4` and `git reflog --date=short` to see the `revert:`, the `commit (amend): Revert ...`, and where `HEAD` points
- I confirm: in my recorded reflog, `c8ab6c4` reverted `42905da` and `e59a4eb` amended that revert; the final `git log` shows `015faea` directly above `a4d5e9d` with the message `logs checking  incident report fixed`
- I fix: reset back to the logs commit (`42905da`) and run `git commit --amend` on that commit to change only its message, instead of amending a revert commit
- Evidence: `labs/git-basics/output/G-git-history-2026-12-25.txt` (`git log` and `git reflog`)

### Permission denied on a file or script (L07)
- I check: `ls -l <file>` to read the mode bits (`-` is a file, `d` is a directory, then user/group/other triplets; `r=4`, `w=2`, `x=1`)
- I confirm: the missing bit matches the failure — no `r` blocks `cat`, no `x` blocks `./script.sh`; you own the file, so no sudo is needed
- I fix: `chmod` only the missing bit with least privilege (`chmod u+r <file>` or `chmod u+x <script>`), not `777`; `man chmod` for help
- I verify: `ls -l` shows `r--------` (400) for a readable file and `rwxr--r--` (744) for a script, `cat`/`./script.sh` succeeds
- Source lab: L07

### Lost or unsure about the current directory on a server (L02)
- I check: `pwd` for the current path, `ls` for visible entries, `ls -a` to include dotfiles, `ls -l` for modes and owners
- I confirm: the prompt shows the short directory name (`~` for home, `home` for `/home`), so a wrong prompt means a wrong location
- I fix: move with relative paths (`cd ..`, `cd dir/`) or absolute paths (`cd /home/user/`), then confirm with `pwd`
- I verify: `pwd` shows the expected path and the prompt matches it
- Source lab: L02

### Login orientation: wrong command, permission error, or wrong identity (L01)
- I check: `id`, `pwd`, `hostname`, `uname -a`, `cat /etc/os-release`; use `man <cmd>` or `<cmd> --help` before guessing flags
- I confirm: `command not found` means a typo (for example `df-h` must be `df -h`); `Authorization failed` from `firewall-cmd` as a normal user is polkit denying root-level access, not a broken host
- I fix: correct the command syntax; do not use sudo for read-only orientation and do not change the system
- I verify: the corrected command runs cleanly as `rocky`, `getenforce`/`dnf`/`rpm` respond
- Source lab: L01

### SELinux web root 403 or custom port bind fail (R16)
- I check: `ls -Zd <dir>` / `sudo semanage fcontext -l -C` -> `var_t` or `user_tmp_t` instead of `httpd_sys_content_t`.
- I fix: `sudo semanage fcontext -a -t httpd_sys_content_t "<dir>(/.*)?" && sudo restorecon -Rv <dir>`; for custom ports add `sudo semanage port -a -t http_port_t -p tcp <port>`. If `semanage` is missing, install `policycoreutils-python-utils`.
- I verify: `ls -Zd` shows `httpd_sys_content_t` and `curl -i http://localhost:8080/` returns `HTTP/1.1 200 OK`.
- Source lab: R16

### Recent systemd logs (correct `journalctl` syntax)
- I check: `journalctl -n 15` or `journalctl -u nginx -n 15`; for a crash, `journalctl -xeu nginx.service`
- I confirm: `-n 15` prints the last 15 journal lines; `tail` is for files, not a `journalctl` subcommand
