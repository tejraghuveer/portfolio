# Tej Raghuveer — Portfolio

Live at https://tejraghuveer.dpdns.org

AI Product Engineer portfolio of Motipalli Tej Raghuveer — B.Tech Data Science
student building AI products on a Python + full-stack foundation.
Static single-page site (HTML/CSS/JS, GSAP + Lenis), hosted on GitHub Pages.

## Structure

- `index.html` — the whole site (inline CSS/JS, no build step)
- `assets/` — profile photo (WebP + JPEG), resume PDF, OG image, favicon
- `robots.txt`, `sitemap.xml` — SEO basics
- `CNAME` — custom domain for GitHub Pages

## Preview locally

```bash
python3 -m http.server 8765
# open http://localhost:8765/
```

## Premium upgrade (branch: premium-upgrade)

Changes on this branch vs `main`:

- SpeakPrep voice agent added to the showcase (live demo + case study)
- Expandable case studies + labelled architecture diagrams for every featured project
- Hero actions: View Projects / Download Resume / Contact Me
- About tightened; stats updated (5 featured builds)
- Skills expanded to 7 verified categories, each tied to projects
- Education & hackathon timeline (Sarvam in progress, BuildSetu Round 1, HRA 2026, MEDHA)
- RestroOS absolute "zero data leaks" claim softened to an accurate description
- SEO: Open Graph/Twitter cards, canonical URL, Person JSON-LD, favicon, robots.txt, sitemap.xml
- Accessibility: skip link, focus-visible outlines, improved faint-text contrast
  (4.84:1 → 7.2:1), arrow-key tab navigation in the StudyLens demo
- Performance: photo/resume extracted from base64 into `assets/`
  (index.html ~207 KB → ~55 KB), WebP photo, deferred animation scripts
- Scroll progress indicator; copy-email visual confirmation

## Deployment

Production is `main` (GitHub Pages, root folder, custom domain
tejraghuveer.dpdns.org). To ship this upgrade: merge `premium-upgrade` into
`main` and push — Pages redeploys automatically and the domain/link stay the
same. Do not merge without Tej's approval.
