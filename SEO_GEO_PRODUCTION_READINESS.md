# SEO and GEO production readiness

**Recommended production URL** · `https://loracholakova.github.io/`

**Release candidate** · `portfolio-redesign-2026` at `31730995d95c1076da7ccdc22784b072cf88c5aa`. The next commit adds this report. [Pull Request #1](https://github.com/loracholakova/loracholakova.github.io/pull/1)

## Deployment and URL inventory

| Classification | Finding |
| --- | --- |
| Verified and already correct | Public repository `loracholakova/loracholakova.github.io` controls the domain root. GitHub Pages reads `main` from `/` in branch-publishing mode. Its successful live build is `e74677afcd84eebefce56df97ffafe0c869529cb`. |
| Verified and already correct | `/`, `/index.html`, `/about.html`, `/resume.html`, `/services.html`, `/portfolio.html` and `/contact.html` returned HTTP 200 without redirects. The candidate retains all these paths and their substantive section IDs. |
| Verified and already correct | The proposed repository returned 404 both in the GitHub API and at its public repository URL. The two `/professional-portfolio` path variants also returned 404. Any private repository outside the connected account's access would require owner confirmation. |
| Verified and fixed | Live `/robots.txt`, `/sitemap.xml`, `/girotti.html`, `/aerosus.html` and `/resources.html` currently return 404. The candidate contains all five paths. The sitemap and robots policy are intended for the domain root. |
| Verified and fixed | The live legacy badge URL `assets/img/testimonials/le_studio_badge.jpeg` returns 200. Its byte-identical file is retained alongside the copy used by Experience. Comparing the trees found no file deletions relative to production `main`. |
| Requires owner confirmation | The HTTP inventory does not identify which URLs Google or Bing selected or which asset and fragment URLs have external links. Export indexed URLs and linked pages from any existing verified properties before launch. Compare that list against the candidate and preserve unexpected destinations before approval. |

Release from the existing user-site repository after approval. Keep the existing Pages source and public URL. The six legacy pages require no path migration or redirects. The new Resources and case-study pages gain their own canonical URLs. Current Home links use `./`, which resolves to the canonical root over HTTP while `/index.html` remains a functional alias with a canonical to `/`. The `/services/` path is not a supported alias and currently returns 404.

Keeping an indexable project copy under `/professional-portfolio/` would add another set of URLs, metadata and maintenance work. Its own `robots.txt` would sit under that path, while crawlers fetch the site policy at `/robots.txt` on the domain root. For a future path change, preserve the old URL when possible. A true HTTP 301 requires a hosting layer that can issue it. A canonical is an indexing hint, and a client-side navigation script does not change the response status.

## Changes in this release-preparation pass

| Classification | Files | Change |
| --- | --- | --- |
| Verified and fixed | `index.html`, `about.html`, `resume.html`, `services.html`, `portfolio.html`, `girotti.html`, `aerosus.html`, `resources.html`, `contact.html` | Home navigation, wordmark and case breadcrumb links now point to the canonical directory root. The approved visual layout, heading and professional title are intact. |
| Verified and fixed | `404.html` | Added a lightweight, branded error document with `noindex`, working root-relative assets and links to Home, Portfolio and Contact. The local nested-path test models Pages error delivery. Live verification requires release. [GitHub Pages custom 404 documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-custom-404-page-for-your-github-pages-site) |
| Verified and fixed | `assets/img/testimonials/le_studio_badge.jpeg` | Restored the existing public asset path for compatibility. |
| Verified and fixed | `README.md`, `SEO_GEO_PRODUCTION_READINESS.md` | Recorded the production URL, migration assumptions, QA and approval checklist. |
| Verified and already correct | `robots.txt`, `sitemap.xml`, shared CSS and scripts | Existing values cover the intended root site. Sitemap dates match the Git dates for the current HTML. The error document is excluded. |

## Page-by-page search audit

All nine canonical pages passed the static checks for one meaningful H1, ordered headings, unique descriptions and titles, self-referencing HTTPS canonical URLs, absolute Open Graph and X previews, English language, image alternative-text attributes and dimensions, and crawlable linking. The nine pages are reachable from Home, and the sitemap matches them exactly. This is branch-local evidence.

| Page | Classification and verified content |
| --- | --- |
| Home · `/` | Verified and already correct. Exact professional title and approved H1, selected projects, Experience and Contact links, landscape network social preview. |
| About · `/about.html` | Verified and already correct. Portrait, professional background, measurement and technical context, testimonials and profile markup. |
| Experience · `/resume.html` | Verified and already correct. Career, qualifications and contextual links to the two cases. |
| Expertise & Skills · `/services.html` | Verified and already correct. Four capabilities, grouped tool labels and related case links. |
| Portfolio · `/portfolio.html` | Verified and already correct. Distinct case overview and links to GIROTTI and AEROSUS. |
| GIROTTI · `/girotti.html` | Verified and already correct. International e-commerce case summary, localized campaign contribution, product groupings and reporting context. |
| AEROSUS · `/aerosus.html` | Verified and already correct. OEM Search, feed diagnostics and market preparation with contribution boundaries. |
| Resources · `/resources.html` | Verified and already correct. Practical notes and official references, with a related case link and visible YouTube fallback. Actual playback is unconfirmed. |
| Contact · `/contact.html` | Verified and already correct. Descriptive title, visible contact methods and accessible form. Live delivery was not tested during this pass. |

The verified `WebSite`, `ProfilePage`/`Person`, and two `WebPage`/`BreadcrumbList` graphs are unchanged. Schema.org Validator reported zero errors and warnings on all four graph-bearing pages in the preceding SEO review. Google Rich Results Test code submissions recognized one valid profile and a valid breadcrumb item on each case. The person ID, actual LinkedIn URL, title and expertise remain the supported identity signals. Case summaries and links connect that positioning to specific documented work. [Structured-data tests and details](SEO_GEO_IMPLEMENTATION_REVIEW.md)

The `robots.txt` rules allow Googlebot, Bingbot, OAI-SearchBot and PerplexityBot to access the canonical pages and rendering assets. GPTBot retains the existing wildcard permission. Changes to training crawler policy need an owner decision. Search and answer systems determine their own indexing and citation choices.

## Local quality and remaining validation

- **Verified and already correct:** 134 internal links and fragments and 54 local references. Chromium covered all nine pages at 320, 390, 768, 1440 and 1920 px, including image decoding, local fonts, navigation, horizontal overflow, reduced motion and browser errors. Axe checks covered all nine pages at 390 and 1440 px. Contact result handling was tested with intercepted requests.
- **Verified and fixed:** A local HTTP test of a nested missing URL returned 404 with the new fallback document. The document stayed within the viewport and loaded its assets at 320 and 1440 px. The Portfolio recovery link and automated accessibility checks passed at both widths.
- **Measured locally:** On the current candidate, Lighthouse 13.8.0 and headless Chromium reported Home LCP of 257 ms desktop and 1,037 ms simulated mobile. CLS was 0.002 and 0.001, and Total Blocking Time was 0 ms and 10 ms respectively. Both runs scored 100 in performance, accessibility and SEO. Lighthouse navigation audits do not measure INP. The preceding SEO revision's small interaction samples measured 152 ms desktop and 72 ms simulated mobile. These are lab data. [Prior interaction setup](SEO_GEO_IMPLEMENTATION_REVIEW.md#performance-lab)
- **Not tested:** Field Core Web Vitals, real YouTube playback, production Contact delivery, manual screen-reader testing, Search Console indexing, inbound links and AI citations. Case evidence and social images remain limited to the approved material already recorded.
- **Requires deployment access or approval:** Live HTTP and cache checks for the candidate, including the GitHub Pages 404 response, sitemap/robots delivery, and the Search Console and Bing verification and submission steps.

## Launch checklist and approval gate

1. **Owner review.** Review PR #1 and the ZIP. Confirm the domain root as the only production target, the current content, and any verification instructions or indexed URL exports. Explicitly approve both merging the exact PR head and the GitHub Pages publication that follows from the existing `main` source.
2. **Before an approved merge.** Confirm the PR head is the reviewed revision, that the base and Pages source are unchanged, and that `e74677afcd84eebefce56df97ffafe0c869529cb` is available as the rollback reference. Reconcile any owner-supplied backlink or indexed URL that is absent from the candidate.
3. **After an approved merge.** Wait for the Pages build for the resulting `main` commit to succeed. Check the nine HTTPS pages, existing legacy paths, `/index.html`, an unknown nested path with HTTP 404, assets, both case links, Contact and the production robots and sitemap. If the deployment fails or presents a blocking issue, retain the previous revision as the rollback target and obtain approval to revert the PR through Git history.
4. **After HTTPS smoke checks.** Verify Search Console and Bing only with owner-issued files or tags. Submit the production sitemap, inspect representative URLs and monitor selected canonicals, 404 reports, performance and crawler access. Check any external links to obsolete paths before deciding whether further migration work is needed. [Verification setup](SEO_GEO_IMPLEMENTATION_REVIEW.md#p1-after-release-with-owner-approval)
