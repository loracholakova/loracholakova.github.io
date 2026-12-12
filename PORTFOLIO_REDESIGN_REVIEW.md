# Evidence-led portfolio redesign review

- Working branch `portfolio-redesign-2026`
- Latest website implementation commit `1566d45b7dd8f318b5c9af99c72e1bcc7d1c7e9b`. The following commit adds this review report.
- [Pull Request #1](https://github.com/loracholakova/loracholakova.github.io/pull/1)

## Changes by page

| Page | Changes |
| --- | --- |
| Home (`index.html`) | New positioning and calls to action, followed by Professional Focus, GIROTTI and AEROSUS, four expertise pillars, ten tools, a previously published colleague quote, and the contact CTA. The existing network artwork responds to desktop cursor movement. |
| Portfolio (`portfolio.html`) | Featured cards identify the business context, contribution and work delivered. Earlier projects retain their expandable summaries and existing project marks. |
| GIROTTI (`girotti.html`) | Added business context and a contribution summary. Identified shared measurement work, completed deliverables, and product video and feed research separately. |
| AEROSUS (`aerosus.html`) | Added business context and a contribution summary. Clarified OEM Search development, collaborative diagnostics, market preparation and follow-up opportunities. |
| About (`about.html`) | Connected performance marketing, e-commerce, measurement, Computer Science, web systems and AI-assisted work. Preserved the portrait and existing testimonials. |
| Experience (`resume.html`) | Tightened the current-role summary and linked the two case studies as related work. Preserved chronological roles, dates, education and qualifications. |
| Expertise & Skills (`services.html`) | Organized capabilities around four business functions, including the five AI competencies. Placed the full platform library after the capability sections. All ten Home tools use the same icon files and HTML labels as this page. |
| Resources (`resources.html`) and Contact (`contact.html`) | Applied the common navigation order and accessible current-page markers. Preserved the resource content and existing Formspree integration. |

## Evidence and open items

- The case studies use documented work and qualitative deliverables. Both workflow diagrams are labeled as conceptual illustrations. The Home testimonial reuses a sentence and attribution from the existing About page, which was checked against the previously published portfolio.
- Confirm any future client artifacts for public use and provide a measurement definition, period, context and source for each proposed performance claim. The materials available for this review did not include approved dashboard fragments or attributable numerical results.
- The AEROSUS case describes investigated product-data issues and prepared campaign work. Confirm any specific fixes or launches before stating that they were completed. The GIROTTI product-video and enhanced-feed items are documented as research and recommendations.
- Earlier project entries have the summaries available in the existing portfolio. Additional deliverables and standalone case studies would require source material.
- Existing copies of the Le Studio badge at `assets/img/le_studio_badge.jpeg` and `assets/img/testimonials/le_studio_badge.jpeg` are byte-identical. The Experience page references the former. Platform tiles use shared asset paths.
- Pending owner review includes the website and any future merge or publication. LinkedIn profile access and YouTube playback were not independently verified in Chromium. Contact form results were simulated locally. The owner previously confirmed real delivery via Formspree.

## Verification

- Validated all nine HTML files, the shared CSS and both JavaScript files. Checked nine unique titles, descriptions and canonical routes against the sitemap, with a matching sitemap directive in `robots.txt`.
- Checked 127 internal links and fragments and 54 local file references. No broken internal links or missing referenced local assets were found.
- Rendered all nine pages at 320, 390, 768, 1440 and 1920 px in Chromium. Checked horizontal overflow, image decoding, local fonts, navigation state and target sizes. Automated axe checks passed at 390 and 1440 px. Manual assistive-technology testing and a full WCAG conformance audit remain open.
- Exercised the mobile menu, AI section navigation, Experience disclosures, both case-study links and simulated contact validation, error and success responses. Confirmed the mobile navigation fallback with JavaScript disabled and checked that reduced motion and mobile widths disable the cursor effect.
- Fixed a measured layout shift that occurred when the mobile navigation initialized. The shared deferred script completes menu setup before first render in browsers supporting `blocking="render"`.

### Local performance samples

Cold-cache Chromium over local HTTP, one run per page and profile. Mobile simulated 150 ms latency, 1.6 Mbps download and 4× CPU slowdown. These are first-load lab samples. Field LCP, INP and CLS require real-user data. INP was not measured in this run.

| Page | Desktop LCP | Desktop CLS | Mobile LCP | Mobile CLS |
| --- | ---: | ---: | ---: | ---: |
| Home | 372 ms | 0.000 | 840 ms | 0.001 |
| Portfolio | 180 ms | 0.000 | 768 ms | 0.001 |
| GIROTTI | 176 ms | 0.001 | 776 ms | 0.001 |
| AEROSUS | 180 ms | 0.001 | 768 ms | 0.001 |

## Review locally

Extract the ZIP, run `python3 -m http.server 4173` in the extracted folder and open <http://localhost:4173/>. Start with Home and follow the two case-study links in Selected Work. The snapshot includes the tracked images, fonts, styles, scripts and earlier review captures. The HTML pages are the current site at the PR head.
