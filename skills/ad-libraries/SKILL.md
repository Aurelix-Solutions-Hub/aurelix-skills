---
name: ad-libraries
description: Pull the ads a company or keyword runs from the public ad libraries of Facebook and Instagram (Meta Ad Library), Google (Ads Transparency Center), LinkedIn (Ad Library) and TikTok (Ad Library, EU/EEA, UK, Switzerland, Turkey) - ad text, creatives, landing pages, first and last shown dates, and impressions or reach where the library publishes them - through Aurelix Apify Actors. Use when the user asks what ads a brand or competitor runs, wants ad creative examples for a keyword or niche, ad copy research, or an export of an advertiser's ads as CSV or JSON.
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/facebook-ad-library-scraper aurelix/google-ads-transparency aurelix/linkedin-ad-library-scraper aurelix/tiktok-ads-library-scraper
---

# Ad libraries

Returns one row per ad from the public ad library of the platform the user names. No login is used; only what the public library shows.

## Example prompts

- "What ads is HubSpot running on LinkedIn in the US?"
- "Show me active Facebook ads for 'meal kit' in Canada."
- "Every Google ad shopify.com showed in the UK, with dates and formats."
- Out of scope: spend or reach figures a library does not publish, and anything behind a login.

## Pick the Actor

| Platform | Actor | Main input |
|---|---|---|
| Facebook, Instagram (Meta) | `aurelix/facebook-ad-library-scraper` | `queries`: keywords or Facebook page ids |
| Google (Search, YouTube, Shopping, Maps, Play) | `aurelix/google-ads-transparency` | `targets`: advertiser names or domains |
| LinkedIn | `aurelix/linkedin-ad-library-scraper` | `advertisers`, `keywords` or `adLibraryUrls` |
| TikTok (EU/EEA, UK, CH, TR) | `aurelix/tiktok-ads-library-scraper` | `queries`: keywords or advertiser names |

When the user names no platform, ask, or run the ones that fit the advertiser.

## How to call it

**Apify MCP server** (`https://mcp.apify.com`): `fetch-actor-details` (input schema and live price), then `call-actor` with the input, then `get-dataset-items` with the run's `datasetId`.

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/linkedin-ad-library-scraper --input --json 2>/dev/null
apify actors call aurelix/linkedin-ad-library-scraper --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**Facebook / Instagram** (`aurelix/facebook-ad-library-scraper`): `queries` (string[]), `country` (two-letter code or `ALL`), `activeStatus` (`active`, `inactive`, `all`), `mediaType` (`all`, `image`, `video`, `meme`, `none`), `maxResultsPerQuery` (default 100), `includeEuTransparency` (EU reach and targeting for ads delivered in the EU), `incremental`.

```json
{ "queries": ["meal kit"], "country": "CA", "activeStatus": "active", "maxResultsPerQuery": 50 }
```

**Google** (`aurelix/google-ads-transparency`): `targets` (advertiser names or domains), `region` (two-letter code or `anywhere`), `startDate`, `endDate` (`YYYY-MM-DD`), `format` (`all`, `text`, `image`, `video`), `platform` (`all`, `google_search`, `youtube`, `google_shopping`, `google_maps`, `google_play`), `maxResultsPerTarget` (default 100; 0 = no limit), `includeDetails` (per-country dates and impression ranges where published), `incremental`.

```json
{ "targets": ["shopify.com"], "region": "GB", "maxResultsPerTarget": 50 }
```

**LinkedIn** (`aurelix/linkedin-ad-library-scraper`): `advertisers`, `keywords`, `adLibraryUrls` (string[]), `countries` (two-letter codes), `dateRange` (`any`, `last-30-days`, `current-month`, `current-year`, `last-year`, `custom`), `startDate`, `endDate`, `maxAdsPerSearch` (default 10), `includeDetails` (full text, call to action, landing page, paid by, shown dates, impressions), `incremental`.

```json
{ "advertisers": ["HubSpot"], "countries": ["US"], "maxAdsPerSearch": 25, "includeDetails": true }
```

**TikTok** (`aurelix/tiktok-ads-library-scraper`): `queries` (keywords, advertiser names or Ad Library search URLs), `country` (an EU/EEA country, `GB`, `CH`, `TR`, or all covered countries; default `FR`), `days` (last shown within N days, up to 365), `sortBy` (`last_shown`, `published`), `maxResultsPerQuery` (default 12), `includeDetails` (targeting and reach), `incremental`.

```json
{ "queries": ["sneakers"], "country": "DE", "days": 30, "maxResultsPerQuery": 50 }
```

`incremental` on any of them returns only ads an earlier run with the same input did not return; those are not charged.

## Cost

Listed prices on the Apify free plan (confirm with `fetch-actor-details` before a large run), plus a small start charge per run where the Actor has one:

| Actor | Per ad | Add-ons |
|---|---|---|
| `aurelix/facebook-ad-library-scraper` | $0.0007 | $0.0002 per ad with EU transparency data (`includeEuTransparency`) |
| `aurelix/google-ads-transparency` | $0.001 | $0.0004 per results page Google answered with no ad to return |
| `aurelix/linkedin-ad-library-scraper` | $0.0007 | $0.001 per ad whose detail page was read (`includeDetails`) |
| `aurelix/tiktok-ads-library-scraper` | $0.0014 | none |

## Output fields

- Facebook: `ad_id`, `page_name`, `page_url`, `is_active`, `start_date`, `end_date`, `platforms`, `ad_text`, `title`, `cta_text`, `link_url`, `display_format`, `image_urls`, `video_urls`, `impressions_range`, `spend_range`, `eu_total_reach`, `ad_library_url`
- Google: `ad_id`, `advertiser_name`, `format`, `first_shown`, `last_shown`, `days_shown`, `preview_url`, `image_url`, `video_url`, `regions`, `region_details`, `platforms`, `ad_url`
- LinkedIn: `ad_id`, `advertiser_name`, `format`, `headline`, `text`, `full_text`, `cta`, `landing_url`, `media_url`, `video_url`, `paid_by`, `first_shown`, `last_shown`, `impressions`, `impressions_by_country`, `targeting`, `ad_url`
- TikTok: `ad_id`, `advertiser_name`, `paid_for_by`, `first_shown`, `last_shown`, `unique_users_seen`, `ad_text`, `call_to_action`, `landing_url`, `format`, `video_urls`, `image_urls`, `targeting`, `ad_library_url`

## Tips

- Google is searched by advertiser name or domain; Facebook, LinkedIn and TikTok also by keyword.
- Spend and reach appear only where the library publishes them (for example EU-delivered ads).
- The Facebook and Google Actors leave political ads out.
