# AgroAsistan

**English** | [Türkçe](README.md)

**AI-assisted farm cost management and farm-to-shelf traceability on a public blockchain test network**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white)
![Polygon Amoy](https://img.shields.io/badge/Polygon-Amoy%20testnet-7B3FE4?logo=polygon&logoColor=white)
![Status](https://img.shields.io/badge/status-academic%20prototype-lightgrey)

> **This is a showcase repository.** The source code of AgroAsistan is kept in a private repository.
> This repository contains documentation and application screenshots: what the system does, how it is designed and how it was tested.

AgroAsistan is the graduation project of **Semih Kaan Çiler** for the Software Engineering department of
**Konya Technical University (KTÜN)**, Türkiye.

---

## Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [Application Screenshots](#application-screenshots)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Blockchain-Based Traceability](#blockchain-based-traceability)
- [AI-Assisted Decision Support](#ai-assisted-decision-support)
- [Security Considerations](#security-considerations)
- [Testing and Quality Assurance](#testing-and-quality-assurance)
- [Project Status](#project-status)
- [About the Developer](#about-the-developer)

---

## Project Overview

AgroAsistan is an Android-focused Flutter application for four kinds of users: **farmers, wholesalers,
retailers (markets)** and **institutions** such as provincial agriculture directorates or cooperatives.

- Farmers keep their field, expense and profit/loss records on the phone, and these records work **offline**.
- When a farmer lists a harvest, it becomes a **batch** on a shared marketplace. Wholesalers and markets make signed offers on it.
- Every change of hands is written to a smart contract on the **Polygon Amoy test network**: harvest, sale,
  delivery confirmation, transport, storage and shelf price.
- A consumer can scan the QR code on the product. This opens a web page that **recomputes the record hashes in the
  browser** and compares them with the contract, without installing an app or creating an account.

Users never pay transaction fees and do not need to understand cryptocurrency. A server-side relayer pays the fees.
User actions such as harvests, sales and delivery responses must be signed with a key kept on the user's device, so the relayer cannot sign these actions on the user's behalf.
The relayer has two separate administrative permissions on the contract: it assigns roles, and it starts account recovery.

## Problem Statement

Price transparency along the agricultural supply chain is low:

- Farmers often do not know their real cost per field.
- Consumers cannot see how much of the shelf price reached the producer.
- Existing traceability claims are usually stored in a database that the publishing party can edit.

AgroAsistan explores three questions:

1. Can a farmer's bookkeeping stay simple and work without a connection?
2. Can each hand-over in the chain be recorded in a way that makes **later rewriting by any single party, including the operator, detectable**?
3. Can this be done without asking farmers to manage wallets or pay network fees?

## Key Features

| Area | What it does |
|---|---|
| Field management | Fields, crops, expenses and operations; ÇKS (farmer registry) documents can be read with **on-device OCR** to pre-fill parcel, area, crop and location |
| Cost and profit analysis | Per-field and per-period income, expense and net result; works offline on SQLite |
| Marketplace | Farmers list batches; wholesalers and markets make offers; counter-offers and **partial sales** are supported |
| Traceability | Harvest, sale, delivery, transport, storage and shelf-price steps are recorded on-chain as a hash-linked history |
| Delivery confirmation | Sold goods are locked until the buyer confirms ("received") or rejects ("not received") within 3 days. After the deadline the seller can cancel the sale and take the goods back |
| AI-assisted suggestions | Rule-based agronomic warnings, written in plain language with Gemini |
| Plant disease pre-diagnosis | A leaf photo is sent to Gemini, which returns a possible disease, a confidence level and suggestions. The result is a preliminary assessment, not a diagnosis |
| Trade analysis | For wholesalers and markets: purchases, sales, logistics costs and the margin left per kilogram |
| Institution panel | Anonymous price indicators per product and province, from field to shelf, built only from public on-chain records |
| Consumer verification page | A QR code opens a public page that re-verifies the product history against the contract |
| Account recovery | A user who loses a phone verifies by SMS and gets a new wallet. The change takes effect after a waiting period, and the old wallet can still cancel it during that period |

A more detailed description is in [docs/features.md](docs/features.md).

## Application Screenshots

Actual application screens using demo data. The interface is in Turkish. Selected identifiers are redacted for privacy.

### Farmer experience

| Farmer dashboard | Field management | Financial analysis |
| :---: | :---: | :---: |
| <img src="assets/screenshots/home.png" alt="Farmer dashboard" width="230"> | <img src="assets/screenshots/field.png" alt="Field management" width="230"> | <img src="assets/screenshots/analysis.png" alt="Financial analysis" width="230"> |

### Farm operations and marketplace

| Sales, expenses and operations | Financial insights | Marketplace and offers |
| :---: | :---: | :---: |
| <img src="assets/screenshots/field-operations.png" alt="Sales, expenses and operations" width="230"> | <img src="assets/screenshots/insights.png" alt="Financial insights" width="230"> | <img src="assets/screenshots/marketplace.png" alt="Marketplace and offers" width="230"> |

### Trade and institutional dashboards

| Wholesaler inventory | Trade analysis | Institution dashboard |
| :---: | :---: | :---: |
| <img src="assets/screenshots/wholesaler-home.png" alt="Wholesaler inventory" width="230"> | <img src="assets/screenshots/trade-analysis.png" alt="Trade analysis" width="230"> | <img src="assets/screenshots/institution-panel.png" alt="Institution dashboard" width="230"> |

### Blockchain traceability

| Signed product history | Delivery and sale history |
| :---: | :---: |
| <img src="assets/screenshots/traceability.png" alt="Signed product history" width="230"> | <img src="assets/screenshots/traceability-delivery.png" alt="Delivery and sale history" width="230"> |

### Consumer verification

| Consumer verification certificate | Consumer verification timeline |
| :---: | :---: |
| <img src="assets/screenshots/verification.png" alt="Consumer verification certificate" width="230"> | <img src="assets/screenshots/verification-timeline.png" alt="Consumer verification timeline" width="230"> |

## System Architecture

```mermaid
flowchart TB
    subgraph Device["Android device · Flutter app"]
        direction LR
        UI["Flutter UI"]
        DB[("SQLite<br/>offline ledger")]
        Q["Sync queue"]
        KS["Secure storage<br/>user signing key"]
        OCR["ML Kit OCR<br/>on-device"]
        OCR --> UI
        KS --> UI
        UI --> DB --> Q
    end

    subgraph Firebase["Firebase"]
        direction LR
        AUTH["Authentication<br/>phone / SMS"]
        CF["Cloud Functions · Node.js<br/>relayer · suggestions · diagnosis"]
        FS[("Firestore<br/>backup + chain mirror")]
        FCM["Cloud Messaging"]
    end

    subgraph Outside["Blockchain and external services"]
        direction LR
        SC["Smart contract<br/>Polygon Amoy testnet"]
        GEM["Gemini API"]
        WX["Weather + geocoding APIs"]
    end

    subgraph Public["Public verification · no account"]
        direction LR
        C(["Consumer's browser"])
        HOST["Firebase Hosting<br/>verification page"]
    end

    UI -- "EIP-712 signed action" --> CF
    Q -- "personal-record backup" --> FS
    FS -. "read" .-> UI
    CF -- "verify signature, pay fee" --> SC
    CF -- "mirror after receipt" --> FS
    CF --> FCM
    CF --> GEM
    CF --> WX
    C -- "scan QR" --> HOST
    HOST -. "load history" .-> FS
    HOST -. "read chain head" .-> SC
```

How the work is split:

- **SQLite** is the farmer's own ledger. It works without a connection.
- **Firestore** holds a backup of personal records and a fast, readable mirror of the on-chain records.
  - The server manages the fields that come from the chain.
  - Clients can change only a small set of listing and price fields that the security rules allow.
- **Cloud Functions** act as the only writer to the contract (the relayer). They also run scheduled jobs: suggestions, delivery deadlines and notifications.
- **The smart contract** is the source of truth for ownership and history.
  - Direct personal identifiers are not written on-chain: names, phone numbers and parcel IDs. Product details are stored as hashes.
  - Wallet addresses, quantities and prices are public on the test network. Activity can be linked to the same address.

The full description is in [docs/architecture.md](docs/architecture.md).

## Technology Stack

| Layer | Technologies |
|---|---|
| Mobile app | Flutter, Dart, sqflite, web3dart, flutter_secure_storage, Google ML Kit text recognition, mobile_scanner, qr_flutter |
| Backend | Firebase Authentication, Cloud Firestore, Cloud Functions (Node.js 22, ethers v6), Cloud Messaging, Hosting |
| Blockchain | Solidity 0.8, OpenZeppelin (AccessControl, EIP712, ECDSA), Hardhat, Polygon Amoy testnet |
| AI | Gemini API with model fallback, a rule engine and an agronomic model (growing degree days, water balance, frost and disease-risk windows) |
| Web | Static consumer verification page (HTML + ethers.js) |
| Quality | Dart `flutter_test`, Node.js built-in test runner, Hardhat + Chai, ESLint |

## Blockchain-Based Traceability

```mermaid
sequenceDiagram
    autonumber
    actor F as Farmer
    actor W as Wholesaler
    participant R as Relayer (Cloud Function)
    participant SC as Smart contract
    participant DB as Firestore mirror
    actor C as Consumer

    F->>R: Harvest record, signed on device (EIP-712)
    R->>SC: Record harvest: new batch, step 1
    R->>DB: Mirror batch after receipt
    W->>R: Signed offer (quantity, unit price)
    R->>DB: Offer stored off-chain, no fee
    F->>R: Signed approval of the offer
    R->>SC: Approve sale: both signatures checked
    SC-->>SC: Sub-batch created, locked to the seller
    Note over SC: Buyer has 3 days to respond
    alt Buyer confirms delivery
        W->>R: Signed "received"
        R->>SC: Confirm delivery: ownership moves to the buyer
    else Buyer rejects
        W->>R: Signed "not received"
        R->>SC: Reject delivery: goods return to the seller's batch
    else Deadline passes
        F->>R: Signed cancellation
        R->>SC: Cancel sale after deadline
    end
    R->>DB: Mirror updated after each receipt
    C->>DB: Scans QR, page loads the history
    C->>SC: Page reads the chain head and compares hashes in the browser
```

Design points:

- **Hash-linked steps.** Each step stores the hash of the previous one. Reordering or editing an earlier step changes the chain of hashes, and verification detects it.
- **Two signatures per sale.** A sale needs the buyer's signed offer and the seller's signed approval. The relayer cannot produce either signature without the users' device keys.
- **Replay protection.** Signed messages carry a random salt and an expiry time and are bound to the EIP-712 domain: contract address and chain ID.
- **Partial sales** create a child batch that keeps a link to its parent batch. The full journey of the product therefore stays visible.
- **Off-chain data, on-chain hashes.** Product details are hashed with a canonical JSON encoding. The app, the relayer and the verification page all implement the same encoding, and tests check that they agree.

## AI-Assisted Decision Support

AgroAsistan keeps **calculation** and **language** separate:

1. **Deterministic layer.** An agronomic model and a rule engine on the server produce every number and every warning:
   - growing degree days and growth stage;
   - water balance from evapotranspiration and rainfall;
   - frost risk by growth stage;
   - disease-favourable hours;
   - spraying windows and cost changes.
2. **Language layer.** Gemini rewrites these results in plain Turkish for the farmer. It may not add suggestions of its own:
   - every suggestion must carry the ID of a rule that produced it;
   - suggestions without a valid ID are dropped.
3. **Fallbacks.** If a Gemini model is unavailable or rate-limited, the server tries the next one. If none answers, the rule-based text is still shown.

The plant disease feature sends a photo and the crop name. The app does not attach the user's location or profile data to the request.
The photo itself is not inspected or anonymised:
- anything visible in the frame is sent as is;
- embedded image metadata is not explicitly removed by the app.

There is a daily per-user limit, and the server reserves the quota in a Firestore transaction before calling the API.

## Security Considerations

- **Keys stay on the device.** The user's signing key is generated on the phone and kept in Android Keystore-backed secure storage. The app does not send it to the server.
- **Relayer key** is stored as a Firebase secret, not in the repository.
- **Firestore security rules:**
  - users can read and write only their own personal records;
  - the server manages fields that come from the chain (ownership, quantities, step history) and offers;
  - clients can change only limited listing and price fields on their own batches, and the read status of their notifications;
  - public batch data is readable so that consumers can verify without an account.
- **Server-side checks:** the relayer functions check the caller's identity, role and ownership before they send a transaction.
- **Data minimisation:**
  - names, phone numbers and parcel IDs are not written on-chain, but wallet addresses are public and linkable;
  - the suggestion request is built without these identifiers;
  - diagnosis photos are sent as taken (see above).

Details and known limitations: [docs/security.md](docs/security.md).

## Testing and Quality Assurance

The project has three automated test suites and a recorded end-to-end test session:

- **Flutter (`flutter test`):**
  - EIP-712 signature compatibility with the contract;
  - offline bookkeeping and sync queue behaviour;
  - trade analysis;
  - price summaries;
  - diagnosis parsing.
- **Cloud Functions (`eslint` + `node --test`):**
  - suggestion rules and the agronomic model;
  - Gemini output validation;
  - sale, refund and recovery flows using mocked contract and Firestore objects;
  - hash compatibility with the app.
- **Smart contract (Hardhat):**
  - delivery confirmation and cancellation;
  - signature checks;
  - account recovery;
  - relayer behaviour.
- **End-to-end session on an Android emulator:** a full farmer → wholesaler → market journey on the test network, with synthetic demo accounts. Three sources were cross-checked at each step: SQLite, Firestore and the chain.

The end-to-end session found a critical bug: the server failed after a successful on-chain sale, so Firestore
fell out of sync with the chain. The bug was fixed, a lint rule and a regression test were added to reduce the risk of regression, and the
affected records were reconciled with a guarded one-time script.
See [docs/testing.md](docs/testing.md).

## Project Status

- **Academic prototype**, developed as a graduation project, 2026.
- Runs on the **Polygon Amoy test network**. It has not been deployed to a production network, and no real money moves through it.
- Tested on an Android emulator; iOS has not been tested.
- The source code is private. Technical reviewers can request a walkthrough or demo.

## About the Developer

**Semih Kaan Çiler**, final-year Software Engineering student at Konya Technical University.
Interested in mobile development, software architecture and secure systems.

Developed as a software engineering graduation project using AI-assisted development tools, with a focus on system design, feature integration, code review, testing, and technical documentation.

- GitHub: [@semihkn0](https://github.com/semihkn0)

---

<sub>Documentation © 2026 Semih Kaan Çiler. Product names and logos belong to their respective owners.</sub>
