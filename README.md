# INAMIFY 2.0 (project folder: inamify2.0)

Flask + SQLite storefront with an admin panel. Brand colours and logo come from the INAMIFY logo.

## Run
    pip install -r requirements.txt
    ADMIN_PASSWORD="your-strong-password" python app.py     # Windows: set ADMIN_PASSWORD=... then python app.py
Store: http://localhost:5000  Admin: http://localhost:5000/admin

## What's included
- Storefront: category tiles, trending row, offer banners, search, wishlist, cart, product details, checkout
- Orders saved to SQLite; totals and stock are checked on the server, never trusted from the browser
- Admin: log in, view orders and set status (New/Packed/Shipped/Delivered/Cancelled), add products, edit price and stock, remove products

## Before going live
- Set ADMIN_PASSWORD and SECRET_KEY environment variables; serve over HTTPS (e.g. gunicorn behind nginx, or a host such as Render/Railway)
- Card payments are not connected: add a gateway available in your market; orders currently offer pay on delivery
- Products with stock 0 are hidden from the store. Back up inamify.db regularly
- Trending brands, offer banners and category tiles are placeholders in static/index.html; replace with your real ones

## Product catalog
- `data/products_sample.csv` has 48 starter products (8 per category) with sample prices. It loads automatically into a new database.
- To load your REAL products: fill a CSV with columns `name,category,price,stock,emoji,description,image_url` (category must be one of the six store categories), then Admin > Products > Import CSV. Duplicate names are skipped. "Download all products" exports the same format.
- `image_url` must be a full https link to a photo you have the right to use; the store shows it instead of the emoji.

## Settings (environment variables)
`CURRENCY_SYMBOL` (default $), `FREE_DELIVERY_OVER` (default 50), `DELIVERY_FEE` (default 4), `ADMIN_PASSWORD`, `SECRET_KEY`, `PORT`.

## Extra features
Order tracking (customer enters order number + email), low-stock warning (red box at 5 or fewer), sales summary in admin.

## Accounts and pages
- Sign up / sign in pages, "My account" with order history; orders placed while signed in are linked to the account. Guest checkout still works.
- Passwords are stored hashed. Sign-in attempts are limited (8 failures per 10 minutes per email and address).
- Every click opens its own page: categories (#/c/...), products (#/p/...), search (#/s/...), all products (#/all), sign in, sign up, account.
- When you serve the site over HTTPS, set the environment variable HTTPS=1 so the login cookie is marked secure.

## Product photos
- The 48 starter products use illustrated sample images in `static/products/` (not real photographs).
- Add real photos in Admin > Products: choose a JPG, PNG or WebP file (max 2 MB) when adding a product, or press "Photo" on any existing row. Files are checked and saved in `static/uploads/`.
- Free stock sites such as Unsplash or Pexels have photos usable in shops, but read each photo's licence; product photos from suppliers need their permission.
- To attach the sample images to existing products with the same names, import `data/products_sample.csv` again.

## Bulk photo upload
Admin > Products > "Upload product photos": pick many JPG/PNG/WebP files at once (max 2 MB each, about 15-20 per upload). Each file is matched to a product by its file name, e.g. `basmati-rice-5kg.jpg` for "Basmati rice 5kg". The list of exact names is at /admin/photo-names. Compress photos first (about 100-300 KB each) so the store loads fast on phones.

## Categories
Categories are managed in Admin > Categories (add a name and emoji; remove one only when it has no products). New categories show up in the menu, the category tiles and the offer banners automatically. The sample catalog has 12 categories and 108 products.

## Dark / light theme
The store opens in the dark theme by default. The moon button in the header switches between dark and light and remembers the choice. To follow the visitor's device setting instead, change `||"dark"` to `||(matchMedia("(prefers-color-scheme:dark)").matches?"dark":"light")` in the small script at the top of `static/index.html`. The logo is shown on a white badge in dark mode so its navy lettering stays readable.
