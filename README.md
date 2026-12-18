# Website Concepts: 20 Local Business Redesigns

Twenty mobile-first website concepts for pitching, built around video. Each one is a single static `index.html` (CSS and JS inline) with its own `media/` folder of optimised looping videos. No build step and no dependencies.

| # | Concept | Folder |
|---|---------|--------|
| 1 | Y Sied Goffi, Carmarthen | `y-sied-goffi/` |
| 2 | House of Flavours, Reading | `house-of-flavours/` |
| 3 | The Barber Shop, Waterford | `the-barber-shop-waterford/` |
| 4 | Geo Café, Caversham & Henley | `geo-cafe/` |
| 5 | Simla, Newcastle | `simla-newcastle/` |
| 6 | The Italian Way, Cardiff | `the-italian-way/` |
| 7 | The Sandwich Shop, Chelmsford | `the-sandwich-shop-chelmsford/` |
| 8 | The Cutting Crew, Wigan | `the-cutting-crew-wigan/` |
| 9 | Red Diner, Newcastle | `red-diner-newcastle/` |
| 10 | Slice of India, Derby | `slice-of-india-derby/` |
| 11 | Allouez Cafe, Green Bay WI | `allouez-cafe/` |
| 12 | Tortilleria Hernandez, Sioux Falls SD | `tortilleria-hernandez/` |
| 13 | C&L Don't Need No Sauce BBQ, Louisville KY | `cl-dont-need-no-sauce-bbq/` |
| 14 | Dragonfly Bistro, Aberystwyth | `dragonfly-bistro/` |
| 15 | Cafe On The Green, Oldham | `cafe-on-the-green-oldham/` |
| 16 | L's Coffee & Book Shop, Conwy | `ls-coffee-and-books-conwy/` |
| 17 | Caribbean Flavas, Salford | `caribbean-flavas-salford/` |
| 18 | Pacamara, Dundee | `pacamara-dundee/` |
| 19 | Fragola, Acton | `fragola-acton/` |
| 20 | The Golden Curry, Southsea | `the-golden-curry-southsea/` |

`index.html` at the root is a showcase page linking all twenty.

## Publish on GitHub Pages (free)

1. Create a new **public** repository on GitHub (e.g. `website-concepts`).
2. Upload everything in this folder. You can drag and drop it on github.com, but it works more reliably with git:
   ```bash
   cd website-concepts
   git init && git add . && git commit -m "Website concepts"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/website-concepts.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**, set **Source: Deploy from a branch**, then choose **Branch: main / (root)** and save.
4. After a minute or two your sites are live:
   - Showcase: `https://YOUR-USERNAME.github.io/website-concepts/`
   - Each concept: `https://YOUR-USERNAME.github.io/website-concepts/geo-cafe/` (and so on)

Netlify Drop (drag the folder onto app.netlify.com/drop) and Vercel also work, with no settings to change.

## What's in each site

- A full-screen, split or two-up hero video (1080p on desktop, 720p on mobile, chosen automatically), with seamless loops and a textless full-width video break further down the page
- A restrained editorial layout: rectangles and hairline rules only, no decorative shapes, badges or gimmicks. Motion is limited to the footage, one headline reveal and gentle fade-ins
- Live **"Open now / Opens tomorrow at 9am"** status (or "Call for today's hours" where a business doesn't publish them) and today's row marked, calculated in the business's own time zone
- A two-column menu or price list, map embed, booking or enquiry form, and a mobile action bar (Call · Directions · Book)
- Accessible: skip link, keyboard focus styles, `prefers-reduced-motion` support, semantic headings
- Fonts self-hosted (Fontsource, SIL Open Font License); no third-party scripts

## Before handing a site over to a client

- Remove the `noindex` meta tag in the `<head>` and the "Design concept… not the official website" line in the footer.
- Forms currently open the visitor's email app, pre-filled (there's no server). For real submissions, point the form at Formspree, Basin, Netlify Forms or similar.
- Check the details flagged in `PITCH-NOTES.md`. A few hours, prices and menu items need confirming with each owner.

## Credits

Stock footage: [Mixkit](https://mixkit.co), free licence, commercial use allowed.
