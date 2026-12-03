# P2/P3 live run report
Generated: 2026-12-03 11:56 UTC

## P3 Quick answer updates

| URL | Updated | Frontend verified |
|---|---|---|
| `/iget-bar-pro-10000-australia-24-flavours-everyday-carry/` | yes | yes |
| `/iget-one-12000-eco-turbo-modes-australia/` | yes | yes |
| `/iget-one-flavours-first-cart-australia/` | yes | yes |
| `/iget-bar-pro-vs-iget-one-australia/` | yes | yes |
| `/shipping/` | yes | yes |

## P2 Product short descriptions

- OK: **35** (6 Bar Pro with flavour notes + 16 One with notes + 13 Bar Pro specs-only)
- Fail: **0**
- Removed `Match the Taste spelling at checkout` from updated product short descriptions (excerpt).

## Verification notes

- P3: all five Quick answer openings confirmed in browser after update (Playwright); Rank Math `<title>` / canonical URLs unchanged on spot-check.
- P2: spot-check in Chrome — e.g. Mango Ice and Strawberry Watermelon show new note + spec line; no “Match the Taste spelling” in short description.
- `/shipping/` body still contains existing checkout/dispatch numbers below the new opening (e.g. ~A$19.9, 1–2 / 3–7 business days).

## Body neutralization (P3, below Quick answer)

2026-12-03 follow-up: surgical replacements on article body only (QA box, H1, slug, Rank Math title untouched).

| Slug | Replacements | Updated |
|---|---:|---|
| `iget-bar-pro-10000-australia-24-flavours-everyday-carry` | 2 | yes |
| `iget-one-12000-eco-turbo-modes-australia` | 2 | yes |
| `iget-one-flavours-first-cart-australia` | 5 | yes |
| `iget-bar-pro-vs-iget-one-australia` | 2 | yes |
| `shipping` | 0 | — (phrases not present) |

Target phrases cleared below QA on edited pages: `live parent`, `tap one Taste spelling`, `lock Taste`, `From price` (mapped to neutral copy).

**P2-A** (`iget-bar-pro-10000-puffs-passion-fruit-peach-iced-tea`): excerpt already contained `black-tea base`; frontend verified.

QA box screenshots (post-check): `au-site/verify-screens/qa-recheck-p3-*.png`.

## Blockers

- **SiteGround `sgcaptcha`**: unauthenticated `curl`/`requests` often get HTTP 202 on `wp-login.php` and some URLs; editing used headed Chrome (Xvfb) + Playwright storage state and in-browser REST with `X-WP-Nonce`.
- **No git secrets**: WP credentials used only in ephemeral `/tmp` login helpers (not committed).

