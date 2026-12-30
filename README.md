# Sunset Eyewear Repair — website

A plain HTML/CSS site with no build step. Every file in this folder is published as-is.

| File | What it is |
|---|---|
| `index.html` | Home page |
| `services.html` | Services list |
| `mail-in.html` | Quote request form, mail-in and drop-off steps, printable repair slip |
| `bay-area.html` | San Francisco & Bay Area page (local search) |
| `faq.html` | Frequently asked questions (shows up in Google as Q&A) |
| `business.html` | Business account request form |
| `404.html` | "Page not found" page |
| `styles.css`, `main.js` | Look, mobile menu, forms, print button |
| `assets/` | Logo, artwork, link-preview image |
| `robots.txt`, `sitemap.xml` | Tell search engines which pages to index |

## How repairs work on the site

1. Customer requests a quote (form opens their email to info@ — they attach photos).
2. You reply with the exact repairs and price. They confirm.
3. They mail or drop off at 2549 Irving St #415, San Francisco, CA 94122, with the repair slip.

## Google checklist (do these once)

1. **Google Search Console** — add the domain, verify with the DNS record in Cloudflare, submit `https://sunseteyewearrepair.com/sitemap.xml`, then use "URL inspection → Request indexing" on each page.
2. **Google Business Profile** — category "Eyewear repair service" (or "Optical products manufacturer"/"Optician" if not offered). Add services, photos, website, and info@. Ask every customer for a Google review.
3. **Bing Webmaster Tools** — import from Search Console in one click (also feeds DuckDuckGo and ChatGPT search).
4. **Apple Business Connect** — puts you in Apple Maps.
5. **Yelp, Nextdoor, BBB, Facebook page** — list the exact same name, address and website everywhere.
