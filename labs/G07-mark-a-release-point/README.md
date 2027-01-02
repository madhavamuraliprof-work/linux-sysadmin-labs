# G07 — Release tags

Raw checks: `output/checks-2026-12-22.txt` (email redacted).

`tag -l` lists `v0.9.0` and `v1.0.0`. `cat-file -t v1.0.0` printed `tag` and `cat-file -t v0.9.0` printed `commit`. `rev-parse` resolves `HEAD` and `v1.0.0^{commit}` to `93e16569d766e4459163b45ce4f6e864b1745d1d`, and `v0.9.0^{commit}` to `015faea1ba7e68b70d37140cf4d8ff5265e4cecf`. `for-each-ref` shows tagger `Madhavamurali`, date `2026-12-22`, message `hotfix` (email redacted); `tag -n99 -l` shows `v0.9.0` subject `logs checking  incident report fixed` and `v1.0.0` subject `hotfix`. `rev-list --count 015faea..HEAD` printed `1`, and `status --short` shows `M  incident-notes.md` and `?? scratch.txt`.
