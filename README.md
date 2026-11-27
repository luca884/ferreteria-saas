# Ferretería SaaS

**Multi-tenant web system for Argentine hardware stores**: counter sales, stock, supplier price-list updates and electronic invoicing with ARCA (the Argentine tax authority, formerly AFIP).

[**Try the live demo →**](https://frontend-production-c14f.up.railway.app/login)

> The source code is private: this is a product I plan to commercialize. This repository explains what it does, how it is built and which problems I solved. I'm happy to walk through the code in an interview.

---

## Try it

Open **https://frontend-production-c14f.up.railway.app/login** and sign in with:

| Role | Email | Password |
|---|---|---|
| Owner | `Demo@prueba.test` | `demo1234` |

This is a demo account with made-up data (60 articles, 4 customers, sample sales and an open cash drawer), shared with anyone else trying it at the same time. ARCA invoicing is switched off: sales are charged without an invoice. Please don't enter real data.

> The interface is in Spanish (the product targets Argentine hardware stores).

**What to look at**
- **Importing a price list** (Artículos → Importar lista): the core of the system.
- **Selling and invoicing** with the keyboard, like a real counter.
- **Cash drawer**, customer **accounts receivable** and **reports**.

---

## Screenshots

**Counter: a sale in progress, with customer and ticket**
![Counter with a sale in progress](docs/img/04-mostrador-venta.png)

**Importing a price list: preview before applying**
![Price-list import preview](docs/img/03-importar-lista-precios.png)

| Articles | Cash drawer |
|---|---|
| ![Article list](docs/img/02-articulos.png) | ![Open cash drawer with movements](docs/img/05-caja.png) |

| Customers and accounts receivable | Sales |
|---|---|
| ![Customers with balance and credit limit](docs/img/06-clientes-cuenta-corriente.png) | ![Sales list](docs/img/08-ventas.png) |

| Reports | Counter on mobile |
|---|---|
| ![Sales summary report](docs/img/07-reportes.png) | ![Counter on a phone screen](docs/img/09-mostrador-movil.png) |

---

## The problem

A hardware store handles thousands of articles, and suppliers send their prices in spreadsheets or PDFs hundreds of pages long. Updating everything by hand is unworkable, and invoicing with ARCA is often a fight with certificates and cryptic errors.

The system aims at three things, which I set as success criteria before writing any code:
- A sale with an invoice in **under 15 seconds** from the first scan.
- Importing and applying a **5,000-article list in under 2 minutes**.
- A real store using it every day for a month.

The specification started from interviews with store owners: they produced a question sheet that decides what goes into the MVP and what doesn't.

## What it does

I defined 17 use cases, split between two roles:

**Owner**
- Configure the store: tax data, point of sale and ARCA certificate.
- Manage users and articles: cost → margin → VAT chain, rounding, price history and offers.
- **Import supplier price lists** (Excel, CSV or PDF) with a preview before applying.
- Bulk price updates.
- Void sales with a credit note, control stock, record purchases, and look up and reprint sales.
- Accounts receivable collection, sales reports and a customizable menu.

**Salesperson**
- Look up articles by barcode (scanner or camera) or with the keyboard.
- Sell and invoice with mixed payments, customer accounts, quotes and delivery notes. The invoice is printable with a QR code.
- Open and close the cash drawer.

**Platform super admin**
- Create and manage stores, with a second factor (TOTP) to sign in.

---

## How it is built

```mermaid
flowchart LR
  U[Browser<br/>Angular] --> C[Caddy<br/>/api proxy]
  C --> B[Backend<br/>Spring Boot]
  B --> DB[(MySQL 8.4<br/>Flyway)]
  B -->|billing module only| W[ARCA<br/>WSAA + WSFEv1]
  B -.-> S[Built-in ARCA<br/>simulator]
```

| Layer | Technology |
|---|---|
| Frontend | Angular, TypeScript, RxJS |
| Backend | Java 17, Spring Boot, JPA/Hibernate, Maven, JWT |
| Database | MySQL 8.4 with Flyway migrations |
| Quality | JUnit 5, Mockito, Testcontainers, ArchUnit, Karma |
| Deploy | Railway (3 services), Docker, Caddy |

It is a **modular monolith**: one module per business area (catalog, sales, stock, customers, purchasing, billing, etc.) with boundaries enforced by architecture tests.

**Project numbers**
- ~1,070 commits since October 2026.
- 49 database migrations, 37 controllers.
- ~510 test classes on the backend and ~200 specs on the frontend.
- 28 specification documents and 100+ working documents, one per feature.

---

## Technical decisions and problems I solved

### 1. Reading supplier price lists in PDF
Suppliers send PDFs of 150+ pages with no structure. I rebuild the table from the position of the words: I infer the columns from the shared vertical gaps, ignore the headers repeated on every page, and require a currency column when there are amounts in dollars instead of guessing. Scanned or password-protected PDFs are rejected with a clear message. I validated it with real lists of 4,139 and 1,167 articles.

### 2. Hostile files: the parser can't take the server down
An uploaded file is untrusted input. The PDF is read in a **separate child JVM** with bounded memory, time and word count, low CPU priority and one file at a time, so a malicious PDF can't starve the other stores. Excel sheets are read in a streaming fashion with caps on columns and cells, following a security review.

### 3. Electronic invoicing without blind re-sends
The ARCA integration (WSAA for the token, WSFEv1 for the CAE authorization code) builds the XML by hand and signs it with CMS. The hard part is correctness:
- Every attempt is saved **before** calling ARCA. If there is a timeout or a 5xx error, the invoice is left "under verification" and resolved by querying the last authorized document, never by re-sending blindly.
- Numbers are assigned per series (store, environment, point of sale, type) with database-level turns.
- There is a per-store circuit breaker and retries with increasing waits.
- VAT is computed per rate over the whole invoice, because summing line by line breaks the tolerance ARCA validates.

### 4. My own ARCA simulator
To develop and demo without real certificates, I wrote an **ARCA simulator** that replicates the validations in the service manual, validates the XML against the official schemas and verifies the signature. It uses the same client as the real thing; only the transport changes. Simulated output never passes as fiscal: it is issued with letter X and the legend "document not valid as an invoice", and it can't reach the real ARCA.

### 5. Isolation between stores in three layers
- **Code**: ArchUnit rules that forbid queries not filtered by store.
- **Repositories**: access is always scoped to the tenant that comes from the token.
- **Database**: all business foreign keys are composite with the store id, and a test fails if a migration adds a plain key.

An integration test with two stores confirms that reading the other store's data returns 404.

### 6. Secrets and certificates
Certificate private keys are stored encrypted (AES-256-GCM), bound to their store and purpose, with master-key rotation without re-encrypting everything. The super admin signs in with a second factor. Login attempts are rate limited.

### 7. Testing the production image, not just the code
A test profile builds the real Dockerfile, boots it against an empty database in production mode and checks health, time zone, super-admin enrollment, PDF reading from the jar, certificate-request generation, the connection to the simulator and a **graceful shutdown**. The 70-second drain on every deploy is covered by a test that fails if any wait changes.

### 8. Accounts receivable as an accounting ledger
Movements are immutable, with a cached balance protected by database constraints, explicit allocations and a fixed locking order across sale, collection and voiding to avoid deadlocks. Each document keeps a copy of the prices at the time of sale, so an old invoice never changes.

---

## Status

MVP version in development, with an online demo. I designed and built it end to end: field research and specification, backend, frontend, ARCA integration, database, tests and deploy.

I work with coding assistants under strict rules: specification before code, tests as the entry gate and security review. The judgment, the architecture and the review are mine.

## Contact

**Luca Mariño** · [GitHub](https://github.com/luca884)

---

© Luca Mariño. All rights reserved: this repository is a showcase only and does not include source code.
