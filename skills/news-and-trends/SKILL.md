---
name: news-and-trends
description: "Track the public conversation - Google News articles, Google Trends interest, Substack posts, public Telegram channels, academic papers and Polymarket prediction market odds, through Aurelix Actors on Apify (Google News Scraper, Google Trends by Region, Polymarket Odds Scraper, Research Paper Search, Substack Posts Scraper, Telegram Channel Scraper). Use when the user asks for news on a topic or company, search interest over time, newsletter or channel posts, scholarly papers, or prediction market prices, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/google-news-scraper aurelix/google-trends-scraper aurelix/polymarket-odds-tracker aurelix/scholarly-works-search aurelix/substack-posts-scraper aurelix/telegram-channel-scraper
---

# News, trends and markets

Google News, Google Trends, Substack, Telegram, academic papers and Polymarket odds, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "Find this week's news about electric vehicle sales in Germany from Google News and list the publishers"
- "Compare Google Trends interest in the US over the past 12 months for air fryer, pickleball, solar panels and heat pump, and tell me which is growing fastest"
- "Get the top 20 open Polymarket markets about the Fed and show each outcome's implied probability, bid and ask as a table"
- "Find the 20 most cited open-access papers on perovskite solar cell stability since 2022 with their DOIs and free PDF links"
- "Get the last 30 days of posts from lennysnewsletter.com and noahpinion with aurelix/substack-posts-scraper and rank them by likes."

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/google-news-scraper` | Returns Google News articles by keyword, topic or site with decoded publisher links, past the 100-result limit, with optional full text | `queries`, `topics`, `sites` | $0.001 per article |
| `aurelix/google-trends-scraper` | Google Trends interest over time, by region and rising queries for any number of keywords, plus trending searches | `keywords`, `startUrls`, `geo` | $0.0015 per result |
| `aurelix/polymarket-odds-tracker` | Polymarket outcomes with implied probability, bid/ask, volume and results, plus price history and price moves | `searchTerms`, `tags`, `urls` | $0.0004 per outcome |
| `aurelix/scholarly-works-search` | Academic papers from OpenAlex and Crossref by keyword, author or institution, with DOI, citations and free PDF links | `query`, `openAccessOnly`, `minCitations` | $0.0006 per work |
| `aurelix/substack-posts-scraper` | Posts of any Substack publication or keyword search, full archive, likes, comments and free-post text | `searchQueries`, `maxPostsPerPublication`, `maxPostsPerQuery` | $0.0001 per post |
| `aurelix/telegram-channel-scraper` | Public Telegram channel posts with text, date, views, reactions, links and media, plus the channel's subscriber count | `channels`, `maxPostsPerChannel`, `incremental` | $0.0002 per post |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/google-news-scraper"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/google-news-scraper"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/google-news-scraper --input --json 2>/dev/null
apify actors call aurelix/google-news-scraper --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/google-news-scraper`**: `queries` (string[]): Search queries; `topics` (string[]): Topics (optional); `sites` (string[]): Only these sites (optional); `timeWindow` (string): Time window; `maxArticlesPerQuery` (integer): Max articles per query; `language` (string): Language (hl); `country` (string): Country (gl); `includeFullText` (boolean): Include full article text.

```json
{"queries": ["electric vehicles", "interest rates"], "timeWindow": "1d", "maxArticlesPerQuery": 10}
```

**`aurelix/google-trends-scraper`**: `keywords` (string[]): Keywords; `startUrls` (array): Google Trends URLs; `geo` (string): Location; `timeRange` (string): Time range; `category` (integer): Category; `property` (string): Search type; `compareKeywords` (boolean): Put all keywords on one scale; `includeInterestOverTime` (boolean): Interest over time.

```json
{"keywords": ["air fryer", "pickleball", "solar panels"], "geo": "US"}
```

**`aurelix/polymarket-odds-tracker`**: `searchTerms` (string[]): Search keywords; `tags` (string[]): Tags / categories; `urls` (string[]): Event or market links / slugs; `status` (string): Market status; `minVolume` (integer): Minimum total volume (USD); `minLiquidity` (integer): Minimum liquidity (USD); `maxResults` (integer): Max outcome rows; `historyInterval` (string): History range.

```json
{"searchTerms": ["election"], "maxResults": 40}
```

