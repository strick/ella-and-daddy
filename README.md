# EllaAndDaddy.com

Website for the **Ella and Daddy** children's picture books by Brian Strickland:

1. *Can We Play Monster Now?* (2022), illustrated by Okko W
2. *Can I Have That?* (2026)

## Stack

Plain static HTML + CSS. No build step, no JavaScript, no frameworks.

- `index.html`: home page with the newest book, the catalog (`#books`) and about
- `books/<book-name>/index.html`: one page per book
- `css/styles.css`: storybook theme; palette pulled from the book cover art
- `images/`: covers, plus sample pages in `images/pages/`
- `favicons/`: favicon set + web manifest

## Adding a book

1. Save the cover in `images/` as WebP at 480 and 800 px wide, plus a 1200 px
   JPEG for social sharing. Keep the original proportions; the layout handles
   any cover shape. Put a few sample pages in `images/pages/`.
2. Copy an existing `books/<book-name>/` folder and update everything in it:
   text, images, `<title>`, description, canonical URL, `og:` tags and the
   `application/ld+json` block. Only link to stores where the book is on sale.
3. In `index.html`, copy one `<li class="book-tile">` to the top of the catalog,
   point the hero at the new book, and add it to `hasPart` in the JSON-LD.
4. Add the book to the footer list on every page, and to "More from Ella and
   Daddy" on the other book pages.
5. Update `images/series-share.jpg`, the sharing image for the home page.

Fonts: [Fredoka](https://fonts.google.com/specimen/Fredoka) (headings) and
[Nunito](https://fonts.google.com/specimen/Nunito) (body) via Google Fonts.

## Local preview

Any static file server works, e.g.:

```sh
python3 -m http.server 4173
```

## Deploy

Pushes to `main` deploy to Azure Static Web Apps via the pipeline in
`azure-static-web-apps-orange-island-0f210b90f.yml` (publishes the repo root as-is).
