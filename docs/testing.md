# Testing and Quality Assurance

## Automated test suites

| Suite | Runner | What it covers |
|---|---|---|
| Flutter app | `flutter test` | EIP-712 signature compatibility with the contract; on-chain record verification; offline sync queue (ordering, account change, retry limit); deleting and archiving products and fields; profit/loss texts; price summaries; trade analysis; institution price indicators; push notification handling; diagnosis parsing |
| Cloud Functions | `eslint . && node --test` | Suggestion rules and the agronomic model; Gemini output validation and model fallback; morning suggestions; plant disease pre-diagnosis and daily quota; sale, refund and delivery flows using a mocked contract and a mocked Firestore; role assignment; wallet recovery; fee estimation; retry logic; hash compatibility between server and app |
| Smart contract | Hardhat + Chai, local network | Harvest, steps, offers and sales; partial sales and child batches; delivery confirmation, rejection and cancellation after the deadline; signature and expiry checks; wallet recovery and recovery cancellation; relayer behaviour |

The contract tests are designed to run on Hardhat's local in-memory network, and the server tests use mocks. The automated suites are not intended to send transactions to a public network.

Cross-implementation consistency is tested deliberately. The app (Dart) and the relayer (Node.js) must produce the same record hashes and EIP-712 digests as the contract, and dedicated tests check this. The verification page uses the same canonical encoding.

## End-to-end test session

The full supply chain was tested by hand on an **Android emulator** against the Polygon Amoy test network, using synthetic demo accounts (farmer, wholesaler, market) and a demo field:

1. Farmer: sign in, add a field and a crop, add an expense, record a harvest, and check the financial analysis.
2. Farmer: list the batch. The batch ID, quantity, price, owner and last step hash were compared across **SQLite, Firestore and the chain**.
3. Wholesaler: make an offer. The offer is checked to be off-chain only: no fee is paid and the batch does not change.
4. Farmer: accept a partial sale.
5. Wholesaler: reject delivery. Both the chain and the local ledger must return the goods.
6. A second sale, followed by delivery confirmation.
7. Wholesaler sells on to a market. The market confirms delivery and records a shelf price.
8. Consumer: verify through the QR page on the web and in the app. The full history, including the cancelled sale, must be shown.

At every step the session recorded:

- the expected and actual values in all three data sources;
- the relayer's nonce and balance, to confirm that only the intended transactions were sent;
- the gas used by each contract function.

### Issues found and fixed

| Severity | Issue | Fix |
|---|---|---|
| Critical | After a successful on-chain sale, the server failed on a wrong variable name and did not update Firestore. The chain and the mirror diverged | Fixed. ESLint `no-undef` was added to the test command, and regression tests were added for the success path and for the "Firestore write fails" path, to reduce the risk of regression. A guarded one-time script reconciled the affected records: it sends no transactions, checks preconditions against the chain, writes atomically with a backup, and the results were verified |
| High | The consumer price summary used a cancelled sale's price | The summary now counts only completed sales in the batch's own lineage, with the same rule on web and mobile. Regression tests on both sides |
| High | Some product updates were not added to the sync queue | All local changes that must be backed up now enter the queue in the same transaction |
| Medium | After a rejected partial sale, the listed quantity did not grow back | The returned quantity is added back to an open listing exactly once |
| Medium | Sync ran only on app start and on connectivity change | Sync now also starts when a new entry is queued |
| Medium | District-wide warnings were attached to fields without crops | Warnings are now attached only to fields that have crops |
| Low | Wrong currency symbol on some forms; misleading ratio when income is zero; stale role transaction reference on the profile | Fixed; tests were added where the logic changed |

Some flows were not part of this recorded session and were planned for a later round:

- account recovery on a real device;
- offline entry;
- account isolation;
- diagnosis;
- suggestions;
- the institution panel.
