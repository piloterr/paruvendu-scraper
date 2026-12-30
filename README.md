<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=paruvendu-scraper"><img src="images/banner.png" alt="ParuVendu Scraper API by Piloterr – scrape ParuVendu data as JSON" width="100%"></a>
</p>

# ParuVendu Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=paruvendu-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr ParuVendu Scraper API** lets you extract public data from ParuVendu as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **ParuVendu Ad API** — Read one ParuVendu used car ad from its URL: price, year, mileage, fuel, engine power, photos, location and dealer details, as JSON.
- **ParuVendu Search API** — List used cars on ParuVendu by make or results page URL, with price, year, mileage, fuel, gearbox and location, for French car market data.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [ParuVendu Ad API](#paruvendu-ad-api) | `/v2/paruvendu/ad` | 100 | Read one ParuVendu used car ad from its URL |
| [ParuVendu Search API](#paruvendu-search-api) | `/v2/paruvendu/search` | 100 | List used cars on ParuVendu by make or results page URL, with price, year, mileage, fuel, gearbox and location, for French car market data. |

## Table of contents

- [How it works](#how-it-works)
- [ParuVendu Ad API](#paruvendu-ad-api)
- [ParuVendu Search API](#paruvendu-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=paruvendu-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## ParuVendu Ad API

Read one ParuVendu used car ad from its URL: price, year, mileage, fuel, engine power, photos, location and dealer details, as JSON.

`GET | POST https://api.piloterr.com/v2/paruvendu/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of a used car ad on paruvendu.fr, ending with the ad reference, such as a url value returned by ParuVendu Search. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/paruvendu/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.paruvendu.fr/a/voiture-occasion/peugeot/308/1299168484A1KVVOPE308",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ParuvenduAd = {
  id?: string;
  url?: string;
  fuel?: string;
  make?: string;
  name?: string;
  year?: number;
  color?: string;
  doors?: number;
  image?: string;
  model?: string;
  price?: number;
  seats?: number;
  images?: string[];
  co2_g_km?: number;
  currency?: string;
  location?: string;
  power_cv?: number;
  warranty?: string;
  body_type?: string;
  mileage_km?: number;
  description?: string;
  postal_code?: string;
  seller_name?: string;
  seller_phone?: string;
  transmission?: string;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.paruvendu.fr/a/voiture-occasion/peugeot/308/1299168484A1KVVOPE308",
});

const response = await fetch(`https://api.piloterr.com/v2/paruvendu/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ParuvenduAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/paruvendu/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.paruvendu.fr/a/voiture-occasion/peugeot/308/1299168484A1KVVOPE308"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "1299168484A1KVVOPE308",
  "url": "https://www.paruvendu.fr/a/voiture-occasion/peugeot/308/1299168484A1KVVOPE308",
  "fuel": "Essence",
  "make": "PEUGEOT",
  "name": "PEUGEOT 308 1.2 PURETECH 130 ALLURE EAT BVA / DISTRIBUTION FAITE",
  "year": 2016,
  "color": "Gris",
  "doors": null,
  "image": "https://d2runzreg8rdhh.cloudfront.net/vehicle-photos/12488053/IMG_2270.jpeg",
  "model": "308",
  "price": 5790,
  "seats": null,
  "images": [
    "https://d2runzreg8rdhh.cloudfront.net/vehicle-photos/12488053/IMG_2270.jpeg",
    "https://d2runzreg8rdhh.cloudfront.net/vehicle-photos/12488055/IMG_2277.jpeg"
  ],
  "co2_g_km": 106,
  "currency": "EUR",
  "location": "Agen",
  "power_cv": null,
  "warranty": "6 mois",
  "body_type": "Berline",
  "mileage_km": 160000,
  "description": "PEUGEOT 308 1.2 PURETECH 130 ALLURE EAT BVA / DISTRIBUTION FAITE",
  "postal_code": "47000",
  "seller_name": "example",
  "seller_phone": "06.62.53.34.54",
  "transmission": "Automatique"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Ad reference taken from the URL. |
| `url` | string | URL of the ad. |
| `fuel` | string | Fuel type, in French. |
| `make` | string | Car make. |
| `name` | string | Title of the ad. |
| `year` | integer | Year of first registration or model year. |
| `color` | string | Colour, in French. |
| `doors` | number | Number of doors. |
| `image` | string | URL of the first photo. |
| `model` | string | Car model. |
| `price` | integer | Asking price. |
| `seats` | number | Number of seats. |
| `images` | string[] | URLs of the photos. |
| `co2_g_km` | integer | CO2 emissions in grams per kilometre. |
| `currency` | string | Currency code, such as EUR. |
| `location` | string | Town of the seller. |
| `power_cv` | number | Engine power in horsepower (ch). |
| `warranty` | string | Length of the mechanical warranty, such as 6 mois. |
| `body_type` | string | Body style, in French. |
| `mileage_km` | integer | Mileage in kilometres. |
| `description` | string | Description published in the ad data. |
| `postal_code` | string | French postal code. |
| `seller_name` | string | Seller name, when the ad shows one. |
| `seller_phone` | string | Seller phone number, when the ad shows one. |
| `transmission` | string | Gearbox type, in French. |

## ParuVendu Search API

List used cars on ParuVendu by make or results page URL, with price, year, mileage, fuel, gearbox and location, for French car market data.

`GET | POST https://api.piloterr.com/v2/paruvendu/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A car make as written in ParuVendu addresses, or the URL of a used car results page on paruvendu.fr. In a URL, p selects the page. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/paruvendu/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "skoda",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ParuvenduSearch = {
  results?: {
    id?: string;
    url?: string;
    fuel?: string;
    name?: string;
    year?: number;
    image?: string;
    price?: number;
    currency?: string;
    location?: string;
    warranty?: unknown;
    mileage_km?: number;
    transmission?: string;
    price_display?: string;
    mileage_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "skoda",
});

const response = await fetch(`https://api.piloterr.com/v2/paruvendu/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ParuvenduSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/paruvendu/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "skoda"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "1296602247",
      "url": "https://www.paruvendu.fr/a/voiture-occasion/skoda/scala/1296602247A1KVVOSKSCA",
      "fuel": "Essence",
      "name": "SKODA SCALA 1.0 TSI 116 DSG7 SELECTION Caméra Radars Cockpit JA 16'",
      "year": 2025,
      "image": "https://img.paruvendu.fr/media_ext/_https_/files.evialog.net/69/0a/L2xvZ3ZvLzE1LzE3NzcvOTgvMDExNjM3ZmMtNDViZi00YTg4LTkwOGMtMjlkNDNkZWExOT…",
      "price": 19450,
      "currency": "EUR",
      "location": "Lescure-d'Albigeois (81380)",
      "warranty": null,
      "mileage_km": 18900,
      "transmission": "Boîte automatique",
      "price_display": "19 450 €",
      "mileage_display": "18 900 km"
    }
  ],
  "pagination": {
    "next": "https://www.paruvendu.fr/a/voiture-occasion/skoda/?p=2",
    "page": 1,
    "per_page": 25,
    "total_pages": 90,
    "total_results": 2231
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Ads of the page: id, name, url, price, price_display, currency, year, mileage_km, mileage_display, fuel, transmission, location, warranty and image. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].fuel` | string |  |
| `results[].name` | string |  |
| `results[].year` | integer |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].warranty` | null |  |
| `results[].mileage_km` | integer |  |
| `results[].transmission` | string |  |
| `results[].price_display` | string |  |
| `results[].mileage_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next, the URL of the following page. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — ParuVendu plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=paruvendu-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape ParuVendu?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/paruvendu/ad` **100**, `/v2/paruvendu/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=paruvendu-scraper) for plans.

### What data does the ParuVendu API return?

Each endpoint returns structured JSON: **ParuVendu Ad** — `id`, `url`, `fuel`, `make`, `name`, `year`; **ParuVendu Search** — `results[]`, `results[].id`, `results[].url`, `results[].fuel`, `results[].name`, `results[].year`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=paruvendu-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=paruvendu-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=paruvendu-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=paruvendu-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>ParuVendu is a trademark of its respective owner. This repository is not affiliated with or endorsed by ParuVendu. Examples are released under the MIT license.</sub>
