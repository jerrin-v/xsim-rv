# X-Sim RV (jerrin-v/xsim-rv) — notes for Claude

Jerrin's browser app for CFD and FEA simulation of 3D models. This public repo holds the app **only sealed**: `backup/xsim-rv.tar.gz.age` is the whole app folder (source, tests, docs, tools and the detailed notes in its own `CLAUDE.md`), sealed with age to `keys/backup-recipient.txt`. `backup/BUILD.txt` names the version inside. Every commit holds only sealed versions.

Public files only: README.md, RESTORE.md, LICENSE, this file, `.github/workflows/` (publish, update-log, test), `tools/pack.sh`, `tools/update-log.py`, `keys/`. `.gitignore` blocks the opened app's paths and any `*key*.txt`. Never commit an opened file, a key or a password.

## Working on X-Sim RV
1. The private key is Jerrin's, kept outside the repo. A session gets it only from him. Never print it, commit it or keep it after the work.
2. Open the backup outside the repo: `mkdir -p /home/claude/xsim-src && age -d -i <key file> backup/xsim-rv.tar.gz.age | tar -xz -C /home/claude/xsim-src`, then read its `CLAUDE.md`: everything else about the app, the website and the tests is there.
3. Change, build and test there; publish `index.html` to the claude.ai artifact.
4. Seal it: `sh tools/pack.sh /home/claude/xsim-src`. Delete the key file from the session when done.

## Working rules (from Jerrin)
- **Push to GitHub only when Jerrin says "Push".**
- **No security details in public files**: no secret values, password or user steps, sign-in behaviour, database names, example logins or IDs.
- Every app update raises the version by 1 in the last place, as the app's own notes say.
- README in the style of his other repos: short, no pictures, no feature details.
- The design system is his own: no other owner's name anywhere.

## When Jerrin says "Push"
1. `git pull --rebase origin main`.
2. Seal the new version and commit `backup/` as `vX.Y.Z: what changed` (the Change column of the README table).
3. `python3 tools/update-log.py`, then commit `README.md` alone as "README: latest updates".
4. Push both commits to `main`, then check the Publish site and Tests runs.
