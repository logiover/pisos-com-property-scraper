# Pisos.com Property Scraper — Python (apify-client) examples

Call the hosted Actor [`logiover/pisos-com-property-scraper`](https://apify.com/logiover/pisos-com-property-scraper) from Python with the official `apify-client` package.

## Install

```bash
pip install apify-client
```

## Scrape and fetch results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/pisos-com-property-scraper").call(run_input={
    "transactionType": "sale",
    "propertyType": "apartment",
    "location": "madrid_capital",
    "sortBy": "newest",
    "minPrice": 200000,
    "maxPrice": 500000,
    "maxListings": 300,
})

for p in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(p.get("price"), "EUR |", p.get("rooms"), "rooms |", p.get("city"), "|", p.get("detailUrl"))
```

## Private-owner rentals for lead generation

```python
run = client.actor("logiover/pisos-com-property-scraper").call(run_input={
    "transactionType": "rent",
    "propertyType": "apartment",
    "location": "barcelona_capital",
    "advertiserType": "private",
    "maxListings": 1000,
    "maxPages": 40,
})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"{len(items)} private-owner rentals")
```

## Export to a pandas DataFrame / CSV

```python
import pandas as pd

run = client.actor("logiover/pisos-com-property-scraper").call(run_input={
    "transactionType": "sale",
    "propertyType": "apartment",
    "location": "espana",
    "maxListings": 1000,
})

rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(rows)
df.to_csv("pisos_spain.csv", index=False)
print(df[["city", "price", "pricePerSqm", "areaSqm", "rooms"]].head())
```

See also: [cli.md](cli.md) · [api-curl.md](api-curl.md) · [javascript.md](javascript.md)
