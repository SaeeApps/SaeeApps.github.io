# My apps website (GitHub Pages)

One website for all my Play Store apps: home page, privacy policies and app-ads.txt.

## Setup (one time)

1. Create a **public** repo named exactly `YOUR-USERNAME.github.io`.
2. Upload everything in this folder to the repo root (including the empty `.nojekyll` file).
3. Wait 1–2 minutes, then open `https://YOUR-USERNAME.github.io`.

## What to edit

| File | What to change |
|---|---|
| `index.html` | The `DEVELOPER` and `APPS` lists near the bottom (name, description, icon, Play Store link, privacy link) |
| `app-ads.txt` | Replace with your exact line(s) from AdMob → Apps → View all apps → app-ads.txt |
| `assets/img/` | Replace `app1-icon.png`, `app2-icon.png` with real icons (512×512 PNG works well) |
| `app1/index.html`, `app2/index.html` | App name, description, Play Store link |
| `app1/privacy-policy/index.html`, `app2/...` | Fill every `[SQUARE BRACKET]` and delete services the app doesn't use |

## Play Console values

| Field | App1 | App2 |
|---|---|---|
| Website | `https://YOUR-USERNAME.github.io` | `https://YOUR-USERNAME.github.io` |
| Privacy policy | `https://YOUR-USERNAME.github.io/app1/privacy-policy/` | `https://YOUR-USERNAME.github.io/app2/privacy-policy/` |

## Adding App3

1. Copy the `app2` folder and rename it `app3`.
2. In the two files inside, replace "App2" with the new app name and update the links.
3. Add the icon as `assets/img/app3-icon.png`.
4. In `index.html`, copy one `{ ... }` block in `APPS` and edit it.
5. If App3 uses a different AdMob account, add its line to `app-ads.txt`.

## Check it works

- `https://YOUR-USERNAME.github.io/app-ads.txt` shows the plain text line
- Each privacy policy URL opens without login
- AdMob → app-ads.txt tab shows "Verified" for each app (can take 24 hours or more)
