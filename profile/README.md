> [!IMPORTANT]
> **Exchange Rate API has joined [AllRatesToday](https://allratestoday.com).** Existing API keys and endpoints (`exchange-rateapi.com/api/*`) keep working unchanged. New signups, docs, and guides now live at [allratestoday.com](https://allratestoday.com) — which now also serves **official central-bank rates from 24 central banks** (ECB, US Federal Reserve, Bank of England, People's Bank of China, Reserve Bank of India, Central Bank of Sri Lanka, and more) for tax, audit, and compliance work: [coverage map & docs](https://allratestoday.com/central-bank-rates-api/).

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

### Official SDKs

| Language | Package | Install |
|----------|---------|---------|
| **JavaScript/TypeScript** | [@exchangerateapi/sdk](https://www.npmjs.com/package/@exchangerateapi/sdk) | `npm i @exchangerateapi/sdk` |
| **Python** | [exchangerateapi](https://pypi.org/project/exchangerateapi/) | `pip install exchangerateapi` |
| **PHP** | [exchangerateapi/sdk](https://packagist.org/packages/exchangerateapi/sdk) | `composer require exchangerateapi/sdk` |

### Links

[Website](https://allratestoday.com) | [API Docs](https://allratestoday.com/docs/) | [API Reference](https://allratestoday.com/api-reference/) | [Central Bank Rates](https://allratestoday.com/central-bank-rates-api/) | [Get Free API Key](https://allratestoday.com/register/) | [Pricing](https://allratestoday.com/pricing/)
