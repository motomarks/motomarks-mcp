---
name: find-brand-logo
description: Find the right Motomarks car brand logo and embed it. Use when the user wants a car/automotive brand logo, badge, or wordmark in their app, site, or docs, or asks for brand colors from the Motomarks library.
---

# Find and embed a Motomarks brand logo

## Workflow

1. **Resolve the brand.** Pass the brand name, company, or slug as `query` to `search_brands`. Use the returned `slug`; ask only if the match is ambiguous. For a palette-only request, call `get_brand` with that slug and stop.
2. **Choose an available asset.** Call `list_brand_assets` with the slug. Use `badge` for a compact mark, `wordmark` for lettering, or `full` for the complete logo. Choose a returned WebP or PNG that fits the requested size, aspect, and color. If the requested combination is missing, offer an available alternative.
3. **Generate a URL only for an embed or link request.** Call `build_image_url` with the selected `slug`, `type`, `format`, `size`, `aspect`, and `color`. This requires a connected account and can create its first API key. Use the returned `url` as-is; do not construct a URL or invent a token.
4. **Embed the logo.** Return a snippet for the user's stack with appropriate alt text (e.g. `alt="Toyota"` when the mark identifies the brand). If `get_account` reports `attributionRequired: true`, include a visible [Motomarks](https://motomarks.io) attribution link.

## Rules

- Guests can search, inspect brands, and list assets on the default endpoint. Leave lookup URL flags off for discovery; lookups never provision keys.
- If a guest needs a CDN URL, direct them to browser OAuth at `https://motomarks.io/api/mcp?auth=oauth`. On the default endpoint, `sign_up` and `complete_sign_up` can verify an email and create an account; verification alone does not authorize the client.
- Embed only the publishable `pk_` token in the returned URL. Never ask for or print a secret key; REST keys belong in the [dashboard](https://motomarks.io/dashboard).
- Manufacturer logos are trademarks of their respective owners, provided for identification. Follow the [usage terms](https://motomarks.io/terms) and [attribution requirements](https://motomarks.io/docs/platform/attribution).