**`aurelix/scholarly-works-search`**: `query` (string): Keyword search; `openAccessOnly` (boolean): Open access only; `minCitations` (integer): Cited at least; `sources` (string[]): Sources; `sort` (string): Order; `maxResults` (integer): Maximum works; `incremental` (boolean): Only new works; `author` (string): Author.

```json
{"query": "large language models evaluation", "sources": ["openalex"], "maxResults": 20}
```

**`aurelix/substack-posts-scraper`**: `searchQueries` (string[]): Search Substack by keyword; `maxPostsPerPublication` (integer): Max posts per publication; `maxPostsPerQuery` (integer): Max posts per search query; `postedBefore` (string): Posted before; `audience` (string): Free or paid posts; `postTypes` (string[]): Post types; `incremental` (boolean): Skip posts already returned.

```json
{"publications": ["https://www.noahpinion.blog"], "maxPostsPerPublication": 5}
```

**`aurelix/telegram-channel-scraper`**: `channels` (string[]): Channels (required); `maxPostsPerChannel` (integer): Max posts per channel; `incremental` (boolean): Only new posts since last run; `postedAfter` (string): Posted after (optional); `postedBefore` (string): Posted before (optional).

```json
{"channels": ["telegram"], "maxPostsPerChannel": 20}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/google-news-scraper`: $0.001 per article ($1.00 per 1,000); $0.001 per full text; $0.0001 per query checked; $0.005 start charge per run
- `aurelix/google-trends-scraper`: $0.0015 per result ($1.50 per 1,000); $0.015 start charge per run
- `aurelix/polymarket-odds-tracker`: $0.0004 per outcome ($0.40 per 1,000); $0.00002 per price point; $0.004 start charge per run
- `aurelix/scholarly-works-search`: $0.0006 per work ($0.60 per 1,000); $0.003 start charge per run
- `aurelix/substack-posts-scraper`: $0.0001 per post ($0.10 per 1,000); $0.005 start charge per run
- `aurelix/telegram-channel-scraper`: $0.0002 per post ($0.20 per 1,000); $0.02 start charge per run

## Output fields

- `aurelix/google-news-scraper`: `status`, `title`, `publisher`, `publisher_url`, `url`, `url_resolved`, `google_news_url`, `published_at`, `snippet`, `query`, `topic`, `language`, `country`, `edition`, `article_id`, `source_url`, `scraped_at`
- `aurelix/google-trends-scraper`: `record_type`, `keyword`, `geo`, `time_range`, `category`, `property`, `compared_with`, `anchor_keyword`, `on_shared_scale`, `average_interest`, `peak_interest`, `peak_time`, `latest_interest`, `top_related_query`, `top_rising_query`, `top_region`, `interest_over_time`, `interest_by_region`, `region_resolution`, `related_queries_top`, `related_queries_rising`, `related_topics_top`, `related_topics_rising`, `trends_url`
- `aurelix/polymarket-odds-tracker`: `row_type`, `row_id`, `title`, `event_title`, `question`, `group_item_title`, `outcome`, `outcome_index`, `price`, `probability_pct`, `best_bid`, `best_ask`, `spread`, `last_trade_price`, `price_change_24h`, `volume`, `volume_24h`, `liquidity`, `start_date`, `end_date`, `status`, `accepting_orders`, `resolved_outcome`, `result`
- `aurelix/scholarly-works-search`: `title`, `authors`, `institutions`, `venue`, `year`, `publicationDate`, `type`, `doi`, `arxivId`, `citations`, `isOpenAccess`, `oaStatus`, `oaPdfUrl`, `oaUrl`, `license`, `abstract`, `abstractLicense`, `openalexId`, `url`, `source`, `searchedAt`
- `aurelix/substack-posts-scraper`: `post_id`, `title`, `subtitle`, `post_url`, `slug`, `published_at`, `post_type`, `audience`, `is_paid`, `authors`, `author_profiles`, `word_count`, `likes`, `comment_count`, `restacks`, `tags`, `section`, `excerpt`, `body_text`, `body_status`, `cover_image_url`, `podcast_duration_seconds`, `language`, `publication_name`
- `aurelix/telegram-channel-scraper`: `post_id`, `post_url`, `channel_username`, `date`, `edited`, `author_signature`, `text`, `views`, `reactions`, `reactions_total`, `links`, `hashtags`, `mentions`, `emails`, `media`, `poll`, `link_preview`, `is_forwarded`, `forwarded_from_channel`, `forwarded_from_title`, `forwarded_from_post_url`, `forwarded_from_author`, `reply_to_post_id`, `channel_title`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
