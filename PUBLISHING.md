# Publishing This Catalog to GitHub Pages

This folder is a ready-to-publish English product handbook for Yunastral. Markdown files are served by GitHub Pages; the homepage is `README.md`.

## Repository setup

1. Create a new **Public** repository on GitHub, e.g. `yunastral-catalog`.
2. Upload every file and folder in this folder, keeping the structure:

```
yunastral-catalog/
├── README.md
├── about.md
├── oem.md
├── calculator.md
├── calculator.html
├── faq.md
├── case-studies.md
├── contact.md
├── _config.yml
├── PUBLISHING.md
└── products/
    ├── index.md
    ├── amenity-kits.md
    ├── bath-body.md
    ├── slippers.md
    ├── eco-amenities.md
    ├── linen.md
    └── other-supplies.md
```

3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)`. Save.
6. Wait a few minutes. Your handbook will be live at:

```
https://<your-github-username>.github.io/yunastral-catalog/
```

## Notes

- **Images** are linked directly to the public images on www.yunastral.com, so no local image folder is required. If you host images yourself, place them under `assets/` and update the links.
- **Language:** this handbook is English only.
- **Public content only:** do not add cost prices, customer lists, bank accounts, contract scans or internal SOPs to this public repository.
- **Updates:** edit any `.md` file and commit; Pages redeploys automatically.
- **Custom domain (optional):** add a `CNAME` file at the repository root containing your domain (e.g. `catalog.yunastral.com`), then point the domain's DNS as GitHub instructs.

## Contact details used in this handbook

- Website: https://www.yunastral.com
- WhatsApp: +86 173 1450 0480
- Email: info@yunastral.com
