# Items for sale

A simple static showcase for my furniture and appliances. It is not a shop:
no cart, no checkout, no payments. Visitors browse the items and contact me on
WhatsApp or by email to ask for information or negotiate the price.

The whole site is one file, [index.html](index.html), with the CSS and
JavaScript inside it. There are no libraries and no build step. Product photos
go in the `images/` folder.

Available in Italian, English and French. The language is chosen from the
visitor's browser, with English as the fallback, and can be changed with the
IT / EN / FR buttons.

## First setup

Open `index.html` in a text editor and find the `<script>` section. At the top:

```js
const WHATSAPP_NUMBER = "391234567890";        // international format, digits only
const CONTACT_EMAIL = "your.email@example.com";
```

- `WHATSAPP_NUMBER`: your number with the country code, no `+`, spaces or dashes.
  Italy example: `393331234567`.
- `CONTACT_EMAIL`: the address used by the "send an email" link.

## Add or edit a product

Everything about the products is in the `products` array, just below the
settings. Copy an existing block, paste it after a comma, and change the values:

```js
{
  id: "oak-table",
  status: "available",
  negotiable: true,
  startingPrice: 120,
  images: ["images/oak-table-1.jpg", "images/oak-table-2.jpg"],
  name: {
    it: "Tavolo in rovere",
    en: "Oak dining table",
    fr: "Table en chêne"
  },
  description: {
    it: "...",
    en: "...",
    fr: "..."
  },
  // optional: shop links to compare prices
  compareLinks: [
    { shop: "Shop name", url: "https://example.com/product", match: "exact" }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `id` | Unique short text, no spaces |
| `status` | `"available"` or `"sold"`. Sold items stay visible, marked as sold |
| `negotiable` | `true` or `false`. Shows a "negotiable" label |
| `startingPrice` | A number in EUR, for example `120` |
| `images` | List of photo paths. The first one is the main photo |
| `name`, `description` | Text in `it`, `en` and `fr` |
| `compareLinks` | Optional. Shop links shown as "Compare prices" in the detail view. Each has `shop`, `url` and `match` (`"exact"` = same model, `"similar"` = similar model). Leave it out and the section is hidden |

If a language is missing in `name` or `description`, the Italian text is shown.

To mark an item as sold, change its `status` to `"sold"`. To remove an item,
delete its block from the array.

## Add photos

1. Put the photo files in the `images/` folder, next to `index.html`.
2. List them in the product's `images` array, for example `"images/oak-table-1.jpg"`.

File names must match exactly, including upper and lower case, because GitHub
Pages is case sensitive. Avoid spaces in file names. Keep photos reasonably
small (about 1600 px on the long side) so the page loads quickly on phones. If
a photo is missing, a grey "No photo" box is shown instead.

## Add or edit translations

- **Product text**: in each product, `name` and `description` have one entry
  per language.
- **Interface text** (buttons, labels, WhatsApp and email messages): the
  `translations` object in the `<script>` section, one block per language. In
  the messages, `{name}` and `{price}` are replaced with the product name and
  price.

To add a new language, for example German (`de`):

1. Copy the `en` block inside `translations`, rename it `de` and translate it.
2. Add `"de"` to `SUPPORTED_LANGS`.
3. Add `<button type="button" class="lang-btn" data-lang="de" lang="de" title="Deutsch">DE</button>`
   to the language switcher in the page header.
4. Add a `de` entry to the `name` and `description` of your products
   (optional: Italian is used when it is missing).

## Publish on GitHub Pages

1. Create a **public** repository on GitHub and push this folder to it
   (`index.html`, `images/`, `README.md`).
2. On GitHub, open the repository, then **Settings**, then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the branch `main` and the folder `/ (root)`, then click **Save**.
5. After a minute or two the site is online at
   `https://<your-username>.github.io/<repository-name>/`.

To update the site later, change `index.html` or add photos, commit and push.
The page refreshes itself within a few minutes.

## Try it on your computer

Double-click `index.html` to open it in a browser. No server is needed.
