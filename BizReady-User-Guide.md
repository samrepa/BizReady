# BizReady — How to Use the Product

**Document version:** 1.0
**Date:** 3 July 2026
**Audience:** BizReady end users (business owners and operators)

---

## 1. What BizReady Is

BizReady is your offline business-documents assistant. It runs entirely on your own computer or device — no internet connection is needed once it's installed, and none of your business or client information ever leaves your device. You use it to create quotes, invoices, delivery notes, completion reports, letters, and compliance/legal documents, all consistently branded with your own company details and colours.

## 2. Getting Started

### 2.1 Activating BizReady

The first time you open BizReady, you'll see an activation screen asking for:
- Your company's legal name
- Your company registration number
- Your license key (supplied to you separately)

Enter all three exactly as issued. If the key doesn't match, you'll see a clear error message — double-check for typos, especially in the registration number. Once activated, BizReady remembers this on your device; you won't need to activate again unless you open it on a different device or clear your browser data.

**Tip:** activation permanently ties your license to the company name and registration number you enter, so make sure they're correct and final before confirming.

### 2.2 Setting Up Your Company Profile

Go to **Settings** (bottom of the sidebar) right after activating. Here you'll fill in:
- Trading name, address, phone, email
- VAT number (leave blank if you're not VAT-registered — BizReady will simply not add VAT to your documents)
- Banking details (shown on invoices so clients know how to pay you)
- Brand colours (used across every document you print)
- Document numbering — the prefix and starting number for quotes, invoices, SLAs, NDAs, and delivery notes (e.g. "INV-2026" starting at 1)
- Default terms and a footer note that appears on every document

You can come back and change any of this at any time — future documents will use the updated details (documents you've already created keep whatever was true when you made them).

## 3. Managing Clients

Go to **Clients** in the sidebar to add a new client: name/company, registration number, contact person, phone, email, address, VAT number, and any notes. You don't have to create a client to make a quote — see §4.1 below — but saving a client here means you can quickly re-use their details next time and see their full history in one place.

Click into any client to see their **Client Dashboard**: every project, quote, invoice, and delivery note ever created for them, in one screen.

## 4. Quotes

### 4.1 Creating a Quote

Go to **Quotes → New Quote**. You'll see:
- **Client** — optionally link a saved client (auto-fills their details), or leave it blank and type the "Bill To" details directly for a once-off customer. Either way works; linking a client just saves you re-typing next time.
- **Line items** — add as many rows as you need: description, quantity, unit (e.g. "each", "m²", "hour"), and unit price. The total is calculated for you.
- **Discount** — optional, either a fixed amount or a percentage.
- **Validity date** — defaults to 30 days from today (configurable in Settings).

You must have at least one line item with a description and a quantity before you can save — BizReady will tell you if something's missing.

### 4.2 Saving, Printing, and Sending

- **Save quote** stores it without printing.
- **Save & print / Download PDF** saves it and opens your browser/device's print dialog — choose "Save as PDF" there to get a PDF file, or print directly.
- Use the status buttons (Draft, Sent, Accepted, Declined, Expired) to track where the quote stands.

**Tip for a clean PDF:** in the print dialog, open "More settings" and switch off "Headers and footers" — this removes the browser's own date/URL line from the printed page, since that's a browser setting BizReady's page itself can't control.

### 4.3 Converting a Quote to an Invoice or a Project

Once a quote has a client attached, saving it automatically creates a **Project** behind the scenes to keep everything related to that piece of work together — you don't need to do anything extra for this. From an open, already-saved quote you can also:
- **Convert to invoice** — available while the quote is in any status other than Accepted; carries over the same line items, client, and project into a new invoice.
- **Convert to Project** (if not already linked) or **Open linked project** — jumps to the Project Canvas (§8).

## 5. Invoices

### 5.1 Creating and Editing

Works the same way as quotes (§4.1), with a **due date** instead of a validity date. Invoices also show your banking details by default so clients know how to pay you.

### 5.2 Recording Payments

Open an invoice and click **+ Record payment**. Enter the amount, date, and payment method. BizReady keeps a running total: total invoiced, total paid, and balance still due. You cannot record a payment date left blank, and you cannot record more than the outstanding balance — if a client genuinely overpays, adjust the invoice or issue a credit note-style follow-up document instead.

Each payment can be printed as a **standalone receipt** — useful to hand a client proof of a specific payment without reprinting the whole invoice.

### 5.3 Marking an Invoice as Sent

Use the **Mark as sent** button once you've delivered the invoice to your client — this is purely a status marker for your own tracking.

## 6. Delivery Notes

Once you have an invoice, you can generate a **Delivery Note** against it — go to **Delivery Notes → New**, or generate one directly from the invoice or its Project. The delivery note copies the invoice's line items automatically (you can't add or remove items here — a delivery note confirms what was actually handed over against what was invoiced). For each item, tap to toggle it **Delivered** or **Not delivered**, then capture who received the goods/work in "Received by," and print/sign as needed.

## 7. Completion Reports

From a **Project's** page, click **Generate Completion Report**. BizReady automatically pulls together everything linked to that project — the quote, invoice, SLA, and delivery note, if they exist — into a single downloadable report. This opens directly in Microsoft Word (it downloads as a `.doc` file); you can then edit it further before sending it to a client, for example to add a project narrative or photos.

You can also see every completion report opportunity in one place under **Completion Reports** in the Transactional Suite section of the sidebar.

## 8. Projects

Every quote or invoice you create for a real client is automatically tracked as part of a **Project** — you don't need to remember to set this up. Go to **Projects** in the sidebar to search and browse every project across all your clients. Open any project to see its **Project Canvas**: a visual progress bar (Planning → Accepted → Active → Invoiced/Settled) plus every linked quote, invoice, and delivery note in one place, and buttons to generate a delivery note or completion report directly.

The progress bar updates itself based on your actual documents (e.g., it moves to "Accepted" the moment a linked quote is marked Accepted) — you can also manually set a project's own status (Planning, In Progress, Completed, On Hold) separately, for your own internal tracking.

**Walk-in/once-off work:** if you create a quote or invoice with no client attached, no project is created — this is expected, since a project always belongs to a specific client.

## 9. Bid-Ready Vault (Compliance Documents)

Go to **Bid-Ready Vault** in the Operational Suite to store proof documents you'll need for tenders or client vetting: insurance certificates, tax clearance, licenses, safety certifications, and so on. For each one, capture a title, category, reference number, responsible person, issue date, and expiry date (or tick "does not expire"). You can attach the actual file (up to 1.5MB per document).

When you need to submit a tender pack, select the relevant documents and export a single combined **Compliance Pack** PDF — much faster than gathering scattered files by hand.

**Keep an eye on expiry dates** — documents nearing or past expiry are flagged so you're not caught out submitting outdated proof.

## 10. SLA Generator and Mutual NDA

Both work the same way: go to **SLA Generator** or **Mutual NDA**, optionally pick a client and project, and BizReady drafts a standard agreement for you to review and adjust. These are starting templates, not legal advice — read through the wording (especially scope of services and commercial terms) and adjust for your specific situation before sending anything to a client. Both require an effective date and non-empty agreement text before they can be saved.

## 11. Letters

Go to **Letterhead & Letters** for free-form correspondence — anything that doesn't fit the structured document types above. Fill in the date, recipient, subject, and body text; it prints on your branded letterhead. A recipient and body are both required before saving.

## 12. Email Signature and Digital Business Card

Under the Identity Suite:
- **Email Signature** generates a ready-to-use HTML signature block from your name, job title, direct phone, and website (layered on your company details from Settings) — copy it into your email client's signature settings.
- **Digital Business Card** produces a shareable card including an offline-generated QR code, useful for sharing your contact details quickly in person or digitally.

## 13. Backing Up Your Data

Since everything lives only on the device you're using, go to **Settings → Export/Import** regularly to download a backup file of your entire BizReady database. Keep this file somewhere safe (it contains all your business and client data, unencrypted, so treat it like any sensitive document). To move your data to a new device or restore after a problem, use **Import** with that same backup file.

**Important:** the Windows, Android, and iOS versions of BizReady (if you're using a packaged app rather than a browser) each keep their own separate data — they don't automatically sync with each other. Use Export/Import to move data between them if you need to.

## 14. Frequently Asked Questions

**Do I need an internet connection to use BizReady?**
No — everything works fully offline, including creating and printing documents. You'd only need a connection to email a saved PDF or backup file to someone else.

**What happens if I lose my device?**
Whatever data hasn't been backed up via Export/Import is lost with the device — BizReady itself doesn't store anything in the cloud. Back up regularly, especially before any device change.

**Can more than one person use BizReady in my business?**
BizReady is built around a single operator per install today. There's no separate login or permissions system for multiple staff members working in the same installation.

**Why can't I save a quote/invoice with no line items?**
BizReady requires at least one properly filled-in line item (a description and a quantity greater than zero) before saving — this avoids accidentally creating a blank or R0 document.

**I entered a negative quantity or price by mistake — what happens?**
BizReady automatically treats negative quantities/prices as zero, so they can't silently distort your totals.

**Can I invoice a client without adding them as a saved Client first?**
Yes — type their details directly into the "Bill To" section of the quote/invoice. Saving them as a full Client is optional and just makes it faster to reuse their details next time.

**My printed document shows the browser's date/time and file path — how do I remove that?**
That line comes from your browser's own print settings, not from BizReady. In the print dialog, open "More settings" and turn off "Headers and footers."

## 15. Getting Help

If something doesn't behave as described here, check the *BizReady — System Analysis Documentation* for a deeper technical reference, or reach out to whoever provided your license for support.
