# Sweet Mishpuchah — IndexM Website

IndexM is the upgraded, fully working version of your IndexE site. It keeps the
exact same look and feel, but adds real ordering, customer accounts, review
moderation, an English ⇄ Russian toggle, and Google Sheets + email integration.

> **TL;DR for editing:** almost everything you'll ever change lives in two
> clearly-marked spots — the **cake list** at the top of the `<script>` in
> `IndexM.html` and the **CONFIG block** at the top of `Code.gs`.

---

## What's in this repo

| File | What it is |
|------|------------|
| `IndexM.html` | The whole website (home, gallery, order/checkout, reviews, contact, account/admin). One file, just like IndexE. |
| `Code.gs` | The Google Apps Script backend (orders, accounts, reviews, contact, calendar, receipts, emails). |
| `Receipt.html` | The professional PDF receipt that is emailed to the customer and to you. |
| `appsscript.json` | Apps Script project manifest (permissions + web-app settings). |

### How it works
- Deployed as a **Google Apps Script Web App**, the page talks to `Code.gs`
  through `google.script.run`, which reads/writes your Google Sheet and sends
  email.
- Opened as a **plain file** (e.g. double-clicked, or hosted statically), the
  page automatically falls back to an offline “preview” mode that stores
  everything in the browser, so you can click around and test without deploying.

---

## One-time setup & deployment

1. Go to <https://script.google.com> → **New project**.
2. Create three files with these **exact names** and paste in the matching file
   from this repo:
   - `Code.gs`  (Apps Script → a `.gs` file)
   - `IndexM.html`  (Apps Script → **File ▸ New ▸ HTML**, name it `IndexM`)
   - `Receipt.html`  (HTML file named `Receipt`)
   - (Optional) Project Settings ▸ “Show appsscript.json” and paste `appsscript.json`.
3. In `Code.gs`, confirm `SHEET_ID` points to your Google Sheet (it already does).
   Open that sheet once so it exists; the tabs **Orders, Users, Reviews,
   Contact, PasswordResets** are created automatically on first use (or run the
   `setupSheets` function once from the editor).
4. **Deploy ▸ New deployment ▸ Web app.**
   - *Execute as:* **Me**
   - *Who has access:* **Anyone**
   - Authorize the permissions when prompted (Sheets + Gmail).
5. Open the web-app URL. Done — that URL is your live site.
6. **Make yourself the admin:** on the live site, go to **Account ▸ Create
   Account** and sign up with **thesweetmishpuchah@gmail.com**. That email is
   automatically given admin powers (review moderation + password help).

---

## Editing the things you'll actually change

### ➕ Add / edit a cake (and its extra design photos)
Open `IndexM.html`, find `const CAKES = [` near the top of the `<script>`.
Each cake looks like this:

```js
{
  id:0, name:"Medovik", nameRu:"Медовик", category:"Classic",
  tag:"Best Seller", tagRu:"Хит продаж",
  img:"https://i.imgur.com/Q62En7b.jpeg", price:"$100",
  size:"10 inches.", sizeRu:"10 дюймов.",
  serves:"10–15 people.", servesRu:"10–15 человек.",
  desc:"…english…",      descRu:"…русский…",
  ingr:"…english…",      ingrRu:"…русский…",
  variations:[                       // ← the extra design photos
    { img:"https://i.imgur.com/Q62En7b.jpeg" },          // plain photo, reuses the text above
    { img:"https://i.imgur.com/jE6fRsM.png",
      name:"Chocolate Glazed Medovik", nameRu:"Медовик в шоколадной глазури",
      desc:"…", descRu:"…", ingr:"…", ingrRu:"…", id:"chocolate-glazed-medovik" }
  ]
}
```

- **More photos of the same cake:** add more `{ img:"…" }` entries to
  `variations`. The arrows in the popup flip through them.
- **A photo that is really a different flavor/option:** give that variation its
  own `name` / `desc` / `price` / `id` and it becomes its own “Add to cart” item.
