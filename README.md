# Chandra Prakash — personal profile website

A self-contained static website for `https://c-prakash.github.io/`. No dependencies, build commands, tracking scripts or API keys are required. The background image, portrait and CSS are embedded in `index.html`. The `assets/profile.webp` copy is used for social sharing metadata.

## Deploy to GitHub Pages
1. Sign in to GitHub as `c-prakash`. Open or create the public repository `c-prakash.github.io`.
2. Back up any existing files before replacing them. Upload the contents of this ZIP (not the enclosing directory) to the root of your publishing branch, normally `main`. Include `index.html`, the `assets/` directory, `.nojekyll`, `robots.txt` and `sitemap.xml`. This README is optional.
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. If the repository already uses a different publishing source, reconcile the settings instead of overwriting blindly.
4. Once GitHub finishes deployment, visit `https://c-prakash.github.io/`.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Update the site
- Edit `index.html` in any text editor. Each publication is an `article` with `data-type` and `data-year` attributes. Keep author order, DOI, publication date and type accurate. The filter and count are generated automatically.
- Citation totals, h-index and i10-index are intentionally not hard-coded; readers can follow Google Scholar for the latest available metrics.
- The owner confirmed Gold Editor recognition in 2026. Keep the award documentation and update the linked journal record if needed. Confirm JCTA duties and NeurIPS 2026 completed service before elaborating.
- The supplied headshot, LinkedIn and GitHub links are included. To replace the headshot, update both the embedded WebP data URI and `assets/profile.webp`. The public contact is the IEEE email supplied by the owner; confirm that you want it publicly visible.
- Keep confidential employer metrics, compensation, immigration strategy and attorney documents off the public repository. Add enterprise outcome figures only after employer approval.
- Published material should be linked to original independent coverage if obtained; do not describe a personal blog or paid advertorial as independent recognition.
- Update the footer date whenever you revise the profile.

## Content basis
Primary publication and service list: https://cprakash.com/research-and-publications/ (accessed December 13, 2026). Publication records are linked individually when supplied by the archive. Additional source links: official IEEE webinar, IJIKM editorial board, JCTA editorial board, conference committee pages, ORCID and ResearchGate. Career history, education, membership, Gold Editor recognition, portrait and social links are owner-provided; review and confirm before publishing. The historical writing links are from the original technical blog. No third-party endorsements, usage claims or unverified professional distinctions have been invented.

## December 13, 2026 — publication update
Added the December 1 original research paper, *Data as Fourth Context: Extending TOE for Organizational AI Adoption Quality – A PLS-SEM Study*, with its publisher-verified author order, issue 7(14), DOI and a research highlight drawn from the published abstract. Source: https://www.wr-publishing.org/index.php/ijarbm/article/view/1021. The archive now contains 15 entries (8 journal articles, 4 conference publications, 1 book chapter, 1 preprint and 1 dissertation). The original headshot and all other profile details remain unchanged.

## V4 — feedback and usability refinements (December 13, 2026)
- Selected review venues are visible and the full service list is behind one closed accordion, grouped by journal and conference year.
- Engineering scope counts and a published architecture case study are shown; confidential company savings, portfolio values, incident rates, traffic and patient population metrics are deliberately excluded until the owner confirms public disclosure is permitted.
- Each of 15 entries has its own BibTeX file in `citations/`; `publications.bib` contains the full collection. Publication resource links use the known DOI or publisher record, not invented full-text or code links. The dissertation has a related university symposium link. No paper-specific source code has been confirmed.
- New short architecture notes are drafts based on the author's published papers and IEEE webinar. Review their first-person wording before publishing. They are commentary, not new peer-reviewed publications. GitHub projects are separately labeled historical technical contributions.
- Latest polished headshot is embedded and included as `assets/profile.webp`. `assets/social-preview.jpg` is a 1200×630 social sharing card.
- JSON-LD now links one Person record to all 15 scholarly entries; publication type and date are preserved. This does not guarantee search indexing, citation indexing, or knowledge-panel display.
- The copy-email button uses Clipboard API with a local fallback; the email remains visible if copying is blocked. Empty publication search messages are created only when there are no matches.
- Upload the entire V4 folder, including `assets/`, `citations/`, `publications.bib`, `.nojekyll`, `robots.txt`, and `sitemap.xml`. For future publications, update the article markup, its BibTeX file, the combined bibliography and the JSON-LD entry.
