# CartSplit privacy policy

Last updated: December 2, 2026

CartSplit is a Chrome extension. It splits an online grocery or delivery order among the people you shop with. This policy covers what it reads, what it keeps, what it sends, and what it never does.

## In short

- CartSplit saves your households, orders and splits in your browser. There are no CartSplit accounts or servers, and nothing is uploaded to the developer.
- **No analytics or telemetry of any kind.** No ads, no tracking, and nothing is sold or shared.
- Spending insights and Smart auto-assign learning are computed on your device from your own saved orders.
- CartSplit Pro is optional: a one-time $4.99 purchase, with no subscription. A 7-day free trial needs only an email. Payment goes through ExtensionPay and Stripe: ExtensionPay gets your email and your payment and trial status, and Stripe handles your card. CartSplit never sees your card details.

## What CartSplit reads

CartSplit reads your cart only on stores you enable, and only while you're on that store's website:

- the cart items shown on the page: names, quantities and prices;
- the store's own replies to its cart requests on that page (for example, the updated cart after you add an item);
- the order summary: subtotal, fees, tip, tax and total, including any gift card or account credit amount the summary shows.

**Live cart updates.** This setting is on by default. With it on, CartSplit may load a store's cart page once, using your existing session, after you change your cart elsewhere on that site. It only reads that page. Turn it off under Stores.

**extensionpay.com.** CartSplit includes ExtensionPay's small script for extensionpay.com pages. It passes "paid" and "trial started" messages from ExtensionPay's own checkout and trial pages to CartSplit, so Pro turns on straight away. It reads nothing else on those pages.

CartSplit never reads or saves:

- passwords, cookies, card numbers or bank details;
- your delivery address;
- the full content of pages;
- your browsing history.

## What CartSplit saves, and where

CartSplit saves the following in Chrome's extension storage on your computer (`chrome.storage.local`):

- your households and the names you type for the people in them;
- your orders: the store, item names, quantities, prices and order totals (with any gift card or credit amount the store's summary showed), who each item is assigned to, who paid, and any final receipt total you enter;
- Venmo usernames, Cash App $cashtags and PayPal.me names you add for people, used only to build payment links;
- payments you record with Settle up;
- Smart auto-assign rules you add, splits you chose to reuse, and which items you marked taxable;
- your settings, and your last known Pro status (so Pro keeps working offline).

None of this leaves your computer, and CartSplit doesn't copy it to Chrome sync.

**ExtensionPay's synced storage.** ExtensionPay's code inside CartSplit keeps its own items in Chrome's synced extension storage (`chrome.storage.sync`). If you use Chrome sync, Chrome copies them to your other signed-in browsers:

- the time CartSplit was installed;
- once you open checkout, the trial or Restore purchase: a purchase key that ExtensionPay issued for this browser;
- ExtensionPay's last answer about your purchase: whether you've paid, when you paid or started the trial, and the email you used.

## What CartSplit sends, and to whom

Nothing goes to the CartSplit developer.

- **Live cart updates** (above) go to the store's own website, which already holds that cart.
- **CartSplit Pro** (only after you open checkout, the trial or Restore purchase):
  - CartSplit asks extensionpay.com whether you've paid or started a trial, using the purchase key above.
  - Checkout, the trial and Restore purchase open ExtensionPay's and Stripe's own pages. What you enter there, such as your email and card, goes to them under their own terms, not to CartSplit.
  - ExtensionPay keeps your email and your payment and trial status. That lets it tell CartSplit you have Pro, and lets you restore it on another browser.
- **Payment links** (Pro) open Venmo, Cash App or PayPal in a new tab, only when you click one. A link carries the amount and the username or name you added. For Venmo it also carries a short note naming the newest order, such as "CartSplit: H-E-B 11/22". From then on you're on that service's site.
- **Export** and **Save as image** (Pro) save a file to your computer. Where it goes from there is up to you.
- **Copy breakdown** copies a text summary of the split to your clipboard. Where you paste it is up to you.

## Your choices

- **Delete one order:** open Saved orders and delete it.
- **Remove a payment username:** clear it under Balances → Payment usernames and save. This works with or without Pro.
- **Stop CartSplit reading a store:** turn the store off under Stores. This also withdraws Chrome's site access for that store. H-E-B access comes with the install, so to stop CartSplit reading H-E-B, remove the extension.
- **Delete everything:** remove the extension from Chrome. This deletes everything CartSplit saved in this browser. A Pro purchase stays on record with ExtensionPay under your email, so you can restore it later.

## Permissions CartSplit asks for

| Permission | Why |
|---|---|
| `storage` | To save your households, orders and settings in your browser. ExtensionPay's code also uses it for its items above. |
| `scripting` | To run the cart reader only on stores you've enabled. |
| `sidePanel` | To show the split beside the store page. |
| Site access for heb.com (at install) | To read your H-E-B cart. |
| Site access for each other store (only when you enable that store) | To read that store's cart. |
| ExtensionPay's script on extensionpay.com | To pass "paid" and "trial started" from ExtensionPay's pages to CartSplit, as ExtensionPay requires. Chrome lists it as access to extensionpay.com. |

## Children

CartSplit isn't directed at children and doesn't knowingly collect anyone's personal information.

## Changes

If this policy changes, the new version will be posted here with a new date. Any change to what CartSplit collects will also be noted in the extension's release notes.

## Contact

Email adittrp08@gmail.com, or open an issue at https://github.com/adittrp/CartSplit-Legal/issues.
