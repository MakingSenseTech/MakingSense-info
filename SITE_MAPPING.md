# SITE_MAPPING

> **Audience: AI agents updating this repo.** This file maps the public makingsense.com site to its mirrored markdown counterparts in this repository. Use it to find which file to update when a website page changes, and to maintain consistency across runs.

## Conventions

- **Source-of-truth.** Every doc has a `Source:` link in its first lines pointing to the source URL. Do not remove this line; update its URL only if the live page moves.
- **Image policy.** Decorative images, hero/background images, contact CTA images, and "people working" shots are **stripped**. The repo retains only:
  - `assets/logo.svg` — brand mark used in `README.md` (source: `https://makingsense.com/assets/svgs/logo.svg`).
  - `assets/favicon.png` — site favicon.
  - `assets/case-studies/<client>.{webp,svg,png}` — one per case study where a client logo could be located.
- **External links.** Blog, careers/jobs portal, HubSpot meeting scheduler, and PDF resources stay as external links. Do not mirror them as repo files.
- **Excluded from mirror.** Blog, Privacy Policy, Terms of Use, 404 page, contact form fields, and the M&A ebook PDF (linked from README, not mirrored).
- **Rendering notes.** The header JS still references `services.html` and `industries.html`, both HTTP 404 — ignore them. Header, footer, and the home-page testimonials slider are rendered client-side (`/js/components/header.js`, `/js/components/footer.js`, `/js/modules/request-quotes.js`). Nav structure comes from `header.js`; testimonials come from `https://makingsense.com/blog/api/get-quotes` (JSON). FAQ accordions and some card sections are hidden in static text extraction — check the raw HTML. Industry-page FAQs are rendered from `/js/page/<page>.js`.
- **Last sync.** 2026-09-08.

## Site navigation (as of last sync)

- **Company:** About Us · How We Work · Careers
- **Services:** Tech Advisory Services · Intelligent Workflow Automation · Agentic AI Solutions · AI Adoption and Enablement · Custom Software Development · Legacy System Modernization · Private Equity Partners · Tech Due Diligence (footer also lists Discovery Services and Cloud & Scalable Architectures)
- **Industries:** Healthcare · Legal · Fintech · Agtech · Security · Animaltech
- **Case Studies:** All · Vetsource · Esquire · VAS · Auto Approve · CCI Puesto de Bolsa · Hanwha · Viallion Tech · Opya · EnforceNet · Remote Legal · Doppler
- **Other:** Blog · Contact Us

## Page mapping

