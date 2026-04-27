# SITE_MAPPING

> **Audience: AI agents updating this repo.** This file maps the public makingsense.com site to its mirrored markdown counterparts in this repository. Use it to find which file to update when a website page changes, and to maintain consistency across runs.

## Conventions

- **Source-of-truth.** Every doc has a `Source:` link in its first lines pointing to the source URL. Do not remove this line; update its URL only if the live page moves.
- **Image policy.** Decorative images, hero/background images, contact CTA images, and "people working" shots are **stripped**. The repo retains only:
  - `assets/favicon.png` — used as brand mark in `README.md` (canonical logo not yet located; see local 404-REPORT.md).
  - `assets/case-studies/<client>.{webp,svg}` — one per case study where a client logo could be located.
- **External links.** Blog, careers/jobs portal, and PDF resources stay as external links. Do not mirror them as repo files.
- **Excluded from mirror.** Blog, Privacy Policy, Terms of Use, 404 page, contact form fields, and the M&A ebook PDF (linked, not mirrored).
- **Engagement pages.** `service-idea`, `service-growth`, `service-team` are mirrored under `docs/services/` with the prefix `engagement-` (e.g. `engagement-idea.md`).
- **Last sync.** 2026-04-27.

## Page mapping

| Source URL | Repo path | Type | Status | Notes |
|---|---|---|---|---|
| https://makingsense.com/ | `README.md` | home | mirrored | Adapted as repo landing; full content lives in README. |
| https://makingsense.com/about-us.html | `docs/about.md` | top-level | mirrored | |
| https://makingsense.com/careers.html | `docs/careers.md` | top-level | mirrored | External jobs portal linked at top: https://makingsense.hiringroom.com/jobs |
| https://makingsense.com/contact-us.html | `docs/contact.md` | top-level | mirrored | Contact form fields stripped; form URL kept as link. |
| https://makingsense.com/uplift.html | `docs/services/uplift.md` | service | mirrored | Pre-built platforms; PDFs linked externally. |
| https://makingsense.com/m-a-value-creation-ebook.html | `docs/resources/m-a-ebook.md` | resource | mirrored | Landing page; PDF linked: https://makingsense.com/assets/dwn/ebook.pdf |
| https://makingsense.com/technology-advisory.html | `docs/services/technology-advisory/index.md` | service-index | mirrored | |
| https://makingsense.com/technology-advisory/ai-data-strategy.html | `docs/services/technology-advisory/ai-data-strategy.md` | service | mirrored | |
| https://makingsense.com/technology-advisory/cloud-scalable-architectures.html | `docs/services/technology-advisory/cloud-scalable-architectures.md` | service | mirrored | |
| https://makingsense.com/technology-advisory/custom-software-development.html | `docs/services/technology-advisory/custom-software-development.md` | service | mirrored | |
| https://makingsense.com/technology-advisory/innovation-emerging-tech.html | `docs/services/technology-advisory/innovation-emerging-tech.md` | service | mirrored | |
| https://makingsense.com/technology-advisory/legacy-system-modernization.html | `docs/services/technology-advisory/legacy-system-modernization.md` | service | mirrored | |
| https://makingsense.com/technology-advisory/qa-consulting-services.html | `docs/services/technology-advisory/qa-consulting-services.md` | service | mirrored | |
| https://makingsense.com/technology-advisory/tech-due-diligence.html | `docs/services/technology-advisory/tech-due-diligence.md` | service | mirrored | |
| https://makingsense.com/technology-advisory/ux-product-design.html | `docs/services/technology-advisory/ux-product-design.md` | service | mirrored | |
| https://makingsense.com/digital-transformation-consulting.html | `docs/services/digital-transformation/index.md` | service-index | mirrored | |
| https://makingsense.com/digital-transformation-consulting/agtech.html | `docs/services/digital-transformation/agtech.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/animaltech.html | `docs/services/digital-transformation/animaltech.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/fintech.html | `docs/services/digital-transformation/fintech.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/healthcare.html | `docs/services/digital-transformation/healthcare.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/legal.html | `docs/services/digital-transformation/legal.md` | industry | mirrored | |
| https://makingsense.com/digital-transformation-consulting/security.html | `docs/services/digital-transformation/security.md` | industry | mirrored | |
| https://makingsense.com/private-equity-consulting.html | — | service | **skipped** | Live URL returns HTTP 404 (still listed in sitemap). Not mirrored; not linked from anywhere in this repo. |
| https://makingsense.com/service-idea.html | `docs/services/engagement-idea.md` | engagement | mirrored | |
| https://makingsense.com/service-growth.html | `docs/services/engagement-growth.md` | engagement | mirrored | |
| https://makingsense.com/service-team.html | `docs/services/engagement-team.md` | engagement | mirrored | |
| https://makingsense.com/case-studies.html | `docs/case-studies/index.md` | case-index | mirrored | |
| https://makingsense.com/case-vas.html | `docs/case-studies/vas.md` | case | mirrored | Logo: `assets/case-studies/vas.webp` |
| https://makingsense.com/case-opya.html | `docs/case-studies/opya.md` | case | mirrored | Logo: `assets/case-studies/opya.webp` |
| https://makingsense.com/case-enforcenet.html | `docs/case-studies/enforcenet.md` | case | mirrored | Logo: `assets/case-studies/enforcenet.webp` |
| https://makingsense.com/case-remote-legal.html | `docs/case-studies/remote-legal.md` | case | mirrored | Logo: `assets/case-studies/remote-legal.webp` |
| https://makingsense.com/case-auto-approve.html | `docs/case-studies/auto-approve.md` | case | mirrored | Logo: `assets/case-studies/autoapprove.webp` |
| https://makingsense.com/case-cci-puesto-de-bolsa.html | `docs/case-studies/cci-puesto-de-bolsa.md` | case | mirrored | Logo: `assets/case-studies/cci-puesto-de-bolsa.svg` |
| https://makingsense.com/case-esquire.html | `docs/case-studies/esquire.md` | case | mirrored | Logo: `assets/case-studies/esquire.webp` |
| https://makingsense.com/case-hanwha.html | `docs/case-studies/hanwha.md` | case | mirrored | Logo: `assets/case-studies/hanwha.webp` |
| https://makingsense.com/case-vetsource.html | `docs/case-studies/vetsource.md` | case | mirrored | Logo: `assets/case-studies/vetsource.webp` |
| https://makingsense.com/case-viallion.html | `docs/case-studies/viallion.md` | case | mirrored | No client logo found on the source site. |
| https://makingsense.com/blog/ | — | external | excluded | Out of scope; linked from README only. |
| https://makingsense.com/assets/dwn/Privacy-Policy.pdf | — | external | excluded | Out of scope. |
| https://makingsense.com/assets/dwn/Terms-of-Use.pdf | — | external | excluded | Out of scope. |
| https://makingsense.hiringroom.com/jobs | — | external | linked | Linked from `docs/careers.md` and `README.md`. |
| https://landing.makingsense.com/ai-jumpstart-kits | — | external | linked | Mentioned in `docs/services/technology-advisory/ai-data-strategy.md`. |

