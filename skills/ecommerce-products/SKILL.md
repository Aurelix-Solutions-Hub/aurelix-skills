---
name: ecommerce-products
description: "Get e-commerce product data - Amazon search results, product pages, sellers, keyword ranks and price history; AliExpress, Best Buy Canada and Vinted listings; every product of a Shopify store, store best sellers and Shopify App Store apps, through Aurelix Actors on Apify (AliExpress Scraper, Amazon Brand Audit, Amazon International Scraper, Amazon Keyword Rank Tracker, Amazon Price Tracker, Amazon Product Details Scraper, Amazon Search Results Scraper, Amazon Seller Information Lookup, Best Buy Canada Scraper, Shopify Best Sellers Tracker, Shopify Product Export Scraper, Vinted Scraper). Use when the user asks for product prices, ranks or listings on Amazon (beyond best seller lists), AliExpress, Best Buy Canada, Vinted or Shopify stores, product research, or Shopify apps, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/aliexpress-product-search aurelix/amazon-brand-audit aurelix/amazon-international-search aurelix/amazon-keyword-rank-tracker aurelix/amazon-price-rank-tracker aurelix/amazon-product-details-scraper aurelix/amazon-product-search aurelix/amazon-seller-scraper aurelix/best-buy-canada-scraper aurelix/shopify-best-sellers-tracker aurelix/shopify-products-scraper aurelix/vinted-scraper
---

# E-commerce products

Amazon search, product pages, sellers and ranks; AliExpress, Best Buy Canada, Vinted and Shopify, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "Search AliExpress for posture corrector sorted by most orders and give me the top 30 with price, rating and units sold in a table"
- "Audit the Hamilton Beach brand on amazon.com: for its top 20 ASINs, who holds the buy box and which listings have fewer than 7 images?"
- "Search amazon.de for "kaffeemühle" and list the first 50 results with price in euros, rating and review count"
- "Where does ASIN B09FT58QQP rank on Amazon.com for "wireless earbuds" today, organic and sponsored?"
- "Check the Amazon.com price, deal, coupon and Best Sellers Rank of ASIN B005EPRFKO and tell me what changed since yesterday"

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/aliexpress-product-search` | AliExpress search results by keyword: price, discount, rating, units sold, ship-from country and sponsored flag | `queries`, `maxPagesPerQuery`, `maxResultsPerQuery` | $0.0018 per product |
| `aurelix/amazon-brand-audit` | Amazon brand audit: every ASIN's rank, buy box, offers, reviews and listing gaps, plus a brand summary | `brand`, `marketplace`, `maxAsins` | $0.01 per ASIN |
| `aurelix/amazon-international-search` | Amazon search results on amazon.in, .de, .co.jp and .co.uk: position, ASIN, local price, rating, reviews and sponsored flag | `searches`, `marketplace`, `maxResultsPerSearch` | $0.0001 per amazon.in product |
| `aurelix/amazon-keyword-rank-tracker` | Where your ASINs rank in Amazon search for your keywords, organic and sponsored, with real moves since your last run | `tracks`, `asins`, `marketplace` | $0.001 per results page |
| `aurelix/amazon-price-rank-tracker` | Amazon price and Best Sellers Rank per ASIN, with the previous check and history on every row | `products`, `marketplace`, `onlyChanges` | $0.0015 per product |
| `aurelix/amazon-product-details-scraper` | Amazon product pages by ASIN on 4 marketplaces: price, list price, buy box, stock, BSR, variants | `products`, `marketplace`, `includeVariants` | $0.0015 per product |
| `aurelix/amazon-product-search` | Amazon search results for any keyword: position, ASIN, price, rating, reviews, Prime and sponsored flag | `searches`, `maxResultsPerSearch`, `marketplace` | $0.0001 per product |
| `aurelix/amazon-seller-scraper` | Amazon seller profiles by seller ID or link: store name, rating, feedback, business name, address and storefront products | `sellers`, `marketplace`, `includeProducts` | $0.006 per seller |
| `aurelix/best-buy-canada-scraper` | Best Buy Canada search results: CAD price, sale savings, rating, reviews and seller, plus optional UPC and specs | `queries`, `maxResultsPerQuery`, `sort` | $0.0009 per product |
| `aurelix/shopify-best-sellers-tracker` | Competitor Shopify stores' best-sellers, new products, price changes, stock-outs and restocks since your last run, plus catalogue summary | `storeUrls`, `maxBestSellers`, `newWithinDays` | $0.003 per row |
| `aurelix/shopify-products-scraper` | Every public product of any Shopify store with variants, SKUs, prices, barcodes, stock counts and collections | `storeUrls`, `maxProductsPerStore`, `incremental` | $0.0009 per product |
| `aurelix/vinted-scraper` | Returns new Vinted listings for any search: title, price, currency, brand, size, condition, photo and link | `searches`, `country`, `maxItemsPerSearch` | $0.0012 per listing |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/aliexpress-product-search"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/aliexpress-product-search"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/aliexpress-product-search --input --json 2>/dev/null
apify actors call aurelix/aliexpress-product-search --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/aliexpress-product-search`**: `queries` (string[]): Search keywords; `maxPagesPerQuery` (integer): Pages per search; `maxResultsPerQuery` (integer): Max products per search; `sort` (string): Sort by; `includeSponsored` (boolean): Include sponsored results; `incremental` (boolean): Only new products; `onlyChanges` (boolean): Only new items and changes; `shipToCountry` (string): Ship to country (optional).

