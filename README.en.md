# DeepSeal — Sales Team Assistant for Telegram and Max

**[Русская версия](README.md)**

An internal system for an online flooring store: a bot in Telegram and Max (a Russian messenger) plus a web version. It covers the daily work of managers, accountants, drivers and management: quotes (KP), invoices in 1C (a Russian ERP), deliveries, supplier requests, product information, payment control and payment orders. Works with text and voice. Up to 25 people use it daily.

> **This is a project showcase.** The production code is private: it contains company details, the client base and bank integrations. This repository describes the goals, architecture and results, and includes a few standalone modules (PDF quote generator, package calculation, payment purpose text) with tests and fictional data.

## Features

**Quotes (KP)**
- Create a quote by product ID from the website, by link or by name: photos and specs come from the site, area is converted to packages with a cutting allowance.
- Several products, own photos, per-item and whole-quote discounts, delivery and lifting, an installation block, a "separate items, no total" mode with its own lead time per item.
- Edit your own quote, find another manager's quote and make a copy for yourself.
- Turn a quote into a 1C invoice in one step.
- Shared quote base for all managers: search by number and product.

**Invoices in 1C**
- Create an invoice from the dialog: company, client, items, discounts, delivery, comment.
- Edit or delete an invoice, get a print PDF (with a payment QR code per GOST R 56042-2014, three legal entities) or a PDF without the comment.
- Shipment documents for an invoice: waybill / TORG-12 / UPD as PDF. VAT invoices get a draft in 1C, the rest a posted document.
- Find an invoice by the client's phone number.
- Add the invoice to the company's own order-control system in Google Sheets (in addition to the CRM).

**Deliveries**
- Full delivery information for any day: addresses, goods, how much the driver collects from the client.
- Add, reschedule or correct a delivery; assign or change the driver.
- Driver documents as PDF: one by one or as a single file for the day.
- Driver payment calculation, pickup requests to suppliers.

**Suppliers**
- Supplier request from a website link: issue an invoice, check stock, reserve the order.
- Email tracking: when a supplier invoice arrives, the bot reads it, checks quantities, adds it to the payments sheet and replies to the supplier at the press of a button.

**Product information**
- By product link, brand or supplier: stock, ordering terms, price list, which manager handles the brand, supplier contacts.

**Voice**
- "Make a quote for 45 m² of Alsafloor with 5% extra", "check stock with the supplier": speech is transcribed, an LLM extracts the intent and parameters, then the same flow runs as with buttons.

**For management**
- Payment and shipment control: every invoice is reconciled against three bank statements, store cash desks and 1C; every evening tomorrow's deliveries are checked, with lists of underpayments and errors.
- Just send the bot a supplier invoice file and it creates a draft payment order in the right bank (duplicate protection, a person signs).
- Daily bank receipts and summaries for past months.

## Screenshots

| Quote by product ID — [video with sound](docs/video/kp_hand.mp4) | Quote by voice, two products — [video with sound](docs/video/kp_voice.mp4) |
|---|---|
| <img src="docs/video/kp_hand.gif" width="300"> | <img src="docs/video/kp_voice.gif" width="300"> |

![Quote with several products](docs/kp_multi.png)

