# BizReady — System Analysis Documentation

**Document version:** 1.0
**Date:** 3 July 2026
**System:** BizReady — offline business-document platform for South African SMME contractors
**Primary artifact:** `index.html` (single-file application, ~4,100 lines / ~238 KB)

---

## 1. Purpose and Scope

This document is a formal system analysis of BizReady: what it does, who it's for, how it's built, how data flows through it, what rules govern its behaviour, and what constraints and risks apply. It covers the core application, its packaging into Windows/Android/iOS installable apps, and the testing approach used to validate it.

It does **not** cover future roadmap items beyond what's noted under Known Limitations, and it does not restate the source code line-by-line — it describes the system at the level a technical reviewer, auditor, or new engineer would need to understand it without reading all 4,100 lines first.

## 2. Business Context

South African small and medium contractors (builders, electricians, cleaning services, security firms, general trades) routinely need to produce professional business documents — quotes, invoices, compliance packs for tender bids, service agreements — but often can't justify the cost, internet dependency, or complexity of a full accounting/ERP system.

BizReady's premise: give a single operator a self-contained tool that runs entirely on their own device, requires no subscription, no internet connection, and no IT setup, while still producing documents that look and behave like they came from an established business.

**Primary users:** owner-operators of small contracting businesses, typically non-technical, working solo or with a small team, often quoting and invoicing from a phone or laptop on-site.

**Core value proposition:**
- Zero ongoing cost after purchase (no server, no subscription).
- Fully offline — works with no signal on a remote job site.
- One license activation ties the software to one company's legal details.
- Every document type a small contractor is likely to need is in one place: quotes, invoices, delivery notes, completion reports, letters, compliance evidence, SLAs, NDAs, an email signature, and a digital business card.

## 3. System Overview

BizReady is a **single self-contained HTML file**. There is no server, no build pipeline, no external API, and no content delivery network dependency of any kind — CSS, JavaScript, fonts, icons, and even a QR-code generator are all inlined in the one file. It is opened directly in a browser (`file://` or via a packaged app shell) and runs entirely client-side.

Persistent data is stored in the browser's **IndexedDB**, scoped to wherever the file is opened from. There is no cloud sync and no multi-device data sharing by design — each install/browser profile is its own independent business record.

Access is gated by a one-time **license activation** step tied cryptographically to the company's legal name and registration number (see §9).

```mermaid
flowchart LR
    U["Contractor (user)"] -->|opens file| APP["index.html<br/>(HTML + CSS + JS, one file)"]
    APP -->|reads/writes| IDB[("IndexedDB<br/>'bizready_db' → store 'kv'")]
    APP -->|reads/writes| LS[("localStorage<br/>activation flag only")]
    APP -->|window.print()| PRINT["Browser print engine<br/>(PDF / paper output)"]
    APP -.->|no network calls ever| X(("✕ no backend"))
```

## 4. Technology Stack

| Layer | Choice | Notes |
|---|---|---|
| UI | Hand-written HTML/CSS, no framework | Dark glassmorphism theme; print stylesheet switches to a light, brand-colored layout for output documents |
| Logic | Vanilla JavaScript (ES2017+), no framework, no build step | Single `<script>` block; string-template based DOM rendering (`innerHTML` swaps, not a virtual DOM) |
| Storage | IndexedDB (browser-native), one database, one object store | `DB_NAME = "bizready_db"`, `DB_VERSION = 1`, `STORE = "kv"` — a single key/value store holding every record type, discriminated by a `type` field |
| Session flag | `localStorage` | Only stores the activation flag (`bizready_activated_v1`); all real business data lives in IndexedDB |
| Crypto | Web Crypto API (`crypto.subtle.digest`, SHA-256) | Used solely for the license-key derivation, not for encrypting stored data |
| Printing/PDF | Native browser print (`window.print()`) | No PDF-generation library; "Download PDF" is really "print to the OS's Save-as-PDF option" |
| QR codes | Bundled, dependency-free QR encoder | Adapted from the MIT-licensed `qrcode-generator` project, namespaced and inlined — no runtime dependency |
| Packaging | Electron (Windows/Mac/Linux desktop) and Capacitor (Android/iOS) | Wrap the same `index.html` unchanged; see §14 |

