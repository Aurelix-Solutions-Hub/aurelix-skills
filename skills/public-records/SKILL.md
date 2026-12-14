---
name: public-records
description: "Search public government records - building permits and development applications in US and Canadian cities, government tenders and contract awards, city council agendas, WARN layoff notices and trademark registers, through Aurelix Actors on Apify (Brand Name Check, New York Building Permits Scraper, Canada Building Permits, City Council Agendas, Government Tenders USA Scraper, Australia & Canada Trademark Search, UK & Australia Tenders, US Zoning Applications, USPTO Trademark API, WARN Notices). Use when the user asks for permits or planning applications in a city, open tenders or contract awards, what a city council is discussing, layoff notices, or trademark searches and new filings, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/brand-name-check aurelix/building-permits-scraper aurelix/canada-building-permits-scraper aurelix/city-council-agendas aurelix/government-tenders-scraper aurelix/trademark-search-australia-canada aurelix/uk-australia-tenders aurelix/us-development-applications aurelix/uspto-trademark-search aurelix/warn-layoff-notices
---

# Public records

Building permits, planning applications, tenders, council agendas, layoff notices and trademarks, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "Check whether the brand names Qwikbrew, Brewlane and Kettlecraft are free as trademarks for coffee (class 30) in the US, Canada and Australia, and whether the .com is available"
- "List new construction permits issued in Austin and Chicago in the last 7 days worth at least 100,000 dollars, with the contractor company and address"
- "Find rezoning and site plan applications filed in Toronto in the last 90 days and list their addresses, wards and statuses"
- "Find agenda items about rezoning in Seattle, Denver and Oakland council and committee meetings this month, with the meeting date and agenda link"
- "Find open US federal tenders on SAM.gov posted in the last 3 days under NAICS 5415 and list the title, agency, closing date and link."

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/brand-name-check` | Clear, caution or conflict for each candidate brand name: US, Canadian and Australian trademarks, UK company names and domains | `names`, `classes`, `countries` | $0.08 per name |
| `aurelix/building-permits-scraper` | Building permits from 12 US city open-data portals in one schema, with value, status, contractor, owner and applicant | `cities`, `daysBack`, `permitTypes` | $0.0015 per permit |
| `aurelix/canada-building-permits-scraper` | Building permits and development applications from 7 Canadian cities: address, type, status, dates, value, applicant, contractor and Toronto planner contact | `cities`, `daysBack`, `maxResultsPerCity` | $0.003 per application |
| `aurelix/city-council-agendas` | Keyword search over city council and committee agendas in 29 US and Canadian cities, with vote results and agenda links | `cities`, `keywords`, `daysBack` | $0.002 per agenda item |
| `aurelix/government-tenders-scraper` | Open tenders from SAM.gov, CanadaBuys and EU TED in one table: buyer, codes, value, deadline, contact and link | `sources`, `daysBack`, `keywords` | $0.002 per tender |
| `aurelix/trademark-search-australia-canada` | Australian and Canadian trademark search and new filings | `office`, `marks`, `owners` | $0.0015 per record |
| `aurelix/uk-australia-tenders` | UK Contracts Finder, Find a Tender and AusTender notices: tenders and awards with buyer, value, deadline, codes and suppliers | `sources`, `daysBack`, `keywords` | $0.0015 per notice |
| `aurelix/us-development-applications` | Zoning, land-use and planning applications from Seattle, New York City, Austin and San Francisco: number, type, address, proposal, status, dates and applicant business | `cities`, `daysBack`, `maxResultsPerCity` | $0.003 per application |
| `aurelix/uspto-trademark-search` | US trademark search and tracking from USPTO: mark, owner or number lookups, new filings, owner, attorney, goods | `marks`, `owners`, `numbers` | $0.001 per record |
| `aurelix/warn-layoff-notices` | WARN Act layoff and closure notices from California, Texas, Maryland, Tennessee, Alabama, Utah, Nebraska, Wisconsin and Oregon: employer, location, employees affected and dates | `states`, `daysBack`, `maxResultsPerState` | $0.004 per notice |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/brand-name-check"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/brand-name-check"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/brand-name-check --input --json 2>/dev/null
apify actors call aurelix/brand-name-check --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/brand-name-check`**: `names` (string[]): Brand names; `classes` (string[]): Nice classes (optional); `countries` (string[]): Registers; `tlds` (string[]): Domain extensions; `maxMarksPerOffice` (integer): Evidence rows per register.

```json
{"names": ["Qwikbrew"]}
```

**`aurelix/building-permits-scraper`**: `cities` (string[]): Cities; `daysBack` (integer): Issued in the last N days; `permitTypes` (string[]): Permit types; `statuses` (string[]): Statuses; `keywords` (string[]): Keywords; `minValuation` (integer): Minimum valuation (USD); `contractorOnly` (boolean): Only permits with a contractor company; `maxResultsPerCity` (integer): Max results per city.

