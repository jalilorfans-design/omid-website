# Omid Afghanistan — website redesign (staging v1)

A static, bilingual English/Dari website with 20 main pages and a 404 page. No packages, build step, database, or API keys are required. The temporary book icon/wordmark is not the official logo. Replace `assets/mark.svg` with an approved logo or update the image references. The hero is an original vector illustration.

## Preview locally

Open `index.html` in a browser, or run `python -m http.server 8000` from this folder and visit http://localhost:8000. Switch to Dari in the top navigation.

## GitHub staging

1. Create a repository named `omid-website` (private for source review if desired; public for free GitHub Pages staging). Do not upload student records, API credentials, Apps Script secrets or Google Form editor links.
2. Upload the **contents** of this folder, including `assets/` and `.nojekyll`, to the root of `main` and commit.
3. For an eligible informational preview, open Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save. GitHub displays the resulting Pages URL. See https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site.
4. Review the preview before deployment. `noindex, nofollow` is intentionally set on all main pages; this is not an access control and the Pages preview is public. Do not rely on it for confidential data.

GitHub Pages is not intended for running an online business, commercial transactions, or sensitive transactions. Use GitHub for version control and use the existing website host or an appropriate production host for the operational school website, especially enrollment or payment workflows. See https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits.

## Connect existing forms

In `assets/site.js`, fill the `links` object with the **public respondent URLs** of the existing Google Forms (not edit links): `mock`, `reschedule`, `admissions`. If blank, the buttons intentionally open email drafts to the center. Verify each form, confirmation email, payment workflow, and rescheduling action end-to-end before launch. The site does not process payments, store student records or change your existing automation. Do not collect sensitive information in a GitHub repository.

## Before production

- Replace the temporary mark and illustrative hero with approved brand assets if desired.
- Confirm program descriptions, historical achievements, official TOEFL/CPA recognition wording, and current fees with administration. Historical results/contact data sourced from https://omid.edu.af/ and its contact page. Newer program descriptions are based on project context; no partnership logos or unverified certification claims are published.
- Add approved student photos, current achievements and news, social links and Pashto translation. The current build is English and Dari only.
- Inventory the existing WordPress URLs, online lessons, exams, materials, and results links; migrate or preserve them and configure redirects before replacing the old site. They are not integrated in this build.
- Add privacy notice, consent practices, accessibility review, and analytics if needed; remove staging robots meta and configure canonical URLs, hreflang, sitemap and search console after the final production hostname is chosen.
- Back up the current website and DNS records. Keep email MX/TXT/SPF/DKIM/DMARC records intact. No DNS changes are required for staging. Coordinate cutover and rollback with your hosting provider.
