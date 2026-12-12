---
name: web-to-data
description: "Turn web pages and files into clean data for AI - website to Markdown, PDF and Word files to Markdown, knowledge base chunks kept in sync with a site, changed pages only, full-page screenshots, and merging and deduplicating datasets, through Aurelix Actors on Apify (Merge CSV Files & Datasets, PDF Table Extraction, Website to Knowledge Base Sync, Website Change Tracker, Bulk Website Screenshot Tool, Website to Markdown API). Use when the user wants a site or document as Markdown or RAG chunks, only the pages that changed, screenshots of URLs, or several datasets merged without duplicates, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/dataset-merge-dedup aurelix/pdf-to-markdown aurelix/rag-site-sync aurelix/website-change-monitor aurelix/website-screenshot aurelix/website-to-markdown
---

# Web pages to data for AI

Website and PDF to Markdown, RAG chunks, changed pages, screenshots, dataset merge, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "Merge these three Apify datasets and remove duplicates by website: <ids>"
- "Convert https://arxiv.org/pdf/1706.03762 to Markdown, one row per page, and give me the chunks with page numbers so I can cite them"
- "Sync https://docs.python.org/3/tutorial/ into knowledge base chunks, up to 50 pages, and show me the chunks with their citations"
- "Track https://docs.apify.com/academy as corpus apify-academy, up to 50 pages, and tell me which pages were added, changed or deleted since the last run"
- "Take full-page screenshots of https://www.python.org and https://react.dev on desktop and on mobile, and give me the image links in a table"

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/dataset-merge-dedup` | Merges datasets, CSV, JSON and Excel files and removes duplicates with careful URL, email and number matching | `fileUrls`, `rows`, `dedupeFields` | $0.00002 per row |
| `aurelix/pdf-to-markdown` | Turns linked PDF and Word files into Markdown per page, with tables as JSON rows, RAG chunks and OCR | `urls`, `maxPagesPerDocument`, `ocr` | $0.0003 per page |
| `aurelix/rag-site-sync` | Turns a website into knowledge base chunks with stable IDs, then returns only chunks to upsert or delete | `startUrls`, `maxPages`, `incremental` | $0.0001 per changed chunk |
| `aurelix/website-change-monitor` | Re-checks a site and returns only added, changed and deleted pages, with chunks to upsert and IDs to delete | `startUrls`, `corpusId`, `maxPages` | $0.0015 per changed page |
| `aurelix/website-screenshot` | Full-page screenshots or PDFs of a list of URLs, cookie banners hidden, lazy images loaded, a public link per image | `urls`, `device`, `fullPage` | $0.0015 per screenshot |
| `aurelix/website-to-markdown` | Crawls a site and returns one row of clean main-content Markdown per page, with title, headings and links | `startUrls`, `maxPages`, `scope` | $0.00065 per page |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/dataset-merge-dedup"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/dataset-merge-dedup"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/dataset-merge-dedup --input --json 2>/dev/null
apify actors call aurelix/dataset-merge-dedup --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/dataset-merge-dedup`**: `fileUrls` (array): File links; `rows` (array): Rows; `dedupeFields` (string[]): Dedupe by fields; `smartMatch` (boolean): Smart matching; `ignoreCase` (boolean): Ignore upper/lower case; `keep` (string): Which duplicate to keep; `emptyKeyRows` (string): Rows with empty dedupe fields; `onlyNewEntries` (boolean): Only rows new since the last run.

```json
{"fileUrls": ["https://api.apify.com/v2/key-value-stores/twkCCtTWzsi8fVbx5/records/merge-sample-a.csv", "https://api.apify.com/v2/key-value-stores/twkCCtTWzsi8fVbx5/records/merge-sample-b.json"], "dedupeFields": ["website"]}
```

**`aurelix/pdf-to-markdown`**: `urls` (string[]): Document URLs (required); `maxPagesPerDocument` (integer): Max pages per document; `ocr` (boolean): OCR scanned pages; `ocrLanguage` (string): OCR language; `chunkSize` (integer): Chunk size (characters).

```json
{"urls": ["https://arxiv.org/pdf/1706.03762"], "maxPagesPerDocument": 15}
```

**`aurelix/rag-site-sync`**: `startUrls` (string[]): Start URLs or sitemaps (required); `maxPages` (integer): Max pages checked per run; `incremental` (boolean): Only changes after the first run; `scope` (string): Crawl scope; `includeGlobs` (string[]): Include URL patterns; `excludeGlobs` (string[]): Exclude URL patterns; `useSitemaps` (boolean): Also use the sites' sitemaps; `chunkSize` (integer): Max chunk size (characters).

