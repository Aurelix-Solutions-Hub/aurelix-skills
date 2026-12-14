---
name: company-contacts
description: "Find company contacts and B2B leads from public sources - published emails, phones and social pages from company websites, founders and managers from team pages, tech stacks, newly funded and newly incorporated companies, carriers, healthcare providers and trademark applicants, through Aurelix Actors on Apify (Companies House Scraper, Website Contact Finder, Decision Maker Finder, FMCSA API, Newly Funded Companies Hiring, New Business Registrations, NPI Lookup, Recently Funded Companies, Tech Stack API, USPTO Trademark Leads). Use when the user has a list of company websites to enrich, wants decision makers at companies, needs leads from public registries (SEC filings, Companies House, FMCSA, NPI, USPTO), or wants which tools a site runs, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/companies-house-scraper aurelix/contact-details-scraper aurelix/decision-maker-finder aurelix/fmcsa-carrier-api aurelix/funded-companies-hiring aurelix/new-business-registrations aurelix/npi-registry-search aurelix/recently-funded-companies aurelix/tech-stack-detector aurelix/uspto-pro-se-trademark-leads
---

# Company contacts and B2B leads

Company emails, phones, decision makers and tech stacks, plus leads from public business registries, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "Find software and IT companies incorporated in London in the last 7 days, with their SIC codes, registered office postcode and directors' roles, and give me a table"
- "Find the published contact emails and phone numbers for sparkbox.com, fueled.com and metalab.com and give me a table with the page each one came from"
- "Find the founders and CEOs listed on the team pages of sparkbox.com, fueled.com and rlb.ca and give me a table with name, title and the page each one is listed on"
- "Look up USDOT 53467 and MC-133655: is their authority active, how much BIPD insurance is on file, and are they out of service?"
- "Find US technology companies that raised at least $5 million in the last 7 days and are hiring, and give me a table with the amount raised, open roles, top departments and a company email."

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/companies-house-scraper` | Newly incorporated UK companies from Companies House: SIC codes, region, registered office, directors with roles | `daysBack`, `maxResults`, `sicCodes` | $0.002 per company |
| `aurelix/contact-details-scraper` | Published company emails, phones, addresses, social pages and team members from a list of company websites | `domains`, `maxPagesPerDomain`, `includePeople` | $0.003 per company |
| `aurelix/decision-maker-finder` | Founders, CEOs, VPs and department heads from company team pages, with title, seniority and function | `domains`, `seniorities`, `functions` | $0.0009 per decision-maker |
| `aurelix/fmcsa-carrier-api` | FMCSA carriers by DOT, MC or name, plus new-authority leads: contacts, fleet, cargo, insurance, out of service | `dotNumbers`, `mcNumbers`, `companyNames` | $0.001 per record |
| `aurelix/funded-companies-hiring` | Companies that just raised money (SEC Form D), with their open roles and business contacts, with an only-new mode | `daysBack`, `maxResults`, `hiringOnly` | $0.02 per hiring company |
| `aurelix/new-business-registrations` | Newly formed LLCs and corporations from the official Colorado, Connecticut and New York registries, with registered agent and the Connecticut business email | `states`, `daysBack`, `entityTypes` | $0.002 per company |
| `aurelix/npi-registry-search` | NPI registry lookup over the official CMS NPPES API: organizations and providers by taxonomy, name, place or NPI number | `taxonomy`, `states`, `providerType` | $0.001 per provider |
| `aurelix/recently-funded-companies` | US companies that just filed an SEC Form D: amount raised, industry, state, executives, confirmed website | `daysBack`, `maxResults`, `excludePooledFunds` | $0.005 per filing |
| `aurelix/tech-stack-detector` | CMS, e-commerce platform, analytics, ad pixels, chat, CDN and email provider for each domain you enter | `domains` | $0.0015 per domain |
| `aurelix/uspto-pro-se-trademark-leads` | New USPTO trademark applications and office actions by businesses with no attorney of record | `leadType`, `days`, `classes` | $0.005 per lead |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/companies-house-scraper"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/companies-house-scraper"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/companies-house-scraper --input --json 2>/dev/null
apify actors call aurelix/companies-house-scraper --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/companies-house-scraper`**: `daysBack` (integer): Incorporated in the last N days; `maxResults` (integer): Max companies; `sicCodes` (string[]): SIC codes; `industries` (string[]): Industries (SIC sections); `regions` (string[]): UK regions; `postcodeAreas` (string[]): Postcode areas or districts; `companyTypes` (string[]): Company types; `excludeDormant` (boolean): Exclude dormant companies.

```json
{"daysBack": 1, "maxResults": 10}
```

**`aurelix/contact-details-scraper`**: `domains` (string[]): Company domains or URLs (required); `maxPagesPerDomain` (integer): Max pages per company; `includePeople` (boolean): Include people; `maxPeoplePerCompany` (integer): Max people per company.

