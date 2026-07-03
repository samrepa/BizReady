# BizReady — Seller Notes

BizReady is a single offline HTML file (`index.html`) sold once-off to one company. It needs no server, no install, and no internet connection. This page covers what you need to know to sell it.

## 1. Change the secret salt before selling

Both `index.html` and `keygen.html` contain this line near the top of their `<script>`:

```js
const SECRET_SALT = "SECRET_SALT_CHANGE_ME";
```

Before you sell BizReady to anyone, change this value in **both files** to your own private string (e.g. a long random phrase only you know). The salt is what makes license keys impossible to guess — if you leave the default in place, anyone who reads the code could generate their own valid keys.

The salt in `index.html` and the salt in `keygen.html` must be **identical** for a given customer, or the keys `keygen.html` produces won't activate that customer's copy of `index.html`.

## 2. Generate a customer's license key

1. Open `keygen.html` on your own computer (never send this file to a customer).
2. Enter the customer's company legal name and registration number exactly as you expect them to type them into BizReady's activation screen.
3. Click "Generate license key" — it produces a key in the form `XXXX-XXXX-XXXX`.
4. Send the customer their `index.html` file along with that license key, and tell them to enter their company name, registration number, and this key exactly as you used them, on first launch.

The license key is never shown, printed, or stored anywhere inside `index.html` after activation — only the company name and registration number appear on printed documents.

## 3. Deliver the product

Two options:

- **Send the file.** Email `index.html` as an attachment (or share via a file link). The customer saves it anywhere on their computer or phone and opens it in a browser — no install needed.
- **Host it.** Upload `index.html` to any static web host or internal file server and give the customer the link. It still works fully offline once loaded, since it makes no network calls after the page loads.

Do not send `keygen.html` to customers under any circumstances.

## 4. Use a unique salt per customer

Each customer build should ideally use its own unique `SECRET_SALT` value (change it in their copy of `index.html`, and use the matching value in your own private `keygen.html` copy — or just re-open `keygen.html`, change the salt, generate the key, then change it back). This means a leaked salt or key only affects one customer, not your entire customer base.

A simple way to manage this: keep a private spreadsheet of customer name → salt used → key issued, and duplicate `index.html` per customer before changing its salt.
