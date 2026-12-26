# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 26 Dec 2026, 5:31:37 PM UAE<br><sub>Sat 26 Dec 2026, 1:31:37 PM UTC</sub> | one-line header on desktop and tablet, all messages at the bottom centre | v1.1.69 | [`dbe3864`](https://github.com/jerrin-v/xsim-rv/commit/dbe386428dd1ee18705a15976aa98c4b46de42f1) |
| Sat 26 Dec 2026, 10:24:40 AM UAE<br><sub>Sat 26 Dec 2026, 6:24:40 AM UTC</sub> | loading card stays 5 seconds, also after sign-in; no empty space in the sign-in fields | v1.1.68 | [`129c975`](https://github.com/jerrin-v/xsim-rv/commit/129c975adbe8830abd4b4be2f0665a3ceb6367d9) |
| Sat 26 Dec 2026, 10:10:58 AM UAE<br><sub>Sat 26 Dec 2026, 6:10:58 AM UTC</sub> | new loading card with steps, the same as X-Jobs but fast | v1.1.66 | [`7518798`](https://github.com/jerrin-v/xsim-rv/commit/75187984539ca4dde6765b9dfe5d514653ab8dbe) |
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
