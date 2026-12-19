# Seating Chart Maker

A wedding seating chart tool in one static file (`index.html`). Free plan holds 40 guests; Pro ($12 one-time) unlocks unlimited guests, no print footer and CSV export.

## Turning on payments (Gumroad)

1. Create a $12 digital product on Gumroad and turn on **Generate a unique license key per sale**.
2. In `index.html`, fill in the `CONFIG` block near the top of the script:
   - `CHECKOUT_URL`: the product link, e.g. `https://name.gumroad.com/l/seating`
   - `GUMROAD_PRODUCT_ID`: the product ID shown in the license key section
3. Commit. The site redeploys on its own.

Buyers get a license key by email and paste it into the app to unlock Pro.

## Hosting

Served as a static site by GitHub Pages from this repository.
