# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Mon 28 Dec 2026, 1:23:25 PM UAE<br><sub>Mon 28 Dec 2026, 9:23:25 AM UTC</sub> | Portfolio colours in both themes, padding and overflow fixes on all devices, sharp cuts instead of fades, new Unsaved work tile | v1.1.83 | [`aeaed09`](https://github.com/jerrin-v/xsim-rv/commit/aeaed09be675411c8ccf51e8662b0680c782932b) |
| Mon 28 Dec 2026, 10:03:10 AM UAE<br><sub>Mon 28 Dec 2026, 6:03:10 AM UTC</sub> | one height for buttons, fields and tab switches on every device | v1.1.76 | [`9a82966`](https://github.com/jerrin-v/xsim-rv/commit/9a82966fcb4fb565c325434815e219136ba2409e) |
| Sun 27 Dec 2026, 10:48:36 AM UAE<br><sub>Sun 27 Dec 2026, 6:48:36 AM UTC</sub> | black icons in the light popups | v1.1.75 | [`8c7f81e`](https://github.com/jerrin-v/xsim-rv/commit/8c7f81e9a25b3eb39c97af9f0b5d9eaded9a3a07) |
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
