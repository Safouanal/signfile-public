# Signfile

Public website for Signfile: https://signfile.app/

Signfile is an Android app for signing the file the user already has, with the
fewest possible steps:

> Open the file, place a signature, save or share the signed file.

## Public Pages

- Home: https://signfile.app/
- Privacy Policy: https://signfile.app/privacy/
- App ads: https://signfile.app/app-ads.txt
- Sitemap: https://signfile.app/sitemap.xml
- Robots: https://signfile.app/robots.txt

## Hosting

This repository follows the Tasnif public-site pattern:

- public website repository;
- GitHub Pages hosting;
- Cloudflare DNS in front of the domain;
- iCloud Mail for `support@signfile.app`;
- store-facing files kept public and easy to crawl.

GitHub Pages should publish from the `main` branch root.

## Production Notes

- Replace `app-ads.txt` with the exact AdMob publisher line before production
  ad review.
- Keep `CNAME` set to `signfile.app`.
