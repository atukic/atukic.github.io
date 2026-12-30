# Maintaining Alem Tukic’s academic website

## Edit the site

- Keep public content in `index.html` and presentation in `styles.css`. The site uses plain HTML and CSS with zero runtime dependencies. Keep core content and navigation usable with JavaScript disabled.
- Preserve the section anchors `#home`, `#research`, `#education`, `#publications`, and `#cv`. Use semantic HTML, meaningful link text, and visible keyboard focus. Check heading order and mobile reflow after edits.
- Use Alem’s supplied or explicitly approved academic information. Omit unconfirmed credentials, dates, affiliations, research details, publications, presentations, identifiers, and contact information.
- When Alem supplies publication or presentation records, replace the availability notice in `#publications` with semantic lists. Use supplied citations, provenance, and stable links such as DOIs or official event pages when available.
- Replace `assets/alem-tukic-cv.pdf` with the approved PDF when Alem updates the CV. Preserve the original PDF layout, the direct link in `#cv`, and the embedded preview for desktop browsers. Review the file for private information before including it in a public deployment.

## Search and sharing

- Keep the title, description, Open Graph tags, and `ProfilePage` and `Person` JSON-LD consistent with the visible page. Add external profile links or `sameAs` values only when Alem has approved them.
- The GitHub Pages URL is `https://atukic.github.io/`. If it changes, update the canonical URL, Open Graph URLs, JSON-LD identifiers and URLs, `robots.txt`, and `sitemap.xml` together.
- Keep `robots.txt` permissive unless Alem requests otherwise. Include canonical page URLs in `sitemap.xml`. Section anchors belong in HTML navigation since they are part of the same document.
- The 1200 × 630 `assets/academic-profile.png` is a typographic preview for sharing. Update it if the name, research fields, or institution shown on the card change. Keep its Open Graph alt text aligned with the image.

## Preview and deploy

- Open `index.html` directly in a browser for a local preview. Check at narrow and wide viewport widths. Tab through the skip link and navigation, verify the section targets, and check that site assets resolve.
- Keep the deployable files and `.nojekyll` at the repository root. GitHub Pages can serve the site from the `main` branch and `/ (root)` with no custom build workflow. Use the existing `atukic/atukic.github.io` repository and preserve unrelated content.
- Before publishing, check the canonical URL, JSON-LD, social image, sitemap, and robots rules. Publish when requested. After deployment, verify the live page and public asset URLs.