**Deliberate architectural constraint:** zero external network calls, zero CDN references, zero npm dependencies at runtime. Every session in this project's history that considered adding an external asset (fonts, icon sets, chart libraries) rejected it specifically to preserve "opens and works with no internet, forever, from one file."

## 5. Data Model

All records are stored in one IndexedDB object store, keyed by `id`, and distinguished by a `type` field. `STATE` (an in-memory JS object) mirrors the database after `loadAllData()` runs at startup, split into typed arrays for convenience.

| STATE property | `type` value | Represents |
|---|---|---|
| `STATE.settings` | `"settings"` (singleton, `id:"settings"`) | Company profile, banking details, brand colors, document numbering, personal brand |
| `STATE.clients` | `"client"` | Customer/company records |
| `STATE.projects` | `"project"` | A client engagement grouping quotes/invoices/SLAs/NDAs/delivery notes together |
| `STATE.quotes` | `"quote"` | Quotations |
| `STATE.invoices` | `"invoice"` | Invoices, including nested payment records |
| `STATE.deliveryNotes` | `"deliverynote"` | Delivery/handover confirmations against an invoice |
| `STATE.letters` | `"letter"` | Free-form letterhead correspondence |
| `STATE.compliance` | `"compliance"` | Bid-Ready Vault documents (licenses, insurance, certifications), with optional file attachment |
| `STATE.slas` | `"sla"` | Service Level Agreements |
| `STATE.ndas` | `"nda"` | Mutual Non-Disclosure Agreements |
| `STATE.logoBlob` | n/a (`id:"logo"`) | The uploaded company logo, stored as a Blob |

### 5.1 Settings (singleton)

```
{
  id, companyLegalName, regNumber, tradingName, address, postalAddress,
  phone, email, vatNumber, taxRefNumber,
  bank: { bankName, accountHolder, accountNumber, branchCode, accountType },
  colors: { primary, secondary, accent },
  vatRate, quoteValidityDays, invoiceTermsDays, currency,
  quotePrefix, nextQuoteNumber, invoicePrefix, nextInvoiceNumber,
  slaPrefix, nextSLANumber, ndaPrefix, nextNDANumber,
  deliveryNotePrefix, nextDeliveryNoteNumber,
  footerNote, quoteTerms, invoiceTerms, lastExportDate,
  personalBrand: { fullName, jobTitle, directPhone, website, signatureLayout }
}
```
`companyLegalName` and `regNumber` are set once at activation and double as the cryptographic input for the license key (§9).

### 5.2 Client

```
{ id, type:"client", name, registration, contact, phone, email, vat, address, notes, createdAt }
```

### 5.3 Project

```
{ id, type:"project", clientId, name, status, createdAt }
```
`status` is one of `Planning | In Progress | Completed | On Hold` (user-editable). A separate **derived** workflow stage (`Planning → Accepted → Active → Invoiced/Settled`) is computed on the fly from linked quotes/invoices — it is never persisted, only calculated for display (see §10.2).

### 5.4 Quote / Invoice

Quotes and invoices share the same line-item and totals structure:

```
{
  id, type:"quote"|"invoice", number,
  clientId, clientSnapshot, projectId,
  date, validityDate (quote) / dueDate (invoice),
  reference, items: [{ desc, qty, unit, price }],
  discount: { mode:"amount"|"percent", value },
  status (quote) / manualStatus (invoice), terms, showBanking,
  createdAt,
  // invoice-only:
  payments: [{ date, amount, method }], sourceQuoteId
  // quote-only:
  linkedInvoiceId
}
```

`clientSnapshot` is a **detached copy** of client details (name, registration, contact, phone, email, address, VAT) captured at document-save time. This is what makes linking to a saved Client optional — a quote/invoice can carry a manually-typed "Bill To" block with no `clientId` at all (see §10.1), which matters for true walk-in/once-off work.

### 5.5 Delivery Note

