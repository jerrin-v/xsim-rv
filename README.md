# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 26 Dec 2026, 10:10:58 AM UAE<br><sub>Sat 26 Dec 2026, 6:10:58 AM UTC</sub> | new loading card with steps, the same as X-Jobs but fast | v1.1.66 | [`3af3346`](https://github.com/jerrin-v/xsim-rv/commit/3af334646dc3318b477a63350b18575309031763) |
| Fri 25 Dec 2026, 7:14:53 PM UAE<br><sub>Fri 25 Dec 2026, 3:14:53 PM UTC</sub> | folded side bar with a round search button and no empty sections | v1.1.65 | [`6e12a9a`](https://github.com/jerrin-v/xsim-rv/commit/6e12a9addcfb49fc46f1dfde641cd5d754d0e4ae) |
| Fri 25 Dec 2026, 11:36:46 AM UAE<br><sub>Fri 25 Dec 2026, 7:36:46 AM UTC</sub> | phones have one UI size; tablet and desktop keep Default and Compact | v1.1.63 | [`ccd74b4`](https://github.com/jerrin-v/xsim-rv/commit/ccd74b475d090ad2e2adf7ea579dddb691c8ee9a) |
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
