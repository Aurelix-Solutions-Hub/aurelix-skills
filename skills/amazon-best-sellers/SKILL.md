---
name: amazon-best-sellers
description: Get Amazon Best Sellers and New Releases lists - rank, ASIN, title, price, currency, rating and review count for up to the top 100 of a category - on 10 Amazon marketplaces (US, UK, DE, FR, IT, ES, CA, AU, IN, JP), with rank and price change versus your previous run, through the Apify Actor aurelix/amazon-best-sellers. Use when the user asks for top-selling or newly released products in an Amazon category, product research or trending products by category, or an Amazon bestseller list as CSV or JSON.
license: MIT
metadata:
  author: Aurelix
  apify-actor: aurelix/amazon-best-sellers
---

# Amazon best sellers

Returns the ranked Best Sellers or New Releases list of one or more Amazon categories, one row per product.

## Example prompts

- "Top 100 best sellers in Kitchen on amazon.com."
- "New releases in Beauty on amazon.de and amazon.fr."
- "Which products are new to the Pet Supplies top 100 since my last pull?"
- Out of scope: full product pages (use `aurelix/amazon-product-details-scraper`), keyword search results (use `aurelix/amazon-product-search`), seller data.

## Actor

`aurelix/amazon-best-sellers` (pay per result). Store page: https://apify.com/aurelix/amazon-best-sellers

## How to call it

**Apify MCP server** (`https://mcp.apify.com`): `fetch-actor-details` with `actor: "aurelix/amazon-best-sellers"`, then `call-actor` with the input, then `get-dataset-items` with the run's `datasetId`.

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/amazon-best-sellers --input --json 2>/dev/null
apify actors call aurelix/amazon-best-sellers --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

| Field | Type | Notes |
|---|---|---|
| `categories` | string[] | Category slugs from the Best Sellers URL, e.g. `["kitchen", "pet-supplies"]`, or full list URLs from any supported marketplace (default `["kitchen"]`) |
| `amazonDomain` | string | Marketplace for bare slugs: `com`, `co.uk`, `de`, `fr`, `it`, `es`, `ca`, `com.au`, `in`, `co.jp` (default `com`). Full URLs keep their own marketplace. |
| `listType` | string | `bestsellers` or `new-releases` for bare slugs (default `bestsellers`) |
| `maxPages` | integer | 1 = top 50, 2 = top 100 (default 2) |
| `onlyNewEntries` | boolean | Return only products that were not on the same list at your previous run |
| `onlyChanges` | boolean | Return only products new to the list or whose rank or price moved since the previous run |
| `stateKey` | string | Name for the previous-run memory, e.g. `kitchen-us` |

```json
{ "categories": ["kitchen", "beauty"], "amazonDomain": "com", "listType": "bestsellers", "maxPages": 2 }
```

## Cost

Listed prices on the Apify free plan (confirm with `fetch-actor-details`):

- $0.00055 per product returned ($0.55 per 1,000); a full top-100 list is about $0.055
- a small start charge per run

## Output fields

`rank`, `asin`, `title`, `product_url`, `image_url`, `price`, `price_max`, `price_text`, `currency`, `rating`, `reviews_count`, `list_type`, `marketplace`, `category_name`, `category_url`, `previous_rank`, `rank_change`, `new_entry`, `previous_price`, `price_change`, `scraped_at`.

## Tips

- Prices come in the marketplace's own currency (`currency` field).
- `previous_rank`, `rank_change` and `price_change` are filled from the previous run with the same `stateKey` (or the same list when it is empty); the first run has none.
- Movers and Shakers and Most Wished For lists are not offered.
