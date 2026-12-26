# Yunastral — Hotel Amenities Product & Specification Catalog

> Buyer-facing Markdown handbook for **Yangzhou Yunastral Hotel Supplies Co., Ltd.** (brand: Yunastral), Hangji, Yangzhou, China.
> Official company website: **https://www.yunastral.com** · Catalog: **https://catalog.yunastral.com**

This is a Jekyll Markdown repository published by GitHub Pages. It is **not a competing SEO site**: every page declares a `canonical` in its front matter pointing to the matching page on `www.yunastral.com`, so all search ranking signals and link equity go to the primary company website. The subdomain serves as a readable SKU specification and purchasing reference for buyers, distributors and AI search engines.

## Editing

Edit any `.md` file and commit to `main`; GitHub Pages rebuilds automatically. Keep these rules:

- Keep the YAML front matter (`layout`, `title`, `description`, `canonical`).
- Link to other catalog pages with `.html` URLs (e.g. `/about.html`, `/products/amenity-kits.html`), **not** `.md` — Jekyll renders `about.md` to `/about.html`.
- `index.md` is the catalog home; `README.md` is only the repository description shown on GitHub.
- `calculator.html` is the interactive calculator and stays HTML; `calculator-methodology.md` renders to `/calculator-methodology.html`.
- Do not add a `.nojekyll` file — it would disable Markdown rendering.
- Do not change the compliance statements or the certification disclosures.

## Files

- `index.md`, `about.md`, `oem.md`, `faq.md`, `case-studies.md`, `contact.md`, `calculator-methodology.md`
- `products/index.md` + 6 category pages
- `calculator.html`, `assets/catalog.css`, `_layouts/default.html`, `_config.yml`
- `llms.txt` (AI-readable entity facts and page index), `sitemap.xml`, `robots.txt`, `CNAME`

## Publishing

Push to `main`. In **Settings → Pages**, choose **Deploy from a branch: `main` / `(root)`**, and keep the DNS CNAME for `catalog.yunastral.com` pointing to `<username>.github.io`.

## Contact

WhatsApp +86 173 1450 0480 · info@yunastral.com · https://www.yunastral.com

Official social channels (same entity; DM "CATALOG" for the latest catalog and quotation):
Facebook https://www.facebook.com/yunastral.supply · Instagram https://www.instagram.com/yunastral.supply · LinkedIn https://www.linkedin.com/company/yunastral-supply · TikTok https://www.tiktok.com/@yunastral.supply · YouTube https://www.youtube.com/@yunastral.supply · X https://x.com/yunastralsupply

**Public content only:** do not add cost prices, customer lists, bank accounts, contract scans or internal SOPs to this public repository.
