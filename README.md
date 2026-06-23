[Gmaps Lead Scraper](https://apify.com/juryless_lens/gmaps-lead-scraper?fpr=data)

# Google Maps B2B Lead Scraper

Extract highly valuable B2B leads from Google Maps without getting blocked. This Actor bypasses the complex dynamic frontend of Google Maps to cleanly extract localized businesses, their contact information, and review metrics.

Perfect for sales teams, marketing agencies, and real estate developers who need local business data at scale.

## What does this scraper extract?

For each business found in the search results, the scraper will extract:

- **Business Name**
- **Category** (e.g. Plumber, Coffee Shop, Web Design Agency)
- **Phone Number** (Cleaned and formatted)
- **Website URL**
- **Physical Address**
- **Star Rating** & **Total Reviews**
- **Google Maps URL** for direct navigation

## Why use this Google Maps Scraper?

Unlike other platforms (LinkedIn, TikTok) that employ strict Datacenter bot-blocks and CAPTCHAs, this scraper uses a customized Playwright workflow that reliably bypasses Google Map's lazy-loading "feed" sidebar, making it extremely fast, stable, and cost-effective.

## Input Parameters

The Actor accepts the following input:

- `searchQueries` (Array): A list of localized search terms. (e.g. `["Plumbers in Austin, TX", "Roofing contractors in Seattle"]`).
- `maxItems` (Integer): The maximum number of leads to extract per search query.

## Sample Output

```
{
  "businessName": "Reliant Plumbing",
  "category": "Plumber",
  "rating": "4.8",
  "reviews": "2,865",
  "address": "3841 Ranch Rd 620 S, Austin, TX 78738",
  "phone": "(512) 222-6029",
  "website": "https://reliantplumbing.com/",
  "gmapsUrl": "https://www.google.com/maps/place/Reliant+Plumbing/..."
}
```

## Setup & Deployment

Run this Actor directly on the Apify Cloud. Depending on your target volume, Datacenter proxies are usually sufficient, but switch to Residential groups if you request high volumes.