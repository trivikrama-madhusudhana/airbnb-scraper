# Airbnb Scraper

Scrapes Airbnb by location, search URL, or listing ID. You get prices in a currency you choose, availability calendars, host profiles, and reviews, exported as JSON, CSV, or Excel.

[![Run on Apify](https://img.shields.io/badge/Run_on-Apify-00C853?style=for-the-badge&logo=apify&logoColor=white)](https://apify.com/automation_craft/airbnb-scraper)

It runs on Apify. This repo is here to write down what the scraper does and how it deals with the parts of Airbnb that are genuinely annoying to get right. The actor code stays private.

## The tricky parts

Fetching a page is the easy 10%. The real work is getting good data out of a source that doesn't hand it over cleanly. A few things that took actual effort:

### The 280 result ceiling

Any single Airbnb search stops at roughly 280 results, and it won't tell you. Ask for "Lisbon" and you get 280 rows while thousands of real listings sit unseen. So when a search area looks maxed out, the actor splits its map box into smaller boxes and searches each one, going finer until every box comes back under the limit. Then it dedupes across all of them. In a busy city that's the gap between an actual dataset and a random sample of 280.

### Prices that change shape by language

Airbnb returns prices as display text, so the same field arrives as `3 nights x $253.70` in one locale, `3泊 x ¥13,629 JPY` in another, `3 nuits x 120 €` in a third. Writing one regex per language is a treadmill you never get off. The one rule that survives everywhere is that the nightly rate always sits right after the `x`, so the parser keys off that and ignores the rest. From there every price is converted to whatever ISO currency you set on input. The upshot is that a listing reads the same in your data no matter which proxy the run happened to exit from.

### The small stuff that quietly breaks a dataset

- Listing IDs run to 19 digits, past the largest integer JavaScript can hold safely. Keep them as numbers and downstream tooling rounds the tail, which can fold two different listings into one. They stay strings for that reason.
- A dead listing answers with a 200, not a 404. What you get back is an empty shell page. The client has to separate a true 404 from that shell from a geo-redirect stub, and retry across Airbnb's country domains rather than write out a phantom row.
- After you add dates, Airbnb's price filter switches to the full stay total, though people still think in per-night terms. The inputs get scaled so the filter lands where the user expected.

### Billing only for data you got

Charges follow what actually comes back. An empty search, a location Airbnb can't resolve, or a detail page that won't load costs you nothing beyond the actor start. And if a field can be salvaged from a page that was already pulled, it's filled in for free instead of billed twice.

### Noticing what's new

Runs are keyed to their input, so monitoring mode remembers the last pass and returns only listings it hasn't seen before. That turns a nightly full scrape into a cheap diff.

Underneath all of it: no headless browser, just the API, residential proxies with failover between domains, and a plain pipeline that goes from raw cards to normalized records to enrichment to billing.

## Output

| Field | Type | Notes |
|-------|------|-------|
| `id` | String | Listing ID, kept as a string on purpose |
| `url` | String | Canonical listing URL |
| `title` | String | Listing title |
| `price.nightly` | Number | Nightly rate in your chosen currency |
| `price.total` | Number | Stay total once dates are set |
| `price.currency` | String | ISO code, fixed by you |
| `price.breakdown` | Array | Line items behind the total |
| `rating.value` | Number | Overall rating, 1 to 5 |
| `rating.reviewCount` | Number | Number of reviews |
| `subRatings` | Object | Cleanliness, location, value, and so on |
| `coordinates` | Object | Latitude and longitude |
| `host` | Object | Name, superhost flag, years hosting, profile URL |
| `amenities` | Array | Amenities grouped by category |
| `calendar` | Array | Per-day availability, if requested |
| `reviews` | Array | Reviews with host replies, if requested |

## Input

| Field | Type | Notes |
|-------|------|-------|
| `locationQueries` | Array | Plain place names like `Brooklyn, NY` |
| `searchUrls` | Array | Airbnb search URLs, filters and all |
| `roomUrlsOrIds` | Array | Listing URLs or bare IDs |
| `checkIn`, `checkOut` | String | `YYYY-MM-DD`, turns on stay-accurate pricing |
| `currency` | String | ISO code applied to every price out |
| `includeCalendar` | Boolean | Adds 1 to 12 months of availability |
| `includeReviews` | Boolean | Adds reviews, newest first |
| `fullCoverage` | Boolean | Turns on the map-splitting that beats the 280 cap |
| `monitoringMode` | Boolean | Returns only listings not seen before |

## Example

```json
{
  "type": "listing",
  "id": "1547194623602171394",
  "url": "https://www.airbnb.com/rooms/1547194623602171394",
  "title": "Apartment in Lisbon",
  "price": { "nightly": 136.33, "total": 409.0, "nights": 3, "currency": "EUR" },
  "rating": { "value": 4.91, "reviewCount": 32 },
  "subRatings": { "cleanliness": 4.88, "location": 4.97, "value": 4.91 },
  "coordinates": { "latitude": 38.71989, "longitude": -9.12956 },
  "host": {
    "id": "8361172", "name": "Camila And Cynthia",
    "isSuperhost": true, "ratingAverage": 4.86, "yearsHosting": 10
  }
}
```

## Pricing

Billing is per event, so you pay for what comes back and empty runs are free.

| Event | Price |
|-------|-------|
| Actor start | $0.005 |
| Search result card | $0.001 |
| Listing details | $0.004 |
| Availability calendar | $0.002 |
| Host profile add-on | $0.002 |
| Review | $0.0005 |

## Running it

The actor lives on the [Apify Store](https://apify.com/automation_craft/airbnb-scraper). Give it a location, a search URL, or a listing ID, set your dates and currency, and run. Output comes back as JSON, CSV, or Excel, or you can pull it over the API.

## Other scrapers I've built

- [Amazon Data Scraper](https://github.com/trivikrama-madhusudhana/amazon-data-scraper), covering search, products, best sellers, and sellers
- [G2 Reviews Scraper](https://github.com/trivikrama-madhusudhana/g2-reviews-scraper), with optional AI summaries
- [Google Trends Scraper](https://github.com/trivikrama-madhusudhana/google-trends-scraper), for interest, comparison, and trending now
- [ShopBack and Affiliate Network Detector](https://github.com/trivikrama-madhusudhana/affiliate-network-detector)

## About

I build web scrapers that run on Apify, priced so you only pay for results. All of them are on my [Apify Store profile](https://apify.com/automation_craft).

## License

Docs under MIT. The actor source is proprietary and runs on Apify.
