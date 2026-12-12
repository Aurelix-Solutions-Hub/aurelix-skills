---
name: google-maps-leads
description: Build local business lead lists from Google Maps with the Apify Actor aurelix/google-maps-scraper - name, category, address, phone, website, rating, review count, opening hours, and optionally the emails and social links each business publishes on its own website. Use when the user asks for a list of businesses of a type in a city or area ("dentists in Austin", "plumbers in Toronto with emails", "every cafe in Lyon"), wants local B2B leads, or wants Google Maps listings as CSV or JSON.
license: MIT
metadata:
  author: Aurelix
  apify-actor: aurelix/google-maps-scraper
---

# Google Maps leads

Turns "business type + place" into a lead list from public Google Maps listings, with an optional pass over each business's own website for published emails and social links.

## Example prompts

- "Find 200 dentists in Austin, TX with phone numbers and websites."
- "Plumbers and electricians in Toronto ON, with any emails their websites list, as a CSV."
- Out of scope: full review text (use `aurelix/google-maps-reviews-scraper`), or anything behind a Google login.

## Actor

`aurelix/google-maps-scraper` (pay per result). Store page: https://apify.com/aurelix/google-maps-scraper

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/google-maps-scraper"`
2. `call-actor` with `actor: "aurelix/google-maps-scraper"` and the input below
3. `get-dataset-items` with the run's `datasetId`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/google-maps-scraper --input --json 2>/dev/null
apify actors call aurelix/google-maps-scraper --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

| Field | Type | Notes |
|---|---|---|
| `searchTerms` | string[] | Required. What to search, e.g. `["dentist"]`. Up to 200 terms. |
| `locations` | string[] | Cities or areas, e.g. `["Austin, TX"]`. Each term runs in each location. |
| `maxResultsPerSearch` | integer | Places per term x location (default 60). One search returns at most about 300. |
| `splitArea` | boolean | Search the city's postal areas too, for full-city coverage (up to 5,000 per search). |
| `enrichWebsiteContacts` | boolean | Read each business website (robots.txt obeyed) for published emails, extra phones and social links. |
| `maxContactLookups` | integer | Cap on websites read per run. |
| `addOwnerNames` | boolean | Add owners and managers the business names on its own team or about pages. |
| `checkGoogleAds` | boolean | Add whether the business's domain shows ads in Google's Ads Transparency Center. |
| `language` | string | `en`, `fr`, `es` or `de` (default `en`). |
| `includeReviewSnippets` | boolean | Up to 3 short review snippets per place (default true). |
| `incremental` | boolean | Return only places an earlier run with the same searches did not return; those are not charged. |

Minimal input:

```json
{ "searchTerms": ["dentist"], "locations": ["Austin, TX"], "maxResultsPerSearch": 50 }
```

With website contacts:

```json
{ "searchTerms": ["plumber", "electrician"], "locations": ["Toronto ON"], "maxResultsPerSearch": 100, "enrichWebsiteContacts": true }
```

## Cost

Listed prices on the Apify free plan (confirm with `fetch-actor-details` before a large run):

- $0.00085 per place returned ($0.85 per 1,000)
- $0.0015 per place where `enrichWebsiteContacts` found at least one email, phone or social link
- a small start charge per run
- `addOwnerNames` and `checkGoogleAds` have their own events; read their current price before turning them on

Estimate before running: places = terms x locations x `maxResultsPerSearch` (upper bound). Tell the user the estimate when it is over a few dollars.

## Output fields

`name`, `category`, `categories`, `address`, `street`, `city`, `region`, `postal_code`, `country_code`, `phone`, `website`, `primary_email`, `emails`, `social_profiles`, `facebook_url`, `instagram_url`, `linkedin_url`, `people`, `decision_makers`, `runs_google_ads`, `rating`, `review_count`, `review_snippets`, `hours`, `latitude`, `longitude`, `google_maps_url`, `place_id`, `search_term`, `search_location`.

## Tips

- Put the place in `locations`, not in the term, so each term runs in each location.
- Emails come only from the business's own website; places without a website have none.
- Deliver a count, the file or table, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
