---
name: seo-and-ad-research
description: "Research search and advertising - autocomplete keyword ideas, site SEO audits with broken links, Google Maps rank on a geo-grid, archive.org snapshot history, TikTok Creative Center top ads and per-company reports of new ads and page changes, through Aurelix Actors on Apify (Competitor Ads Checker, Competitor Tracker, Google Autocomplete API, Google Maps Rank Tracker, Broken Link Crawler & SEO Audit, TikTok Creative Center API, Wayback Machine Snapshots). Use when the user wants keyword ideas, an SEO audit, local rank checks, how a page looked in the past, top performing TikTok ads, or what a company changed in its ads and pages, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/competitor-ads-checker aurelix/competitor-watch aurelix/google-autocomplete-scraper aurelix/google-maps-rank-tracker aurelix/seo-audit-crawler aurelix/tiktok-creative-center-scraper aurelix/wayback-snapshot-history
---

# SEO and ad research

Keyword ideas, SEO audits, local rank grids, archive history and ad research, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "Check whether allbirds.com, glossier.com and Gymshark run ads now, and give me a table of active and total ads per ad library"
- "Check my competitors allbirds.com and glossier.com with the state key my-competitors and tell me what is new since last time: new ads, page changes, new products and price changes."
- "Give me every Google autocomplete suggestion for coffee maker in the US, grouped by question, commercial and comparison intent"
- "Where does Bond Street Dental rank on Google Maps for 'dentist' across a 5x5 grid of downtown Toronto?"
- "Run an SEO audit of https://books.toscrape.com, up to 100 pages, and list the top issues with the pages affected"

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/competitor-ads-checker` | One profile per brand: runs ads yes/no, active and total ads, first and last seen, landing domains, formats and regions | `brands`, `maxBrands`, `libraries` | $0.02 per brand profile |
| `aurelix/competitor-watch` | One report per competitor with only what is new: Meta, TikTok and Google ads, page changes, Shopify products and prices, jobs | `competitors`, `sources`, `watchPaths` | $0.03 per competitor check |
| `aurelix/google-autocomplete-scraper` | Expands seed keywords into hundreds of real Google and YouTube autocomplete phrases, tagged by search intent | `keywords`, `sources`, `expansions` | $0.00045 per keyword |
| `aurelix/google-maps-rank-tracker` | Your Google Maps rank at every point of a geo-grid, with the top 3 businesses there and change since your last run | `business`, `keywords`, `centre` | $0.001 per grid point |
| `aurelix/seo-audit-crawler` | Audits a whole site: one row per page with SEO checks and broken links, plus a ranked issues summary | `siteUrl`, `maxPages`, `useSitemap` | $0.0025 per page |
| `aurelix/tiktok-creative-center-scraper` | TikTok Creative Center Top Ads with CTR, likes, budget level, objective, industry and video links for 28 countries | `countries`, `period`, `sortBy` | $0.0009 per ad |
| `aurelix/wayback-snapshot-history` | Archive.org snapshot history of any page or site: capture dates, status, content type and archive links, or the capture closest to a date | `urls`, `matchType`, `from` | $0.0006 per snapshot |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/competitor-ads-checker"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/competitor-ads-checker"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/competitor-ads-checker --input --json 2>/dev/null
apify actors call aurelix/competitor-ads-checker --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/competitor-ads-checker`**: `brands` (string[]): Brands, domains or advertiser names; `maxBrands` (integer): Max brands; `libraries` (string[]): Ad libraries; `country` (string): Country; `tiktokCountry` (string): TikTok country; `includeAds` (boolean): Add ad rows; `maxAdsPerBrand` (integer): Max ad rows per brand and library; `incremental` (boolean): Only new brands since last run.

```json
{"brands": ["allbirds.com"], "libraries": ["google", "meta"]}
```

