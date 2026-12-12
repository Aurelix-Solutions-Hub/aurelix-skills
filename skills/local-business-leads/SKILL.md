---
name: local-business-leads
description: "Build local business lead lists beyond Google Maps - Yellow Pages Canada listings, Shopify and WooCommerce stores by niche and city, newly licensed businesses, new liquor licenses and restaurant inspection records, through Aurelix Actors on Apify (Liquor License Applications, New Business Licenses Scraper, Restaurant Inspections, Shopify Store List, Yellow Pages Canada Scraper). Use when the user wants businesses of a type in a city from directories or city open data, brand new businesses or venues to sell to, or online stores in a niche, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/liquor-license-applications aurelix/new-business-licenses aurelix/restaurant-inspections aurelix/shopify-woocommerce-store-leads aurelix/yellow-pages-canada-scraper
---

# Local business leads

Yellow Pages Canada, online stores by niche and city, new business and liquor licenses, restaurant inspections, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "List new liquor license applications for restaurants in Los Angeles and Houston filed in the last 7 days, with trade name, license type and address"
- "List restaurants and cafes that got a new business licence in Chicago and San Francisco in the last 30 days, with address and issue date"
- "List New York City restaurants that were closed or got a C grade in the last 14 days, with the critical violations"
- "Find 30 Shopify clothing boutiques in Toronto with their product count, price range and Instagram, as a table"
- "Find 50 dentists in Calgary AB on Yellow Pages Canada with their phones and websites and give me a table"

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/liquor-license-applications` | New liquor license applications and new licenses from California, Texas, New York, Missouri, Washington and Ontario | `states`, `daysBack`, `statuses` | $0.0009 per lead |
| `aurelix/new-business-licenses` | Newly licensed businesses from 11 US and Canadian city open-data portals in one schema, with category, issue date and address | `cities`, `daysBack`, `categories` | $0.0025 per lead |
| `aurelix/restaurant-inspections` | Restaurant inspections from New York City, Chicago, Austin and Seattle & King County plus UK food hygiene ratings: business, address, date, score, grade and violations | `cities`, `ukAuthorities`, `daysBack` | $0.002 per inspection |
| `aurelix/shopify-woocommerce-store-leads` | Shopify and WooCommerce stores by niche and city, with product counts, price ranges, social links and optional business emails | `searchTerms`, `locations`, `storeUrls` | $0.002 per store |
| `aurelix/yellow-pages-canada-scraper` | YellowPages.ca businesses by search term and city: phone, website, address, postal code, hours and rating | `searchTerms`, `locations`, `maxResultsPerSearch` | $0.0015 per business |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/liquor-license-applications"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/liquor-license-applications"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/liquor-license-applications --input --json 2>/dev/null
apify actors call aurelix/liquor-license-applications --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/liquor-license-applications`**: `states` (string[]): States and provinces; `daysBack` (integer): Filed or issued in the last N days; `statuses` (string[]): Statuses; `applicationTypes` (string[]): Application types; `licenseTypes` (string[]): License types; `cities` (string[]): Cities; `maxResultsPerState` (integer): Max results per state; `incremental` (boolean): Only new since last run.

```json
{"states": ["CA", "NY", "TX"], "maxResultsPerState": 10}
```

**`aurelix/new-business-licenses`**: `cities` (string[]): Cities; `daysBack` (integer): Issued in the last N days; `categories` (string[]): Business categories; `keywords` (string[]): Keywords; `maxResultsPerCity` (integer): Max results per city; `incremental` (boolean): Only new since last run; `sinceDate` (string): Since date (optional).

```json
{"cities": ["chicago", "san-francisco", "seattle"], "maxResultsPerCity": 10}
```

**`aurelix/restaurant-inspections`**: `cities` (string[]): US cities; `ukAuthorities` (string[]): UK local authorities (Food Hygiene Rating Scheme); `daysBack` (integer): Inspected in the last N days; `maxResultsPerSource` (integer): Max results per city or authority; `keywords` (string[]): Business name, type or address contains; `results` (string[]): Result, grade or rating contains; `postcodes` (string[]): ZIP codes or postcodes (prefix); `withViolationsOnly` (boolean): Only inspections with violations.

