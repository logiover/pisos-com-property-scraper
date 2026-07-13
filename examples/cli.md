# Pisos.com Property Scraper — Apify CLI examples

Client-side usage of the hosted Actor [`logiover/pisos-com-property-scraper`](https://apify.com/logiover/pisos-com-property-scraper) via the Apify CLI. These commands call the hosted Actor — no Actor source code here.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Apartments for sale in Madrid (with price & room filter)

```bash
apify call logiover/pisos-com-property-scraper --input '{
  "transactionType": "sale",
  "propertyType": "apartment",
  "location": "madrid_capital",
  "sortBy": "newest",
  "minPrice": 200000,
  "maxPrice": 500000,
  "minRooms": 2,
  "maxListings": 200,
  "maxPages": 20
}'
```

## Rentals in Barcelona — private advertisers only (lead gen)

```bash
apify call logiover/pisos-com-property-scraper --input '{
  "transactionType": "rent",
  "propertyType": "apartment",
  "location": "barcelona_capital",
  "advertiserType": "private",
  "sortBy": "newest",
  "maxListings": 1000,
  "maxPages": 40
}'
```

## New-build (Obra Nueva) developments in Valencia province

```bash
apify call logiover/pisos-com-property-scraper --input '{
  "transactionType": "new",
  "propertyType": "apartment",
  "location": "valencia",
  "maxListings": 300,
  "maxPages": 20
}'
```

## Download the results

```bash
apify datasets get-items --format=csv   > pisos.csv
apify datasets get-items --format=json  > pisos.json
```

See also: [api-curl.md](api-curl.md) · [javascript.md](javascript.md) · [python.md](python.md)
