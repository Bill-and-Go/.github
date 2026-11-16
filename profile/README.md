# BasilBook

Software for restaurants, cafés and shops in Cambodia, made in Phnom Penh.

- **[Bill&Go](https://billandgo.app)**: the POS for restaurants and cafés. A POS at the counter on any tablet or computer, a console for owners, kitchen printing, pick-up ordering and a Telegram Mini App, multi-branch.
- **[BasilBook](https://basilbook.com)**: accounting and operations for restaurants, cafés, shops and service businesses: purchases, what you owe suppliers, recipe costs, stock and waste. It started at a restaurant in Phnom Penh.

## Open source: Cambodian payments

KHQR and the banks' payment APIs, as small libraries with no framework, for Node (written in TypeScript, with types; ESM and CommonJS) and PHP 8.1+. MIT licensed. The same code runs Bill&Go in production.

| | Node (npm) | PHP (Composer) |
|---|---|---|
| **KHQR**: encode, decode and draw KHQR codes; a Bakong client | [`@basilbook/khqr`](https://www.npmjs.com/package/@basilbook/khqr) · [source](https://github.com/basilbook/khqr-js) | [`basilbook/khqr`](https://github.com/basilbook/khqr-php) |
| **ABA PayWay**: QR payments, checks, refunds, webhooks | [`@basilbook/payway`](https://www.npmjs.com/package/@basilbook/payway) · [source](https://github.com/basilbook/payway-js) | [`basilbook/payway`](https://github.com/basilbook/payway-php) |
| **Canadia Bank** KHQR: create, check, refund | [`@basilbook/canadia`](https://www.npmjs.com/package/@basilbook/canadia) · [source](https://github.com/basilbook/canadia-js) | [`basilbook/canadia`](https://github.com/basilbook/canadia-php) |
| **ACLEDA** ToanChet Pay KHQR: open, check, refund | [`@basilbook/acleda`](https://www.npmjs.com/package/@basilbook/acleda) · [source](https://github.com/basilbook/acleda-js) | [`basilbook/acleda`](https://github.com/basilbook/acleda-php) |

```sh
npm install @basilbook/khqr
composer require basilbook/khqr
```

Issues and pull requests are welcome on each package's repository.

## Contact

[basilbook.com](https://basilbook.com) · [support@basilbook.com](mailto:support@basilbook.com) · [LinkedIn](https://www.linkedin.com/company/basilbook)
