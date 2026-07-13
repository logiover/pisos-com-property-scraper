# Pisos.com Property Scraper — REST API & curl examples

Call the hosted Actor [`logiover/pisos-com-property-scraper`](https://apify.com/logiover/pisos-com-property-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from https://console.apify.com/account/integrations.

## Run synchronously and get dataset items in one call

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~pisos-com-property-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "transactionType": "sale",
    "propertyType": "apartment",
    "location": "madrid_capital",
    "sortBy": "newest",
    "maxListings": 300
  }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~pisos-com-property-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "transactionType": "rent", "propertyType": "apartment", "location": "barcelona_capital", "maxListings": 500 }' \
  -o pisos.csv
```

## Private-owner rentals for lead generation

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~pisos-com-property-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "transactionType": "rent",
    "propertyType": "apartment",
    "location": "valencia_capital",
    "advertiserType": "private",
    "maxListings": 1000,
    "maxPages": 40
  }'
```

## Start a run asynchronously, then fetch the dataset

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~pisos-com-property-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "transactionType": "new", "propertyType": "apartment", "location": "espana", "maxListings": 500 }'

curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json&clean=true"
```

See also: [cli.md](cli.md) · [javascript.md](javascript.md) · [python.md](python.md)
