# Architecture

This document describes how AgroAsistan is built. It contains no source code; the implementation lives in a private repository.

## 1. Components

| Component | Role |
|---|---|
| Flutter app | The single mobile app for all roles (farmer, wholesaler, market, institution) |
| SQLite (on device) | The farmer's personal ledger: fields, crops, expenses, operations, sales, diagnoses, suggestions, sync queue |
| Firebase Authentication | Phone-number (SMS) sign-in |
| Cloud Firestore | (a) backup of personal records, (b) read-optimised mirror of on-chain records (the server manages fields that come from the chain; owners can change limited listing and price fields), (c) offers, notifications, cached suggestions |
| Cloud Functions (Node.js) | Relayer for all contract writes; suggestion engine; plant disease pre-diagnosis; scheduled jobs |
| Smart contract (Solidity) | Source of truth for batches, ownership, step history, pending deliveries, roles and wallet recovery |
| Firebase Hosting | Static consumer verification page opened from QR codes |
| Gemini API | Writes suggestions in plain language; pre-diagnosis from leaf photos |
| Weather and geocoding APIs | Forecasts and historical weather for the agronomic model; district coordinates |

## 2. Offline-first data management

The farmer's bookkeeping must keep working in a field with no signal, so **SQLite is the primary store for personal data**.

- Every change to fields, crops, expenses and operations is written to SQLite. The same local transaction adds an entry to a **sync queue**, so either both are written or neither is.
- The sync service sends the queue to Firestore in order:
  - when the app starts;
  - when connectivity returns;
  - right after a new entry is queued.
- Before each entry, the service checks that the signed-in account has not changed. If it has, sending stops and the remaining entries stay queued.
- Entries that fail repeatedly stop retrying automatically and are kept for inspection. They are not dropped.
- On-chain results are applied to the local ledger **idempotently**. Each transaction hash is processed once, so a repeated sale or delivery result does not change stock or income a second time.
- A sale counts as income only after the buyer confirms delivery. Until then it stays pending. If the buyer rejects or the sale is cancelled, the sale is marked as cancelled and its quantity goes back to stock.

### Split of responsibility between SQLite and Firestore

| Data | SQLite | Firestore | Chain |
|---|---|---|---|
| Fields, expenses, operations | Primary | Backup (owner-only) | — |
| Batches and steps | Local link to the batch | Mirror, publicly readable; the server manages fields that come from the chain, the owner can edit listing and price fields | Source of truth |
| Offers | — | Primary (signed, off-chain) | Only when approved |
| Notifications | Local copy | Primary (owner-only) | — |
| AI suggestions | Cached | Primary (server-written) | — |

## 3. EIP-712 signed actions and the relayer

Each user has a wallet key generated **on the device** and kept in secure storage. Users never hold funds. Instead:

1. The app builds a typed message for the action and signs it with EIP-712. The signature domain is bound to the contract address and the chain ID. The actions are:
   - harvest;
   - step;
   - offer;
   - approval;
   - delivery response;
   - delivery cancellation;
   - recovery cancellation.
2. The app sends the message and signature to a callable Cloud Function.
3. The function:
   - checks the caller's Firebase identity, role and ownership of the batch;
   - recovers the signer;
   - checks that the signer matches the wallet registered to the account;
   - submits the transaction from the relayer wallet and pays the fee.
4. The contract **verifies the signature again** and enforces its own rules:
   - roles;
   - ownership;
   - deadlines;
   - expiry and replay protection.
5. After the receipt, the function writes the resulting state to Firestore and sends notifications.

The relayer runs as a single instance with concurrency 1 to reduce the risk of transaction nonce collisions.
If the outcome of a transaction is unknown (for example, the connection drops after sending), the function records it for later reconciliation and does not resend it blindly.

Messages carry a random salt and an expiry time, and the contract checks the signer. As a result:
- the relayer cannot sign user actions (harvests, steps, offers, sale approvals, delivery responses) on a user's behalf;
- it cannot change a signed message without invalidating the signature;
- it cannot replay a message that has already been used or has expired.

The relayer has two separate administrative permissions on the contract, and neither requires a user signature:
- **Role assignment:** it gives a wallet the farmer, wholesaler or market role.
- **Starting account recovery:** it proposes a replacement wallet after SMS verification. The replacement takes effect only after the waiting period, and the old wallet can cancel it during that period.