```json
{"cities": ["nyc", "chicago"], "ukAuthorities": ["Westminster"], "daysBack": 7, "maxResultsPerSource": 10}
```

**`aurelix/shopify-woocommerce-store-leads`**: `searchTerms` (string[]): Niche or product keywords; `locations` (string[]): Locations; `storeUrls` (string[]): Store URLs to check (optional); `platforms` (string[]): Platforms; `maxStoresPerSearch` (integer): Max stores per search; `includeContacts` (boolean): Add business emails and phones; `incremental` (boolean): Only new stores since last run; `language` (string): Search language.

```json
{"searchTerms": ["clothing boutique"], "locations": ["Toronto ON"], "maxStoresPerSearch": 10}
```

**`aurelix/yellow-pages-canada-scraper`**: `searchTerms` (string[]): Search terms (required); `locations` (string[]): Locations (required); `maxResultsPerSearch` (integer): Max businesses per search; `includeDetails` (boolean): Include opening hours and coordinates; `incremental` (boolean): Only new businesses since last run.

```json
{"searchTerms": ["plumber"], "locations": ["Toronto ON"], "maxResultsPerSearch": 20}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/liquor-license-applications`: $0.0009 per lead ($0.90 per 1,000); $0.003 start charge per run
- `aurelix/new-business-licenses`: $0.0025 per lead ($2.50 per 1,000); $0.015 start charge per run
- `aurelix/restaurant-inspections`: $0.002 per inspection ($2.00 per 1,000); $0.0005 per source checked; $0.005 start charge per run
- `aurelix/shopify-woocommerce-store-leads`: $0.002 per store ($2.00 per 1,000); $0.0015 per contact result (one store whose own pages gave at least one business email or phone); $0.005 start charge per run
- `aurelix/yellow-pages-canada-scraper`: $0.0015 per business ($1.50 per 1,000); $0.015 start charge per run

## Output fields

- `aurelix/liquor-license-applications`: `id`, `state`, `state_name`, `country`, `source`, `regulator`, `status`, `status_raw`, `application_type`, `application_type_raw`, `date`, `application_date`, `issue_date`, `notice_deadline`, `license_type`, `license_type_code`, `license_number`, `application_number`, `business_name`, `dba`, `address`, `city`, `county`, `premises_state`
- `aurelix/new-business-licenses`: `lead_key`, `source`, `jurisdiction`, `business_name`, `dba_name`, `license_number`, `license_type`, `category`, `naics_code`, `naics_description`, `ownership_type`, `issue_date`, `expiration_date`, `status`, `address`, `city`, `state`, `zip_code`, `country`, `neighborhood`, `phone`, `latitude`, `longitude`, `personal_details_removed`
- `aurelix/restaurant-inspections`: `inspection_id`, `source`, `jurisdiction`, `country`, `business_name`, `business_id`, `business_type`, `address`, `city`, `postcode`, `latitude`, `longitude`, `inspection_date`, `inspection_type`, `score`, `grade`, `result`, `violation_count`, `critical_violations`, `violations`, `uk_rating`, `uk_hygiene_score`, `uk_structural_score`, `uk_management_score`
- `aurelix/shopify-woocommerce-store-leads`: `store_name`, `domain`, `website`, `platform`, `description`, `country`, `region`, `city`, `currency`, `product_count`, `price_min`, `price_max`, `price_currency`, `ships_to_countries`, `myshopify_domain`, `social_profiles`, `facebook_url`, `instagram_url`, `tiktok_url`, `youtube_url`, `x_url`, `linkedin_url`, `pinterest_url`, `primary_email`
- `aurelix/yellow-pages-canada-scraper`: `listing_id`, `name`, `category`, `categories`, `street`, `city`, `province`, `postal_code`, `phone`, `website`, `rating`, `review_count`, `open_status`, `is_ad`, `yp_url`, `hours`, `latitude`, `longitude`, `search_term`, `search_location`, `source_url`, `scraped_at`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