```
{
  id, type:"deliverynote", number, invoiceId,
  clientId, clientSnapshot, projectId, date,
  items: [{ desc, qty, unit, delivered:boolean }],
  recipientName, notes, createdAt
}
```
Items are a **frozen snapshot** taken from the source invoice at creation time — quantities and descriptions cannot be edited independently; only the `delivered` flag per line is toggled, since the document's purpose is confirming what was actually handed over against what was invoiced, not re-authoring the invoice.

### 5.6 SLA / NDA

```
{ id, type:"sla"|"nda", number, clientId, clientSnapshot, projectId, effectiveDate, body, createdAt }
```
`body` is the full agreement text, generated from a standard template at creation and freely editable afterward.

### 5.7 Compliance document

```
{
  id, type:"compliance", category, title, refNumber, responsible,
  issueDate, expiryDate, noExpiry:boolean, notes,
  attachmentName, attachmentSize, attachmentBlobId, createdAt
}
```
Attachments are capped at 1.5 MB and stored as a separate Blob record linked by `attachmentBlobId`.

### 5.8 Letter

```
{ id, type:"letter", date, subject, recipient, body, clientId, createdAt }
```

## 6. Functional Modules

| Module (nav location) | What it does |
|---|---|
| **Dashboard** (top) | At-a-glance overview of the business — recent activity across quotes/invoices/projects |
| **Clients** (top) | CRUD for customer records; each client has a full account view showing every document ever created against them |
| **Projects** (top) | Standalone, searchable list of every project across all clients; a Project Canvas per project shows a workflow bar and every linked document |
| **Letterhead & Letters** (Identity Suite) | Free-form correspondence on branded letterhead |
| **Email Signature** (Identity Suite) | Generates an HTML email signature from a shared "personal brand" profile layered on the company profile |
| **Digital Business Card** (Identity Suite) | A shareable digital card including an offline-generated QR code |
| **Quotes** (Transactional Suite) | Create/edit/print quotations; status workflow (Draft/Sent/Accepted/etc.); convert an accepted quote directly into an invoice or a project |
| **Invoices** (Transactional Suite) | Create/edit/print invoices; record payments against an invoice; auto-computed balance due; print a standalone payment receipt |
| **Delivery Notes** (Transactional Suite) | Generate a delivery note from an existing invoice; mark each line item delivered/not delivered; print/sign |
| **Completion Reports** (Transactional Suite) | Generates a single Word-openable (`.doc`) completion report per project, assembling sections from whichever of Quote/Invoice/SLA/Delivery Note are linked to that project — not stored as its own record, always built fresh from the live linked documents |
| **Bid-Ready Vault** (Operational Suite) | Stores compliance evidence (insurance certs, licenses, tax clearance, etc.) with expiry tracking and optional file attachment; can export a combined "Compliance Pack" PDF for tender submissions |
| **SLA Generator** (Operational Suite) | Produces a standard Service Level Agreement, editable per client/project |
| **Mutual NDA** (Operational Suite) | Produces a standard mutual non-disclosure agreement, editable per client/project |
| **Settings** (bottom) | Company profile, banking details, brand colors, document numbering/prefixes, default terms, backup export/import |

Every printable document (quote, invoice, receipt, delivery note, letter, SLA, NDA, compliance pack) shares a common print engine: a consistent brand-colored letterhead, a "From/To" block pairing the company's own details with the counterparty's, a grayscale low-opacity logo watermark, and a document-specific print title (see §10.4).

## 7. Business Rules and Validation

Every save operation in the system validates its inputs before persisting; a rejected save shows a toast message explaining exactly what's wrong and leaves the on-screen draft untouched so the user can fix it.

| Area | Rule |
|---|---|
| Quotes / Invoices | Must contain at least one line item with a non-empty description and a quantity greater than zero. Negative quantity or unit price is clamped to zero as it's typed (cannot be saved as negative). A manually-entered Bill-To email, if provided, must be a plausible email format. |
| Payments | Must have a payment date. Amount must be greater than zero and cannot exceed the invoice's outstanding balance (overpayment is blocked, not silently allowed). |
| Delivery Notes | Must have a delivery date. |
| Letters | Must have a non-empty recipient and non-empty body text. |
| SLA / NDA | Must have an effective date and non-empty agreement text. |
| Compliance documents | Must have a title. Expiry date (when set and "does not expire" is unchecked) cannot be earlier than the issue date. File attachments are capped at 1.5 MB. |
| Clients | Must have a name. Email, if provided, must be a plausible format. |
| Settings | Trading name is required. Email must be a plausible format. VAT rate must be between 0 and 100. Document-numbering fields (next quote/invoice/SLA/NDA number) are clamped to a minimum of 1. |
| Discounts | A negative discount value is clamped to zero at calculation time — it can never act as a silent surcharge. |

