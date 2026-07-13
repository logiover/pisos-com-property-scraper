# Pisos.com Property Scraper — Spain Real Estate Listings, Prices & Leads (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/pisos-com-property-scraper)
[![Run on Apify](https://img.shields.io/badge/▶️_Run_on_Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/pisos-com-property-scraper)
![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)
![No login](https://img.shields.io/badge/No%20login-required-2ea44f)
![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

> ### ▶️ [Run the Pisos.com Property Scraper on Apify →](https://apify.com/logiover/pisos-com-property-scraper)
> This repository is **documentation only**. The scraper runs as a hosted Actor on Apify — no browser, no infrastructure, no code to maintain.

Scrape property listings from **Pisos.com**, one of Spain's largest real estate portals — apartments, houses, attics, duplexes, studios, lofts, rural estates, commercial premises, offices, warehouses, land, garages and storage rooms, for **sale (venta), rent (alquiler) or new development (obra nueva)**, anywhere in Spain. The **Pisos.com Property Scraper** returns each listing with **price in EUR, price per m², price drops, built/usable/terrain area, rooms, bathrooms, energy class, full address, GPS coordinates, advertiser data and image galleries** in clean structured JSON. **No API key, no login — just a location and filters.**

Target any Spanish province (e.g. `madrid`) or city (e.g. `madrid_capital`), or all of Spain with `espana`, apply price/area/room filters, and get hundreds to thousands of listings per run. Use it as an unofficial **Pisos.com API alternative** for Spanish real-estate market research, investment screening, rental-yield analysis and advertiser lead generation.

---

## 📤 What you get (output fields)

Every run writes one structured row per listing. Core fields shown in the dataset overview:

| Field | Description |
|-------|-------------|
| `adId` | Listing ID. |
| `title` | Listing headline. |
| `transactionType` | `sale`, `rent` or `new`. |
| `propertyType` | Property category (apartment, house, attic, …). |
| `price` | Price in EUR. |
| `priceCurrency` | Currency (EUR). |
| `pricePerSqm` | Price per m². |
| `areaSqm` | Built surface area in m². |
| `rooms` | Number of rooms. |
| `bathrooms` | Number of bathrooms. |
| `city` | City. |
| `province` | Province. |
| `advertiserName` | Advertiser / agency name. |
| `advertiserType` | `agency` or `private`. |
| `detailUrl` | Listing detail page URL. |

Additional fields available in each record include: `priceDropValue`, `hasPriceDrop`, `usableAreaSqm`, `terrainAreaSqm`, `roomsLabel`, `floor`, `buildingCondition`, `yearBuilt`, `orientation`, `energyClass`, `energyConsumption`, `energyEmissions`, `district`, `neighborhood`, `fullAddress`, `latitude`, `longitude`, `mainImageUrl`, `imageUrls`, `imageCount`, `advertiserId`, `advertiserUrl`, and 15+ boolean feature flags (`hasElevator`, `hasParking`, `hasGarage`, `hasTerrace`, `hasBalcony`, `hasAirConditioning`, `hasHeating`, `hasGarden`, `hasPool`, `hasStorage`, `hasFittedWardrobes`, `hasSeaView`, `isFurnished`, `isLuxury`, `isExterior`, `isFeatured`), plus `datePosted`, `labels` and `scrapedAt`.

## 💡 Use cases

- **Spanish property market research** — track prices, price/m² and price drops across provinces, cities and neighborhoods over time.
- **Investment & rental-yield screening** — compare sale vs. rent pricing per area to estimate gross rental yield before buying.
- **Portals & aggregators** — feed Pisos.com listings into your own search platform or price-comparison tool.
- **Lead generation** — set `advertiserType: private` for direct-owner leads, or cluster agency listings by `advertiserId` for outreach lists.
- **Relocation & buyer's agents** — build curated shortlists filtered by price, area, rooms and features (pool, parking, sea view…).
- **Valuation & mortgage analysis** — assemble structured area, energy-class and location data to feed valuation models.
- **Data journalism** — quantify the Spanish housing market with GPS-tagged, exportable listing data.

## 🚀 Quick start (4 ways)

### 1) Apify Console (no code)
1. Open the [Pisos.com Property Scraper](https://apify.com/logiover/pisos-com-property-scraper) and click **Try for free**.
2. Pick **Transaction type** (sale / rent / new), **Property type** (e.g. apartment) and a **Location slug** (e.g. `madrid_capital`). Add price/room filters if you want.
3. Click **Start**, then open the **Output** tab and export to **JSON, CSV or Excel**.

### 2) Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/pisos-com-property-scraper --input '{
  "transactionType": "sale",
  "propertyType": "apartment",
  "location": "madrid_capital",
  "maxListings": 200
}'
```

### 3) API / curl (run and get results in one call)
```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~pisos-com-property-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "transactionType": "sale",
    "propertyType": "apartment",
    "location": "barcelona_capital",
    "sortBy": "newest",
    "minPrice": 200000,
    "maxPrice": 500000,
    "maxListings": 300
  }'
```

### 4) apify-client (JavaScript & Python)
See [`examples/javascript.md`](examples/javascript.md) and [`examples/python.md`](examples/python.md). More curl recipes in [`examples/api-curl.md`](examples/api-curl.md) and CLI recipes in [`examples/cli.md`](examples/cli.md).

## 📥 Input

All inputs have sensible defaults; set the transaction, property type and location to target your search.

| Field | Type | Description |
|-------|------|-------------|
| `transactionType` | select | `sale` (Venta), `rent` (Alquiler) or `new` (Obra Nueva). |
| `propertyType` | select | `apartment`, `house`, `attic`, `duplex`, `studio`, `loft`, `ruralEstate`, `commercial`, `office`, `warehouse`, `land`, `garage`, `storage`. |
| `location` | string | Pisos.com location slug. Province alone (e.g. `madrid`) targets the whole province; append `_capital` for the city (`madrid_capital`). Use `espana` for all Spain. |
| `sortBy` | select | `relevance`, `newest`, `priceAsc`, `priceDesc` or `areaDesc`. |
| `minPrice` / `maxPrice` | integer | Price range in EUR (applied client-side). |
| `minArea` / `maxArea` | integer | Surface area range in m² (client-side). |
| `minRooms` / `maxRooms` | integer | Room-count range 0–20 (client-side). |
| `advertiserType` | select | `all`, `agency` or `private`. |
| `keyword` | string | Optional substring filter on title and description. |
| `maxListings` | integer | Hard cap on listings saved. Default `200`. |
| `maxPages` | integer | Hard cap on search pages crawled. Default `20` (~33 listings/page). |
| `proxyConfiguration` | object | Apify Proxy — RESIDENTIAL group with country=ES recommended and set by default. |

### Location slug cheat-sheet

| Slug | Coverage | Slug | Coverage |
|------|----------|------|----------|
| `espana` | All Spain | `sevilla_capital` | Seville city |
| `madrid` | Madrid province | `malaga` / `malaga_capital` | Málaga |
| `madrid_capital` | Madrid city | `alicante` | Alicante |
| `barcelona` | Barcelona province | `zaragoza` | Zaragoza |
| `barcelona_capital` | Barcelona city | `bilbao` | Bilbao |
| `valencia` / `valencia_capital` | Valencia | `mallorca` | Mallorca |

> **Finding a slug:** browse pisos.com, apply a location filter, and copy the slug from the URL. Use lowercase ASCII, replace spaces with underscores, and append `_capital` for the city itself.

## 📦 Output sample

A trimmed dataset row:

```json
{
  "adId": "12345678_67890",
  "detailUrl": "https://www.pisos.com/comprar/piso-madrid_capital_chamberi-12345678_67890/",
  "title": "Piso reformado en Chamberí",
  "transactionType": "sale",
  "propertyType": "apartment",
  "price": 425000,
  "priceCurrency": "EUR",
  "pricePerSqm": 5882,
  "priceDropValue": 15000,
  "hasPriceDrop": true,
  "areaSqm": 72,
  "usableAreaSqm": 65,
  "rooms": 2,
  "bathrooms": 1,
  "floor": "3",
  "energyClass": "E",
  "province": "Madrid",
  "city": "Madrid",
  "district": "Chamberí",
  "neighborhood": "Trafalgar",
  "fullAddress": "Calle de Trafalgar, Chamberí, Madrid",
  "latitude": 40.4324,
  "longitude": -3.7012,
  "mainImageUrl": "https://static.pisos.com/…/main.jpg",
  "imageCount": 18,
  "advertiserName": "Inmobiliaria Centro Madrid",
  "advertiserType": "agency",
  "hasElevator": true,
  "hasTerrace": true,
  "hasAirConditioning": true,
  "datePosted": "2026-07-02",
  "scrapedAt": "2026-07-06T10:30:00.000Z"
}
```

## 🔌 Integrations & automation

- **Schedules** — run daily to monitor new Spanish listings and price changes by city.
- **Webhooks** — trigger a downstream workflow when a run finishes.
- **Google Sheets / Airtable** — auto-append new listings or leads to a tracking sheet.
- **Amazon S3 / storage** — archive each run's dataset.
- **Zapier · Make · n8n · Pipedream** — route new listings or price drops into Slack, a CRM or a BI dashboard.
- **Apify API** — start runs and pull the dataset from your own backend.

## 📄 Export formats

Download any run's dataset as **CSV, JSON, JSONL, Excel (XLSX) or XML** from the Console, or fetch it through the Apify Dataset API.

## ❓ FAQ

### How do I scrape Pisos.com without an API key or login?
Open the [Pisos.com Property Scraper](https://apify.com/logiover/pisos-com-property-scraper), set your transaction type, property type and location slug, and run it. It extracts publicly visible listings with no login and no API key — only an Apify account.

### Does Pisos.com have a public API?
There is no open public listings API, so this Actor works as an unofficial **Pisos.com API alternative** — it returns structured Spanish real-estate data (price, area, rooms, energy class, GPS, advertiser) from the public listings.

### How do I scrape apartments for sale in Madrid?
Set `transactionType` to `sale`, `propertyType` to `apartment` and `location` to `madrid_capital`. The Actor returns every Madrid apartment listing with price and price-per-m².

### How do I scrape rental properties in Barcelona?
Set `transactionType` to `rent` and `location` to `barcelona_capital`. You get Barcelona rentals with price, area, rooms and GPS coordinates.

### Can I filter listings by price and number of rooms?
Yes. `minPrice`, `maxPrice`, `minRooms` and `maxRooms` apply client-side after fetching pages. With very narrow filters, raise `maxPages` so the Actor crawls enough pages to find matches.

### How do I get private-owner leads for outreach?
Set `advertiserType` to `private` to keep only direct-owner listings, or cluster agency listings by `advertiserId` for an agency contact list.

### How much data can I get in one run?
Pisos.com shows ~33 listings per page. Use `maxListings` and `maxPages` to control volume — a single run can return hundreds to thousands of listings.

### Does it include GPS coordinates and energy class?
Yes. Each listing includes `latitude`/`longitude`, a full address breakdown, and energy-certificate fields (`energyClass`, `energyConsumption`, `energyEmissions`) when available.

### How do I export Spain real estate data to CSV or Excel?
Run the Actor, then download the dataset as CSV, JSON or Excel from the Console, or pull it via the Apify API for a clean Spanish property-data export.

### Why are some detail-page fields empty?
Card-level data does not include every detail-page field (full energy certificate, exact agency phone, complete feature list). Follow the `detailUrl` in a downstream step to enrich those.

## 🔗 Related actors by logiover

- [Idealista-style European real-estate suite — Otodom.pl (Poland)](https://apify.com/logiover/otodom-pl-scraper-polish-real-estate-data) — same structured output for the Polish market.
- [Casa.it Property Scraper (Italy)](https://apify.com/logiover/casa-it-scraper-italy-real-estate) — Italian listings for a cross-country property dataset.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)** — 180+ actors across real estate, jobs, crypto, social media and B2B data.

---

📄 **Documentation only** — this repository contains no source code. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/pisos-com-property-scraper

Released under the [MIT License](LICENSE) · © 2026 logiover
