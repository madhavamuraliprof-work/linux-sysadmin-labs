# R16 — SELinux Web Root

**Ticket:** Northstar Logistics `#1116` (practice scenario) (status site 403 under Enforcing SELinux)  
**Host:** Rocky Linux 9.9 (`192.168.116.133`, SELinux `Enforcing`)  
**RCA:** none written

## What Happened
`mv /tmp/index.html` kept the `user_tmp_t` label and `/var/www/r16-site` had `var_t`, so nginx could not serve the page even with correct Unix ownership. Minimal Rocky 9.9 also had no `semanage` command.

## Fix (real commands from the run)
- `sudo dnf install -y policycoreutils-python-utils` — adds `semanage`.
- `sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/r16-site(/.*)?"` — saved the label rule (`sudo semanage fcontext -l -C` listed it).
- `sudo restorecon -Rv /var/www/r16-site` — relabeled dir and file to `unconfined_u:object_r:httpd_sys_content_t:s0`.
- `curl -i http://localhost:8080/` -> `HTTP/1.1 200 OK`, body `R16 SELinux Test`.

## Quick Takeaway
`mv` carries the old SELinux label along. An fcontext rule only stores the policy — `restorecon` is what actually relabels the files. A port not allowed by SELinux may need semanage port before nginx can bind to it.

## Round 2 (2026-12-26, `/srv/noc-portal` on port 8888)

### What broke
- As `rocky`, `mkdir -p /srv/noc-portal` and writing `/tmp/index.html` returned `Permission denied`; I switched to `sudo su`.
- After `mv /tmp/index.html /srv/noc-portal/`, `ls -Zd /srv/noc-portal` showed `unconfined_u:object_r:var_t:s0` and `ls -Z /srv/noc-portal` showed `unconfined_u:object_r:user_tmp_t:s0 index.html`.
- `vim /etc/nginx/conf.d/noc-portal.conf` returned `bash: vim: command not found`, so I used `nano`.

### Fix
- `sudo semanage port -a -t http_port_t -p tcp 8888`; `sudo semanage port -l | grep http_port_t` then listed `8888` in `http_port_t`.
- `semanage fcontext -a -t httpd_sys_content_t "/srv/noc-portal(/.*)?"` and `restorecon -Rv /srv/noc-portal` relabeled the directory and `index.html` to `unconfined_u:object_r:httpd_sys_content_t:s0` (`ls -Zd` / `ls -Z` confirmed both).
- Wrote `server {listen 8888; server_name _; root /srv/noc-portal; index index.html; }` to `/etc/nginx/conf.d/noc-portal.conf` in `nano`, then `nginx -t && systemctl restart nginx` (`syntax is ok`, `test is successful`).

### Verification
- `ss -tulpn | grep 8888` showed nginx listening on `0.0.0.0:8888`.
- `curl -i http://127.0.0.1:8888` returned `HTTP/1.1 200 OK` with body `<h1>hello</h1>`.

**Round 2 proof:** `output/R16-round2-2026-12-26.txt` (raw `script` capture from my run).

**Round 1 proof:** `output/R16-selinux-webroot-2026-12-25.txt` (raw `script` capture from my run).

## Solo redo (2026-12-28, port 8889)
Redone using man pages only: folder label, port label and nginx config.
Proof: `output/R16-verify.txt`
