# The Scent Archive

A perfume library on a single page: 9 fragrance families, 90 bottles, and the top, heart and base notes of each.

**Live site:** https://charliebear07.github.io/scent-archive/

> Every perfume is a pyramid. **Top notes** greet you in the first minutes, the **heart** lasts a few hours, and the **base** is what stays on skin by evening.

## What's inside

Each family has a short introduction and a carousel of 10 well-known perfumes:

| # | Family | Character |
|---|--------|-----------|
| 01 | Citrus | Bright, zesty peel oils, the original eau de cologne |
| 02 | Aquatic | Sea air and wet minerals, the defining scent of the '90s |
| 03 | Floral | Single flowers or full bouquets, the biggest family |
| 04 | Fougère | Lavender, oakmoss and tonka, the classic barbershop accord |
| 05 | Chypre | Bergamot over mossy oakmoss and patchouli |
| 06 | Amber | Warm resins, vanilla, incense and spice |
| 07 | Woody | Sandalwood, cedar, vetiver and oud |
| 08 | Gourmand | Praline, caramel, coffee and vanilla |
| 09 | Leather | Birch tar, suede and tobacco |

Every bottle card shows the perfume's name, house, year and its top, heart and base notes.

## Features

- Carousels you can move with the buttons, a swipe, a trackpad or the arrow keys
- A counter and progress bar for each family
- Layout that adapts to desktop, tablet and phone
- No build step and no dependencies: plain HTML, CSS and JavaScript
- Respects the reduced-motion setting

## Project structure

```
index.html   Page layout, styles and carousel logic
data.js      All families and bottles (edit this to change content)
images/      Bottle photos, one JPG per perfume
```

## Editing the collection

All content lives in `data.js`. Each family has a `name`, a `blurb` and a list of `bottles`. Each bottle is one array:

```js
["Eau Sauvage", "Dior", 1966, "6PMQ287JQ9X3BKWV9C9D932C0Z", "Lemon, bergamot, basil, rosemary", "Jasmine, coriander, lavender", "Oakmoss, vetiver, musk, amber"]
//  name          house   year  image file name (in images/, without .jpg)  top notes  heart notes  base notes
```

To add a perfume, drop its photo into `images/` and add a line to the right family. The header count ("9 families · 90 bottles") and the carousel counters update automatically.

## Running it locally

Any static file server works. From this folder:

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173.

## Deployment

The site is hosted on GitHub Pages from the root of the `main` branch. Pushing to `main` publishes a new version within about a minute; each deploy appears under the repo's **Actions** tab as "pages build and deployment".

## Credits

Designed in [Paper](https://paper.design). Type set in [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) and [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts.

Perfume names, bottle photos and trademarks belong to their respective houses. This is a non-commercial reference project.
