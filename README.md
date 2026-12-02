# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Wed 02 Dec 2026, 12:42:51 PM UAE<br><sub>Wed 02 Dec 2026, 8:42:51 AM UTC</sub> | phone sign-in shows the version beside the logo, no footer | v1.1.39 | [`1999da0`](https://github.com/jerrin-v/xsim-rv/commit/1999da09bacab8eafbaf078b9cc30b40d6d0b724) |
| Wed 02 Dec 2026, 12:14:33 PM UAE<br><sub>Wed 02 Dec 2026, 8:14:33 AM UTC</sub> | dark theme turns the light theme's black to white; phone sign-in as a bottom sheet | v1.1.38 | [`ef67aa5`](https://github.com/jerrin-v/xsim-rv/commit/ef67aa57838963b0ffe2cab6eda896de8b5aa67d) |
| Mon 30 Nov 2026, 11:13:49 AM UAE<br><sub>Mon 30 Nov 2026, 7:13:49 AM UTC</sub> | RESTORE: the app needs nothing from the internet; the server can serve it | v1.1.37 | [`27f2c25`](https://github.com/jerrin-v/xsim-rv/commit/27f2c25d0d2160bd0e844bc1de7f8b74df06aa27) |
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
