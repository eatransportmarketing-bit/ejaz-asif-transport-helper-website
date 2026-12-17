# Ejaz & Asif Transport Helper – Official Website

A lightweight, responsive landing page for the **Ejaz & Asif Transport Helper** Firefox extension by **Ejaz & Asif Transport L.L.C.** The page introduces the extension, explains its main features, and links visitors to the official Mozilla Add-ons listing, the GitHub source repository, and related transport services.

## Project links

- **Official business website:** https://eatransport.ae/
- **Firefox Add-ons listing:** https://addons.mozilla.org/en-US/firefox/addon/ejaz-asif-transport-helper/
- **GitHub source repository:** https://github.com/eatransportmarketing-bit/ejaz-asif-transport-helper
- **Netlify website:** https://ejaz-asif-transport-helper-ttax.netlify.app/

## About the extension

Ejaz & Asif Transport Helper is a Firefox browser extension designed to make moving preparation more organised. Its features include:

- A moving checklist with eight tasks.
- Progress tracking saved locally in the browser.
- Practical packing tips.
- Quick links to selected transport and moving service pages.

The extension is intended as a handy planning companion. It does not replace professional moving advice or a transport booking service.

## Related transport services

- [House Movers in Dubai](https://eatransport.ae/house-movers-in-dubai/)
- [3 Ton Pickup Rental in Dubai](https://eatransport.ae/3-ton-pickup-rent-dubai/)
- [Vehicle Recovery](https://eatransport.ae/vehicles-recovery/)
- [Transport Company in Dubai](https://eatransport.ae/transport-company-in-dubai/)
- [Ejaz & Asif Transport – Official Website](https://eatransport.ae/)

## Repository structure

```text
.
├── README.md
├── netlify.toml
└── website/
    ├── index.html
    ├── robots.txt
    └── sitemap.xml
```

## Publish with Netlify

This repository is arranged so Netlify can publish the `website` folder as the website root.

1. Create a **public** GitHub repository named `ejaz-asif-transport-helper-website`.
2. Add `README.md` and `netlify.toml` to the repository root.
3. Create a folder named `website` and upload `index.html`, `robots.txt`, and `sitemap.xml` inside it.
4. Connect this GitHub repository to Netlify and choose the `main` branch.
5. The included `netlify.toml` sets the publish directory to `website`; leave the build command empty because this is a static HTML site.
6. Trigger a deploy. After it completes, open the Netlify site URL and check that the homepage loads.

### Netlify configuration

The `netlify.toml` file contains:

```toml
[build]
  publish = "website"
```

No framework, package installation, or build command is required.

## Search engine information

The `website` folder includes:

- `robots.txt`, which allows search engine crawlers to access the public site.
- `sitemap.xml`, which lists the landing page URL.
- A page title, meta description, canonical URL, and Open Graph metadata in `index.html`.

After the site is live, verify the final public URL in Google Search Console and submit its sitemap at `/sitemap.xml`. Crawling and indexing are controlled by search engines and are not guaranteed. If the Netlify site URL is changed, update the canonical URL and Open Graph URL in `website/index.html`, and the sitemap URL in both `website/robots.txt` and `website/sitemap.xml`.

## Ownership and contact

**Brand:** Ejaz & Asif Transport L.L.C.  
**Official website:** https://eatransport.ae/  
**Support email:** eatransport.marketing@gmail.com

This landing page is an informational companion to the Firefox extension. Mozilla and Firefox are trademarks of the Mozilla Foundation; this project is not an official Mozilla product.
