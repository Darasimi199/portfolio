# Darasimi Oyebisi — AI Creative Producer

A static portfolio and case-study site for Oluwadarasimi “Darasimi” Oyebisi. Built with hand-written HTML, CSS, and vanilla JavaScript — no framework and no build step.

**Live site:** https://darasimi-oyebisi.pages.dev/  
**Backup:** https://darasimi199.github.io/portfolio/  
**Repository:** https://github.com/Darasimi199/portfolio

## What is included

- Editorial homepage with selected work for Goodnews, Efamol, and PharmacyOS
- Indexable service page targeting “AI Creative Producer in Lagos”
- Indexable case-study pages with full films, project notes, and stills
- Desktop hover previews with muted vertical loops
- Legacy in-page case-study overlays for old shared hashes: `#goodnews`, `#efamol`, `#pharmacyos`
- Light/dark mode with persisted preference
- Live Lagos time in the header and footer
- Responsive layouts for desktop, tablet, and mobile
- Keyboard-accessible dialog, skip link, reduced-motion support, alt text, and focus states
- SEO metadata, Person structured data, social preview image, and favicon
- Working contact form via Web3Forms with a direct email fallback
- One-page A4 resume linked from the About and Contact sections

## Resume

- `resume.pdf` — the downloadable one-page PDF
- `resume.html` — the print-ready A4 source with a Print / Save PDF button

## Structure

```text
index.html                              Main page and static copy
ai-creative-producer-lagos/index.html   Service page for the Lagos search query
work/
  goodnews/index.html                   Goodnews case study
  efamol/index.html                     Efamol case study
  pharmacyos/index.html                 PharmacyOS case study
assets/
  css/styles.css                        Design system and shared layout
  css/pages.css                         Inner-page and case-study styles
  js/main.js                            Project data and interactions
  fonts/                                Self-hosted WOFF2 fonts
  img/                                  Favicon and social preview image
  media/
    goodnews/                           Full films, previews, posters, stills
    efamol/
    pharmacyos/
    stills/
sitemap.xml
robots.txt
.nojekyll
```

Original source media and local tooling are intentionally excluded from Git:

- `assets/source/` — downloaded originals
- `assets/contact-sheets/` — review frames
- `.tools/` — local ffmpeg and preview harnesses

## Preview locally

Open `index.html` directly in a modern browser, or serve the folder with any static server:

```sh
npx serve .
# or
python -m http.server 8000
```

The contact form only submits when the site is served over HTTP(S); direct file previews are for layout and interaction testing.

## Deployments

The site is static and has no build step.

- **Primary:** Cloudflare Pages, connected to `Darasimi199/portfolio`. Pushing to `main` deploys automatically to https://darasimi-oyebisi.pages.dev/.
- **Backup:** GitHub Pages, deployed from `main` at https://darasimi199.github.io/portfolio/.

Cloudflare Pages settings:

- Framework preset: None
- Build command: blank
- Build output directory: `/`
- Production branch: `main`

The GitHub Pages backup uses **Deploy from a branch → `main` → `/`**. The `.nojekyll` file is included so GitHub Pages serves the static files as-is.

## Contact form

The form posts to **Web3Forms**:

```text
https://api.web3forms.com/submit
```

The public access key is stored in the hidden `access_key` field in `index.html`. The free plan includes 250 submissions per month, spam protection, and a custom redirect. Successful submissions redirect to `thanks.html` and arrive at `daraoyebisi@gmail.com`.

If you change the destination email later, create a new Web3Forms access key and replace the existing key.

## SEO structure

The site now has separate, indexable pages for the main commercial query and for each project:

- `/` — brand homepage, targeting “Darasimi Oyebisi” and “AI Creative Producer in Lagos”
- `/ai-creative-producer-lagos/` — primary service page, targeting “AI Creative Producer in Lagos”
- `/work/goodnews/`, `/work/efamol/`, `/work/pharmacyos/` — case studies targeting long-tail project and service queries

The service page includes `Person`, `Service`, `FAQPage`, and `BreadcrumbList` structured data. Case-study pages include `CreativeWork` and `BreadcrumbList` data. `sitemap.xml` lists every indexable page, and `robots.txt` points to it.

When a custom domain is connected:

1. Update the `canonical`, `og:url`, and `twitter:image` URLs on every page.
2. Update the absolute URLs in `sitemap.xml`, `robots.txt`, the JSON-LD blocks, and the Web3Forms redirect.
3. Add the domain to Google Search Console and submit `sitemap.xml`.

Add LinkedIn, Behance, Dribbble, or other profile URLs to the `sameAs` array in the Person schema when they are available. Do not invent profile URLs.

## Editing project content

The indexable case-study pages are static HTML:

- `work/goodnews/index.html`
- `work/efamol/index.html`
- `work/pharmacyos/index.html`

Update the copy, metadata, videos, stills, and structured data directly in those files. Keep the visible copy and the `CreativeWork` JSON-LD in sync.

The `projects` object in `assets/js/main.js` still powers:

- the desktop hover previews
- the legacy case-study dialog for old `#goodnews`, `#efamol`, and `#pharmacyos` links
- the “next project” navigation inside that dialog

When project media or metadata changes, update both the static page and the matching `projects` entry.

A project row can be repointed by changing its `href` and `data-project` attributes in `index.html`.

## Media notes

- Full films: H.264 MP4, 1080 × 1920, AAC stereo, max ~3 Mbps, `faststart`
- Hover loops: 540 × 960, muted, no audio
- Posters and stills: WebP
- Google Drive is not used at runtime; all media is served from the site
- Keep the optimized media in `assets/media/`; do not commit the original camera/Drive files

## Still to add

- LinkedIn, Behance, Vimeo, or YouTube URLs in the Person `sameAs` data
- A custom domain, then update every canonical and absolute URL
- Google Business Profile if the studio is eligible as a service-area business
- A Lagos/Nigeria local citation and backlink pass
- Any real campaign metrics, credits, or client quotes
- Page-specific Open Graph images for the service page and case studies
- CV PDF and headshot, if desired

## Credits

Design and build for Darasimi Oyebisi. All campaign work is credited to Darasimi Oyebisi unless updated in the project data.
