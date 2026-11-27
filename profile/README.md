# bill&go

Software for restaurants, cafés, shops and the teams behind them, made in Phnom Penh.

- **[BasilBook](https://billandgo.app)**: the all-in-one restaurant platform for Cambodia. A POS at the counter on any tablet or computer, a console for owners and managers, kitchen printing, QR and Telegram Mini App ordering, own-rider delivery, every branch in one place. Its books, at [basilbook.com](https://basilbook.com), keep purchases, what you owe suppliers, recipe costs, stock and waste.
- **[SupportDock](https://supportdock.io)**: feedback and support from inside your app, with screenshots, in one inbox.
- **[DailyBrew](https://dailybrew.work)**: staff check in by QR or NFC, and DailyBrew keeps their shifts and hours.

## Open source: Cambodian payments

KHQR and the banks' payment APIs, as small libraries with no framework, for Node (written in TypeScript, with types; ESM and CommonJS) and PHP 8.1+. MIT licensed. The same code runs BasilBook in production.

| | Node (npm) | PHP (Composer) |
|---|---|---|
| **KHQR**: encode, decode and draw KHQR codes; a Bakong client | [`@basilbook/khqr`](https://www.npmjs.com/package/@basilbook/khqr) · [source](https://github.com/Bill-and-Go/khqr-js) | [`basilbook/khqr`](https://github.com/Bill-and-Go/khqr-php) |
| **ABA PayWay**: QR payments, checks, refunds, webhooks | [`@basilbook/payway`](https://www.npmjs.com/package/@basilbook/payway) · [source](https://github.com/Bill-and-Go/payway-js) | [`basilbook/payway`](https://github.com/Bill-and-Go/payway-php) |
| **Canadia Bank** KHQR: create, check, refund | [`@basilbook/canadia`](https://www.npmjs.com/package/@basilbook/canadia) · [source](https://github.com/Bill-and-Go/canadia-js) | [`basilbook/canadia`](https://github.com/Bill-and-Go/canadia-php) |
| **ACLEDA** ToanChet Pay KHQR: open, check, refund | [`@basilbook/acleda`](https://www.npmjs.com/package/@basilbook/acleda) · [source](https://github.com/Bill-and-Go/acleda-js) | [`basilbook/acleda`](https://github.com/Bill-and-Go/acleda-php) |

And [`recurrence`](https://github.com/Bill-and-Go/recurrence): calendar-date recurrence maths for JS/TS, with no dependencies.

```sh
npm install @basilbook/khqr
composer require basilbook/khqr
```

Issues and pull requests are welcome on each package's repository.

## Contact

[billandgo.app](https://billandgo.app) · [basilbook.com](https://basilbook.com) · [support@basilbook.com](mailto:support@basilbook.com) · [LinkedIn](https://www.linkedin.com/company/basilbook)