| Source URL | Repo path | Type | Status | Notes |
|---|---|---|---|---|
| https://makingsense.com/ | `README.md` | home | mirrored | Adapted as repo landing; full content lives in README. Testimonials pulled from the quotes API. |
| https://makingsense.com/about-us.html | `docs/about.md` | top-level | mirrored | |
| https://makingsense.com/how-we-work.html | `docs/how-we-work.md` | top-level | mirrored | Added 2026-09. Framework, engagement models, UX approach. |
| https://makingsense.com/careers.html | `docs/careers.md` | top-level | mirrored | External jobs portal linked at top: https://makingsense.hiringroom.com/jobs |
| https://makingsense.com/contact-us.html | `docs/contact.md` | top-level | mirrored | Contact form fields stripped; scheduling link kept: https://meetings.hubspot.com/marcelo-spezia |
| https://makingsense.com/technology-advisory.html | `docs/services/technology-advisory/index.md` | service-index | mirrored | Service list restructured 2026-09 (see nav above). |
| https://makingsense.com/technology-advisory/intelligent-workflow-automation.html | `docs/services/technology-advisory/intelligent-workflow-automation.md` | service | mirrored | Added 2026-09. |
| https://makingsense.com/technology-advisory/agentic-ai-solutions.html | `docs/services/technology-advisory/agentic-ai-solutions.md` | service | mirrored | Added 2026-09. |
| https://makingsense.com/technology-advisory/ai-adoption-enablement.html | `docs/services/technology-advisory/ai-adoption-enablement.md` | service | mirrored | Added 2026-09. |
| https://makingsense.com/technology-advisory/custom-software-development.html | `docs/services/technology-advisory/custom-software-development.md` | service | mirrored | Former `qa-consulting-services.html` now redirects here. |
| https://makingsense.com/technology-advisory/legacy-system-modernization.html | `docs/services/technology-advisory/legacy-system-modernization.md` | service | mirrored | |
| https://makingsense.com/technology-advisory/discovery.html | `docs/services/technology-advisory/discovery.md` | service | mirrored | Added 2026-09. Footer-only nav entry. |
| https://makingsense.com/technology-advisory/cloud-scalable-architectures.html | `docs/services/technology-advisory/cloud-scalable-architectures.md` | service | mirrored | Footer-only nav entry. |
| https://makingsense.com/technology-advisory/tech-due-diligence.html | `docs/services/technology-advisory/tech-due-diligence.md` | service | mirrored | |
| https://makingsense.com/private-equity-consulting-services.html | `docs/services/private-equity.md` | service | mirrored | Added 2026-09. Former `m-a-value-creation-ebook.html` now redirects here. |
| https://makingsense.com/digital-transformation-consulting.html | — | service-index | **removed** | 301 → `technology-advisory.html` since 2026-09. File deleted; industry docs link straight back to README. |
| https://makingsense.com/digital-transformation-consulting/healthcare.html | `docs/services/digital-transformation/healthcare.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/legal.html | `docs/services/digital-transformation/legal.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/fintech.html | `docs/services/digital-transformation/fintech.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/agtech.html | `docs/services/digital-transformation/agtech.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/security.html | `docs/services/digital-transformation/security.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/animaltech.html | `docs/services/digital-transformation/animaltech.md` | industry | mirrored | |
| https://makingsense.com/case-studies.html | `docs/case-studies/index.md` | case-index | mirrored | 11 cases as of 2026-09. |
| https://makingsense.com/case-vetsource.html | `docs/case-studies/vetsource.md` | case | mirrored | Logo: `assets/case-studies/vetsource.webp` |
| https://makingsense.com/case-esquire.html | `docs/case-studies/esquire.md` | case | mirrored | Logo: `assets/case-studies/esquire.webp` |
| https://makingsense.com/case-vas.html | `docs/case-studies/vas.md` | case | mirrored | Logo: `assets/case-studies/vas.webp` |
| https://makingsense.com/case-auto-approve.html | `docs/case-studies/auto-approve.md` | case | mirrored | Logo: `assets/case-studies/autoapprove.webp` |
| https://makingsense.com/case-cci-puesto-de-bolsa.html | `docs/case-studies/cci-puesto-de-bolsa.md` | case | mirrored | Logo: `assets/case-studies/cci-puesto-de-bolsa.svg` |
| https://makingsense.com/case-hanwha.html | `docs/case-studies/hanwha.md` | case | mirrored | Logo: `assets/case-studies/hanwha.webp` |
| https://makingsense.com/case-viallion.html | `docs/case-studies/viallion.md` | case | mirrored | Logo: `assets/case-studies/viallion.svg` (from `assets/images/logos/gallery-updated/logo-viallion.svg`) |
| https://makingsense.com/case-opya.html | `docs/case-studies/opya.md` | case | mirrored | Logo: `assets/case-studies/opya.webp` |
| https://makingsense.com/case-enforcenet.html | `docs/case-studies/enforcenet.md` | case | mirrored | Logo: `assets/case-studies/enforcenet.webp` |
| https://makingsense.com/case-remote-legal.html | `docs/case-studies/remote-legal.md` | case | mirrored | Logo: `assets/case-studies/remote-legal.webp` |
| https://makingsense.com/case-doppler.html | `docs/case-studies/doppler.md` | case | mirrored | Added 2026-09. Logo: `assets/case-studies/doppler.png` |
| https://makingsense.com/technology-advisory/ai-data-strategy.html | — | service | **removed** | 301 → `technology-advisory.html`. File deleted 2026-09. |
| https://makingsense.com/technology-advisory/innovation-emerging-tech.html | — | service | **removed** | 301 → `technology-advisory.html`. File deleted 2026-09. |
| https://makingsense.com/technology-advisory/qa-consulting-services.html | — | service | **removed** | 301 → `custom-software-development.html`. File deleted 2026-09. |
| https://makingsense.com/technology-advisory/ux-product-design.html | — | service | **removed** | 301 → `how-we-work.html`. File deleted 2026-09; UX content now lives in `docs/how-we-work.md`. |
| https://makingsense.com/service-idea.html | — | engagement | **removed** | 301 → `technology-advisory.html`. File deleted 2026-09. Engagement models now described in `docs/how-we-work.md`. |
| https://makingsense.com/service-growth.html | — | engagement | **removed** | 301 → `technology-advisory.html`. File deleted 2026-09. |
| https://makingsense.com/service-team.html | — | engagement | **removed** | HTTP 404. File deleted 2026-09. |
| https://makingsense.com/uplift.html | — | service | **removed** | 301 → `technology-advisory.html`. File deleted 2026-09. |
| https://makingsense.com/m-a-value-creation-ebook.html | — | resource | **removed** | 301 → `private-equity-consulting-services.html`. File deleted 2026-09; the PDF itself is still live and linked from README. |
| https://makingsense.com/private-equity-consulting.html | — | service | **removed** | HTTP 404 (since before 2026-04). Superseded by `private-equity-consulting-services.html`. |
| https://makingsense.com/assets/dwn/ebook.pdf | — | external | linked | M&A Value Creation ebook; linked from README Resources. |
| https://makingsense.com/blog/ | — | external | excluded | Out of scope; linked from README only. |
| https://makingsense.com/assets/dwn/Privacy-Policy.pdf | — | external | excluded | Out of scope. |
| https://makingsense.com/assets/dwn/Terms-of-Use.pdf | — | external | excluded | Out of scope. |
| https://makingsense.com/assets/dwn/industries/*.pdf | — | external | linked | Industry one-pagers / case PDFs (URUS, Vetsource International, LexisNexis, Helix, CIOX) linked from the industry docs. |
| https://makingsense.hiringroom.com/jobs | — | external | linked | Linked from `docs/careers.md` and `README.md`. |
| https://meetings.hubspot.com/marcelo-spezia | — | external | linked | "Schedule a meeting" / "Book a meeting" CTA; linked from `docs/contact.md` and used by the PE page widget. |