```json
{"cities": ["seattle", "chicago", "austin"], "maxResultsPerCity": 10}
```

**`aurelix/canada-building-permits-scraper`**: `cities` (string[]): Cities; `daysBack` (integer): Dated in the last N days; `maxResultsPerCity` (integer): Max results per city; `keywords` (string[]): Keywords; `applicationTypes` (string[]): Application types; `incremental` (boolean): Incremental: new and status-updated records; `wards` (string[]): Wards.

```json
{"cities": ["toronto-building", "calgary-building", "toronto"], "daysBack": 30, "maxResultsPerCity": 7}
```

**`aurelix/city-council-agendas`**: `cities` (string[]): Cities; `keywords` (string[]): Keywords; `daysBack` (integer): Meetings from the last N days; `daysAhead` (integer): Upcoming meetings, next N days; `bodies` (string[]): Councils or committees (optional); `incremental` (boolean): Incremental: skip items already returned; `maxResultsPerCity` (integer): Max results per city.

```json
{"cities": ["Seattle", "Denver", "Ottawa"], "keywords": ["rezon*", "contract*", "agreement"], "maxResultsPerCity": 20}
```

**`aurelix/government-tenders-scraper`**: `sources` (string[]): Sources; `daysBack` (integer): Published in the last N days; `keywords` (string[]): Keywords; `maxResultsPerSource` (integer): Max results per source; `openOnly` (boolean): Open tenders only; `includeDescription` (boolean): Include description; `incremental` (boolean): Only new tenders since last run; `naicsCodes` (string[]): NAICS code prefixes (SAM.gov).

```json
{"sources": ["sam.gov", "canadabuys", "ted"], "maxResultsPerSource": 10}
```

**`aurelix/trademark-search-australia-canada`**: `office` (string): Trademark office; `marks` (string[]): Mark words; `owners` (string[]): Owner names; `numbers` (string[]): Application numbers; `classes` (string[]): Nice classes; `filedWithinDays` (integer): Filed in the last N days; `maxResultsPerSearch` (integer): Max results per search; `maxResults` (integer): Max results per run.

```json
{"office": "australia", "marks": ["aurora"], "maxResultsPerSearch": 20}
```

**`aurelix/uk-australia-tenders`**: `sources` (string[]): Sources; `daysBack` (integer): Published in the last N days; `keywords` (string[]): Keywords; `stages` (string[]): Stages; `categoryCodes` (string[]): CPV or UNSPSC code prefixes; `buyers` (string[]): Buyer contains; `minValue` (integer): Minimum value; `maxValue` (integer): Maximum value.

```json
{"sources": ["contracts-finder", "find-a-tender", "austender"], "daysBack": 1, "keywords": ["software", "cleaning", "construction"], "maxResultsPerSource": 10}
```

**`aurelix/us-development-applications`**: `cities` (string[]): Cities; `daysBack` (integer): Filed in the last N days; `maxResultsPerCity` (integer): Max results per city; `keywords` (string[]): Keywords; `applicationTypes` (string[]): Application types; `businessApplicantsOnly` (boolean): Only applications with a named business; `incremental` (boolean): Incremental: skip applications already returned.

```json
{"cities": ["seattle", "austin", "san-francisco"], "daysBack": 14, "maxResultsPerCity": 10}
```

**`aurelix/uspto-trademark-search`**: `marks` (string[]): Marks (words in the trademark); `owners` (string[]): Owners (applicant or registrant); `numbers` (string[]): Serial or registration numbers; `classes` (string[]): Nice classes; `status` (string): Status; `matchMode` (string): Mark match; `filedWithinDays` (integer): Filed in the last N days; `sortBy` (string): Sort.

```json
{"marks": ["star wars"], "maxResultsPerSearch": 20}
```

**`aurelix/warn-layoff-notices`**: `states` (string[]): States; `daysBack` (integer): Notices from the last N days; `maxResultsPerState` (integer): Max results per state; `companies` (string[]): Company name contains; `locations` (string[]): City, county or address contains; `minEmployees` (integer): Minimum affected employees; `incremental` (boolean): Incremental: skip notices already returned.

