# Security and Privacy

AgroAsistan is an academic prototype running on a public **test network**. This document describes the protections that are in place and the limits that remain.

## Threat model in brief

| Actor | What we want to prevent |
|---|---|
| Another user | Reading or changing someone else's records; selling a batch they do not own; answering an offer or delivery meant for someone else |
| The operator / relayer | Creating or changing a user's action; rewriting history after the fact |
| A compromised client | Writing chain-mirrored data directly; setting arbitrary prices or quantities on someone else's batch |
| Replay | Re-submitting an old signed message |

## Keys and secrets

- **User keys:**
  - generated on the device;
  - stored in Android Keystore-backed secure storage;
  - not sent to the server by the app.
- A lost key is **not recovered**. Instead, a new key replaces it on-chain through the recovery flow.
- **The relayer key and the Gemini API key** are Firebase secrets. They are not stored in source control.
- The relayer cannot sign actions that require a user signature, such as harvests, steps, offers, sale approvals and delivery responses.
- The relayer also has a registrar role on the contract. This role has two separate permissions, and neither needs a user signature:
  - **Role assignment:** it gives a wallet the farmer, wholesaler or market role.
  - **Starting account recovery:** it proposes a replacement wallet after SMS verification. The change takes effect only after a waiting period, and the old wallet can cancel it during that period.

## Signatures

- Every user action that changes on-chain state is an **EIP-712 typed message**.
  - Its domain includes the contract address and chain ID, so signatures cannot be reused on another contract or network.
  - Each message has a random salt and an expiry time. The contract rejects reused or expired messages.
- The relayer verifies the signer **before** submitting, so obviously invalid requests cost no fee.
  The contract verifies it again, so the validity of user-signed actions does not depend on trusting the relayer.
  The relayer is still trusted for availability, role assignment, starting recovery and keeping the Firestore mirror up to date.
- A sale needs two independent signatures: the buyer's offer and the seller's approval.

## Authorisation

- **Callable functions** check the Firebase identity, role and resource ownership before any transaction.
  - Only a farmer can record a harvest.
  - Only the batch owner can add steps.
  - Only the offer or delivery recipient can answer it.
- **Firestore security rules:**
  - personal records are readable and writable only by their owner;
  - the server manages fields that come from the chain (ownership, quantities, step history) and offers; clients cannot write them;
  - batch owners can change only listing status, minimum price and listed quantity, within the bounds that the rules check;
  - a batch with a pending delivery cannot be relisted;
  - notification tokens are private to their owner and cannot be moved to another account;
  - the collection that tracks unresolved transactions is closed to all clients.

## Privacy

- **On-chain:**
  - Direct personal identifiers are not written to the chain: names, phone numbers and parcel IDs.
  - The chain holds quantities, prices, wallet addresses, step types and hashes of off-chain details.
  - Wallet addresses are public, and all activity of one address can be linked together. Anyone who learns which person uses an address can follow that person's on-chain history.
- **Public mirror:** batch and step data are public on purpose, so consumers can verify without an account.
- **AI services:**
  - the suggestion request is a summary built without names, phone numbers or parcel IDs;
  - the diagnosis request contains the photo and the crop name. The app does not add location or profile data, but:
    - it does not inspect the photo's content;
    - it does not explicitly remove embedded image metadata.

    Anything visible in the photo, or stored in its metadata, may reach the AI service.
- **OCR** runs on the device.

## Abuse and cost limits

- Plant disease pre-diagnosis has a daily per-user limit:
  - the quota is reserved in a Firestore transaction **before** calling the AI API;
  - it is returned if the call fails.
- Offers are stored off-chain and cost no fee. Fees are paid only when a sale is approved.

## Known limitations

- **Test network only.** The contract runs on Polygon Amoy and has not been audited.
- **Single relayer.** Availability depends on one server-side wallet and its test-token balance. Users cannot submit transactions themselves in the current design.
- **Relayer permissions.** If the relayer key were compromised, an attacker could assign roles or start a wallet recovery. Recovery is limited by the waiting period and the old wallet's right to cancel. The attacker could not sign user actions.
- **Verification page trust.** The consumer page detects changed Firestore records, but it depends on the integrity of the hosted page and of the public RPC endpoint it reads from.
- **Mirror consistency.** Firestore is updated after each on-chain receipt. If that write fails, the chain and the mirror can diverge until they are reconciled.
  - This happened once during end-to-end testing, see [testing.md](testing.md).
  - Failed writes are now retried and logged for reconciliation. A guarded script is available to repair them.
- **Public batch data.** Wallet addresses and trade prices of batches are visible to anyone, by design.
- **AI output is advisory.** The diagnosis is a preliminary assessment, not an agronomic or plant-health diagnosis.
- **Platform coverage.** Key storage and testing target Android. iOS has not been tested.
