# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 29 Nov 2026, 11:34:58 PM UAE<br><sub>Sun 29 Nov 2026, 7:34:58 PM UTC</sub> | bottom sheets, one-line tabs and tighter padding on phones; Cloud files full height with an empty screen; 16 px lines for 14 px text | v1.1.36 | [`e8d9847`](https://github.com/jerrin-v/xsim-rv/commit/e8d9847466a48e8d679ad39d6a85740f56a61c93) |
| Sun 29 Nov 2026, 3:36:52 PM UAE<br><sub>Sun 29 Nov 2026, 11:36:52 AM UTC</sub> | phone top bar and simulation head as X-Jobs; black for chosen chips and tabs; Barlow 400-600 only; Trash | v1.1.32 | [`3f88a33`](https://github.com/jerrin-v/xsim-rv/commit/3f88a33ae49c86234f9e83938c0ba19a809b6889) |
| Sun 29 Nov 2026, 10:44:48 AM UAE<br><sub>Sun 29 Nov 2026, 6:44:48 AM UTC</sub> | file browser - Trash, stars, drag and drop, folder tree, ⋮ menus; three.js r187 built in; app CSS cleaned; audit fixes | v1.1.29 | [`3dcf4e5`](https://github.com/jerrin-v/xsim-rv/commit/3dcf4e576023d221d2959928fe6deddf748aa353) |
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