```json
{"states": ["CA", "MD", "WI"], "daysBack": 30, "maxResultsPerState": 5}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/brand-name-check`: $0.08 per name ($80.00 per 1,000); $0.005 start charge per run
- `aurelix/building-permits-scraper`: $0.0015 per permit ($1.50 per 1,000); $0.008 start charge per run
- `aurelix/canada-building-permits-scraper`: $0.003 per application ($3.00 per 1,000); $0.012 start charge per run
- `aurelix/city-council-agendas`: $0.002 per agenda item ($2.00 per 1,000); $0.0002 per city checked; $0.003 start charge per run
- `aurelix/government-tenders-scraper`: $0.002 per tender ($2.00 per 1,000); $0.02 start charge per run
- `aurelix/trademark-search-australia-canada`: $0.0015 per record ($1.50 per 1,000); $0.0003 per search checked; $0.003 start charge per run
- `aurelix/uk-australia-tenders`: $0.0015 per notice ($1.50 per 1,000); $0.0005 per source checked; $0.008 start charge per run
- `aurelix/us-development-applications`: $0.003 per application ($3.00 per 1,000); $0.0005 per city checked; $0.012 start charge per run
- `aurelix/uspto-trademark-search`: $0.001 per record ($1.00 per 1,000); $0.004 start charge per run
- `aurelix/warn-layoff-notices`: $0.004 per notice ($4.00 per 1,000); $0.0003 per state checked; $0.005 start charge per run

## Output fields

- `aurelix/brand-name-check`: `row_type`, `name`, `verdict`, `reasons`, `uspto_marks`, `cipo_marks`, `ip_australia_marks`, `uk_companies`, `classes_checked`, `countries_checked`, `domain_com`, `domain_ca`, `domain_io`, `domain_ai`, `note`, `source_url`, `scraped_at`
- `aurelix/building-permits-scraper`: `permit_key`, `city`, `state`, `permit_number`, `permit_type`, `permit_subtype`, `description`, `address`, `addresses`, `zip_code`, `neighborhood`, `valuation`, `status`, `applied_date`, `issued_date`, `expires_date`, `completed_date`, `contractor_company`, `contractor_phone`, `contractor_email`, `contractor_name`, `contractor_address`, `owner_name`, `applicant_name`
- `aurelix/canada-building-permits-scraper`: `app_id`, `city`, `province`, `application_number`, `application_type`, `category`, `address`, `addresses`, `postal_code`, `ward`, `neighbourhood`, `description`, `status`, `submitted_date`, `decision_date`, `issued_date`, `project_value`, `land_use`, `permit_category`, `contractor_company`, `contractor_address`, `contractor_contact`, `applicant`, `applicant_address`
- `aurelix/city-council-agendas`: `city`, `region`, `country`, `platform`, `body`, `meeting_date`, `meeting_time`, `item_number`, `file_number`, `item_title`, `matched_keywords`, `item_text`, `item_type`, `item_status`, `action`, `result`, `vote_tally`, `change`, `item_url`, `meeting_url`, `agenda_url`, `minutes_url`, `attachments`, `meeting_location`
- `aurelix/government-tenders-scraper`: `tender_id`, `source`, `notice_id`, `title`, `buyer`, `buyer_unit`, `country`, `region`, `notice_type`, `category`, `status`, `naics`, `unspsc`, `cpv`, `value`, `currency`, `published_date`, `closes_at`, `solicitation_number`, `url`, `description`, `contact_name`, `contact_title`, `contact_email`
- `aurelix/trademark-search-australia-canada`: `office`, `application_number`, `registration_number`, `mark`, `mark_type`, `status`, `status_detail`, `classes`, `goods_services`, `filing_date`, `priority_date`, `registration_date`, `renewal_due_date`, `owner_name`, `owner_type`, `representative_name`, `image_url`, `url`, `search`, `search_type`, `change_type`, `source`, `scraped_at`
- `aurelix/uk-australia-tenders`: `tender_id`, `source`, `source_name`, `notice_id`, `ocid`, `stage`, `release_tags`, `title`, `description`, `buyer`, `region`, `country`, `category`, `cpv`, `unspsc`, `classification`, `procurement_method`, `status`, `value`, `award_value`, `currency`, `published_date`, `release_date`, `closes_at`
- `aurelix/us-development-applications`: `app_id`, `city`, `state`, `application_number`, `dataset`, `licence`, `application_type`, `category`, `project_name`, `address`, `zip`, `district`, `description`, `status`, `submitted_date`, `decision_date`, `existing_zoning`, `proposed_zoning`, `housing_units`, `project_value`, `applicant_business`, `applicant_type`, `owner_business`, `contractor_business`
- `aurelix/uspto-trademark-search`: `search`, `search_type`, `match_found`, `serial_number`, `registration_number`, `mark`, `mark_type`, `drawing_type`, `standard_characters`, `status`, `status_code`, `status_description`, `registered`, `filing_date`, `registration_date`, `published_for_opposition_date`, `abandoned_date`, `cancelled_date`, `renewal_date`, `first_use_date`, `first_use_in_commerce_date`, `priority_date`, `international_classes`, `goods_and_services`
- `aurelix/warn-layoff-notices`: `notice_id`, `state`, `state_name`, `company`, `location`, `county`, `employees_affected`, `notice_date`, `effective_date`, `effective_date_text`, `notice_type`, `industry`, `notice_number`, `agency`, `url`, `source_url`, `scraped_at`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
