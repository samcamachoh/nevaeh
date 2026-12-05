# Nevaeh Coffee Company

A focused, static landing page for Nevaeh — a mobile coffee cart appearing at pop-ups across Central Florida.

## Site structure

- A direct introduction to the coffee cart
- A pop-up schedule message and contact link for prospective hosts

The site is intentionally lightweight: one HTML file, no build step, no embedded forms, and no client-side JavaScript. Display type loads from Google Fonts.

The visual direction is a high-contrast street poster: near-black espresso, warm newsprint, a deep violet (`#7e22ce`), and an electric purple accent (`#c45cff`). Oversized condensed type, a scrolling marquee, sticker shadows, and a light grain texture. The page still uses no photography. `mark.png` and `sticker.png` are cropped from the intact logo files `Nevaeh (1).png` and `Nevaeh.png`. `nevaeh-logo.png` and `N Responsive.jpg` in the repo are truncated and do not decode, so the page does not reference them.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete site, including styles and structured data |
| `mark.png` | Header and footer mark, cropped from `Nevaeh (1).png` |
| `sticker.png` | Hero sticker, cropped from `Nevaeh.png` |
| `grain.png` | Tiled noise texture |
| `N Responsive.jpg` | Legacy responsive mark (truncated file, not used on the page) |
| `og-image.png` | Existing social sharing image |
| `apple-touch-icon.png` | Home-screen icon |
| `robots.txt` | Search crawler rules |
| `sitemap.xml` | Canonical site URL |
| `CNAME` | Custom domain configuration |

## Contact and schedule

The public contact address is `info@nevaeh-coffee.com`. The page currently says that the first pop-up dates are coming soon. Replace that message with confirmed locations and dates when the schedule is ready.

## Deployment

The page can be hosted on GitHub Pages, Vercel, Netlify, or any static host. The canonical domain is `https://nevaeh-coffee.com/`.