## Update procedure (for AI agents)

1. Pull the live sitemap: `https://makingsense.com/sitemap.xml`. Diff against the **Source URL** column above. New URLs → add a row, fetch the page, create a new `.md` under the appropriate folder following the existing structure. Removed URLs → mark `status` as `removed` and decide whether to keep the local copy.
2. For each mirrored page, refetch the source URL and reconcile content. Preserve the `Source:` line and the bottom-of-page navigation links (`[← All …](index.md) · [Back to README](../../README.md)`).
3. When client logos are missing for a case study (currently: viallion), retry the canonical paths under `assets/images/logos/gallery-updated/<slug>.webp`, `assets/images/pages/our-work/webp/Logo.<Slug>.webp`, or `assets/svgs/<slug>.svg` before giving up.
4. Skip blog, privacy, and terms — they are intentionally excluded.
5. Update **Last sync** at the top of this file.

## Style rules

- Strip nav, footer, cookie banners, scripts, and contact-form fields from all converted pages.
- Convert images to either `*[Image: alt-text]*` (when stripping) or to a real `![alt](relative/path)` reference if the asset is mirrored under `assets/`.
- Preserve testimonials as Markdown blockquotes with author attribution on the next line (`> "quote"` then `> — **Name**, Role at Company`).
- Preserve metric callouts as bulleted lists or short tables.
- Keep external links absolute (`https://...`); intra-repo links relative.
