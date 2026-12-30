<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=allegro-scraper"><img src="images/banner.png" alt="Allegro Scraper API by Piloterr – scrape Allegro data as JSON" width="100%"></a>
</p>

# Allegro Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=allegro-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Allegro Scraper API** lets you extract public data from Allegro as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Allegro Product API** — Get an Allegro.pl offer or product page by URL as JSON: name, price, images, brand, GTIN, availability and rating, for price tracking.
- **Allegro Search API** — Search Allegro by keyword or listing URL and get offers with price in PLN, seller, image, delivery text, sponsored flag and pagination.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Allegro Product API](#allegro-product-api) | `/v2/allegro/product` | 300 | Get an Allegro.pl offer or product page by URL as JSON |
| [Allegro Search API](#allegro-search-api) | `/v2/allegro/search` | 300 | Search Allegro by keyword or listing URL and get offers with price in PLN, seller, image, delivery text, sponsored flag and pagination. |

## Table of contents

- [How it works](#how-it-works)
- [Allegro Product API](#allegro-product-api)
- [Allegro Search API](#allegro-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=allegro-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Allegro Product API

Get an Allegro.pl offer or product page by URL as JSON: name, price, images, brand, GTIN, availability and rating, for price tracking.

`GET | POST https://api.piloterr.com/v2/allegro/product` · **300 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of an offer or product page on allegro.pl, with a /produkt/, /oferta/ or /ogloszenie/ path. The listing_url values of Allegro Search can be used. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/allegro/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://allegro.pl/produkt/mufa-ocynkowana-ticka-zlaczka-mufowa-fi-125-do-rur-spiro-wentylacja-6357bbc1-df4f-48ec-8e99-b346a1326f3c?offerId=16509668391",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AllegroProduct = {
  sku?: string;
  url?: string;
  bars?: unknown[];
  icon?: string;
  name?: string;
  skin?: string;
  type?: number;
  brand?: unknown;
  image?: string;
  offer?: {
    id?: string;
    name?: string;
    images?: {
      alt?: string;
      url?: string;
    }[];
    seller?: {
      id?: string;
      company?: Record<string, unknown>;
    };
    category?: {
      id?: string;
      name?: string;
      tree?: string;
    };
    location?: {
      city?: string;
      country?: string;
      province?: string;
      country_code?: string;
    };
    parameters?: {
      id?: unknown;
      name?: string;
      values?: Record<string, unknown>[];
    }[];
    breadcrumbs?: {
      id?: string;
      url?: string;
      name?: string;
      type?: string;
    }[];
    selling_mode?: {
      advertisement?: Record<string, unknown>;
    };
  };
  price?: Record<string, unknown>;
  route?: string;
  title?: string;
  erotic?: boolean;
  offer_id?: string;
  currency?: string;
  images?: string[];
  description?: string;
  gtin?: string;
  availability?: string;
  condition?: string;
  rating?: number;
  review_count?: number;
};

const params = new URLSearchParams({
  "query": "https://allegro.pl/produkt/mufa-ocynkowana-ticka-zlaczka-mufowa-fi-125-do-rur-spiro-wentylacja-6357bbc1-df4f-48ec-8e99-b346a1326f3c?offerId=16509668391",
});

const response = await fetch(`https://api.piloterr.com/v2/allegro/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AllegroProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/allegro/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://allegro.pl/produkt/mufa-ocynkowana-ticka-zlaczka-mufowa-fi-125-do-rur-spiro-wentylacja-6357bbc1-df4f-48ec-8e99-b346a1326f3c?offerId=16509668391"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "sku": "11917354378",
  "url": "https://allegro.pl/ogloszenie/obejmy-fi50-fi51-fi52-i-inne-obejma-uchwyty-slupek-11917354378",
  "bars": [],
  "icon": "https://a.allegroimg.com/original/341ba4/cb3e84504cacb8b50a0f2c505a62/illustration-small-wallet-d2280e232b",
  "name": "obejmy fi50 fi51 fi52 i inne obejma uchwyty słupek",
  "skin": "common",
  "type": 2,
  "brand": null,
  "image": "https://a.allegroimg.com/original/1109e9/c8450d474d65a25d8082ca52dbf3/obejmy-fi50-fi51-fi52-i-inne-obejma-uchwyty-slupek",
  "offer": {
    "id": "11917354378",
    "name": "obejmy fi50 fi51 fi52 i inne obejma uchwyty słupek",
    "images": [
      {
        "alt": "obejmy fi50 fi51 fi52 i inne obejma uchwyty słupek",
        "url": "https://a.allegroimg.com/original/1109e9/c8450d474d65a25d8082ca52dbf3/obejmy-fi50-fi51-fi52-i-inne-obejma-uchwyty-slupek"
      },
      {
        "alt": null,
        "url": "https://a.allegroimg.com/original/110924/2f2fc328416faa649198eb3b0f0d"
      }
    ],
    "seller": {
      "id": "example",
      "company": {
        "name": "example",
        "address": {},
        "verified": true
      }
    },
    "category": {
      "id": "258984",
      "name": "Pozostałe",
      "tree": "navigation-pl"
    },
    "location": {
      "city": "Łubniany",
      "country": "Polska",
      "province": "opolskie",
      "country_code": "PL"
    },
    "parameters": [
      {
        "id": null,
        "name": "Faktura",
        "values": [
          {}
        ]
      }
    ],
    "breadcrumbs": [
      {
        "id": "954b95b6-43cf-4104-8354-dea4d9b10ddf",
        "url": "https://allegro.pl",
        "name": "Allegro",
        "type": "DEPARTMENT"
      },
      {
        "id": "4bd97d96-f0ff-46cb-a52c-2992bd972bb1",
        "url": "https://allegro.pl/dzial/firma",
        "name": "Firma i usługi",
        "type": "DEPARTMENT"
      }
    ],
    "selling_mode": {
      "advertisement": {
        "price": {},
        "price_prefix_label": null
      }
    }
  },
  "price": "6.00",
  "route": "allegro.pl/ogloszenie/:offerId",
  "title": "Metody płatności",
  "erotic": false
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string | Earlier response shape: offer number. |
| `url` | string | URL of the offer or product page. |
| `bars` | any[] | Earlier response shape: information bars of the page. |
| `icon` | string | Earlier response shape: icon URL. |
| `name` | string | Name of the offer or product. |
| `skin` | string | Earlier response shape: page theme. |
| `type` | integer | Earlier response shape: Allegro page type number. |
| `brand` | null | Brand name. |
| `image` | string | Main image URL. |
| `offer` | object | Earlier response shape: offer details such as seller, delivery, category and parameters. |
| `offer.id` | string |  |
| `offer.name` | string |  |
| `offer.images[]` | object[] |  |
| `offer.seller` | object |  |
| `offer.category` | object |  |
| `offer.location` | object |  |
| `offer.parameters[]` | object[] |  |
| `offer.breadcrumbs[]` | object[] |  |
| `offer.selling_mode` | object |  |
| `price` | object | Price as amount and currency. The example, in the earlier shape, shows it as a string. |
| `route` | string | Earlier response shape: Allegro route of the page. |
| `title` | string | Earlier response shape: page title block. |
| `erotic` | boolean | Earlier response shape: true for adult offers. |
| `offer_id` | string | Allegro offer number. |
| `currency` | string | Currency code of the price. |

## Allegro Search API

Search Allegro by keyword or listing URL and get offers with price in PLN, seller, image, delivery text, sponsored flag and pagination.

`GET | POST https://api.piloterr.com/v2/allegro/search` · **300 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or an allegro.pl/listing URL that carries the search text in string or phrase. Only the search text and page number of a URL are used. |
| `page` | number | — | Result page, from 1. When set, it replaces the page number of a listing URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/allegro/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "mufowa",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AllegroSearch = {
  results?: {
    price?: number;
    title?: string;
    currency?: string;
    offer_id?: string;
    position?: number;
    image_url?: string;
    seller_id?: string;
    product_id?: string;
    listing_url?: string;
    seller_name?: string;
    is_sponsored?: boolean;
    delivery_info?: string;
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
  "query": "mufowa",
});

const response = await fetch(`https://api.piloterr.com/v2/allegro/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AllegroSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/allegro/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "mufowa"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "price": 17.84,
      "title": "ZŁĄCZKA MUFOWA ZAPRASOWYWANA PEX ALUPEX 32 x 1'' GW TYP SZCZĘK \"U\" MOSIĄDZ",
      "currency": "PLN",
      "offer_id": "13183761915",
      "position": 0,
      "image_url": "https://a.allegroimg.com/s360/116ee2/44bad5d14926a20193c6cb2d8c29/ZLACZKA-MUFOWA-ZAPRASOWYWANA-PEX-ALUPEX-32-x-1-GW-TYP-SZCZEK-U-MOSIADZ",
      "seller_id": "36900410",
      "product_id": "8d15c247-8aeb-4b82-b078-dfae9aa50931",
      "listing_url": "https://allegro.pl/oferta/zlaczka-mufowa-zaprasowywana-pex-alupex-32-x-1-gw-typ-szczek-u-mosiadz-13183761915",
      "seller_name": "example",
      "is_sponsored": true,
      "delivery_info": "28,33 zł z dostawą"
    },
    {
      "price": 3.8,
      "title": "Mufa ocynkowana TICKA złączka mufowa fi 125 do rur spiro wentylacja",
      "currency": "PLN",
      "offer_id": "16509668391",
      "position": 1,
      "image_url": "https://a.allegroimg.com/s360/112b7f/92e216854e069e9f43f2adbc4c74/Mufa-ocynkowana-TICKA-zlaczka-mufowa-fi-125-do-rur-spiro-wentylacja",
      "seller_id": "48847819",
      "product_id": "6357bbc1-df4f-48ec-8e99-b346a1326f3c",
      "listing_url": "https://allegro.pl/produkt/mufa-ocynkowana-ticka-zlaczka-mufowa-fi-125-do-rur-spiro-wentylacja-6357bbc1-df4f-48ec-8e99-b346a1326f3c?offer…",
      "seller_name": "example",
      "is_sponsored": false,
      "delivery_info": "14,29 zł z dostawą"
    }
  ],
  "pagination": {
    "next": "https://allegro.pl/listing?string=mufowa&p=2",
    "page": 1,
    "per_page": 74,
    "total_pages": 13,
    "total_results": 1628
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | One entry per offer: product_id, offer_id, title, price, currency, listing_url, image_url, seller_name, seller_id, is_sponsored, delivery_info, position, rating |
| `results[].price` | number |  |
| `results[].title` | string |  |
| `results[].currency` | string |  |
| `results[].offer_id` | string |  |
| `results[].position` | integer |  |
| `results[].image_url` | string |  |
| `results[].seller_id` | string |  |
| `results[].product_id` | string |  |
| `results[].listing_url` | string |  |
| `results[].seller_name` | string |  |
| `results[].is_sponsored` | boolean |  |
| `results[].delivery_info` | string |  |
| `pagination` | object | page, per_page (offers on this page), total_results, total_pages and next, the listing URL of the following page or null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Allegro plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=allegro-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Allegro?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/allegro/product` **300**, `/v2/allegro/search` **300**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=allegro-scraper) for plans.

### What data does the Allegro API return?

Each endpoint returns structured JSON: **Allegro Product** — `sku`, `url`, `bars`, `icon`, `name`, `skin`; **Allegro Search** — `results[]`, `results[].price`, `results[].title`, `results[].currency`, `results[].offer_id`, `results[].position`.

### How do I paginate Allegro results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=allegro-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=allegro-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=allegro-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=allegro-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Allegro is a trademark of its respective owner. This repository is not affiliated with or endorsed by Allegro. Examples are released under the MIT license.</sub>
