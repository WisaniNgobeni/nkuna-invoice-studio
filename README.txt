NKUNA INVOICE STUDIO

Files:
- index.html: the invoice generator
- manifest.webmanifest: installable app settings
- sw.js: offline cache

No paid backend or subscription is required. Invoices are stored in the browser on the device.
Use Settings > Backup & restore regularly. To move to another device, download a backup on the old device and restore it on the new one.

IMPORTANT:
For Android "Add to Home screen" installation and offline caching, these files need to be hosted on an HTTPS static host (for example GitHub Pages). The files themselves are free and do not require a database or server backend. Opening index.html directly will still allow the generator to work in a modern browser, but PWA installation/offline caching may not be available.

Business details prefilled from the supplied sample invoice:
Nkuna's Clothing & Embroidery
Telephone: 073 350 2468 / 079 991 4338
Bank: Capitec, account 1341478589
Signature: S. P. Nkuna

Please verify all business and banking details before issuing real invoices.

PHASE 1 UPDATE:
- Removed the physical shop address from business settings and invoice PDFs.
- Kept telephone and banking details.
- Simple invoices show agreed totals only; itemised invoices show product, quantity, unit price and line amount.
- Older saved settings/backups are sanitised so a previously saved physical address is not brought back into the app.
