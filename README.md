# DEPL Drive: home-screen app wrapper

A tiny static page (GitHub Pages) that opens the DEPL Drive Apps Script app full screen and lets phones install it.
The app itself always loads live from Apps Script.

**Open:** https://depl-pmo.github.io/depl-drive-app/  (admin: add `?page=admin`)

**Install:** Android: Chrome menu > Install app. iPhone: Safari Share > Add to Home Screen.

**When the app changes:** Apps Script > Deploy > Manage deployments > pencil > Version: New version > Deploy. The link stays the same, so nothing changes here.

**Only if you make a brand new deployment (new link):** edit `index.html` on GitHub (pencil icon), replace ONLY the `APP_URL` line, commit. Then in `sw.js` change `depl-drive-shell-v1` to `v2` and commit.