## 4. Smart contract model

- **Roles:** farmer, wholesaler and market roles are assigned on-chain by the relayer, which holds a registrar role.
- **Batch:**
  - owner;
  - quantity in grams;
  - number of steps;
  - hash of the last step;
  - for child batches, a link to the parent batch and to the sale that created it.
- **Step types:**
  - harvest;
  - sale;
  - transport;
  - storage;
  - shelf price;
  - delivery;
  - cancellation.
- **Hash chain:** each step's hash covers the previous step's hash and the hash of its off-chain details.
- **Sales:**
  - a sale requires the buyer's signed offer and the seller's signed approval;
  - a partial sale creates a child batch;
  - the goods stay with the seller as a pending delivery until the buyer responds or the deadline passes.
- **Wallet recovery:** a new wallet can replace an old one after a waiting period set at deployment. During that period the old wallet can cancel the recovery with its own signature.

## 5. Product traceability

```mermaid
stateDiagram-v2
    [*] --> Listed: Farmer records harvest
    Listed --> Offered: Buyer signs offer (off-chain)
    Offered --> Listed: Offer rejected / expired
    Offered --> PendingDelivery: Seller signs approval, sale recorded on-chain
    PendingDelivery --> Delivered: Buyer signs "received"
    PendingDelivery --> Returned: Buyer signs "not received"
    PendingDelivery --> Returned: Deadline passed, seller cancels
    Returned --> Listed: Quantity returns to the seller's batch
    Delivered --> Listed: New owner lists the batch again
    Delivered --> OnShelf: Market records shelf price
    OnShelf --> [*]
```

## 6. Consumer verification

The QR code holds the address of a static verification page for the batch. The page:

1. loads the batch and its full history (including parent batches) from the public Firestore mirror;
2. recomputes every step's hash in the browser using the same canonical encoding as the app and the relayer;
3. reads the batch's latest hash **directly from the contract** through a public RPC endpoint;
4. shows "verified" only if the recomputed chain ends at the on-chain value. Otherwise it reports which steps do not match.

This checks the integrity of the Firestore records against the hash values on the chain: a record changed in Firestore makes verification fail.
Some trust assumptions remain:
- The page is served from the project's hosting. A modified page could show a wrong result.
- The chain value is read through a public RPC endpoint, and the result is only as reliable as that endpoint.
The price summary on the page counts only completed sales. Cancelled sales stay in the timeline but are marked as cancelled.

## 7. Rule-based suggestions and the Gemini split

| Concern | Rule engine / model (deterministic) | Gemini (language) |
|---|---|---|
| Numbers (degree days, water deficit, costs) | Calculated | Must not change them |
| Which warnings exist | Decided by rules | May not add new ones |
| Priority | Set by rules | Must keep it |
| Wording | — | Plain, farmer-friendly text |

The server runs the suggestion engine:

- on demand;
- on a schedule (morning suggestions);
- in a background job that adds Gemini wording to rule-based text produced earlier.

The app sends the server a summary that is built without names, phone numbers or parcel IDs.

## 8. Authentication and authorisation

- Sign-in uses Firebase phone authentication.
- The roles are farmer, wholesaler, market and institution:
  - a role is set when the profile is created;
  - Firestore rules accept only those four values;
  - on-chain roles are assigned by the relayer when the user first needs one.
- Callable functions check identity, role and ownership on every request, for example:
  - only a farmer can record a harvest;
  - only the owner can list a batch;
  - only the recipient can answer an offer or a delivery.
- Firestore rules limit clients to a small set of fields:
  - pricing and listing on their own batches;
  - profile fields;
  - marking a notification as read.

## 9. Repository layout (private source)

| Folder | Content |
|---|---|
| `lib/` | Flutter app: screens, services, data models, SQLite helper |
| `functions/` | Cloud Functions: relayer, suggestion rules, agronomic model, diagnosis, tests |
| `blockchain/` | Solidity contract, deployment scripts, Hardhat tests |
| `dogrulama_web/` | Consumer verification page |
| `test/` | Flutter tests |
| `araclar/` | Maintenance scripts: read-only backups, demo reset, guarded reconciliation |