```json
{"domains": ["sparkbox.com", "welchllp.com", "steamwhistle.ca"], "maxPagesPerDomain": 5, "maxPeoplePerCompany": 10}
```

**`aurelix/decision-maker-finder`**: `domains` (string[]): Company domains or URLs (required); `seniorities` (string[]): Seniority levels; `functions` (string[]): Functions; `maxPagesPerDomain` (integer): Max pages per company; `maxPeoplePerCompany` (integer): Max decision-makers per company.

```json
{"domains": ["sparkbox.com", "welchllp.com", "rlb.ca"], "maxPagesPerDomain": 6, "maxPeoplePerCompany": 10}
```

**`aurelix/fmcsa-carrier-api`**: `dotNumbers` (string[]): USDOT numbers; `mcNumbers` (string[]): MC / MX / FF numbers; `companyNames` (string[]): Company names; `feed` (string): New carriers feed; `authorityEvents` (string[]): Authority events; `authorityTypes` (string[]): Authority types; `daysBack` (integer): Feed window: last N days; `states` (string[]): States.

```json
{"dotNumbers": ["53467", "80806"], "maxResults": 20}
```

**`aurelix/funded-companies-hiring`**: `daysBack` (integer): Filed in the last N days; `maxResults` (integer): Max companies; `hiringOnly` (boolean): Hiring companies only; `enrichContacts` (boolean): Add business contacts; `includeDecisionMakers` (boolean): Include leaders named on the company's team page; `sectors` (string[]): Sectors; `states` (string[]): Issuer states; `minAmountSold` (integer): Minimum amount raised (USD).

```json
{"daysBack": 14, "maxResults": 2}
```

**`aurelix/new-business-registrations`**: `states` (string[]): States; `daysBack` (integer): Formed in the last N days; `entityTypes` (string[]): Entity types; `domesticOnly` (boolean): Only companies formed in that state; `cities` (string[]): Cities; `zipCodes` (string[]): ZIP codes or ZIP prefixes; `onlyWithEmail` (boolean): Only with a business email (Connecticut); `maxResultsPerState` (integer): Max results per state.

```json
{"states": ["co", "ct", "ny"], "daysBack": 14, "maxResultsPerState": 10}
```

**`aurelix/npi-registry-search`**: `taxonomy` (string): Taxonomy (specialty or provider type); `states` (string[]): States; `providerType` (string): Provider type; `npiNumbers` (string[]): NPI numbers; `deepSearch` (boolean): Go past the 1,200-result limit; `maxResults` (integer): Maximum providers; `incremental` (boolean): Only providers not returned before; `organizationName` (string): Organization name.

```json
{"taxonomy": "Pharmacy", "states": ["VT"], "maxResults": 20}
```

**`aurelix/recently-funded-companies`**: `daysBack` (integer): Filed in the last N days; `maxResults` (integer): Max filings; `excludePooledFunds` (boolean): Exclude investment funds and SPVs; `excludeRealEstate` (boolean): Exclude real-estate offerings; `sectors` (string[]): Sectors; `states` (string[]): Issuer states; `minAmountSold` (integer): Minimum amount sold (USD); `minOfferingAmount` (integer): Minimum offering size (USD).

```json
{"daysBack": 7, "maxResults": 4}
```

**`aurelix/tech-stack-detector`**: `domains` (string[]): Domains (required).

```json
{"domains": ["allbirds.com", "apify.com"]}
```

**`aurelix/uspto-pro-se-trademark-leads`**: `leadType` (string): Lead type; `days` (integer): Last N days; `classes` (string[]): Nice classes; `maxResults` (integer): Max leads; `incremental` (boolean): Only new since last run.

```json
{"leadType": "new_applications", "days": 3, "maxResults": 4}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/companies-house-scraper`: $0.002 per company ($2.00 per 1,000); $0.01 per contact result; $0.01 start charge per run
- `aurelix/contact-details-scraper`: $0.003 per company ($3.00 per 1,000); $0.0005 per person result; $0.015 start charge per run
- `aurelix/decision-maker-finder`: $0.0009 per decision-maker ($0.90 per 1,000); $0.015 start charge per run; a price change is announced; read the current price first
- `aurelix/fmcsa-carrier-api`: $0.001 per record ($1.00 per 1,000); $0.002 start charge per run
- `aurelix/funded-companies-hiring`: $0.02 per hiring company ($20.00 per 1,000); $0.01 per contact result; $0.021 start charge per run
- `aurelix/new-business-registrations`: $0.002 per company ($2.00 per 1,000); $0.01 start charge per run
- `aurelix/npi-registry-search`: $0.001 per provider ($1.00 per 1,000); $0.003 start charge per run
- `aurelix/recently-funded-companies`: $0.005 per filing ($5.00 per 1,000); $0.015 per contact result; $0.0046 start charge per run
- `aurelix/tech-stack-detector`: $0.0015 per domain ($1.50 per 1,000); $0.002 start charge per run
- `aurelix/uspto-pro-se-trademark-leads`: $0.005 per lead ($5.00 per 1,000); $0.004 start charge per run

