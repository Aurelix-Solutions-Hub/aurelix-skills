---
name: reviews
description: "Collect public reviews with ratings and text - Google Maps reviews, Agoda and Booking.com hotel reviews, App Store and Google Play app reviews, Shopify App Store apps, through Aurelix Actors on Apify (Agoda API, App Store & Google Play Scraper, Google Maps Reviews Scraper, Google Play Reviews Scraper, Shopify App Store Scraper). Use when the user wants reviews of a place, hotel or app, customer sentiment research, or ratings over time, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/agoda-reviews-scraper aurelix/app-store-google-play-scraper aurelix/google-maps-reviews-scraper aurelix/google-play-reviews-scraper aurelix/shopify-app-store-scraper
---

# Reviews and ratings

Google Maps, hotel, App Store and Google Play reviews, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "Get the 200 newest Agoda reviews of The Peninsula Bangkok and summarise what guests praise and complain about"
- "Get the latest 100 App Store and Google Play reviews of the Spotify app in the US and summarise the main complaints"
- "Get the Google Maps reviews Google shows for these three dental clinics in Austin and tell me which have no owner reply"
- "Get the 1,000 newest Google Play reviews of com.spotify.music and summarise the main complaints"
- "List the top 20 email marketing apps on the Shopify App Store with their cheapest paid plan and rating"

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/agoda-reviews-scraper` | Agoda and Booking.com guest reviews with owner replies, ratings, hotel scores and sub-scores, by hotel link, ID or name | `hotels`, `maxReviewsPerHotel`, `sortBy` | $0.0005 per review |
| `aurelix/app-store-google-play-scraper` | App Store and Google Play apps and reviews in one schema: ratings, versions, review text and replies | `apps`, `maxReviewsPerApp`, `developers` | $0.00018 per app |
| `aurelix/google-maps-reviews-scraper` | Google Maps reviews from many places per run with an only-new mode: rating, text, date, likes, owner reply | `places`, `maxReviewsPerPlace`, `sortBy` | $0.0003 per review |
| `aurelix/google-play-reviews-scraper` | Returns public Google Play reviews of Android apps, thousands per app, with rating, text, date, version, thumbs-up and developer reply | `apps`, `maxReviewsPerApp`, `sort` | $0.00005 per review |
| `aurelix/shopify-app-store-scraper` | Shopify App Store apps with pricing plans, ratings, category ranks and reviews, only new apps and reviews on repeat runs | `appUrls`, `categoryUrls`, `developerUrls` | $0.00075 per app |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/agoda-reviews-scraper"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/agoda-reviews-scraper"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/agoda-reviews-scraper --input --json 2>/dev/null
apify actors call aurelix/agoda-reviews-scraper --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/agoda-reviews-scraper`**: `hotels` (string[]): Hotels; `maxReviewsPerHotel` (integer): Reviews per hotel; `sortBy` (string): Review order; `sources` (string[]): Review sources; `language` (string): Review language; `onlyNewReviews` (boolean): Only new reviews; `minRating` (number): Lowest rating; `maxRating` (number): Highest rating.

```json
{"hotels": ["https://www.agoda.com/the-peninsula-bangkok/hotel/bangkok-th.html"], "maxReviewsPerHotel": 20}
```

**`aurelix/app-store-google-play-scraper`**: `apps` (string[]): Apps; `maxReviewsPerApp` (integer): Reviews per app; `developers` (string[]): Developer pages; `appStoreCharts` (string[]): App Store top charts; `chartGenre` (string): Chart category; `countries` (string[]): Countries; `maxAppsPerList` (integer): Apps per chart or developer; `language` (string): Google Play language.

```json
{"apps": ["https://apps.apple.com/us/app/spotify-music-and-podcasts/id324684580", "com.spotify.music"], "maxReviewsPerApp": 20}
```

**`aurelix/google-maps-reviews-scraper`**: `places` (string[]): Places; `maxReviewsPerPlace` (integer): Reviews per place; `sortBy` (string): Review order; `language` (string): Language; `onlyNewReviews` (boolean): Only new reviews since last run; `reviewsNewerThan` (string): Reviews newer than.

