# Einstein's Game Pages

Public GitHub Pages site for the Einstein's Game App Store links.

## Purpose

This repo hosts:

- the public privacy policy page
- the public support page
- the public AdMob `app-ads.txt` file

These URLs are intended for App Store Connect:

- `/privacy/`
- `/support/`
- `/app-ads.txt`

## Local structure

- `.github/workflows/pages.yml`
- `docs/public/index.html`
- `docs/public/app-ads.txt`
- `docs/public/privacy/index.html`
- `docs/public/support/index.html`
- `docs/public/styles.css`

## Deployment

Use GitHub Pages with **Source = GitHub Actions**.

Expected site URLs after publishing:

- `https://leontopodi.github.io/einsteins-game-pages/privacy/`
- `https://leontopodi.github.io/einsteins-game-pages/support/`

## AdMob app-ads.txt

AdMob verifies `app-ads.txt` from the root of the developer website hostname
listed in Google Play Console. A GitHub Pages project URL such as
`https://leontopodi.github.io/einsteins-game-pages/` publishes this file at:

- `https://leontopodi.github.io/einsteins-game-pages/app-ads.txt`

That path is useful for checking the file content, but AdMob may instead crawl:

- `https://leontopodi.github.io/app-ads.txt`

For AdMob verification, either configure a custom domain for this Pages site and
set that domain as the Play Console developer website, or publish the same
`app-ads.txt` file from the root user site at `https://leontopodi.github.io/`.
