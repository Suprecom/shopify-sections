# Suprecom Shopify Sections

Free, dependency-free sections for Shopify themes. Built for Dawn and Horizon, and written for any Online Store 2.0 theme: each file carries its own scoped CSS and vanilla JavaScript, with no libraries.

| Section | What it does | Where to add |
|---|---|---|
| `suprecom-announcement-rotator` | Rotating announcement bar, pauses on hover, respects reduced motion | Header group |
| `suprecom-free-shipping-bar` | Progress toward free shipping, updates when the cart changes | Header group or cart |
| `suprecom-faq` | Accessible accordion plus FAQPage structured data for Google | Any page |
| `suprecom-countdown` | Countdown to a date, hides or shows a message at the end | Any page |
| `suprecom-trust-badges` | Icon row for shipping, returns, secure payment, support | Any page |
| `suprecom-sticky-add-to-cart` | Bottom bar once the main add-to-cart button scrolls away | Product page |
| `suprecom-size-chart` | "Size guide" button that opens a table in a dialog | Product page |

## Install

1. In your theme code (Online Store, Themes, Edit code), open the `sections` folder and add a new section with the same file name.
2. Paste the file contents and save.
3. In the theme editor, click "Add section" and pick the new section.

## Notes

- Files pass Shopify Theme Check and were tested on a fresh Dawn theme (desktop and mobile). Settings labels are in English; translate them in the schema if you need other languages.
- Always preview on a duplicate theme before publishing.
- The free shipping bar threshold is in your store currency.

## License

MIT. Free for personal and commercial use.

Made by [Suprecom](https://www.linkedin.com/company/suprecom/), a Shopify Partner studio.