## Update procedure (for AI agents)

1. Pull the live sitemap: `https://makingsense.com/sitemap.xml`. Diff against the **Source URL** column above. New URLs → add a row, fetch the page, create a new `.md` under the appropriate folder following the existing structure. Removed URLs → check the HTTP status (`curl -sIL`); if 404 or redirected away, mark `status` as **removed**, delete the local copy, and remove links to it from README and other docs.
2. Also diff the nav in `/js/components/header.js` and `/js/components/footer.js`; some pages (e.g. Discovery, Cloud & Scalable Architectures) appear only in the footer and not in the sitemap ordering.
3. For each mirrored page, refetch the source URL and reconcile content. Preserve the `Source:` line and the bottom-of-page navigation links (`[← All …](index.md) · [Back to README](../../README.md)`; industry docs have only the README link since their live index was removed). Check the raw HTML for FAQ accordions and card grids that plain-text extraction drops.
4. Refresh home-page testimonials in README from `https://makingsense.com/blog/api/get-quotes`.
5. When client logos are missing for a case study, try the paths referenced on `case-studies.html` first, then `assets/images/logos/gallery-updated/<slug>.webp`, `assets/images/pages/our-work/webp/Logo.<Slug>.webp`, or `assets/svgs/<slug>.svg`.
6. Skip blog, privacy, and terms — they are intentionally excluded.
7. Update **Last sync** and the **Site navigation** block at the top of this file.

## Style rules

- Strip nav, footer, cookie banners, scripts, CTA buttons, "Related posts" placeholders, and contact-form fields from all converted pages.
- Convert images to either `*[Image: alt-text]*` (when stripping and the alt text carries meaning) or to a real `![alt](relative/path)` reference if the asset is mirrored under `assets/`.
- Preserve testimonials as Markdown blockquotes with author attribution on the next line (`> "quote"` then `> — **Name**, Role at Company`).
- Preserve metric callouts as bulleted lists or short tables.
- Render FAQs as `### Question` + answer paragraphs under `## Frequently asked questions`.
- Keep external links absolute (`https://...`); intra-repo links relative.