**`aurelix/competitor-watch`**: `competitors` (array): Competitors (domains); `sources` (string[]): What to track; `watchPaths` (string[]): Pages to track (paths on each competitor's site); `metaCountry` (string): Meta ads country; `tiktokCountry` (string): TikTok ads country; `googleCountry` (string): Google ads country; `maxAdsPerCompetitor` (integer): Max ads read per competitor and ad library; `maxProductsPerCompetitor` (integer): Max Shopify products per competitor.

```json
{"competitors": ["allbirds.com", "glossier.com"], "sources": ["meta_ads", "website", "shopify"]}
```

**`aurelix/google-autocomplete-scraper`**: `keywords` (string[]): Seed keywords (required); `sources` (string[]): Autocomplete sources; `expansions` (string[]): Modifiers; `countries` (string[]): Countries; `languages` (string[]): Languages; `depth` (integer): Depth; `maxResults` (integer): Max keywords.

```json
{"keywords": ["coffee maker"], "maxResults": 100}
```

**`aurelix/google-maps-rank-tracker`**: `business` (string): Business (required); `keywords` (string[]): Keywords (required); `centre` (string): Grid centre (optional); `gridSize` (string): Grid size; `spacing` (number): Distance between points; `unit` (string): Distance unit; `zoom` (integer): Map zoom; `language` (string): Language.

```json
{"business": "Bond Street Dental", "keywords": ["dentist"], "gridSize": "3x3", "spacing": 1}
```

**`aurelix/seo-audit-crawler`**: `siteUrl` (string): Site URL (required); `maxPages` (integer): Max pages; `useSitemap` (boolean): Read the XML sitemap; `checkExternalLinks` (boolean): Check external links; `maxLinkChecks` (integer): Max extra link checks.

```json
{"siteUrl": "https://books.toscrape.com", "maxPages": 25, "maxLinkChecks": 100}
```

**`aurelix/tiktok-creative-center-scraper`**: `countries` (string[]): Countries; `period` (string): Period; `sortBy` (string): Sort by; `maxResults` (integer): Max ads per search; `keywords` (string[]): Keywords (optional); `industries` (string[]): Industries (optional); `objectives` (string[]): Campaign objectives (optional); `adFormat` (string): Ad format.

```json
{"countries": ["US"], "maxResults": 20}
```

**`aurelix/wayback-snapshot-history`**: `urls` (string[]): Web addresses; `matchType` (string): Match; `from` (string): From date; `collapse` (string): One row per; `statusFilter` (string): Captures; `htmlOnly` (boolean): Web pages only; `newestFirst` (boolean): Newest captures first; `closestTo` (string[]): Closest capture to these dates.

```json
{"urls": ["apify.com"], "from": "2024", "collapse": "month", "maxSnapshotsPerUrl": 20}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/competitor-ads-checker`: $0.02 per brand profile ($20.00 per 1,000); $0.02 per tiktok check; $0.001 per ad row; $0.015 start charge per run
- `aurelix/competitor-watch`: $0.03 per competitor check ($30.00 per 1,000); $0.001 per new item; $0.014 start charge per run
- `aurelix/google-autocomplete-scraper`: $0.00045 per keyword ($0.45 per 1,000); $0.004 start charge per run
- `aurelix/google-maps-rank-tracker`: $0.001 per grid point ($1.00 per 1,000); $0.01 start charge per run
- `aurelix/seo-audit-crawler`: $0.0025 per page ($2.50 per 1,000); $0.0015 start charge per run
- `aurelix/tiktok-creative-center-scraper`: $0.0009 per ad ($0.90 per 1,000); $0.003 per search checked; $0.003 per empty page; $0.008 start charge per run
- `aurelix/wayback-snapshot-history`: $0.0006 per snapshot ($0.60 per 1,000); $0.003 start charge per run

## Output fields

- `aurelix/competitor-ads-checker`: `record_type`, `brand`, `domain`, `input`, `runs_ads`, `advertising_on`, `active_ads`, `total_ads`, `first_seen`, `last_seen`, `landing_domains`, `formats`, `regions`, `google_status`, `google_matched_by`, `google_advertisers`, `google_active_ads`, `google_total_ads`, `google_ads_read`, `google_first_seen`, `google_last_seen`, `google_formats`, `google_regions`, `google_platforms`
- `aurelix/competitor-watch`: `record_type`, `state_key`, `competitor`, `competitor_key`, `domain`, `status`, `baseline`, `summary`, `new_items_total`, `new_meta_ads`, `new_tiktok_ads`, `new_google_ads`, `pages_changed`, `new_products`, `price_changes`, `new_jobs`, `price_moves`, `highlights`, `tracking`, `sources`, `note`, `previous_check_at`, `checked_at`, `source_url`
- `aurelix/google-autocomplete-scraper`: `keyword`, `seed`, `source`, `country`, `language`, `modifier`, `query`, `position`, `depth`, `intents`, `word_count`, `source_url`, `scraped_at`
- `aurelix/google-maps-rank-tracker`: `row_type`, `keyword`, `business_name`, `business_place_id`, `grid_size`, `spacing_km`, `zoom`, `centre_latitude`, `centre_longitude`, `grid_row`, `grid_col`, `latitude`, `longitude`, `distance_km`, `rank`, `rank_label`, `in_top_3`, `in_top_10`, `results_count`, `business_rating`, `business_review_count`, `top_3`, `maps_url`, `source_url`
- `aurelix/seo-audit-crawler`: `record_type`, `url`, `final_url`, `status_code`, `redirect_count`, `redirects`, `error`, `content_type`, `response_time_ms`, `page_size_bytes`, `crawl_depth`, `in_sitemap`, `title`, `title_length`, `meta_description`, `meta_description_length`, `h1_count`, `h1`, `canonical_url`, `noindex`, `nofollow`, `language`, `word_count`, `internal_links_count`
- `aurelix/tiktok-creative-center-scraper`: `ad_id`, `rank`, `brand_name`, `ad_title`, `industry`, `industry_id`, `objective`, `ctr`, `ctr_label`, `likes`, `budget_level`, `video_url`, `video_resolution`, `video_urls`, `cover_url`, `video_id`, `duration_s`, `width`, `height`, `country`, `period_days`, `sort_by`, `keyword`, `detail_url`
- `aurelix/wayback-snapshot-history`: `url`, `original_url`, `timestamp`, `captured_at`, `status_code`, `mime_type`, `content_hash`, `length_bytes`, `archive_url`, `raw_archive_url`, `requested_date`, `match_type`, `source`, `searched_at`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
