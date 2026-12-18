# pirang-1256.github.io

The developer website for all apps, served by GitHub Pages at https://pirang-1256.github.io. Use this address as the **Website** on every store listing.

## What lives here

| Path | Purpose |
|---|---|
| `index.html` | The apps page: one section per app, with its privacy policy and support links |
| `images/` | App icons shown on the page |
| `app-ads.txt` | AdMob's list of who may sell ads in your apps. One file covers every app on the AdMob account. Added once the AdMob publisher ID exists |
| `.nojekyll` | Serves files exactly as they are, including the `.well-known/` folder Android and iOS read for app links |

Project 2027's privacy policy is served from its own repository at https://pirang-1256.github.io/Project-2027/privacy.html, the same file the app shows in Settings.

## Adding another app

1. Copy the `<section class="app">` block in `index.html` and change the name, icon, text and links.
2. Put its icon in `images/`.
3. If it shows AdMob ads under the same AdMob account, `app-ads.txt` already covers it.

Do not create a folder named after another repository that has its own Pages site (such as `Project-2027/`): that repository's site owns that path.
