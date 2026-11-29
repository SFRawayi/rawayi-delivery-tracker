# Upgrading the Rawayi Delivery Tracker to Rawayi Admin

The upgrade uses what the tracker already has: the same Google Sheet, the same logins, the Shopify token and ProShip login in `ExchangeSettings.gs`, and the same link (`sfrawayi.github.io/rawayi-delivery-tracker`). It takes about 15 minutes.

## What's in this folder

| File | Where it goes | What changed |
|---|---|---|
| `Admin.gs` | Apps Script, **new file** | All the new features: orders with products, NDR, Products, Collections, Analytics, Picklist, Creative links, AI. Everything sits inside `RawayiAdmin`, so nothing clashes with your other scripts. |
| `Code.gs` | Apps Script, **replace** | One change: actions starting with `adm.` are passed to `Admin.gs`. Logins, users, Packed by, Returns and Exchanges are untouched. |
| `Tracker.gs` | Apps Script, **replace** | Adds an **NDR Reason** column to *Live Orders*, read from ProShip for orders that are Not Serviceable, Failed Delivery, Lost, Damaged or Shipment Held. The token and ProShip login now come from `ExchangeSettings.gs`, so this file has no passwords in it. |
| `index.html` | GitHub, **replace** | The new Shopify-style app. |
| `classic.html` | GitHub, **new file** | Your current app, unchanged except that it can open inside the new one. It powers **Packed by**, **Customer returns** and **Exchanges** in the left bar, and is still available on its own at `/classic.html`. |
| `config.js` | GitHub, keep | Same file and same URL, so nothing to change. |

`Return.gs`, `Exchange.gs` and `ExchangeSettings.gs` stay exactly as they are.

## Steps

**1. Back up (1 min).** In Apps Script, open `Code.gs` and `Tracker.gs` and copy each into a text file on your computer.

**2. Update the scripts (3 min).** Open the tracker's Google Sheet, then **Extensions → Apps Script**.
- Open `Code.gs`, select all, and paste the new `Code.gs`. Save.
- Open `Tracker.gs`, select all, and paste the new `Tracker.gs`. Save.
- Click **+ → Script**, name it `Admin`, and paste `Admin.gs`. Save.

**3. Run the first sync (2–5 min).** In the function dropdown, pick **`setupAdmin`** and click **Run**. Approve permissions if asked.
- This creates hidden tabs (`_AdminOrders`, `_AdminProducts`, `_NDR`, `_Picklists`, `_CreativeLinks`) and a 15-minute timer (`runAdminSync`).
- It also pulls the last **60 days** of orders with their products. That can take two or three runs of the timer to finish.

**4. Publish the new backend version (1 min).** Go to **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**. The URL stays the same, so `config.js` doesn't change.

**5. Update GitHub (2 min).** In `sfrawayi/rawayi-delivery-tracker`, upload `index.html` (replacing the old one) and `classic.html`. Within a minute, the link opens the new app. Everyone signs in with the same username and password as before.

> Never upload `ExchangeSettings.gs` (or any `.gs` file) to GitHub. That repository is public.

**6. Let the app make changes in Shopify (5 min).** Your current token was set up to read orders and products. To edit products and prices, reorder collections, create creative links, add tags and notes, and mark orders fulfilled, it needs write access:
- Shopify admin → **Settings → Apps and sales channels → Develop apps**
- Open the app whose token is in `ExchangeSettings.gs` (it starts with `shpat_9e6e…`)
- Go to **Configuration → Admin API access scopes** and tick:
  `read_orders, write_orders, read_products, write_products, read_inventory, write_inventory, read_locations, read_merchant_managed_fulfillment_orders, write_merchant_managed_fulfillment_orders, read_publications, write_publications`
- Click **Save**, then **Install/Update app**.
- If Shopify shows a new token, paste it into `SHOPIFY_TOKEN` in `ExchangeSettings.gs`.

Until this is done, everything that reads data works, and saving to Shopify shows a "Shopify refused the request (403)" message.

**7. Turn on Sale recommendations (optional).** In Apps Script, open **Project Settings → Script properties → Add**: `ANTHROPIC_API_KEY` = your Claude API key.

## Checking the NDR reason

After the next tracker run (every 30 minutes), *Live Orders* gets an **NDR Reason** column. ProShip's exact field name for the reason isn't in the documentation available to me, so `Tracker.gs` looks for the usual names (`ndrReason`, `remarks`, `reason`…).

If the column stays empty for orders in NDR:
1. Open `Tracker.gs` and find `function debugProshipNdr`.
2. Put an NDR order's AWB in its first line: `awb = awb || '19108…';`
3. Run it and send me what **View → Logs** shows. Then I can point it at the exact field.

## Daily script time

Every 15–30 minutes, four timed scripts now run: Tracker, Returns, Exchanges and Admin. A **free Gmail** account gets about 90 minutes of timed-script running per day, and a Google Workspace account gets 6 hours.

The Admin sync only writes to the sheet when something has actually changed, to keep its share small. If you ever get an email saying *"Service using too much computer time for one day"*, open `Admin.gs` and change `everyMinutes(15)` in `ensureTimer_` to `everyMinutes(30)`. Then delete the `runAdminSync` trigger (clock icon) and run `setupAdmin` again.

## What's where in the new app

- **Orders:** last 60 days, with products, payment, fulfilment, delivery status and location from *Live Orders*, and who packed it.
  - Tabs: Unfulfilled, Not shipped, Pickup pending, In transit, Out for delivery, Delivered, Failed delivery, Stuck, Lost / damaged, RTO, Cancelled.
  - The "stuck" rules are the same as before: pickup pending 3+ days, in transit 7+ days, or Delayed / Held / Not Serviceable.
- **NDR:** Not Serviceable / Failed Delivery / Lost / Damaged / Shipment Held, with ProShip's reason, the reattempt counter, an Excel download, and conversion %.
- **Delivery tracker:** Packed by (admins), Customer returns and Exchanges. These are your existing screens.
- **Store:** Products, Collections, Analytics.
- **Operations:** Picklist, Creative links, Sale recommendations.
- **Settings → Users:** the same `_AppUsers` list. "Staff" is your current "viewer" role.
