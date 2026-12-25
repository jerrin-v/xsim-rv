# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 25 Dec 2026, 11:36:46 AM UAE<br><sub>Fri 25 Dec 2026, 7:36:46 AM UTC</sub> | phones have one UI size; tablet and desktop keep Default and Compact | v1.1.63 | [`ccd74b4`](https://github.com/jerrin-v/xsim-rv/commit/ccd74b475d090ad2e2adf7ea579dddb691c8ee9a) |
| Fri 25 Dec 2026, 11:17:44 AM UAE<br><sub>Fri 25 Dec 2026, 7:17:44 AM UTC</sub> | new interface in the X Vault design on phone, tablet and desktop; all functions stay the same | v1.1.62 | [`b5f5212`](https://github.com/jerrin-v/xsim-rv/commit/b5f521232383457466f491b948f4f0c7f094c2c3) |
| Thu 24 Dec 2026, 2:19:13 PM UAE<br><sub>Thu 24 Dec 2026, 10:19:13 AM UTC</sub> | airflow can run on the graphics chip, checked against the processor before every run | v1.1.61 | [`4d86399`](https://github.com/jerrin-v/xsim-rv/commit/4d86399292e621d2f12ead300004c51ab89d20af) |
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
