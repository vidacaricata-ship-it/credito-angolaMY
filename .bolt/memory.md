# Project memory

## Product intent & audience

- Site/app "Tumbaao" is a payment/transfer service (PT-language audience): users select an amount, are redirected to an external checkout, then verify a transfer.
- Project was imported from GitHub as a built/exported static site (minified JS bundles, `assets` folder), not source code.

## Brand personality & voice

- Communication with user in Portuguese; simple, direct flow from amount selection → checkout.

## Visual design & UX direction

- Multi-step funnel inferred: landing page → amount-selection page → transfer → verification page.
- Includes Facebook Pixel tracking scripts (only external links present in available files).

## Decisions, constraints & rationale

- Goal: replace an old external checkout link with new URL `https://tumbaao.lovable.app/checkout/68cc0c3d-d8ce-4f4d-9879-6f48a3c9c69d` — pending; the link lives in bundled page files (`assets`) not present in the project.
- Only front-page files exist locally; referenced page bundles were not imported, blocking the edit.

## Open questions & assumptions

- Need from user: the old checkout URL (possibly encoded/obfuscated in bundles) or a complete re-import of the site export including the `assets` folder.
- Assumption: checkout URL is embedded inside a minified/obfuscated bundle on a non-front-page route.