```json
{"queries": ["phone case"], "maxPagesPerQuery": 1, "maxResultsPerQuery": 30}
```

**`aurelix/amazon-brand-audit`**: `brand` (string): Brand name; `marketplace` (string): Marketplace; `maxAsins` (integer): ASINs from the brand search; `checkSponsored` (boolean): Check sponsored results on the brand search; `minImages` (integer): Images for a complete listing; `asins` (string[]): ASINs or product links (optional); `trackingName` (string): Tracking name (optional).

```json
{"brand": "Hamilton Beach", "maxAsins": 4}
```

**`aurelix/amazon-international-search`**: `searches` (string[]): Searches; `marketplace` (string): Amazon marketplace; `maxResultsPerSearch` (integer): Results per search; `sort` (string): Sort by; `includeSponsored` (boolean): Include sponsored results; `onlyNewProducts` (boolean): Only new products; `onlyChanges` (boolean): Only new items and changes.

```json
{"searches": ["wireless earbuds"], "marketplace": "in", "maxResultsPerSearch": 50}
```

**`aurelix/amazon-keyword-rank-tracker`**: `tracks` (string[]): Keywords and ASINs; `asins` (string[]): ASINs for every keyword (optional); `marketplace` (string): Amazon marketplace; `maxPages` (integer): Result pages to search; `samples` (integer): Visits per keyword; `onlyChanges` (boolean): Only changed positions.

```json
{"tracks": ["yoga mat | B07H9PDL2Y, B0DG3WYD54"], "marketplace": "com", "maxPages": 1, "samples": 3}
```

**`aurelix/amazon-price-rank-tracker`**: `products` (string[]): ASINs or product links; `marketplace` (string): Marketplace for bare ASINs; `onlyChanges` (boolean): Only changed products.

```json
{"products": ["B005EPRFKO", "https://www.amazon.com/dp/B07Z8G97PY"]}
```

**`aurelix/amazon-product-details-scraper`**: `products` (string[]): ASINs or product links; `marketplace` (string): Marketplace for bare ASINs; `includeVariants` (boolean): Include variants; `maxVariantsPerProduct` (integer): Variants per product; `onlyChanges` (boolean): Only changed products; `watchFields` (string[]): Changes that count; `fullPage` (boolean): Always full pages (paid add-on).

```json
{"products": ["B005EPRFKO", "https://www.amazon.com/dp/B07Z8G97PY"]}
```

**`aurelix/amazon-product-search`**: `searches` (string[]): Searches; `maxResultsPerSearch` (integer): Results per search; `marketplace` (string): Amazon marketplace; `category` (string): Department; `sort` (string): Sort by; `includeSponsored` (boolean): Include sponsored results; `onlyNewProducts` (boolean): Only new products; `onlyChanges` (boolean): Only new items and changes.

```json
{"searches": ["coffee grinder"], "maxResultsPerSearch": 50}
```

**`aurelix/amazon-seller-scraper`**: `sellers` (string[]): Sellers; `marketplace` (string): Marketplace for bare seller IDs; `includeProducts` (boolean): Include storefront products; `maxProductsPerSeller` (integer): Products per storefront; `onlyNewProducts` (boolean): Only new storefront products.

```json
{"sellers": ["A294P4X9EWVXLJ"], "marketplace": "com", "maxProductsPerSeller": 48}
```

**`aurelix/best-buy-canada-scraper`**: `queries` (string[]): Search keywords; `maxResultsPerQuery` (integer): Max products per search; `sort` (string): Sort by; `onSaleOnly` (boolean): On sale only; `minRating` (integer): Minimum star rating; `minReviews` (integer): Minimum reviews; `sellers` (string): Sold by; `includeDetails` (boolean): Include product details.