```json
{"startUrls": ["https://docs.apify.com/academy"], "maxPages": 20}
```

**`aurelix/website-change-monitor`**: `startUrls` (string[]): Start URLs or sitemaps; `corpusId` (string): Corpus ID; `maxPages` (integer): Max pages checked per run; `scope` (string): Crawl scope; `includeGlobs` (string[]): Include URL globs; `excludeGlobs` (string[]): Exclude URL globs; `useSitemaps` (boolean): Also use the sites' sitemaps; `returnBaseline` (boolean): Return the baseline.

```json
{"startUrls": ["https://docs.apify.com/academy"], "corpusId": "apify-academy", "maxPages": 20}
```

**`aurelix/website-screenshot`**: `urls` (string[]): Page URLs (required); `device` (string): Device; `fullPage` (boolean): Full page; `format` (string): Image format; `hideCookieBanners` (boolean): Hide cookie banners and popups; `hideSelectors` (string[]): Hide these elements; `blockAds` (boolean): Block ads and trackers; `selector` (string): Element to capture (CSS selector).

```json
{"urls": ["https://apify.com", "https://www.python.org", "https://en.wikipedia.org/wiki/Screenshot"]}
```

**`aurelix/website-to-markdown`**: `startUrls` (string[]): Start URLs (required); `maxPages` (integer): Max pages; `scope` (string): Crawl scope; `includeGlobs` (string[]): Include URL globs; `excludeGlobs` (string[]): Exclude URL globs.

```json
{"startUrls": ["https://docs.apify.com/academy"], "maxPages": 20}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/dataset-merge-dedup`: $0.00002 per row ($0.02 per 1,000); $0.0015 per rows read 1000; $0.00005 per data read mb; $0.02 start charge per run
- `aurelix/pdf-to-markdown`: $0.0003 per page ($0.30 per 1,000); $0.008 per ocr page result; $0.0025 start charge per run
- `aurelix/rag-site-sync`: $0.0001 per changed chunk ($0.10 per 1,000); $0.0005 per page checked; $0.01 start charge per run
- `aurelix/website-change-monitor`: $0.0015 per changed page ($1.50 per 1,000); $0.0005 per page checked; $0.01 start charge per run
- `aurelix/website-screenshot`: $0.0015 per screenshot ($1.50 per 1,000); $0.002 per full page; $0.006 start charge per run
- `aurelix/website-to-markdown`: $0.00065 per page ($0.65 per 1,000); $0.005 start charge per run; a price change is announced; read the current price first

## Output fields

- `aurelix/dataset-merge-dedup`: `name`, `website`, `city`, `category`, `rating`, `_source`
- `aurelix/pdf-to-markdown`: `url`, `file_name`, `file_type`, `title`, `page`, `pages_total`, `markdown`, `tables`, `chunks`, `word_count`, `ocr`, `source_url`, `scraped_at`
- `aurelix/rag-site-sync`: `op`, `chunk_id`, `doc_id`, `url`, `chunk_url`, `title`, `heading_path`, `chunk_index`, `text`, `char_count`, `citation`, `reason`, `sync_id`, `source_url`, `scraped_at`
- `aurelix/website-change-monitor`: `corpus_id`, `change`, `doc_id`, `url`, `fetched_url`, `title`, `reason`, `upsert_count`, `delete_count`, `unchanged_chunk_count`, `chunk_count`, `upsert_chunks`, `delete_chunk_ids`, `markdown`, `word_count`, `language`, `last_modified`, `http_status`, `first_seen_at`, `previous_check_at`, `source_url`, `scraped_at`
- `aurelix/website-screenshot`: `url`, `final_url`, `title`, `http_status`, `screenshot_url`, `key`, `format`, `content_type`, `device`, `viewport`, `full_page`, `selector`, `image_width`, `image_height`, `truncated`, `file_size_bytes`, `image_sha256`, `changed`, `banners_hidden`, `load_time_ms`, `source_url`, `scraped_at`
- `aurelix/website-to-markdown`: `url`, `title`, `description`, `language`, `last_modified`, `markdown`, `headings`, `links`, `word_count`, `crawl_depth`, `http_status`, `source_url`, `scraped_at`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
