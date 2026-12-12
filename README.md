# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 12 Dec 2026, 12:06:43 PM UAE<br><sub>Sat 12 Dec 2026, 8:06:43 AM UTC</sub> | Settings name and email rows no longer squeezed on tablet and desktop; runs table button stays inside its cell | v1.1.54 | [`66bfe15`](https://github.com/jerrin-v/xsim-rv/commit/66bfe15e7e810f6f6b7f801c91834c7918b8b56c) |
| Sat 12 Dec 2026, 11:02:26 AM UAE<br><sub>Sat 12 Dec 2026, 7:02:26 AM UTC</sub> | start fresh in a new repository (older history kept in the backup) | v1.1.53 | [`9b6f4c7`](https://github.com/jerrin-v/xsim-rv/commit/9b6f4c783300ea4bffd567d8d8166ad30f2222ec) |
| Mon 07 Dec 2026, 4:40:08 PM UAE<br><sub>Mon 07 Dec 2026, 12:40:08 PM UTC</sub> | one Save window for every save, cloud first with a button to save to the computer; bolder popup icons | v1.1.52 | `9c7afd2` (old repo) |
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