```json
{"places": ["https://www.google.com/maps/place/?q=place_id:ChIJb5gBC-u0RIYRHkntaUcdJGs", "Museo Nacional del Prado Madrid"], "maxReviewsPerPlace": 10}
```

**`aurelix/google-play-reviews-scraper`**: `apps` (string[]): Apps; `maxReviewsPerApp` (integer): Reviews per app; `sort` (string): Review order; `stars` (string): Star rating filter; `language` (string): Language; `countries` (string[]): Countries; `onlyNewReviews` (boolean): Only new reviews.

```json
{"apps": ["com.spotify.music"], "maxReviewsPerApp": 200}
```

**`aurelix/shopify-app-store-scraper`**: `appUrls` (string[]): Apps; `categoryUrls` (string[]): Categories; `developerUrls` (string[]): Developers; `categorySort` (string): Category order; `maxAppsPerCategory` (integer): Max apps per category; `appDetails` (boolean): Full app details; `includeReviews` (boolean): Include reviews; `maxReviewsPerApp` (integer): Max reviews per app.

```json
{"appUrls": ["https://apps.shopify.com/judgeme"], "categoryUrls": ["Email marketing"], "maxAppsPerCategory": 3, "includeReviews": true, "maxReviewsPerApp": 10}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/agoda-reviews-scraper`: $0.0005 per review ($0.50 per 1,000); $0.0003 per hotel checked; $0.01 start charge per run
- `aurelix/app-store-google-play-scraper`: $0.00018 per app ($0.18 per 1,000); $0.000025 per review result; $0.0043 start charge per run
- `aurelix/google-maps-reviews-scraper`: $0.0003 per review ($0.30 per 1,000); $0.0001 per empty place; $0.004 start charge per run
- `aurelix/google-play-reviews-scraper`: $0.00005 per review ($0.05 per 1,000); $0.0002 per app checked; $0.0035 start charge per run
- `aurelix/shopify-app-store-scraper`: $0.00075 per app ($0.75 per 1,000); $0.000025 per review result; $0.0033 start charge per run

## Output fields

- `aurelix/agoda-reviews-scraper`: `input`, `hotel_id`, `hotel_name`, `hotel_url`, `reviews_url`, `accommodation_type`, `star_rating`, `address`, `area`, `city`, `country`, `postal_code`, `agoda_score`, `agoda_review_count`, `agoda_sub_scores`, `agoda_score_distribution`, `booking_score`, `booking_review_count`, `booking_sub_scores`, `review_id`, `source`, `rating`, `rating_text`, `title`
- `aurelix/app-store-google-play-scraper`: `type`, `store`, `app_id`, `bundle_id`, `title`, `url`, `developer`, `developer_id`, `developer_url`, `developer_website`, `summary`, `description`, `genre`, `genre_id`, `genres`, `price`, `currency`, `is_free`, `in_app_purchases`, `contains_ads`, `rating`, `ratings_count`, `reviews_count`, `rating_histogram`
- `aurelix/google-maps-reviews-scraper`: `place_name`, `place_id`, `place_cid`, `place_url`, `place_address`, `place_category`, `place_rating`, `place_review_count`, `review_id`, `review_url`, `rating`, `text`, `review_language`, `published_at`, `updated_at`, `relative_date`, `likes`, `photos_count`, `owner_response`, `owner_response_at`, `reviewer_name`, `reviewer_is_local_guide`, `reviewer_review_count`, `input`
- `aurelix/google-play-reviews-scraper`: `type`, `store`, `app_id`, `review_id`, `reviewer_name`, `reviewer_avatar_url`, `rating`, `text`, `date`, `app_version`, `helpful_votes`, `developer_reply`, `developer_reply_at`, `url`, `country`, `language`, `source_url`, `scraped_at`
- `aurelix/shopify-app-store-scraper`: `record_type`, `app_handle`, `app_url`, `name`, `tagline`, `intro`, `description`, `highlights`, `icon_url`, `rating`, `review_count`, `rating_distribution`, `pricing_summary`, `pricing_plans`, `currency`, `built_for_shopify`, `developer_name`, `developer_url`, `developer_website`, `developer_address`, `developer_country`, `privacy_policy_url`, `launched_date`, `languages`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
