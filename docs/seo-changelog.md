# SEO Changelog — radioreach.us

Public-facing freshness signals (visible "Updated" dates, sitemap lastmod, hub
"Recently updated" block) are generated from the `updated` fields in
`scripts/resources/content-*.mjs` — **only bump a date when the page actually
changed.** This file records what changed and why, so GSC movement can be
traced back to specific work.

## 2026-12-21 — Fix broken production build (GSC "Not found (404)" report)

- **Root cause:** `873d6f6` (2026-08-27) deleted the `signal-rot-mastering-suite/`
  directory but left `package.json` referencing it in `build`, `lint`, and `test`.
  Every Cloudflare Pages production build since has failed (confirmed on PRs #46,
  #56, #58), so the live site has been frozen at the ~2026-08-28 state. The
  /resources/sync-licensing-for-independent-artists/ guide merged in PR #58 exists
  on GitHub (canonical + llms.txt URLs are indexed there) but 404s on the live
  site — the URL Google flagged with the 2026-12-16 "Not found (404)" indexing
  email on radioreach.us.
- **Fix:** removed the dangling `signal-rot-mastering-suite` references from
  `package.json` (`build` is now `node scripts/build-resources.mjs && vite build`;
  `lint`/`test` keep their non-signal-rot targets; the six signal-rot-only
  scripts were dropped). Production builds succeed again, which ships the
  pending #58 content and turns the flagged 404 into a 200.
- **Sitemap:** added `/frequency-dominion/` (standalone static sales page,
  `lastmod` 2026-08-28) — it was live but absent from the sitemap. Sitemap now
  has 19 URLs; all verified 200 from the built `dist/`.
- **Frequency Dominion page:** added `robots` `index,follow` meta + self
  canonical (`https://radioreach.us/frequency-dominion/`); previously it had
  neither (indexable only by default, no canonical signal).
- **Verification:** `npm run build` succeeds; `npm run lint` passes;
  `npm run test:seo` 5/5; local server sweep of all 19 sitemap URLs returns 200
  and unknown paths return a real 404 (no soft-404 catch-all).

## 2026-11-04 — Sync/scoring cluster + one editorial cross-link

- **New guide:** `/resources/sync-licensing-for-independent-artists/` (category
  *Comparisons & strategy*, FAQPage schema). Written for the artists the radio
  playbooks serve least well — instrumental, atmospheric, experimental — and the
  only page that carries a contextual link out to
  `horror.zazieproductions.com` in body copy.
- **Contextual edits (2 pages):** `electronic-music-radio-promotion` gained a
  "Where electronic artists go next" section; `electronic-press-kit-radio`
  gained "If your music is instrumental, add a cue page". Each links once, in
  sentence, to the score archive as a worked example.
- **Internal linking:** `how-to-get-your-song-on-the-radio` closes with a
  "Radio is one channel" section pointing at the new guide, so the cluster is
  crawled from the strongest page rather than orphaned.
- **Footer credit line:** one `Elsewhere:` link, generated once
  (`scripts/resources/layout.mjs`, hub in `scripts/build-resources.mjs`) plus the
  existing SalesPage footer. Deliberately **not** on checkout, upsell, success,
  or legal pages.
- **Structured data:** the new guide's `Article` node carries
  `mentions: CreativeWork` for the cited archive. No `sameAs`, no shared
  `Organization`, no `rel="me"` — the two brands stay separate entities.
- **Attribution:** `Referrer-Policy` relaxed from `no-referrer` to
  `strict-origin-when-cross-origin` (`public/_headers`, `index.html`) so the
  destination can see the origin of referral traffic. Origin only — no path,
  query string, or fragment is sent.
- **Governance:** URLs live in `src/config/sister-sites.json` (consumed by both
  the generator and the React app); placement rules, anchor table, and the
  quarterly review checklist are in `docs/backlink-strategy.md`.
- Sitemap regenerated (18 URLs); `llms.txt` gained a *Sync and scoring* entry and
  an *Elsewhere* section.

## 2026-09-30 — Product snippet warnings triaged (no markup change)

- GSC reported two **non-critical** Product snippet items on `/`:
  `aggregateRating` and `review`. Neither is a required property — Google
  requires `name` plus one of `offers` / `review` / `aggregateRating`, and the
  homepage `Product` (`#radio-reach-vault`) already ships a valid `Offer`
  (USD 25.00, `InStock`, canonical URL, `RadioReach` seller). Snippet
  eligibility is unaffected.
- No structured data changed: there is still no verifiable first-party rating
  set, and inventing one violates Google's structured data policies. Standing
  explanation and the legitimate paths to clear the warnings (a real
  post-purchase review flow, or Merchant Center ratings) are documented in
  `docs/product-snippets.md`.
- Added `scripts/test-structured-data.ts` (`npm run test:seo`) as a regression
  guard: it asserts the homepage JSON-LD parses, contains exactly one `Product`
  with `name` + a qualifying `Offer`, that price/currency match
  `src/config/storefront.ts` and the OG product meta tags, and that
  canonical/image/brand/seller references resolve. It intentionally never
  requires `aggregateRating` or `review`, so the warnings can't be "fixed" by
  fabricated values.

## 2026-08-18 — SEO pass 1: content library + technical foundation

### Content expansion (12 pages + hub)
- New `/resources/` hub: categorized library with auto "Recently updated",
  `CollectionPage` + `ItemList` schema. (The old breadcrumb pointed to a
  resources index that did not exist.)
- New guides: `how-to-get-your-song-on-the-radio` (HowTo schema),
  `radio-pitch-email-templates`, `electronic-press-kit-radio`,
  `diy-radio-promotion-vs-radio-promoter`, `hip-hop-radio-promotion`,
  `electronic-music-radio-promotion`, `country-radio-promotion`,
  `radio-promotion-glossary` (40+ terms, `DefinedTermSet`),
  `radio-promotion-faq` (FAQPage schema).
- Existing 3 guides upgraded in place (same URLs): added sections, FAQs,
  breadcrumbs, TOC, dates, full OG/Twitter cards.

### Technical
- All guide pages rebuilt from `scripts/build-resources.mjs`: consistent
  canonicals, hreflang-free single-locale metadata, BreadcrumbList schema,
  author/datePublished/dateModified, skip-link, semantic HTML, inline CSS
  (no render-blocking requests), system fonts.
- Sitemap regenerated with all 16 indexable URLs + honest lastmod dates.
- Homepage OG/Twitter image switched from 1.9 MB PNG to 192 KB 1200×800 JPEG
  (`/images/og/radioreach-share-1200x800.jpg`); added `og:image:alt`,
  `twitter:image:alt`, `og:locale`.
- Homepage footer: added links to resources hub, privacy, terms (previously
  orphaned legal pages). "Free Radio Promotion Guides" section expanded from
  3 to 8 links.
- 404 page: added recirculation links (still noindex).
- `_headers`: explicit `must-revalidate` for all HTML, HSTS, hourly cache for
  sitemap/robots/llms.txt.
- Removed stale committed `dist/_redirects` whose `/* /index.html 200`
  catch-all served the homepage with HTTP 200 for every unknown URL (soft 404s).
  The SPA uses hash routing, so no fallback rewrite is needed; real 404s now
  return the 404 status via `404.html`.
- `llms.txt` rewritten to cover the full library.
- Added `docs/seo-measurement.md` (GSC/CWA runbook).

### Intentionally not done
- No programmatic state/city landing pages: without a real per-state station
  dataset in the repo, templated pages would be thin content. Revisit only if
  the Vault export can seed genuinely unique per-state data.
- No `aggregateRating` or review markup on the Product schema: no verifiable
  first-party review data; fabricating it violates Google's structured data
  policies.
- FAQ rich-result eligibility note: Google restricted FAQ rich results to
  government/health sites in 2023. FAQPage markup is kept (valid, used by
  other engines, reinforces Q&A semantics) but no Google FAQ rich result
  should be expected.