- `id` numbers must stay unique. To add a brand-new cake, copy a block, bump the
  `id` to the next number, and update **28** → **29** in the hero “Cake
  Varieties” stat if you like.

The **ribbon** and the **gallery** both read this same list, so editing here
updates both automatically.

### 📅 Order calendar (blocked days)
In **`Code.gs`** → CONFIG (and mirrored in `IndexM.html` → `var CONFIG`):

```js
const BLOCK_BEFORE_DAYS      = 3;  // days blocked starting from today (moves with the date)
const BLOCK_AFTER_ORDER_DAYS = 2;  // days blocked after each booked order
const MAX_ORDERS_PER_DAY     = 2;  // orders allowed on the same day
```

`BLOCK_BEFORE_DAYS = 3` means the next 3 days from *today* are never available,
and it slides forward automatically every day. Change the number to change the
window. (Keep the `CONFIG` values in `IndexM.html` the same as `Code.gs`.)

### 💳 Payment handles / pickup address / bakery name
`Code.gs` → CONFIG:

```js
const BAKERY_NAME    = "Sweet Mishpuchah";
const PICKUP_ADDRESS = "2404 East 28th Street, Brooklyn, New York, 11235";
const PAYMENT_HANDLES = {
  zelle:"thesweetmishpuchah@gmail.com", venmo:"@sweetmishpuchah",
  cashapp:"$sweetmishpuchah", cash:""
};
```

### 📣 Promotion banner text
`IndexM.html` → the translations object → `promo.title`, `promo.line1`,
`promo.line2` (both `en:` and `ru:`).

### 🌐 Translations (English / Russian)
All interface text lives in the `I18N = { en:{…}, ru:{…} }` object in
`IndexM.html`. Cake text uses the `…Ru` fields shown above. If a Russian field
is left blank, the English version is shown automatically.

### 🧾 Receipt
`Receipt.html` is the emailed PDF. It already says **Sweet Mishpuchah** and
includes items, total, cake writing, payment instructions, and pickup address.

---

## Feature checklist (what was built)

- ✅ Ribbon is now the **first** thing on the homepage, above the family-owned
  artisan bakery section, with the rich **descriptions + ingredients** added.
- ✅ **Attention Special Promotion** banner sits under the ribbon, before the
  artisan section.
- ✅ Ribbon **and** gallery share one cake list; arrows flip between **multiple
  design photos** of the same cake.
- ✅ Cakes use **Add to Cart**; the order page is a real **checkout cart** with
  only: order date (moving blocked calendar), full name, phone, email, cake
  writing, payment method (Zelle / Cash App / Venmo / Cash), **Place Order** and
  **Clear Cart**.
- ✅ **Customer accounts** (sign up / sign in), **order history**, and ordering
  from your account.
- ✅ **Admin account** (thesweetmishpuchah@gmail.com): approve/reject reviews
  before they appear, and **reset passwords / sign out** locked-out customers.
- ✅ **Forgot-password** flow for customers (emailed reset code).
- ✅ **Reviews** are moderated before they show publicly.
- ✅ **Contact form** emails you at thesweetmishpuchah@gmail.com; “Lead Time”
  renamed to **Bake Time**.
- ✅ **English ⇄ Russian** toggle for the entire site.
- ✅ Decorative emojis on the homepage replaced with **cake photos**.
- ✅ Orders + emailed **PDF receipt** to the customer and to you; everything
  saved to Google Sheets.
- ✅ Mobile + desktop responsive, same modern look as IndexE.

---

## Notes
- Passwords are stored hashed (SHA-256 + per-account salt) in the `Users` tab.
- The displayed contact phone is “Available on request” (your live site blocked
  an automated read of the number — change it in `IndexM.html` → `contact.phoneValue`
  whenever you'd like to show a real number).
- Two Google Sheets weren't both provided, so all data lives in **one
  spreadsheet with separate tabs**. To split later, change `SHEET_ID`/tab
  constants in `Code.gs`.
