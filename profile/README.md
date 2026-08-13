> [!IMPORTANT]
> **Exchange Rate API has joined [AllRatesToday](https://allratestoday.com).** Existing API keys and endpoints (`exchange-rateapi.com/api/*`) keep working unchanged. New signups, docs, and guides now live at [allratestoday.com](https://allratestoday.com) — which also serves **official published rates from 54 central banks and 3 national tax authorities** for tax, audit, and compliance work: [coverage map & docs](https://allratestoday.com/central-bank-rates-api/).

## Free Exchange Rate API for 160+ Currencies

[![Powered by Exchange-RateAPI](https://img.shields.io/badge/Powered%20by-Exchange--RateAPI-blueviolet.svg)](https://exchange-rateapi.com)

[![API Status](https://img.shields.io/badge/API-Online-brightgreen)](https://exchange-rateapi.com) [![License](https://img.shields.io/badge/license-MIT-blue)](https://github.com/Exchange-RateAPI)

**Exchange Rate API** provides accurate, real-time and historical currency exchange rate data through a simple REST API. Mid-market rates from institutional interbank market data, fetched live — no markup, no spread.

### Quick Start

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://exchange-rateapi.com/api/v1/rates?source=USD&target=EUR,GBP,JPY"
```

```json
[
  { "source": "USD", "target": "EUR", "rate": 0.9234, "time": "2026-05-25T12:00:00Z" },
  { "source": "USD", "target": "GBP", "rate": 0.7891, "time": "2026-05-25T12:00:00Z" },
  { "source": "USD", "target": "JPY", "rate": 149.52, "time": "2026-05-25T12:00:00Z" }
]
```

### Official Central Bank Rates

The rates above are **mid-market** — the live interbank midpoint, right for pricing, converters and display. They are not what a tax filing needs. Filings, customs declarations, audits and statutory accounts require the **official rate published by the named central bank** for a given date: fixed, citable, and unchanged after publication.

That API lives on AllRatesToday — **54 central banks and 3 national tax authorities**, over 8 million published rates, the oldest reaching back to 1914. It is not served on the `exchange-rateapi.com` host, but the same account and API key work:

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://allratestoday.com/api/v1/central-bank/ecb/latest?source=EUR&target=USD"
```

```json
{
  "bank": "ecb",
  "rate_date": "2026-08-12",
  "source": "EUR",
  "target": "USD",
  "rate": 1.1545,
  "rate_type": "reference",
  "derived": false,
  "method": "published"
}
```

| Endpoint | Returns |
|----------|---------|
| `/api/v1/central-banks` | Every covered source — home currency, rate types, latest date, depth of history |
| `/api/v1/central-bank/{bank}/latest` | The bank's most recent published table — free tier included |
| `/api/v1/central-bank/{bank}/{YYYY-MM-DD}` | The official table in force on that date |
| `/api/v1/central-bank/{bank}/history` | Daily series for one pair over a date range |
| `/api/v1/central-bank/{bank}/availability` | Which dates the bank actually published |

Every response carries the institution's own publication date, so a weekend or holiday returns the table that was legally in force (flagged `published_on_requested_date: false`). Pairs a bank does not print directly are computed from its own table and flagged `derived` — an official rate is never confused with one we calculated. Add `?format=csv`, `xml` or `xlsx` for the spreadsheet an auditor asks for.

Coverage spans the ECB, US Federal Reserve (H.10), Bank of England, People's Bank of China, Reserve Bank of India, Bank of Canada, Bank of Japan, Swiss National Bank, Central Bank of Sri Lanka and 45 more, plus HM Revenue & Customs, the US Treasury and Swiss customs (BAZG) for tax work. Each source also has a zero-dependency npm package — see the [coverage map](https://allratestoday.com/central-bank-rates-api/).

### Official SDKs

| Language | Package | Install |
|----------|---------|---------|
| **JavaScript/TypeScript** | [@exchangerateapi/sdk](https://www.npmjs.com/package/@exchangerateapi/sdk) | `npm i @exchangerateapi/sdk` |
| **Python** | [exchangerateapi](https://pypi.org/project/exchangerateapi/) | `pip install exchangerateapi` |
| **PHP** | [exchangerateapi/sdk](https://packagist.org/packages/exchangerateapi/sdk) | `composer require exchangerateapi/sdk` |

### Links

[Website](https://allratestoday.com) | [API Docs](https://allratestoday.com/docs/) | [API Reference](https://allratestoday.com/api-reference/) | [Central Bank Rates](https://allratestoday.com/central-bank-rates-api/) | [Get Free API Key](https://allratestoday.com/register/) | [Pricing](https://allratestoday.com/pricing/)
