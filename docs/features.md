# Features

The features below are implemented in the private source. Availability depends on the user's role.

## Farmer

- **Fields:**
  - add, rename and archive fields;
  - weather for the field's district.
- **ÇKS document import:**
  - a photo or PDF of the farmer registry document is read on the device with Google ML Kit text recognition;
  - block/parcel numbers, area, crop and province/district are extracted;
  - text recognition runs on the device; the document is not sent to a server for OCR.
- **Crops and operations:**
  - crop lifecycle (growing, harvested);
  - expenses by type;
  - field operations;
  - harvest quantity.
- **Profit and loss:**
  - income, expense and net result per field and per period;
  - plain-language insights (for example, a period with no income is reported as "no income recorded", not as a percentage).
- **Listing on the marketplace:**
  - a harvest becomes an on-chain batch with a minimum price;
  - visibility can be public, QR-only or closed.
- **Offers:**
  - accept, reject or counter-offer;
  - partial sales, shown as a share of the batch.
- **Product journey and QR code** for each batch.
- **AI suggestions** on the home and field screens. Each one has a "how was this calculated?" section with the model's intermediate values.
- **Plant disease pre-diagnosis:**
  - from a leaf photo;
  - the result is saved to the crop's history.

## Wholesaler and market

- **Marketplace:** browse listed batches and make signed offers.
- **Delivery response:**
  - confirm or reject delivery within the deadline;
  - ownership moves only after confirmation.
- **Selling on:**
  - list purchased stock again;
  - for markets, record the **shelf price** as an on-chain step.
- **Trade analysis:**
  - purchases, sales, transport and storage costs;
  - remaining stock;
  - the margin left per kilogram.

## Institution

- **Institution panel:** price indicators by product and province, from farm gate to shelf.
  - Built only from public on-chain records.
  - Only completed sales are counted. Sales that are still pending or were cancelled are excluded.

## Consumer (no account)

- **Verification page from a QR code:**
  - product details;
  - the timeline from field to shelf;
  - how the price was split along the chain;
  - a "verified" result, checked against the contract in the browser.

## Account and wallet

- **Phone-number sign-in.**
- **On-device wallet:** created automatically; there is no seed phrase for the user to manage.
- **Account recovery** for a lost phone:
  - the user verifies by SMS;
  - a new wallet replaces the old one on-chain after a waiting period;
  - during that period the old wallet can cancel the change.
- **Push and in-app notifications:**
  - new offers;
  - approvals;
  - delivery results;
  - delivery deadlines.
