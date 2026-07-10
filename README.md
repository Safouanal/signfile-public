# Signfile

Public website for Signfile: https://signfile.app/

Signfile is an Android app for signing the file the user already has, with the
fewest possible steps:

> Open the file, place a signature, save or share the signed file.

## Public Pages

- Home: https://signfile.app/
- Privacy policy: https://signfile.app/privacy/
- App ads: https://signfile.app/app-ads.txt
- Sitemap: https://signfile.app/sitemap.xml
- Robots: https://signfile.app/robots.txt

## Hosting

This repository follows the Tasnif public-site pattern:

- GitHub Pages publishes the `main` branch root;
- Cloudflare manages DNS in front of the domain;
- iCloud Mail provides `support@signfile.app`;
- store-facing files remain public and easy to crawl.

## Production Notes

- The July 10, 2026 privacy-policy revision is prepared locally and must be
  deployed before the Play submission.
- Replace the placeholder in `app-ads.txt` with the exact AdMob publisher line
  before production ad review.
- Keep `CNAME` set to `signfile.app`.
- Fix `www.signfile.app` TLS by pointing the DNS-only `www` CNAME directly to
  `safouanal.github.io`, then verify GitHub Pages redirects it to the apex.
- Confirm the live support mailbox, privacy page, and `app-ads.txt` after every
  deployment.

Local preview:

```sh
python3 -m http.server 8080
```
