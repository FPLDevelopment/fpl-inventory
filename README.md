# FPL Inventory

Offline inventory app for Franklin Power & Light.

Open `index.html` in Microsoft Edge, or install the app from GitHub Pages once it is published (Add to home screen / Install).

- Data stays in this browser profile (IndexedDB and localStorage). Use **Export JSON** regularly; it is the only off-browser copy.
- The file includes sample catalog data (poles, transformers, conduit and fittings) taken from a read-only SharePoint export. It is not live stock, and it does not include prices or on-hand quantities.
- No server, and no network calls for inventory data.
- This app is meant to sit alongside the FPL Timesheet and FPL Training apps. It uses its own manifest id (`/fpl-inventory/`) and cache prefix (`fpl-inventory-`) so it does not replace or clear those apps.
