# Nightlight — Legal (GitHub Pages)

Permanent public legal & support pages for the **Nightlight** baby tracker app.
Separate from the private Nightlight app repo so the privacy, terms, support,
cookies, accessibility, and account-deletion URLs stay stable for Google Play,
users, and reviewers regardless of which app deployment (hosted Firebase or
self-hosted PostgreSQL/Docker) they open. Published free via GitHub Pages.

**Live:** https://nightlight-tracker.github.io/nightlight-legal/

| Page | File | Purpose |
| --- | --- | --- |
| Home | `index.html` | Hub + free-core / no-paywall / ads summary |
| Privacy Policy | `privacy-policy.html` | UK GDPR + DUAA 2025, subprocessors, security, breach, ads §5, complaints §10, children §11 |
| Terms of Use | `terms.html` | Free core, ads, £0.99/month ad-free, UK DMCC Act 2024 cooling-off/reminders/refunds (§2) |
| Support | `support.html` | Contact `nightlighttracker@gmail.com`, subscription/refunds help, s.164A complaints |
| Cookies & Storage | `cookies.html` | Full UK PECR (DUAA 2025) inventory + NPA vs cookieless Limited Ads rules |
| Accessibility | `accessibility.html` | WCAG 2.2 AA statement + 5-working-day response target |
| Delete Account | `delete-account.html` | Immediate in-app / 7-day email deletion, cascades, localStorage & USB backup notes |

## Model (must stay consistent with app copy)

- **Core tracking free forever — no paywall.** No feature is locked.
- **Ads (preparation-only today — no ad SDK live):** if activated, **free accounts always see clearly labelled ads** (never inside logging flows, timers, guided check, emergency guidance, or timeline totals). “Allow personalised ads” requires opt-in consent via a certified IAB TCF CMP; “Reject personalised ads” switches to generic / non-personalised contextual ads (and **never** removes ads). Under UK PECR (post-DUAA 2025), no non-essential ad cookies/identifiers may be stored without consent (cookieless contextual / Limited Ads fallback).
- **Optional ad-free subscription:** **£0.99 GBP/month** (`nightlight_ad_free`), store-billed, removes ads only, no free trial, DMCC Act 2024 14-day cooling-off + 6-monthly durable-medium reminders + easy cancellation. Currently unavailable — no charge possible.
- **No sale of data. No built-in AI. Family logs never shared with advertisers.**

## Updating

Edit the `.html` files directly (plain static HTML, no build step, no JS, no trackers), bump the "Last updated" date on every page + footer, commit to `main`, and push to `tracker` (`nightlight-tracker/nightlight-legal`). GitHub Pages (legacy build from `main:/`) redeploys free within a minute or two. Keep substantive changes mirrored in the app repo's `src/content/legalCopy.ts`, `PLAY_DATA_SAFETY.md`, `PLAY_LISTING.md`, and `MONETISATION_PREP.md`.

## Verify links

```bash
for p in "" privacy-policy.html terms.html support.html cookies.html accessibility.html delete-account.html; do
  curl -s -o /dev/null -w "%{http_code} https://nightlight-tracker.github.io/nightlight-legal/$p\n" "https://nightlight-tracker.github.io/nightlight-legal/$p"
done
```

Related app-repo docs: `MONETISATION_PREP.md`, `BACKUP.md`, `PLAY_DATA_SAFETY.md`, `PLAY_LISTING.md`.