```json
{"queries": ["laptop"], "maxResultsPerQuery": 30}
```

**`aurelix/shopify-best-sellers-tracker`**: `storeUrls` (string[]): Competitor store URLs; `maxBestSellers` (integer): Best-sellers per store; `newWithinDays` (integer): First run: new products from the last N days; `maxProductsPerStore` (integer): Max products per store.

```json
{"storeUrls": ["notebooktherapy.com"], "maxBestSellers": 10, "maxProductsPerStore": 250}
```

**`aurelix/shopify-products-scraper`**: `storeUrls` (string[]): Shopify store URLs; `maxProductsPerStore` (integer): Max products per store; `incremental` (boolean): Only new or changed products; `includeCollections` (boolean): Add collection names; `maxCollections` (integer): Max collections per store; `includeDescription` (boolean): Include description; `includeVariantDetails` (boolean): Barcodes and stock counts.

```json
{"storeUrls": ["kith.com"], "maxProductsPerStore": 100}
```

**`aurelix/vinted-scraper`**: `searches` (string[]): Vinted searches; `country` (string): Country site for search words; `maxItemsPerSearch` (integer): Max listings per search; `incremental` (boolean): Only new since last run.

```json
{"searches": ["https://www.vinted.fr/catalog?search_text=nike%20dunk&order=newest_first"], "maxItemsPerSearch": 60}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/aliexpress-product-search`: $0.0018 per product ($1.80 per 1,000); $0.003 start charge per run
- `aurelix/amazon-brand-audit`: $0.01 per ASIN ($10.00 per 1,000); $0.02 per brand summary; $0.002 per asin checked; $0.01 start charge per run
- `aurelix/amazon-international-search`: $0.0001 per amazon.in product ($0.10 per 1,000); $0.0003 per only new page; $0.02 start charge per run; some sources add a small per-page fee, listed by `fetch-actor-details`
- `aurelix/amazon-keyword-rank-tracker`: $0.001 per results page ($1.00 per 1,000); $0.0006 per results page; $0.0002 per rank checked; $0.02 start charge per run; some sources add a small per-page fee, listed by `fetch-actor-details`
- `aurelix/amazon-price-rank-tracker`: $0.0015 per product ($1.50 per 1,000); $0.0006 per product checked; $0.005 start charge per run; some sources add a small per-page fee, listed by `fetch-actor-details`
- `aurelix/amazon-product-details-scraper`: $0.0015 per product ($1.50 per 1,000); $0.0006 per product checked; $0.005 start charge per run; some sources add a small per-page fee, listed by `fetch-actor-details`
- `aurelix/amazon-product-search`: $0.0001 per product ($0.10 per 1,000); $0.0003 per only new page; $0.02 start charge per run; some sources add a small per-page fee, listed by `fetch-actor-details`; a price change is announced; read the current price first
- `aurelix/amazon-seller-scraper`: $0.006 per seller ($6.00 per 1,000); $0.0001 per product result; $0.0005 per unknown seller checked; $0.0003 per only new page; $0.02 start charge per run; some sources add a small per-page fee, listed by `fetch-actor-details`
- `aurelix/best-buy-canada-scraper`: $0.0009 per product ($0.90 per 1,000); $0.02 start charge per run
- `aurelix/shopify-best-sellers-tracker`: $0.003 per row ($3.00 per 1,000); $0.015 per store summary; $0.003 start charge per run
- `aurelix/shopify-products-scraper`: $0.0009 per product ($0.90 per 1,000); $0.008 start charge per run
- `aurelix/vinted-scraper`: $0.0012 per listing ($1.20 per 1,000); $0.007 per page checked; $0.012 start charge per run

## Output fields

