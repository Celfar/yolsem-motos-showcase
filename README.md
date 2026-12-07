[Leer en español](README.es.md)

# YOLSEM Motos

Online store selling accessories, gear and spare parts for motorcycles to the public in Resistencia, Argentina. Live at https://yolsem.com.ar.

> This is a showcase. The source code is private because it is commercial work for a client. We can walk through it on a call.

## Screenshots

| | |
|---|---|
| ![Home on desktop](screenshots/01-home-desktop.png) | ![Catalog by product line](screenshots/02-catalog-desktop.png) |
| Home page of the store. | Catalog by product line, with price range, stock-only filter and sorting. |
| ![Product with options](screenshots/03-product-options-desktop.png) | ![Home on a phone](screenshots/04-home-mobile.png) |
| One product, many designs: the buyer picks the option inside the product page. | The same store on a phone. |
| ![Product on a phone](screenshots/05-product-mobile.png) | ![Order cart on a phone](screenshots/06-cart-mobile.png) |
| Product page on a phone. | Order cart in three steps: order, contact details, delivery and payment. |

Screenshots of the public store only. Orders and buyer details stay in the owner's back office and are not shown here.

## The problem

The owner already had stock, prices and a management system for selling to shops. They wanted a store with its own brand to sell to the public, with retail prices, without keeping a second stock by hand and without the risk of selling the same item twice.

## What it does

- About 680 products in 11 product lines, with photos, retail prices and dated offers.
- Search by name without caring about accents, filters by line, price range and stock, and sorting.
- One product with its options (colors, sizes, designs) as buttons inside the product page, each option with its own stock.
- Orders without an account: cart, name and WhatsApp, pickup or delivery, bank transfer or cash. The order gets a number and the owner confirms it over WhatsApp.
- An order reserves stock the moment it is placed.
- A shipment tracking link that shows only the order number and its status, with no personal data.
- Product pages built on the server, with readable addresses and structured data for search engines.
- The seven legal pages Argentine consumer law asks for, including the right to cancel a purchase.

## How it is built

- Cloudflare Pages for the store, Pages Functions for the API, D1 (SQLite) for data, R2 for product photos.
- Plain JavaScript modules, no framework and no build step. Fonts served from the site itself, images in WebP.
- Tests with `node --test`, lint, type checks on JavaScript, and a quality gate that runs before every deploy.

Decisions we can explain:

- **One stock, one back office.** The store reads the same products, photos and stock as the owner's management system, which we also built. An order from the public lands in the same order list, tagged by store, so nothing is loaded twice.
- **The server decides price, total and stock.** The browser only sends product ids and quantities. The server prices each line with the retail list and its offers, reserves the stock and only then gives the order number. Twelve orders at once for the last unit leave exactly one.
- **The store only sees the retail list.** Price rules live in one pure function, and the store calls it with the retail list only, so it can never show another price list by mistake.
- **Orders without an account, with brakes.** Anyone can order without signing up, so every order goes through a bot check and per-IP limits before anything is written.
- **The catalog is built ahead of time.** The full catalog is cached at the edge and rebuilt only when a product, price or offer changes, so the store stays within the free plan's limits.

## Status

In production since November 2026. Buyer reviews and an offers newsletter are planned and not built yet.

## Contact

Built by Celfar, Resistencia, Argentina. https://celfar.com.ar
