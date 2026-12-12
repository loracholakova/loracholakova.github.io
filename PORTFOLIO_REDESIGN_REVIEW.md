# Final portfolio refinement review

- Working branch `portfolio-redesign-2026`
- Latest website implementation commit `648e5c2fd67a9e3fe89a9f7f2ab98c8a72cc5114`. The next commit records this review report.
- [Pull Request #1](https://github.com/loracholakova/loracholakova.github.io/pull/1)

## Changes and modified files

| Files | Final refinements |
| --- | --- |
| `index.html`, `about.html` | Added **Performance Marketing & E-commerce Expert** above the Home H1 and to relevant page and Open Graph metadata. About uses the same title. Tightened the two Selected Work summaries. The approved hero, headline, CTA destinations, section order and About portrait remain in place. |
| `girotti.html`, `aerosus.html` | Sharpened the challenges, individual work, team collaboration and concrete deliverables. Revised both conceptual workflows and their captions to explain the decisions they illustrate. Replaced GIROTTI SQL references with the documented contribution to campaign analysis and reporting initiatives using BigQuery and Looker Studio. |
| `resume.html`, `resources.html` | Updated the reporting descriptions to reflect documented contributions. Resources retains its public BigQuery reference and explains how matching multiple report rows can inflate totals. |
| `services.html`, `assets/css/style.css` | Grouped the six most relevant campaign, measurement and product-data tools first. Grouped the other platforms by work area in quieter panels. Retained all 21 Tools entries, all ten Home entries and the approved icon files. Refined the hero title and numbered case workflow layouts. |
| `.github/previews/` | Captured Home, About, Experience, Expertise & Skills, GIROTTI and AEROSUS at 1440 px and 390 px from the final implementation. The GIROTTI files use the `case-study-` prefix. Other, previously pinned screenshots are historical. |
| `PORTFOLIO_REDESIGN_REVIEW.md` | Recorded the final changes, asset decisions, QA and remaining evidence gaps. |

## Asset cleanup

Checked active HTML, CSS and JavaScript references and compared image contents. Removed the following unreferenced items.

- Nine superseded generated icons under `assets/images/platforms/`: `asana.png`, `css.png`, `googleads.png`, `googlebigquery.png`, `googletagmanager.png`, `html5.png`, `jira.png`, `prestashop.png` and `wordpress.png`. Both pages still use their approved equivalents under `assets/img/platforms/`.
- The unused `assets/img/platforms/sql.jpeg` tile image.
- The byte-identical copy at `assets/img/testimonials/le_studio_badge.jpeg`. Experience still links to `assets/img/le_studio_badge.jpeg`.

No byte-identical image files remain across `assets/img/` and `assets/images/`. Retained original portraits, marks, project images, legacy vendor files and archived source material. The generic legacy diagram was reviewed and remains archived.

## Evidence gaps and outstanding review

- The accessible source material contains no project-specific internal screenshots or dashboard fragments with confirmed clearance for public use. Both workflows are explicitly labeled conceptual. Future additions could include an approved anonymized GIROTTI catalog selection or reporting view and an approved AEROSUS part-number Search structure or product-feed diagnostic example.
- The cases describe completed work without publishing quantitative performance claims. Confirm any proposed metrics with their definition, period, context and source. Specific AEROSUS launch completions or feed fixes would need confirmation. GIROTTI product-video and enhanced-feed items remain research and recommendations.
- LinkedIn profile access and real YouTube playback were not independently verified in Chromium. The resource layout was checked with the external video frame stubbed. The current review used simulated Formspree responses and sent no live messages. The owner previously confirmed real delivery.
- Manual assistive-technology testing and field Core Web Vitals, including INP, are still outstanding.

## Confirmed tests

- Validated all nine HTML files, shared CSS and both JavaScript files. Confirmed nine unique titles, descriptions and Open Graph entries, and matching canonicals, sitemap and robots directive.
- Verified 127 internal links and fragments and 54 local file references. No broken internal links or missing referenced local images were found.
- Rendered all nine pages in Chromium at 320, 390, 768, 1440 and 1920 px. Checked image decoding, local fonts, horizontal overflow, current navigation states, target sizes and browser errors. Checked tool-label fit at those widths and at 865 px.
- Automated axe checks passed at 390 and 1440 px. Verified visible keyboard focus, mobile menu activation and Escape, case links, Experience disclosures and the Home link to the AI section.
- Confirmed the exact Home title, H1 and CTA destinations, all 21 retained tools, all ten shared icon paths and the absence of the SQL skill label in rendered site content. Verified desktop cursor response, reduced-motion behavior and mobile motion settings.
- Exercised the contact form’s validation, provider error and success responses with intercepted requests.

### Local performance samples

First-load Chromium samples on local HTTP with cache disabled. Simulated mobile used 150 ms latency, 1.6 Mbps download and 4× CPU slowdown. These readings describe the lab runs.

| Page | Desktop LCP | Desktop CLS | Mobile LCP | Mobile CLS |
| --- | ---: | ---: | ---: | ---: |
| Home | 424 ms | 0.000 | 872 ms | 0.020 |
| Portfolio | 280 ms | 0.000 | 776 ms | 0.001 |
| GIROTTI | 208 ms | 0.001 | 760 ms | 0.001 |
| AEROSUS | 176 ms | 0.001 | 784 ms | 0.001 |

## Local review

Extract the ZIP, run `python3 -m http.server 4173` in the extracted folder and open <http://localhost:4173/>. Start at Home to review the title and both Selected Work cards. The ZIP preserves the branch directory structure, all nine pages, current assets, and the review captures.
