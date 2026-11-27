# BAIGE landing page

Promotional landing page for an early Kazakh Baige horse-racing game concept.

## Development

Use Node.js 22 or newer.

```sh
npm ci
npm run dev
npm run build
```

## Publishing

Push to `main` to build and deploy automatically through GitHub Actions. In repository Settings > Pages, select GitHub Actions as the publishing source.

The Vite base path is `/baige-landing/`. Change `vite.config.ts` if the repository name or domain changes.

## Email waitlist

GitHub Pages serves static files and cannot execute the original Cloudflare D1 API. The frontend requires a configured HTTPS waitlist endpoint via `VITE_WAITLIST_ENDPOINT` at build time. It submits JSON containing email, platform preference, optional pre-order interest, and explicit consent. Never put private API keys in Vite variables: these are public browser configuration.

The signup backend must support CORS for `https://eldar0904.github.io` and save records privately. Email addresses must never be stored in this public repository.

## Artwork and product status

Images are AI-generated game concept mockups, not gameplay captures. Release date, platforms, prices, and features are not confirmed. Pre-order interest does not collect payment.
