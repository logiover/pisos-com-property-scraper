# Pisos.com Property Scraper — JavaScript (apify-client) examples

Call the hosted Actor [`logiover/pisos-com-property-scraper`](https://apify.com/logiover/pisos-com-property-scraper) from Node.js with the official `apify-client` package.

## Install

```bash
npm install apify-client
```

## Scrape and fetch results

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/pisos-com-property-scraper').call({
    transactionType: 'sale',
    propertyType: 'apartment',
    location: 'madrid_capital',
    sortBy: 'newest',
    minPrice: 200000,
    maxPrice: 500000,
    maxListings: 300,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} listings`);
for (const p of items) {
    console.log(`${p.price} EUR — ${p.rooms} rooms — ${p.city} — ${p.detailUrl}`);
}
```

## Rental listings for private-owner leads

```javascript
const run = await client.actor('logiover/pisos-com-property-scraper').call({
    transactionType: 'rent',
    propertyType: 'apartment',
    location: 'barcelona_capital',
    advertiserType: 'private',
    maxListings: 1000,
    maxPages: 40,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

## Estimate rental yield (sale vs. rent per area)

```javascript
async function pull(input) {
    const run = await client.actor('logiover/pisos-com-property-scraper').call(input);
    const { items } = await client.dataset(run.defaultDatasetId).listItems();
    return items;
}

const sales   = await pull({ transactionType: 'sale', propertyType: 'apartment', location: 'valencia_capital', maxListings: 500 });
const rentals = await pull({ transactionType: 'rent', propertyType: 'apartment', location: 'valencia_capital', maxListings: 500 });
console.log(`Sales: ${sales.length}, Rentals: ${rentals.length}`);
```

See also: [cli.md](cli.md) · [api-curl.md](api-curl.md) · [python.md](python.md)
