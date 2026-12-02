# The Scent Archive

A perfume library in two pages: 9 fragrance families with 90 bottles and their top, heart and base notes, plus 100 famous people and the perfume on record as theirs.

- **Live site:** https://charliebear07.github.io/scent-archive/
- **Celebrities:** https://charliebear07.github.io/scent-archive/celebrities.html

> Every perfume is a pyramid. **Top notes** greet you in the first minutes, the **heart** lasts a few hours, and the **base** is what stays on skin by evening.

## What's inside

### Families (`index.html`)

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

### Celebrities (`celebrities.html`)

A grid of 100 well-known people, from Marilyn Monroe and Napoleon to Rihanna and Harry Styles, each shown with their perfume bottle. Hover a card (or tap it on a phone) to see:

- the perfume and its house
- how it is known, marked **In their words** (they said it themselves) or **Reported** (press, biographers or the perfume house)
- a link to the source article
- for perfumes that are also in the archive: the year, the notes and a link to its family

Filter chips narrow the grid to Icons, Royalty, History, Music, Screen, Fashion or Sport.

The pairings come from published roundups in Harper's Bazaar UK, Vogue, ELLE, Allure, Town & Country, the New York Post and others. Paid brand ambassadors are left out unless the person has also named the scent as their own. A few older entries come from the fan-run site Perfume Celebs Wear, which is less reliable; their cards say so. Perfumes in the archive use the real bottle photo; the rest are drawn illustrations generated in the page.

## Features

- Carousels that run to the edge of the window, moved with the buttons, a swipe, a trackpad or the arrow keys
- Hover cards on the Celebrities page that open with a tap on touch screens
- A shared menu between the two pages
- A counter and progress bar for each family
- Layout that adapts to desktop, tablet and phone
- No build step and no dependencies: plain HTML, CSS and JavaScript
- Respects the reduced-motion setting

## Project structure

```
index.html            Families page: layout, styles and carousel logic
data.js               All families and bottles
celebrities.html      Celebrities page: grid, filters, hover cards, drawn bottles
celebrities-data.js   All 100 celebrities and their sources
images/               Bottle photos, one JPG per perfume
```

## Editing the collection

Family content lives in `data.js`. Each family has a `name`, a `blurb` and a list of `bottles`. Each bottle is one array:

```js
["Eau Sauvage", "Dior", 1966, "6PMQ287JQ9X3BKWV9C9D932C0Z", "Lemon, bergamot, basil, rosemary", "Jasmine, coriander, lavender", "Oakmoss, vetiver, musk, amber"]
//  name          house   year  image file name (in images/, without .jpg)  top notes  heart notes  base notes
```

To add a perfume, drop its photo into `images/` and add a line to the right family. The header count ("9 families · 90 bottles") and the carousel counters update automatically.

## Editing the celebrities

Celebrities live in `celebrities-data.js`. Each one is an array:

```js
["Marilyn Monroe", "Icons", "N°5", "Chanel", "N°5 Eau de Parfum", "Asked what she wore to bed, she answered \u201cChanel No. 5\u201d in a 1960 interview.", "NYP", "said"]
//  person          group    perfume house    archive match         how it is known                                         source  "said" or "reported"
```

- **group** sets which filter chip the person appears under; a new name adds a new chip.
- **archive match** is the bottle's exact name in `data.js` if the perfume is in the archive (the card then uses its photo and notes), or `null` for a drawn bottle.
- **source** is a key in the `SOURCES` list at the top of the file, which holds each publication's name and link. Add a new key there when you cite a new article.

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
