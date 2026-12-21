# Ramy Mohamed

**Backend and full-stack developer.** I build complete systems on Node.js, TypeScript and PostgreSQL, from the database and the API to the final screen, with Arabic-first interfaces done right.

Portfolio: **[ramymohamed1.github.io](https://ramymohamed1.github.io/)** · Email: **[ramyelkot9@gmail.com](mailto:ramyelkot9@gmail.com)**

Mansoura, Egypt.

---

## What I am working on

- **Nexora**, an adaptive computer-skills platform for learners aged 10 to 18, built with two other developers. My part is the server and the data model: a skill graph, attempts turning into mastery, parent links, subscriptions and Paymob payment events.
- **InvoiceDesk**, invoicing for freelancers, where the interesting problem is typesetting an Arabic invoice into a PDF format that knows nothing about Arabic.

## Work

| Project | What it is | Stack | Live |
| --- | --- | --- | --- |
| [Grocery POS](https://ramymohamed1.github.io/work/grocery-pos.html) | Shop operations for an Egyptian grocery: barcode sales, returns, credit by customer, shift and drawer reconciliation, daily report, spices by the gram, appliances by serial. Zero dependencies: Node 22 with the built-in SQLite driver. | Node.js 22, `node:sqlite`, vanilla JS, service worker | [Open the till](https://grocery-pos-73ce.onrender.com/) |
| [InvoiceDesk](https://github.com/Ramymohamed1/invoicedesk) | Invoicing and receivables for freelancers: clients, line items and tax, due dates, a public invoice link the client opens with no account, and the same invoice as a PDF in Arabic or English. | Express 5, TypeScript, Prisma, PostgreSQL, PDFKit | [Sample invoice](https://invoicedesk-8ezx.onrender.com/i/yN2_EMOvbb2g) |
| [Store X](https://github.com/Ramymohamed1/store-x) | A whole store for a small shop: server-rendered pages, cart, discount codes, checkout with cash on delivery or an InstaPay reference, order lookup, accounts, and an admin panel for orders, stock and coupons. | Express 5, TypeScript, EJS, PostgreSQL | [Open the store](https://store-x-yegz.onrender.com/) |
| [Nexora](https://github.com/Ramymohamed1/Nexora) | Adaptive computer-skills platform for learners aged 10 to 18: skill graph, activities with hints and misconceptions, mastery, recommendations, parent links, subscriptions. | Express 5, TypeScript, Prisma, PostgreSQL, Redis, Docker, GitHub Actions | — |
| [Dental clinic demo](https://ramymohamed1.github.io/work/dental-clinic.html) | Booking engine, deposit flow and staff screens for a dental clinic: slot holds, a deposit state machine, a refund window measured from the first booking, agenda, patient file. Private repository, fictional data. | Node.js, Express, SQLite, server-rendered views | — |
| [Tazakr](https://github.com/Ramymohamed1/tazakr) | Morning and evening adhkar with their sources, a daily Quran portion that remembers your page, and prayer times computed on the device for 1,636 cities. Works offline, installs to the home screen. | Vanilla JS, service worker, GitHub Pages | [Open the app](https://ramymohamed1.github.io/tazakr/) |
| [restaurant-reservation-api](https://github.com/Ramymohamed1/restaurant-reservation-api) | Table-booking API with capacity per slot, OTP phone verification and WebSocket updates. A team project: I built the categories module, reservation update and delete with live push, and fixed slot generation and the availability check. | NestJS, TypeScript, PostgreSQL, Redis, Socket.IO | — |

Each case study on the portfolio carries the problem, what I built, the hardest part, and the outcome. Screenshots are the running app at load time, on desktop and on a phone. Where there is no deployed build, there is no screenshot.

## Stack

- **Server**: Node.js · Express 5 · NestJS · TypeScript · Zod · JWT
- **Data**: PostgreSQL · Prisma · SQLite · MongoDB / Mongoose · Redis
- **Interface**: HTML / CSS · EJS server rendering · React · Arabic type and RTL · service workers
- **Delivery**: Docker · GitHub Actions · OpenAPI · Linux · Render

## How I work

Small commits with messages that say what changed and why. A pull request for anything that is not trivial. Tests, or a real run against the real scenario, before I call something done: the grocery till has two suites of 61 and 102 checks, and the clinic demo has 39 tests over the deposit and refund rules.

Arabic is not a translation layer on top of an English interface. It is the original, the direction is set from the first element, and the numbers read the way an Egyptian reads them.
