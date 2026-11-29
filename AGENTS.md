# AGENTS.md

## Stack

ShopLedger is a CommonJS Node.js application using Express 4 and body-parser. It serves static browser files from `public/` and stores application data in `data/db.json` through `lib/store.js`. The declared runtime dependencies are `express` and `body-parser`.

## Module map

- `server.js` creates the Express app, mounts routes, and serves the printable order invoice.
- `config.js` contains the port and shop, tax, inventory, and legacy coupon settings.
- `routes/` implements product and coupon, order, customer settlement, report, pricing preview, and admin export endpoints.
- `lib/` contains store access and domain logic for orders, inventory, pricing, coupons, ledger, tax, dates, reports, and invoice rendering.
- `public/` contains the browser UI (`index.html`, `js/app.js`, `css/style.css`).
- `data/db.json` is the file-backed application data store.

## Commands

- `npm start` — run the server (`node server.js`, default port 3000; configurable with `PORT`).
- `npm test` — currently exits with “Error: no test specified”; no test runner is configured.

## Working rules

- Write **characterization tests** before changing behaviour.
- Change only the module the ticket is about.
- Tests never touch `data/db.json`.
- Add no dependencies.
