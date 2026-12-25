# Outing Picker public site

This public repository publishes the privacy policy, the terms of use, the
support page, the legal notice and the main page for the Outing Picker app,
in English and German. It is served by GitHub Pages. The app's source code
lives in the separate `outing_picker` repository.

## Files

| File | Address | What it is |
| --- | --- | --- |
| `index.html` | `/` | Privacy Policy |
| `terms-of-use.html` | `/terms-of-use.html` | Terms of Use |
| `support.html` | `/support.html` | Support |
| `app.html` | `/app.html` | Main page (overview of the app) |
| `legal-notice.html` | `/legal-notice.html` | Legal notice, English |
| `impressum.html` | `/impressum.html` | Impressum, German (§ 5 DDG) |
| `de/index.html` | `/de/` | Datenschutzerklärung |
| `de/terms-of-use.html` | `/de/terms-of-use.html` | Nutzungsbedingungen |
| `de/support.html` | `/de/support.html` | Hilfe |
| `de/app.html` | `/de/app.html` | Main page, German |
| `styles.css` | | Shared styling in the app's colours (blood orange `#f44336`) |
| `assets/icon.svg` | | Site icon |

The pages are plain HTML. They use system fonts, set no cookies and load
nothing from other servers.

## Links for the stores

| Where | Field | Address |
| --- | --- | --- |
| Google Play | Privacy policy | `https://pavlopro7.github.io/outing_privacy/` |
| Google Play | Website (store listing contact details) | `https://pavlopro7.github.io/outing_privacy/app.html` |
| App Store Connect | Privacy Policy URL | `https://pavlopro7.github.io/outing_privacy/` |
| App Store Connect | Support URL | `https://pavlopro7.github.io/outing_privacy/support.html` |
| App Store Connect | Marketing URL | `https://pavlopro7.github.io/outing_privacy/app.html` |

Terms of Use: `https://pavlopro7.github.io/outing_privacy/terms-of-use.html`

German privacy policy: `https://pavlopro7.github.io/outing_privacy/de/`

## Publish with GitHub Pages

1. Create a **public** repository named `outing_privacy` and push this
   folder to its `main` branch.
2. In the repository open **Settings → Pages**, choose **Deploy from a
   branch**, select `main` and the folder `/ (root)`, and save.
3. After a minute or two the addresses above are live.

The repository name is part of every address. If the repository is renamed,
replace `outing_privacy` in the `canonical`, `alternate` and `og:url` lines
at the top of each page, in this file and in the store fields.

## Keep it true

The pages describe the app as it is today (version 0.1.0, the test version
with demo data): no account, no network access, everything in memory on the
phone, erased when the app closes.

Update the privacy policy **before** a version is released that does any of
these: stores data outside the phone, signs users in, sends anything to a
server, an AI model or an analytics service, shows ads, or asks for a
permission such as location. Change the "Effective" date on the page when
you do. The Data safety form in Google Play and the App Privacy answers in
App Store Connect must change at the same time.

If the app gets a new name, replace "Outing Picker" in all pages and in this
file.

Keep `03ppcv@gmail.com` active for support and privacy requests.