## Output fields

- `aurelix/companies-house-scraper`: `company_number`, `company_name`, `incorporation_date`, `company_status`, `company_type`, `company_type_description`, `company_subtype`, `sic_codes`, `sic_descriptions`, `industry`, `address_line_1`, `address_line_2`, `locality`, `county`, `postal_code`, `country`, `postcode_area`, `uk_region`, `officers`, `officers_count`, `corporate_psc`, `individual_psc`, `individual_psc_count`, `website`
- `aurelix/contact-details-scraper`: `domain`, `website`, `company_name`, `primary_email`, `primary_phone`, `address`, `linkedin_url`, `facebook_url`, `x_url`, `instagram_url`, `youtube_url`, `emails`, `phones`, `addresses`, `social_profiles`, `people`, `people_count`, `pages_crawled`, `input`, `source_url`, `scraped_at`
- `aurelix/decision-maker-finder`: `name`, `title`, `seniority`, `function`, `work_email`, `work_phone`, `linkedin_url`, `twitter_url`, `company_name`, `domain`, `website`, `company_linkedin_url`, `source_url`, `scraped_at`
- `aurelix/fmcsa-carrier-api`: `search`, `search_type`, `dot_number`, `legal_name`, `dba_name`, `docket_numbers`, `status`, `entity_types`, `carrier_operation`, `classification`, `registered_date`, `mcs150_date`, `mcs150_mileage`, `mcs150_mileage_year`, `physical_address`, `physical_street`, `physical_city`, `physical_state`, `physical_zip`, `physical_country`, `mailing_address`, `phone`, `cell_phone`, `fax`
- `aurelix/funded-companies-hiring`: `alert_type`, `summary`, `company_name`, `cik`, `entity_type`, `year_of_incorporation`, `street`, `city`, `state`, `state_name`, `zip_code`, `phone`, `industry_group`, `sector`, `accession_number`, `form_type`, `filing_date`, `filing_url`, `date_of_first_sale`, `total_offering_amount`, `total_amount_sold`, `total_remaining`, `investors_count`, `securities_offered`
- `aurelix/new-business-registrations`: `lead_key`, `registry`, `registry_state`, `entity_id`, `entity_name`, `assumed_name`, `entity_type`, `entity_kind`, `domestic_or_foreign`, `formation_jurisdiction`, `status`, `formation_date`, `effective_date`, `filing_document`, `address`, `city`, `address_state`, `zip_code`, `country`, `address_type`, `county`, `mailing_address`, `registered_agent_name`, `registered_agent_address`
- `aurelix/npi-registry-search`: `npi`, `entity_type`, `name`, `organization_name`, `first_name`, `middle_name`, `last_name`, `credential`, `other_names`, `status`, `primary_taxonomy`, `primary_taxonomy_code`, `taxonomies`, `practice_address`, `mailing_address`, `authorized_official_name`, `authorized_official_title`, `other_identifiers`, `enumeration_date`, `last_updated`, `deactivation_date`, `reactivation_date`, `registry_url`, `source`
- `aurelix/recently-funded-companies`: `accession_number`, `form_type`, `is_amendment`, `previous_accession_number`, `filing_date`, `company_name`, `cik`, `entity_type`, `jurisdiction_of_incorporation`, `year_of_incorporation`, `incorporated_within_5_years`, `street`, `city`, `state`, `state_name`, `zip_code`, `phone`, `industry_group`, `sector`, `investment_fund_type`, `is_pooled_fund`, `revenue_range`, `net_asset_value_range`, `federal_exemptions`
- `aurelix/tech-stack-detector`: `domain`, `url`, `http_status`, `title`, `technologies`, `cms`, `ecommerce`, `analytics`, `advertising`, `tag_manager`, `chat`, `crm_marketing`, `payments`, `consent`, `framework`, `backend`, `web_server`, `cdn_hosting`, `email_security`, `email_sender`, `dns_provider`, `email_provider`, `mx`, `spf`
- `aurelix/uspto-pro-se-trademark-leads`: `lead_type`, `serial_number`, `mark`, `mark_type`, `drawing_type`, `status`, `status_code`, `status_description`, `office_action`, `filing_date`, `filing_basis`, `international_classes`, `goods_and_services`, `attorney_of_record`, `owner_name`, `owner_legal_form`, `owner_place_of_organization`, `owner_dba`, `owner_address`, `owner_city`, `owner_state_country`, `owner_count`, `image_url`, `tsdr_url`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
