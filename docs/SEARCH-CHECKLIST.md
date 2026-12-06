# Search Console and Bing checklist (drafted 2026-11-29)

Owner steps. Everything here needs a signed-in browser; none of it can be done from code. Tick and date each line.

Background: the 2026-11-29 export shows impressions falling from 1,900 a day (Nov 18) to about 1 a day (Nov 25). The cause is the `noindex` on nine machine-translated languages (PR #55, 2026-11-14), which made up about 70% of impressions. The site was 2 weeks old and had 12 clicks in total. See the plan below for what grows real traffic.

## A. Google Search Console (Domain property `iduckimg.com`)

Sign in as basicappcompany@gmail.com.

- [ ] **A1. Submit the sitemap.** Sitemaps > "Add a new sitemap" > `sitemap-index.xml` > Submit. Expect status Success and about 256 discovered URLs. (`AUDIT.md` B1: earlier attempts did not register; if the list stays empty, reload and look again before retrying. Also try submitting `sitemap-0.xml` directly.)
- [ ] **A2. Request indexing** (URL Inspection > paste URL > Request indexing, about 10 a day) for:
  - `https://iduckimg.com/`
  - `/image-to-pdf/`, `/compress-image/`, `/resize-image/`, `/convert-image/`, `/crop-image/`, `/png-to-jpg/`, `/jpg-to-png/`, `/favicon-generator/`, `/color-picker-from-image/`, `/aspect-ratio-calculator/`
- [ ] **A3. Inspect one translated URL** (for example `/es/png-to-jpg/`). Expect "Excluded by 'noindex' tag". That confirms the intended state.
- [ ] **A4. Pages > Indexing.** Write down the counts for Indexed and Not indexed. Open each reason:
  - "Crawled, currently not indexed": normal on new sites; recheck in 2 weeks.
  - "Discovered, currently not indexed": crawl budget; keep internal links strong.
  - "Excluded by noindex": should be only the `/hi/ /bn/ /pt-br/ /id/ /ru/ /de/ /es/ /fr/ /tr/` pages, `/chat/`, request, feedback, settings, 404.
  - "Alternate page with proper canonical", "Duplicate, Google chose different canonical": list any English page here.
  - Anything under "Server error (5xx)", "Redirect error" or "Blocked by robots.txt" is a bug: report it.
- [ ] **A5. Manual actions and Security issues.** Security & Manual actions > both should say "No issues detected". Any message here explains a sudden drop better than anything else.
- [ ] **A6. Core Web Vitals and HTTPS reports.** Expect "not enough data" for now. Check again in a month.
- [ ] **A7. Enhancements.** Look for Breadcrumbs, FAQ, HowTo and Videos items. Fix errors on pages with structured data (`src/lib/seo.ts`).
- [ ] **A8. Settings > Crawl stats.** Note total crawl requests per day and any spike of errors.
- [ ] **A9. Links report.** Note external links. Zero is expected; this is the number to grow.
- [ ] **A10. Add a user** (Settings > Users and permissions) if anyone else should see the data.
- [ ] **A11. Weekly export.** Performance > Export, Last 28 days, each Monday. Compare with `docs/` baseline below.

Check the Google Search Status Dashboard (status.search.google.com) for a core or spam update that overlaps any future dip before changing the site.

## B. Bing Webmaster Tools

Needs a Microsoft account (not signed in earlier, `AUDIT.md` B1).

- [ ] **B1. Sign in** at bing.com/webmasters.
- [ ] **B2. Add the site.** Easiest: "Import from Google Search Console" (it copies the verified property and the sitemap). Otherwise add `https://iduckimg.com` and verify by DNS TXT record in Cloudflare.
- [ ] **B3. Submit the sitemap** `https://iduckimg.com/sitemap-index.xml` (Sitemaps).
- [ ] **B4. IndexNow.** Turn on Crawler Hints in Cloudflare (Caching > Configuration) if the switch can be found, or use the IndexNow key option in Bing. Pages then reach Bing and Yandex soon after each deploy.
- [ ] **B5. URL Submission.** Submit the home page and the 10 pages listed in A2.
- [ ] **B6. Site Scan.** Run it on the home page and one tool page; fix anything marked High.
- [ ] **B7. AI Performance / Copilot citations** report, if shown for the property: note whether any page is cited.
- [ ] **B8. Check Bingbot access.** `robots.txt` already allows it (added in `AUDIT.md` B3).

## C. After A and B (growth, in order of effect)

- [ ] **C1. Post the outreach drafts** in `OUTREACH.md` (20 drafted, none posted). Backlinks are the main lever at position 40 to 60.
- [ ] **C2. Choose one language to review** (Spanish or Portuguese-BR first: real demand in the data). A native reader checks it, then set `status: 'reviewed'` in `src/i18n/locales.ts`.
- [ ] **C3. Wait before editing titles.** Titles on the top pages already contain the target phrases. Revisit once a page reaches the top 20 with no clicks.
- [ ] **C4. Decide on ads and Cloudflare Web Analytics** (`CLAUDE.md` gotchas). Not an SEO step.

## D. Baseline to compare against (export 2026-11-29)

| Item | Value |
|---|---|
| Period with data | Nov 12 to Nov 26 |
| Clicks, 3 months | 12 |
| Impressions, 3 months | about 12,800 |
| Peak day | Nov 18: 1,917 impressions |
| Latest days | Nov 25: 4, Nov 26: 1 |
| Average position | 40 to 60 |
| Impressions from translated pages | about 70% (now noindex) |
| Sitemap | 256 URLs, English only |

Expect a few hundred English impressions a day to be a healthy level for the next month. Judge progress by: indexed page count (A4), number of external links (A9), and impressions on English URLs only.

## Update 2026-12-06: re-analysis of the traffic loss (all four iDuck sites)
Full write-up and action list: `iduckcalculator/docs/traffic-recovery-plan.md`. Summary: all four domains are 3 to 5 weeks old with almost no external links; they lost impressions together between 22 and 26 Nov 2026 (core update), with no manual action. Likely causes, in order: (1) new domains with no authority being tested and then withdrawn, (2) a large templated launch at once, (3) about 1,100 unreviewed machine-translated pages per site (now noindex; the earlier idea that the noindex itself caused the fall is not supported, since English pages fell too), (4) repeated noindex, sitemap and hreflang changes, (5) strong incumbents. Live check on 6 Dec: 200, index,follow, canonical, same HTML for Googlebot and a browser, translations noindex and out of the sitemap, no back-button or cloaking code. Rules every change must follow: `docs/google-search-rules.md`. Do not flip indexing on and off again; wait 2 to 4 weeks between changes. Re-measure with fresh Search Console exports (Performance by page and by query, Pages report) before deciding anything else.