## 8. Key Workflows

### 8.1 License activation (first run)

1. User enters their company's legal name, registration number, and a license key (issued separately via `keygen.html`).
2. The app derives the expected key from `SHA256(NAME|REGNUMBER|SECRET_SALT)`, formatted as a 12-character grouped code, and compares it to what was entered.
3. On match, the company name/registration are saved into Settings, an activation flag is written to `localStorage`, and the app unlocks into the main shell.
4. This ties one license to one company identity — it cannot be activated under a different company name/registration without a newly issued key.

### 8.2 Quote-to-project-to-invoice lifecycle

```mermaid
flowchart LR
    A["Create quote<br/>(client optional)"] -->|"client attached + saved"| B["Project auto-created<br/>(ensureProjectForDoc)"]
    B --> C{Client accepts?}
    C -->|Accepted| D["Convert to Invoice<br/>(same project)"]
    C -->|Declined/expired| E["Quote stays in project,<br/>no invoice created"]
    D --> F["Record payment(s)"]
    D --> G["Generate Delivery Note<br/>from invoice"]
    B --> H["Generate Completion Report<br/>(pulls in Quote + Invoice + SLA + Delivery Note)"]
```

As soon as a quote or invoice with a real (non-walk-in) client is saved, a Project is created automatically and linked — the user never has to remember to do this manually. A quote/invoice with no client attached (a true walk-in) stays project-less by design, since a project always belongs to a specific client; if a client is added later and the document re-saved, the project is created at that point.

The project's workflow stage shown on its canvas (Planning / Accepted / Active / Invoiced-Settled) is **derived, not stored** — it's recalculated every time from whichever quotes/invoices are actually linked, so it can never drift out of sync with the real documents.

### 8.3 Printing

Every "Save & Print" / "Download PDF" action first force-saves whatever is on screen, then calls the browser's native `window.print()` against a dedicated print-only DOM region — this guarantees the printed output can never be a stale, previously-saved version of a document the user has since edited.

## 9. Security and Data Privacy Analysis

