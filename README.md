# Nevaeh Coffee Company

A focused, static site for Nevaeh — a mobile coffee cart at pop-ups in Kissimmee, Orlando, and Saint Cloud, Florida.

## Site structure

- A top banner for the next pop-up, when one is scheduled
- The coffee cart, the drink photo, and the three cities, up front
- A short list of the specialty drinks on the cart, with 12 oz prices
- A standalone menu page for standard coffee and specialty drinks
- Instagram, Threads, and TikTok (@tastenevaeh), plus email for hosting

The site is static HTML with no build step and no embedded forms. A small script opens the mobile menu. Display type uses Fraunces, and the interface uses Outfit.

The visual direction is warm paper and plum: paper `#f3ece4`, plum `#834a65`, and a deep ink for text. The N mark is plum on a transparent background. `mark.png` is cropped from `Nevaeh (1).png`. `nevaeh-logo.png` and `N Responsive.jpg` in the repo are truncated and do not decode, so the page does not reference them.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The home page, including styles, menu script, and structured data |
| `menu/index.html` | Standalone menu with 12 oz prices |
| `index.md` | Markdown mirror of the home page for AI agents |
| `menu.md` | Markdown mirror of the menu for AI agents |
| `llms.txt` | Concise AI/agent site index (llms.txt spec) |
| `mark-plum.png` | Header and footer N mark |
| `mark.png` | Legacy mark crop from `Nevaeh (1).png` |
| `sticker.png` | Legacy sticker crop from `Nevaeh.png` |
| `grain.png` | Tiled noise texture used on the page |
| `strawberry-matcha.jpg` | Drink photo in the hero and social image |
| `N Responsive.jpg` | Legacy responsive mark (truncated file, not used on the page) |
| `og-image.png` | Social sharing image |
| `apple-touch-icon.png` | Home-screen icon |
| `robots.txt` | Search and AI crawler rules |
| `sitemap.xml` | Canonical site URL and images |
| `vercel.json` | Legacy path redirects and discovery Link headers |
| `CNAME` | Custom domain configuration |

## Contact and schedule

The public contact address is `info@nevaeh-coffee.com`. Upcoming pop-ups are on Instagram, Threads, and TikTok (`@tastenevaeh`). Drink prices are on `/menu/`, listed for 12 oz cups and set from what small coffee shops charge. The current announcement is Thursday, December 31, 2026, from 3–9 PM at 1022 Carolina Ave, Saint Cloud, FL 34769. After 9 PM Eastern that day, the page script hides the banner and the matching line in the pop-ups section.

## SEO and AI discoverability

- HTML meta, Open Graph, Twitter cards, and Schema.org JSON-LD live in `index.html` and `menu/index.html`
- `/llms.txt` gives AI agents a short site overview (llms.txt v2.1)
- `/index.md` is the markdown mirror of the home page (`rel="alternate"` + `rel="describedby"`)
- `/menu.md` is the markdown mirror of the menu

## Deployment

The page can be hosted on GitHub Pages, Vercel, Netlify, or any static host. The canonical domain is `https://nevaeh-coffee.com/`.