More bot screenshots (quotes, 1C invoices, deliveries, suppliers, payments) are in the [Russian README](README.md#как-это-выглядит) and in [`docs/screens`](docs/screens).

## Web version

A web version on the same data for working from a computer: quotes and 1C invoices share one editor; login is by a code the bot sends in Telegram. An invoice page has every next step: PDF, edit, sales sheet, email to the supplier, UPD, delivery and a client link (a password-free page with the calculation, "Download invoice" and "I want to pay").

![Quote and invoice editor](docs/screens/web_kp_editor.png)

| 1C invoice | All quotes |
|---|---|
| ![Invoice](docs/screens/web_invoice.png) | ![All quotes](docs/screens/web_kp_list.png) |

Client and staff names and contacts in the screenshots are hidden or replaced.

## Problem

- 1C is slow and inconvenient to reach from home or after hours.
- Quotes were assembled by hand in Google Sheets, each manager in their own style, with no shared base.
- Supplier invoices arrive by email; someone had to enter them into the payments sheet, the accountant had to type a payment order for each one, then set the status and send it to the supplier.
- Driver documents (waybills, TORG-12, UPD) were printed one by one for each delivery.
- There was no systematic check that an invoice was fully paid before shipping; discrepancies surfaced at shipment.
- Tasks in work chats got lost.

## Results

| Process | Before | After |
|---|---|---|
| Quote for a client | 15 min | **2.5 min**, a consistent branded PDF |
| Invoice in 1C | 9.5 min | **3.5 min**, from anywhere |
| Supplier payment orders | typed by the accountant | **~40 per day** created and sent automatically |
| Payment reconciliation | manual, up to 1 hour a day | automatic, reported before shipping |

- Deal progression to the next AmoCRM pipeline stage grew by **24%** year over year and by **27%** compared with the three months before launch (store data). There was no control group, since the bot was rolled out to all managers at once. The year-over-year comparison removes seasonality, but part of the growth may come from advertising and prices.
- The payment control service has caught **₽800k** of payment discrepancies before shipment.

## Architecture

```mermaid
flowchart LR
    TG[Telegram] --> BR
    MX[Max] --> BR
    BR[Messenger bridge] --> BOT[DeepSeal Bot<br/>invoices, quotes, deliveries, voice]
    BOT <--> ONEC[(1C OData)]
    BOT <--> GS[(Google Sheets / Drive)]
    BOT --> PDF[PDF: quotes, invoices, documents]
    SW[Supplier Watch<br/>email, payment orders, payment control] <--> GS
    SW <--> BANKS[(Bank APIs)]
    SW <--> MAIL[Email]
    SW <--> BOT
    BOT <--> LLM[LLM: voice, invoices, text]
    SW <--> LLM
```

## Design decisions

- **One codebase, three channels: Telegram, Max and web.** Max messages are converted into the same events as Telegram; replies go back where the request came from; the web version uses the same quote and invoice service. Staff, quotes and invoices share one database.
- **Money goes through a human.** The bot only creates draft payment orders; a person signs them. Duplicate protection and an action log.
- **1C documents by invoice type.** For VAT invoices the shipment document is created as a draft and posted in 1C separately; for the rest it is posted right away.
- **Graceful degradation.** If a bank, 1C or a sheet is unavailable, reconciliation uses the remaining sources, the error goes to the log, and an invoice without confirmation stays "unverified" so it is never marked paid by mistake.
- **Most expensive manual work first.** Quotes and invoices first (most daily time), then payment reconciliation (risk of money errors). Each feature shipped as a minimal version and was refined from staff feedback.

## Engineering highlights

| Problem | Solution |
|---|---|
| Card acquiring lands as one daily sum covering several invoices, sometimes shifted by weekends. | Subset matching of payments to the daily sum (meet-in-the-middle), tolerances for fees and rounding, a ±1–3 business-day window. |
| The sheet says "cash" but the client paid by QR to another company. | The stated method is only the first hypothesis; otherwise the payment is searched in all cash desks, statements and deliveries and flagged "found elsewhere". |
| A quote with any number of products and photos must fit on one page. | Layouts per item count and a scale ladder that shrinks the layout step by step ([kp_pdf.py](src/deepseal/kp_pdf.py)). |
| Quantities must be multiples of packages, with cutting allowance and no extra package due to rounding noise. | A 0.09-package tolerance and a 0.5-unit step for goods sold in halves ([quantity.py](src/deepseal/quantity.py)). |

## In this repository

```bash
pip install -r requirements.txt
python examples/make_demo_kp.py   # quotes appear in output/
pytest -q                         # 14 tests
```

`src/deepseal/` holds the quote generator, package calculation and payment purpose text rules (creating payment orders through bank APIs is in the private part); `examples/` builds sample quotes from fictional data; `docs/` has PNG and PDF samples, bot and web screenshots, GIFs and videos. Bot dialogs, integrations and company data are not included. Floor photos in `examples/photos` are catalogue samples used for the demo; product names are fictional.

## Stack

Python, pyTelegramBotAPI, Max Bot API, 1C OData, Google Sheets / Drive / Gmail API, bank APIs, LLM (DeepSeek) and speech-to-text, SQLite, ReportLab, Pillow, PyMuPDF, Docker, pytest, GitHub Actions.

## My role

The project started with a request from management: optimise internal processes, cut routine work and take load off the managers so they have more time for sales and a calmer working day. There was no ready specification. I analysed how the company works — how managers, accounting, drivers and the director interact, and where time and money are lost — and on that basis designed the bot's logic around the staff's real tasks, set priorities, built and rolled out the solutions. I continue to maintain and develop the system based on feedback and usage statistics.

## License

Code in this repository is MIT, see [LICENSE](LICENSE). DejaVu fonts in `src/deepseal/assets` are under the DejaVu / Bitstream Vera license.
