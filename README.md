# Jerrin Varghese — X-Sim RV (CFD + FEA simulation)

Website: **https://jerrin-v.github.io/xsim-rv/**

X-Sim RV is a browser app for CFD and FEA simulation of 3D models. It runs on the computer's own processor cores.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Mon 07 Dec 2026, 5:11:47 PM UAE<br><sub>Mon 07 Dec 2026, 1:11:47 PM UTC</sub> | subtle outline on the field being typed in, three-dot buttons without a box, Trash link removed from the empty cloud | v1.1.53 | [`7ea5ca3`](https://github.com/jerrin-v/xsim-rv/commit/7ea5ca3468d8e8929434a717b953afa7a819955d) |
| Mon 07 Dec 2026, 4:40:08 PM UAE<br><sub>Mon 07 Dec 2026, 12:40:08 PM UTC</sub> | one Save window for every save, cloud first with a button to save to the computer; bolder popup icons | v1.1.52 | [`9c7afd2`](https://github.com/jerrin-v/xsim-rv/commit/9c7afd247994ebeb638532ec082a53729d16a7eb) |
| Mon 07 Dec 2026, 3:59:45 PM UAE<br><sub>Mon 07 Dec 2026, 11:59:45 AM UTC</sub> | one standard design for all popups, negative actions in red; start page spacing, collapsed side bar and popup button fixes | v1.1.50 | [`bc7077d`](https://github.com/jerrin-v/xsim-rv/commit/bc7077d79166c35ba18dcb6cf248859226c1abcf) |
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
