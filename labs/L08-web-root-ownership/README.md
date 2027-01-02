# L08 — Web root ownership and SGID

Raw `script` capture (ANSI escape codes stripped): `output/L08-ownership-2026-12-25.txt`.

`dnf install -y nginx` reported nginx was already installed. Initially `ls -ld` showed `drwx------. 2 root root` for `/var/www/northstar-status` and `Permission denied` for `index.html`; `namei -l` showed the block at `northstar-status`. The capture includes `sudo chown -R nginx /var/www/northstar-status`, `sudo chgrp -R webdevs /var/www/northstar-status`, `sudo chmod 2750 /var/www/northstar-status`, and `sudo chmod 640 /var/www/northstar-status/index.html`. Afterwards `ls -ld` showed `drwxr-s---. 2 nginx webdevs` and `sudo ls -l` showed `-rw-r-----. 1 nginx webdevs 41` for `index.html`.

The capture ends with `sudo touch /var/www/northstar-status/test-deploy.txt` typed and no output after it: the HTTP check and SGID inheritance are not shown.
