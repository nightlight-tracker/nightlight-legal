# Nightlight — Legal (GitHub Pages)

Permanent public legal & support pages for the **Nightlight** baby tracker app.
Separate from the private app repo (`caloriekitchen-app/Nightlight`) so the
privacy/terms/support URLs stay stable for Google Play, users, and reviewers
regardless of which app deployment (hosted Firebase or self-hosted Docker)
they open the app from. Published free via GitHub Pages (public repo).

**Live:** https://caloriekitchen-app.github.io/nightlight-legal/

| Page | File | Purpose |
| --- | --- | --- |
| Home | `index.html` | Hub + free-core / no-paywall summary |
| Privacy Policy | `privacy-policy.html` | UK GDPR policy incl. advertising §5 |
| Terms of Use | `terms.html` | Free core, opt-in ads, £0.99/month ad-free (§2) |
| Support | `support.html` | Contact `moinul814@gmail.com`, in-app help, subscription help |
| Cookies & Storage | `cookies.html` | PECR inventory; zero ad cookies today |
| Accessibility | `accessibility.html` | WCAG 2.2 AA statement |
| Delete Account | `delete-account.html` | Immediate in-app / 7-day email deletion |

## Model (must stay consistent with app copy)

- **Core tracking free forever — no paywall.** No feature is locked.
- **Optional ads:** currently preparation-only (no ad SDK live). If activated:
  opt-in consent first, clearly labelled, limited placements, family logs
  never shared for ads.
- **Optional ad-free:** £0.99 GBP/month (`nightlight_ad_free`), store-billed,
  cancel anytime, access to paid-through date, restore supported. Currently
  unavailable — no charge without store confirmation.
- **No sale of data. No built-in AI.**

## Updating

Edit the `.html` files directly (plain static HTML, no build step, no JS,
no trackers), bump the "Last updated" date on every page + footer, commit to
`main`, and push. GitHub Pages (legacy build from `main:/`) redeploys free
within a minute or two. Then mirror substantive changes in the app repo's
`src/content/legalCopy.ts` and re-verify every link below.

## Verify links

```bash
for p in "" privacy-policy.html terms.html support.html cookies.html accessibility.html delete-account.html; do
  curl -s -o /dev/null -w "%{http_code} https://caloriekitchen-app.github.io/nightlight-legal/$p\n" "https://caloriekitchen-app.github.io/nightlight-legal/$p"
done
```

Related app-repo docs: `MONETISATION_PREP.md`, `BACKUP.md`, `PLAY_DATA_SAFETY.md`.
App backup before legal-site changes: branch/tag `backup/pre-legal-pages-20261229`.
