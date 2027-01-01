# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 01 Jan 2027, 9:06:09 PM UAE<br><sub>Fri 01 Jan 2027, 5:06:09 PM UTC</sub> | your name is saved with your account, Settings opens at Profile, PDF reports in the new font | v1.1.85 | [`093ff25`](https://github.com/jerrin-v/xsim-rv/commit/093ff2576b7fd5f7ffe05d2e43f715a6d81e1f55) |
| Tue 29 Dec 2026, 4:44:49 PM UAE<br><sub>Tue 29 Dec 2026, 12:44:49 PM UTC</sub> | scroll bars stop before the rounded corners in menus, dropdowns, tables, panels and popups | v1.1.84 | [`48b570c`](https://github.com/jerrin-v/xsim-rv/commit/48b570c1873bd580c8c28debd161cacd45299ff5) |
| Mon 28 Dec 2026, 1:23:25 PM UAE<br><sub>Mon 28 Dec 2026, 9:23:25 AM UTC</sub> | Portfolio colours in both themes, padding and overflow fixes on all devices, sharp cuts instead of fades, new Unsaved work tile | v1.1.83 | [`aeaed09`](https://github.com/jerrin-v/xsim-rv/commit/aeaed09be675411c8ccf51e8662b0680c782932b) |
<!-- latest-updates:end -->

## Open it

1. **Open the website** above in Chrome, Edge, Firefox or Safari.
2. **Pick a simulation**, add a model, set the parameters and run. The examples on the first screen fill everything in.
3. **Save your work** as a `.sb` file from the File menu (click the logo).

## Update it

1. **Ask Claude for the change.** The version goes up by 1 in the last place (v1.0.1 → v1.0.2 → …).
2. **Say "Push".** Nothing is pushed here before that.
3. The update shows in the table above, and on the website a minute or two later.

## What's in this repo

- `backup/` — the app, sealed with [age](https://age-encryption.org), and the version it holds.
- `keys/backup-recipient.txt` — the public key the backup is sealed with.
- `tools/` — seals a new version and keeps the table above up to date.
- `.github/workflows/` — publish the website and update the table after every push.

**If the website is ever gone, see [RESTORE.md](RESTORE.md).**

Note: the results are for comparing designs, not certified values.

---

© 2026 Jerrin Varghese. All rights reserved — see [LICENSE](LICENSE).