- `aurelix/aliexpress-product-search`: `query`, `page`, `position`, `product_id`, `title`, `product_url`, `image_url`, `images`, `price`, `original_price`, `discount_pct`, `currency`, `deal`, `rating`, `sold_text`, `sold_count`, `listed_date`, `ship_from`, `sponsored`, `ship_to`, `source_url`, `scraped_at`, `new_since_last_run`, `previous_price`
- `aurelix/amazon-brand-audit`: `rowType`, `asin`, `requestedAsin`, `parentAsin`, `marketplace`, `url`, `source`, `brand`, `title`, `price`, `currency`, `listPrice`, `inStock`, `availability`, `bsr`, `bsrCategory`, `bestSellersRank`, `buyBoxSeller`, `buyBoxSellerId`, `buyBoxOwner`, `offerCount`, `offerCountLabel`, `rating`, `reviewCount`
- `aurelix/amazon-international-search`: `search_keyword`, `search_url`, `marketplace`, `total_results_text`, `asin`, `title`, `product_url`, `image_url`, `price`, `price_text`, `list_price`, `currency`, `rating`, `reviews_count`, `prime_eligible`, `sponsored`, `badges`, `bought_past_month`, `page`, `position`, `organic_position`, `new_entry`, `previous_price`, `price_change`
- `aurelix/amazon-keyword-rank-tracker`: `keyword`, `asin`, `marketplace`, `search_url`, `found`, `organic_position`, `organic_position_best`, `organic_position_worst`, `organic_page`, `organic_positions`, `samples`, `sponsored_position`, `sponsored_page`, `overall_position`, `pages_checked`, `not_found_note`, `previous_organic_position`, `previous_organic_range`, `organic_change`, `previous_sponsored_position`, `sponsored_change`, `changed`, `first_check`, `title`
- `aurelix/amazon-price-rank-tracker`: `asin`, `requestedAsin`, `marketplace`, `url`, `title`, `price`, `listPrice`, `currency`, `savingsPercent`, `deal`, `dealBadge`, `coupon`, `hasCoupon`, `availability`, `inStock`, `rank`, `rankCategory`, `bestSellersRank`, `rankFromThisCheck`, `rankSeenAt`, `rating`, `reviewCount`, `changeType`, `changedFields`
- `aurelix/amazon-product-details-scraper`: `asin`, `requestedAsin`, `url`, `marketplace`, `title`, `brand`, `price`, `priceText`, `listPrice`, `listPriceLabel`, `savingsPercent`, `currency`, `buyBoxSeller`, `buyBoxSellerId`, `shipsFrom`, `buyBoxPrice`, `availability`, `inStock`, `deliverTo`, `rating`, `reviewCount`, `ratingHistogram`, `bestSellersRank`, `bullets`
- `aurelix/amazon-product-search`: `search_keyword`, `search_url`, `marketplace`, `total_results_text`, `asin`, `title`, `product_url`, `image_url`, `price`, `price_text`, `list_price`, `currency`, `rating`, `reviews_count`, `prime_eligible`, `sponsored`, `badges`, `bought_past_month`, `page`, `position`, `organic_position`, `new_entry`, `previous_price`, `price_change`
- `aurelix/amazon-seller-scraper`: `seller_id`, `marketplace`, `seller_name`, `profile_url`, `storefront_url`, `rating`, `positive_percent_12m`, `ratings_12m`, `rating_30d`, `ratings_30d`, `rating_90d`, `ratings_90d`, `rating_12m`, `rating_lifetime`, `ratings_lifetime`, `histogram_12m`, `business_name`, `business_address`, `business_country`, `business_registered_as_company`, `business_type`, `trade_register_number`, `vat_number`, `business_email`
- `aurelix/best-buy-canada-scraper`: `query`, `position`, `sku`, `title`, `price`, `regular_price`, `on_sale`, `savings`, `sale_ends_at`, `currency`, `rating`, `ratings_count`, `reviews_count`, `category`, `category_ids`, `seller`, `seller_id`, `marketplace`, `clearance`, `online_only`, `in_store_only`, `short_description`, `product_url`, `image_url`
- `aurelix/shopify-best-sellers-tracker`: `record_type`, `store_domain`, `store_name`, `store_url`, `currency`, `rank`, `product_key`, `product_id`, `title`, `handle`, `vendor`, `product_type`, `product_url`, `image_url`, `price_min`, `price_max`, `compare_at_price_max`, `available`, `created_at`, `published_at`, `first_seen_at`, `previous_price_min`, `previous_price_max`, `price_direction`
- `aurelix/shopify-products-scraper`: `product_key`, `product_id`, `store_domain`, `store_name`, `store_url`, `title`, `handle`, `vendor`, `product_type`, `tags`, `options`, `currency`, `price_min`, `price_max`, `compare_at_price_max`, `on_sale`, `available`, `variants_count`, `variants`, `inventory_total`, `image_url`, `images`, `product_url`, `collections`
- `aurelix/vinted-scraper`: `type`, `status`, `error`, `search`, `item_id`, `title`, `price`, `total_price`, `currency`, `brand`, `size`, `condition`, `favourites`, `is_promoted`, `url`, `photo_url`, `country_site`, `position`, `first_seen_at`, `source_url`, `scraped_at`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