**License protection:** activation is a client-side SHA-256 comparison against a hardcoded salt (`SECRET_SALT`) in the source. This is a reasonable deterrent for a single-file offline product (there's no server to defeat), but it is not cryptographically unbreakable — anyone with the source and enough motivation could recover the salt. The README explicitly instructs changing `SECRET_SALT` from its placeholder value before commercial sale; this is a manual step that must not be skipped.

**Data at rest:** all business data (client details, financials, banking details, compliance documents) is stored **unencrypted** in the browser's IndexedDB on the local device. There is no data-at-rest encryption layer. This is an accepted trade-off of the "no backend, no complexity" design — the mitigating factor is that the data never leaves the device in the first place (no transmission risk), but a lost or shared device exposes everything stored on it to whoever has access to that browser profile.

**No network exfiltration surface:** the app makes zero outbound network requests of any kind — there is nothing to intercept, no analytics, no telemetry, no third-party script. This is a meaningful security property for a tool that stores banking details and client PII.

**POPIA (Protection of Personal Information Act) considerations:** since BizReady stores client personal information (names, contact details, addresses) for South African businesses, the *contractor* using BizReady is a POPIA "responsible party" for that data, not BizReady itself (there's no processor relationship — no data ever reaches BizReady's makers). Practical implications worth documenting for users: data lives entirely on their own device (no third-party processor to disclose), but they remain responsible for physically securing that device, and for honouring data-subject requests (e.g., deleting a client's records on request) using the app's own delete functions.

**Backup files:** the Export/Import backup feature produces a plain JSON file (with Blobs base64-encoded) containing the entire unencrypted database. This file should be treated with the same sensitivity as the live data — anyone who obtains it has everything.

## 10. Notable Design Decisions

### 10.1 Optional client linkage ("Bill To" independent of Client records)
Quotes and invoices carry their own detached `clientSnapshot` rather than only a foreign key to a Client record. This lets a document have full "Bill To" details (including company registration number) for a genuine once-off customer without forcing a permanent Client record to exist, while still allowing full auto-fill from a saved Client when one is linked.

### 10.2 Derived vs. stored project state
`project.status` (user-editable: Planning/In Progress/Completed/On Hold) and the workflow-bar "stage" (system-derived from linked documents) are deliberately kept as two separate concepts rather than one field trying to serve both purposes — this avoids the class of bug where a manual status edit silently contradicts what the linked documents actually show.

### 10.3 Automatic project creation
Rather than asking the user to remember to create a project, saving any quote or invoice against a real client silently and idempotently ensures a project exists (`ensureProjectForDoc`) — manual project selection is still respected and never overridden.

### 10.4 Print-document consistency
A shared set of print helpers (`fromToBlockHTML`, `companyFromBlock`, `clientBlock`, `watermarkHTML`, `printHTML`) ensures every document type — quote, invoice, receipt, delivery note, letter, SLA, NDA, compliance pack — has the same professional letterhead, From/To layout, brand coloring, and grayscale watermark, rather than each print function reinventing its own layout.

### 10.5 Completion Report as a generated artifact, not a stored record
The Completion Report intentionally has no database table of its own — it's assembled fresh, every time, from whatever Quote/Invoice/SLA/Delivery Note records are currently linked to a project. This guarantees it's never out of date relative to the real documents, at the cost of not being individually editable/re-openable as a saved artifact (a user edits the underlying documents, not the report).

## 11. Non-Functional Requirements

| Category | Requirement / current behaviour |
|---|---|
| Offline operation | 100% functional with no network connection, indefinitely |
| Portability | Single HTML file — runs from a USB stick, email attachment, or local disk with no install step (in-browser) |
| Dependencies | Zero runtime dependencies, zero CDN calls, zero analytics/telemetry |
| Browser support | Modern Chromium/WebKit/Gecko engines with IndexedDB, Web Crypto, and `<input type="date">` support (i.e., any current Chrome, Edge, Safari, Firefox) |
| Data durability | Bound to the browser profile/origin the file is opened from; the built-in Export/Import feature is the only cross-device/cross-browser data path |
| Performance | Client-side rendering via direct `innerHTML` templating; adequate for the realistic data volumes of a single small business (tens to low hundreds of documents), not designed or tested for enterprise-scale record counts |
| Accessibility | Standard semantic HTML controls (inputs, selects, buttons); no dedicated screen-reader/WCAG audit has been performed |
| Internationalisation | English only; currency symbol and VAT rate are configurable, but all label text is hardcoded in English |

## 12. Constraints and Assumptions

- Assumes a single operator per install/browser profile — there is no concept of multiple user accounts or permission levels within one installation.
- Assumes the device is reasonably physically secured, since data is unencrypted at rest.
- Assumes South African business norms (VAT, ZAR currency default, POPIA context) as the primary market, though currency and tax rate are configurable.
- Assumes the operator (or whoever sells/deploys BizReady) changes `SECRET_SALT` before commercial distribution.
- Assumes printing/PDF export is done through the operating system's own print-to-PDF capability rather than a bundled PDF engine.

## 13. Known Limitations

- **No data sync across devices or installs.** Each packaged app (Windows/Android/iOS) and each browser profile is an independent database; moving data between them requires the manual Export/Import backup feature.
- **No encryption at rest.** Mitigated by the fact that data never leaves the device, but a lost/unlocked device exposes everything.
- **No multi-user/roles model.** Fine for a true owner-operator; a limitation if a business wants field staff to have restricted access.
- **Completion Reports export as Word-*openable* HTML (`.doc`), not true OOXML `.docx`.** A deliberate trade-off to avoid bundling a zip/XML-writing library and preserve the single-file, zero-dependency architecture; Word opens these files correctly but some other strict OOXML-only tools may not.
- **License protection is a deterrent, not a hard cryptographic guarantee** — see §9.
- **No automated regression suite ships with the product** — verification for this codebase has so far been performed via ad hoc Node/DOM-stub test harnesses run during development (see §15), not a checked-in, continuously-run test suite.

## 14. Packaging and Deployment Architecture

BizReady's single-file design means the same `index.html` is wrapped, unmodified, for every target platform rather than being rewritten per platform.

| Platform | Tool | Distribution model | Notes |
|---|---|---|---|
| Windows (also Mac/Linux) | Electron | Direct install file (NSIS installer and a no-install portable `.exe`) | No app-store gatekeeping; unsigned builds trigger a one-time Windows SmartScreen warning unless a code-signing certificate is purchased |
| Android | Capacitor | Direct-install `.apk` (sideload) | Google Play listing is possible later using the same project if desired |
| iOS | Capacitor | Requires the developer's own Mac + Xcode + Apple Developer Program membership; distributed via TestFlight (recommended, up to 10,000 testers, 90-day build expiry) or Ad Hoc (UDID-registered devices, up to 100 per year, no expiry-driven re-upload) | True unsigned sideloading is not possible on iOS outside the EU's DMA-mandated alternative marketplaces, which does not apply to a South African user base |

In every case, IndexedDB and the Web Crypto-based activation logic work identically inside the packaged shell (Electron's Chromium, Capacitor's WKWebView/Android WebView) as they do in a regular browser tab — no code changes were required to the core application to make it packageable. Each packaged install is its own separate data store (see §13).

## 15. Testing and Quality Assurance Approach

Verification during development has combined three layers, repeated after every significant change:

1. **Syntax verification** — the extracted `<script>` contents are parsed with `new Function(js)` to catch any JavaScript syntax error before manual testing begins.
2. **Structural (HTML tag-balance) verification** — a scripted check counts opening/closing tags (`div`, `table`, `tr`, `td`, `th`, `select`, `button`, `p`) across the whole file to catch unclosed or mismatched markup that would otherwise only surface as a rendering glitch. (One consistently reproduced, confirmed-harmless false positive exists in this check: a dynamic template literal for table header cells that a static regex can't fully parse — this is a known artifact of the check itself, not a defect in the app.)
3. **Functional regression testing** — a hand-built Node.js harness stubs the DOM (`document.getElementById`, element property access) and IndexedDB (an in-memory Map-backed fake mirroring the real transaction/request callback shape), then evaluates the actual application script alongside targeted test assertions in a single combined `eval()` call. This has been used to validate, among other things: every validation rule in §7, the full quote→project→invoice→delivery-note→completion-report lifecycle, and that every navigable view renders without throwing. At last run: 117 assertions, 0 failures.

There is currently no continuously-integrated or checked-in automated test suite — testing has been performed interactively during each development session rather than as a standing CI pipeline.

## 16. Appendix A — Glossary

| Term | Meaning |
|---|---|
| Bill To / clientSnapshot | A detached copy of a client's details captured onto a quote/invoice at save time, independent of any live Client record |
| Walk-in | A quote/invoice with no client attached at all |
| Workflow stage | The system-derived Planning/Accepted/Active/Invoiced-Settled indicator shown on a Project Canvas |
| Bid-Ready Vault | The compliance-document module, named for its primary use case: assembling proof documents for tender bids |
| Compliance Pack | A single combined PDF export of selected Bid-Ready Vault documents |
| EDIT_DOC | Internal in-memory working copy of whatever document is currently being edited on screen, kept separate from the persisted `STATE` record until explicitly saved |

## 17. Appendix B — File Inventory

| File | Purpose |
|---|---|
| `index.html` | The entire application — UI, logic, and print templates |
| `keygen.html` | Standalone tool for generating a valid activation license key for a given company name/registration number |
| `README.md` | Setup/ownership notes, including the instruction to change `SECRET_SALT` before commercial sale |
| `bizready-apps/` | Packaging scaffolding: `capacitor-app/` (Android/iOS), `electron-app/` (Windows/Mac/Linux), `icons/` (generated app icon set), and a build guide |

---
*This document reflects the system as of 3 July 2026. It should be reviewed and updated whenever the data model, validation rules, or packaging approach change materially.*
