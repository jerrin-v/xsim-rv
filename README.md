# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 29 Nov 2026, 10:44:48 AM UAE<br><sub>Sun 29 Nov 2026, 6:44:48 AM UTC</sub> | file browser - Trash, stars, drag and drop, folder tree, ⋮ menus; three.js r187 built in; app CSS cleaned; audit fixes | v1.1.29 | [`3dcf4e5`](https://github.com/jerrin-v/xsim-rv/commit/3dcf4e576023d221d2959928fe6deddf748aa353) |
| Sat 28 Nov 2026, 6:35:56 PM UAE<br><sub>Sat 28 Nov 2026, 2:35:56 PM UTC</sub> | Profile Update buttons, Sign out box, no guest card, green tags, notification text, PDF logo, Recent files first, real legend range | v1.1.22 | [`7627209`](https://github.com/jerrin-v/xsim-rv/commit/7627209cbadfcdaee6314f940c7eb770ff1026aa) |
| Sat 28 Nov 2026, 4:36:12 PM UAE<br><sub>Sat 28 Nov 2026, 12:36:12 PM UTC</sub> | sign-in slides back, pill switches, Settings foot, green connection state, reworked file rows, even text sizes | v1.1.20 | [`6ae601c`](https://github.com/jerrin-v/xsim-rv/commit/6ae601caba389e28bfaea01a5a8ed98b26713f3c) |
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
