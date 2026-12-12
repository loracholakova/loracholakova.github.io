# SEO, GEO and AI search visibility review

- Working branch `portfolio-redesign-2026`
- Tested website commit `8843c1eea39ca61d4d7d7d49ab7b64ee9490a719`. The next commit adds this report.
- [Pull Request #1](https://github.com/loracholakova/loracholakova.github.io/pull/1)

## Changes and files

| Files | Implementation |
| --- | --- |
| `index.html` | Keeps the confirmed professional title in the page and metadata. The description includes international paid media, product data, measurement and AI-assisted workflows. Adds a `WebSite` node referencing the portfolio owner. |
| `about.html` | Describes the professional background, measurement, Computer Science and AI-assisted workflows. Adds `ProfilePage` with the owner as its `Person` main entity. |
| `resume.html`, `services.html` | Align titles and descriptions with professional experience and expertise. Expertise adds links from its existing capability cards to the two related cases. Experience keeps its existing case links. |
| `portfolio.html`, `girotti.html`, `aerosus.html` | Describes the case-study topics in unique metadata. The two cases add concise summaries of context, contribution and deliverables, visible breadcrumbs, and related expertise links. Their existing sections and evidence boundaries remain in place. |
| `resources.html`, `contact.html` | Refines the practical resources and contact metadata. Resources connects Merchant Center and GA4 references to the situations in which they are used and links to the AEROSUS diagnostics. |
| `assets/css/style.css` | Adds styling to the visible case breadcrumbs with the existing palette and focus styles. |
| `sitemap.xml` | Retains the nine absolute HTTPS canonicals and adds `lastmod` dates from each HTML file’s last content commit. The current dates derive from `d054548`. Refresh any changed page’s entry on later significant updates. |
| `SEO_GEO_IMPLEMENTATION_REVIEW.md` | Records this implementation, evidence from testing and next steps for verification and monitoring. |

All nine pages have matching page-level Open Graph and X titles, descriptions and preview images. Home uses `summary_large_image` with the approved 1200 × 630 network artwork. Other pages use `summary` with the existing portrait preview. The case studies have no approved project-specific social images available. The homepage network and About portrait load eagerly in the document. Below-the-fold platform icons and the Resources embed use lazy loading.

## Structured data and validation

The shared entity ID is `https://loracholakova.github.io/#lora-cholakova`. The About page defines the name, approved portrait, exact job title, visible topics and LinkedIn profile already listed on the site. A distinct public GitHub profile was not listed in the existing pages, so the published entity references only LinkedIn. The two case pages use `WebPage` with the shared author ID and `BreadcrumbList` matching their visible Home → Portfolio → case hierarchy.

| Page | Schema.org Validator | Google Rich Results Test |
| --- | --- | --- |
| Home | `WebSite`, 0 errors and 0 warnings | Website identity checked with Schema.org Validator. |
| About | `ProfilePage` and `Person`, 0 errors and 0 warnings | One valid profile item. [Google result](https://search.google.com/test/rich-results/result?id=enw1JQRXXOTziFN0AOYVNg) |
| GIROTTI | `WebPage` and `BreadcrumbList`, 0 errors and 0 warnings | One valid breadcrumb item. [Google result](https://search.google.com/test/rich-results/result?id=3CUhC891a7nHie2L62KA5Q) |
| AEROSUS | `WebPage` and `BreadcrumbList`, 0 errors and 0 warnings | One valid breadcrumb item. [Google result](https://search.google.com/test/rich-results/result?id=hHURmky_lCLwB2S2BiKNiA) |

Both validators received the branch HTML as code. Google reported rich-result eligibility for the detected items. Indexing and the eventual appearance of enhancements require post-publication checks.

## Crawling and privacy

`robots.txt` retains its wildcard `Allow: /` and its sitemap declaration. A rules parser confirmed access to the nine pages and their rendering assets for Googlebot, Bingbot, OAI-SearchBot and PerplexityBot. The existing wildcard permission also allows GPTBot. OAI-SearchBot is a search crawler, and GPTBot can collect content for model training under a separate policy. A change to that training policy needs an owner decision. [OpenAI crawler documentation](https://developers.openai.com/api/docs/bots) · [Perplexity crawler documentation](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)

The nine canonical pages are reachable through HTML links from Home. Static and local HTTP checks found no `noindex`, blocked rendering assets, duplicate canonical targets or orphan pages. The branch retains its existing analytics-free implementation, third-party YouTube embed and Formspree contact form. Any future analytics integration requires owner approval.

## Confirmed quality checks

- Validated HTML on all nine pages and parsed the shared CSS and scripts. Confirmed one nonempty H1 per page, heading order, English language, a primary landmark, image alt attributes and dimensions, and unique titles and descriptions. Verified canonical URLs against the sitemap and social metadata against the actual image dimensions.
- Checked 134 internal links and fragments and 54 local references. No broken internal links or missing referenced local assets were found. Nineteen of 21 external links and embeds returned HTTP 200. LinkedIn restricted the automated check and the environment blocked the direct YouTube watch URL.
- Rendered all nine pages at 320, 390, 768, 1440 and 1920 px in Chromium. Checked image decoding, local fonts, horizontal overflow, active navigation, and primary navigation and button target sizes. Axe checks passed at 390 and 1440 px. Also exercised Escape in the mobile menu, case navigation, the Experience disclosures, reduced motion and intercepted Contact validation/error/success states.
- Tested the Resources iframe over local HTTP at 390 px. The displayed frame kept its 16:9 ratio, lazy loading, visible fallback link and `strict-origin-when-cross-origin` referrer policy. The default browser run encountered a certificate error. In a separate diagnostic context the player loaded, but the media host tunnel failed and playback stayed at 0:00. [YouTube embedded player requirements](https://developers.google.com/youtube/terms/required-minimum-functionality)
- Confirmed the approved professional title, homepage hero and tool inventory. No SQL skill label or AI showcase was introduced.

### Performance lab

Lighthouse 13.8.0 with headless Chromium 156 on local HTTP, one navigation per preset with Lighthouse’s simulated throttling. Both Home runs scored 100 in the performance, accessibility and SEO categories. A separate local interaction run used `web-vitals` 6.2.3. Desktop exercised Selected Work and keyboard navigation. At 390 px with 4× CPU slowdown, simulated mobile exercised menu open and close and the work link.

| Home test | LCP | CLS | Total Blocking Time | Sample interaction INP |
| --- | ---: | ---: | ---: | ---: |
| Desktop | 269 ms | 0.002 | 0 ms | 152 ms across two interactions |
| Simulated mobile | 1,125 ms | 0.001 | 17 ms | 72 ms across three interactions |

The measured samples were within the requested thresholds. The interaction runs cover a small set of workflows, and field measurements remain unavailable. Lighthouse’s navigation audits do not measure INP.

## P1 after release, with owner approval

1. Verify the HTTPS URL-prefix property in Google Search Console. Add the owner-provided `google-site-verification` meta element in `index.html`’s `<head>`, or place Google’s verification HTML file at the repository root with its issued filename. For Bing, use the owner-provided `msvalidate.01` meta element in the same `<head>`, or the issued `BingSiteAuth.xml` in the root. Follow the properties’ verification instructions and keep the issued files or tags available for re-verification. [Google verification methods](https://support.google.com/webmasters/answer/9008080?hl=en) · [Bing verification methods](https://www.bing.com/webmasters/help/add-and-verify-site-12184f8b)
2. Submit the production `sitemap.xml` in both consoles. Inspect Home, About, Expertise, Portfolio and both cases for crawl status, indexing and selected canonical. Check representative pages and video playback in a regular browser on the deployed HTTPS origin after approval.
3. In Google Search Console, monitor Page indexing and page and query performance. When the property has Generative AI performance reporting, review impressions, clicks, CTR, query groups and impression share where the metric is available. Label any CTR derived from clicks and impressions within the same filter and period. [Google AI optimization guidance](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
4. In Bing Webmaster Tools, review indexed URLs, crawl errors and sitemap status. In AI Performance, review citations, cited pages and grounding queries where reported. Use Topics Portfolio if it is available for the property.

## P2 and remaining checks

- IndexNow remains optional for this small static portfolio. Start with sitemap discovery. If timely Bing notification becomes useful, obtain an ownership key, place its verification file at the prescribed URL and submit changed URLs after publication through a release step. [IndexNow documentation](https://www.indexnow.org/documentation)
- Obtain owner approval before adding verification tokens, analytics, a different crawler policy, a new public profile URL or project artifacts. Project-specific social images could be added when actual approved imagery becomes available.
- Production search visibility, indexing, field Core Web Vitals, live Formspree delivery and a manual screen-reader audit were outside these local checks. The production site continues to serve `main` while this pull request is under review.
