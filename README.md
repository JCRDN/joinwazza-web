# joinwazza.com — static site

Hosts Android Digital Asset Links for the Wazza app and a minimal placeholder landing page.

## URLs

- `https://joinwazza.com/` — placeholder copy
- `https://joinwazza.com/.well-known/assetlinks.json` — App Link verification (`com.jcrdn.wazza`)

## Deploy

Served by **Cloudflare Pages** from the `public/` directory (no build step).

Before first production deploy, replace `REPLACE_WITH_DEVELOPMENT_SHA256_FINGERPRINT` in `public/.well-known/assetlinks.json` with the SHA-256 fingerprint from:

```bash
eas credentials -p android
```

Select the **development** build profile (matches the EAS dev client APK).

## Local preview

Open `public/index.html` in a browser, or serve `public/` with any static file server.
