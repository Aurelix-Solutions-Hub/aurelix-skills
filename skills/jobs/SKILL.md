---
name: jobs
description: "Pull job postings with salaries, locations and descriptions from LinkedIn, Workday, Greenhouse, Lever, Ashby and SmartRecruiters career sites, Wellfound, Naukri, Job Bank Canada and remote job boards, and hiring changes per company, through Aurelix Actors on Apify (Greenhouse Jobs Scraper, Career Page Jobs Scraper, Job Bank Canada Scraper, LinkedIn Jobs Scraper, Multiple Job Boards Scraper, Naukri Jobs Scraper, Remote Job Board Scraper, Wellfound Jobs API & Scraper, Workday Job Postings Scraper). Use when the user wants open jobs for a role or place, every job a company lists, salary research, or which companies are hiring, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/greenhouse-jobs-scraper aurelix/hiring-signal-monitor aurelix/job-bank-canada-scraper aurelix/linkedin-jobs aurelix/multi-job-board-scraper aurelix/naukri-jobs-scraper aurelix/remote-jobs-scraper aurelix/wellfound-jobs-scraper aurelix/workday-jobs-scraper
---

# Job postings

Jobs from LinkedIn, company career sites, Wellfound, Naukri, Job Bank Canada and remote boards, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "Get every open engineering job at stripe.com, notion.so and wealthsimple.com with the salary range where published, and give me a table sorted by company"
- "Check the job boards of stripe.com, notion.so and ramp.com under the list name sales-targets and tell me which roles each one opened or closed since the last check."
- "Get last month's Job Bank Canada postings for cooks in Ontario with their wages and give me the average wage by city"
- "Find 50 data engineer jobs in Canada posted on LinkedIn in the past week and give me a table with company, city, seniority and job link"
- "Find data engineer jobs in Toronto posted in the past week on LinkedIn and company career sites, merge duplicates and give me a table with title, company, pay and apply link."

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/greenhouse-jobs-scraper` | Live jobs from a company's Greenhouse, Lever, Ashby or SmartRecruiters board, with salary and Canadian province tags | `companies`, `starterList`, `canadaOnly` | $0.0015 per job |
| `aurelix/hiring-signal-monitor` | New, removed and reposted roles plus hiring velocity per company, from seven job-board systems including Workday | `companies`, `watchlistId`, `repostWindowDays` | $0.01 per company check |
| `aurelix/job-bank-canada-scraper` | Official Job Bank Canada postings by month: NOC and NAICS codes, wages, hours and location | `month`, `months`, `provinces` | $0.0005 per job |
| `aurelix/linkedin-jobs` | Public LinkedIn job postings by keyword and country: title, company, location, seniority, job type, salary text, description | `keywords`, `country`, `location` | $0.0008 per job |
| `aurelix/multi-job-board-scraper` | LinkedIn, about 50 company career sites, Remote OK and We Work Remotely jobs in one deduplicated list | `keywords`, `country`, `location` | $0.0015 per job |
| `aurelix/naukri-jobs-scraper` | Naukri.com jobs from all of India with salary in rupees, experience, skills and posted date, optional full description | `keywords`, `location`, `postedWithin` | $0.00015 per job |
| `aurelix/remote-jobs-scraper` | Remote OK and We Work Remotely jobs in one deduplicated list with salary, regions and tags | `sources`, `keywords`, `categories` | $0.0009 per job |
| `aurelix/wellfound-jobs-scraper` | Wellfound startup jobs with salary and equity ranges, remote type, company stage and size | `roles`, `locations`, `startUrls` | $0.0005 per job |
| `aurelix/workday-jobs-scraper` | Jobs from any Workday career site by link or company name, with full descriptions and Canadian province tags | `sites`, `companies`, `starterList` | $0.0015 per job |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/greenhouse-jobs-scraper"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/greenhouse-jobs-scraper"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/greenhouse-jobs-scraper --input --json 2>/dev/null
apify actors call aurelix/greenhouse-jobs-scraper --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/greenhouse-jobs-scraper`**: `companies` (string[]): Companies (website domains, e.g. stripe.com); `starterList` (string): Bundled starter list; `canadaOnly` (boolean): Canada only; `countries` (string[]): Countries (ISO codes); `remoteOnly` (boolean): Remote only; `titleKeywords` (string[]): Title keywords; `maxJobsPerCompany` (integer): Max jobs per company; `includeDescription` (boolean): Include full description.

```json
{"companies": ["stripe.com", "geotab.com", "hootsuite.com"], "maxJobsPerCompany": 15}
```

**`aurelix/hiring-signal-monitor`**: `companies` (string[]): Companies (domains, careers pages or job-board links); `watchlistId` (string): List ID; `repostWindowDays` (integer): Repost window (days); `includeRoleEvents` (boolean): Include role-level changes.

**`aurelix/job-bank-canada-scraper`**: `month` (string): Month; `months` (integer): Number of recent months; `provinces` (string[]): Provinces / territories; `cities` (string[]): Cities; `nocCodes` (string[]): NOC 2021 codes; `titleKeywords` (string[]): Title keywords; `employmentTypes` (string[]): Employment types; `minHourlyWage` (integer): Minimum wage (CAD).

```json
{"month": "latest", "provinces": ["ON"], "maxResults": 100}
```

**`aurelix/linkedin-jobs`**: `keywords` (string[]): Job keywords; `country` (string): Country; `location` (string): Location (optional); `datePosted` (string): Date posted; `jobTypes` (string[]): Job types; `experienceLevels` (string[]): Experience levels; `workplaceTypes` (string[]): Workplace types; `sortBy` (string): Sort by.

```json
{"keywords": ["data engineer"], "maxResultsPerSearch": 10}
```

**`aurelix/multi-job-board-scraper`**: `keywords` (string[]): Job keywords; `country` (string): Country; `location` (string): City or region (optional); `remoteOnly` (boolean): Remote jobs only; `datePosted` (string): Date posted; `sources` (string[]): Sources; `companies` (string[]): Extra companies (career sites); `starterList` (string): Bundled company list (career sites).

```json
{"keywords": ["data engineer"], "maxBoards": 10, "maxResultsPerSource": 5}
```

**`aurelix/naukri-jobs-scraper`**: `keywords` (string[]): Job keywords; `location` (string): Location; `postedWithin` (string): Posted within (freshness); `salaryRanges` (string[]): Salary (lakhs per year); `workMode` (string): Work mode; `sortBy` (string): Sort by; `searchUrls` (string[]): Naukri search links; `maxJobsPerSearch` (integer): Max jobs per search.

```json
{"keywords": ["python developer"], "location": "bangalore", "maxJobsPerSearch": 20}
```

**`aurelix/remote-jobs-scraper`**: `sources` (string[]): Sources; `keywords` (string[]): Keywords; `categories` (string[]): Categories; `regions` (string[]): Regions or time zones; `includeWorldwide` (boolean): Include worldwide jobs in region filter; `employmentTypes` (string[]): Employment types; `minSalary` (integer): Minimum yearly salary; `maxResultsPerSource` (integer): Max results per source.

```json
{"keywords": ["python"], "maxResultsPerSource": 10}
```

**`aurelix/wellfound-jobs-scraper`**: `roles` (string[]): Roles; `locations` (string[]): Locations; `startUrls` (string[]): Wellfound search links; `remoteOnly` (boolean): Remote only; `jobTypes` (string[]): Job types; `titleKeywords` (string[]): Title keywords; `salaryOnly` (boolean): Only jobs with a salary range; `maxJobs` (integer): Max jobs.

```json
{"roles": ["software-engineer"], "locations": ["new-york"], "maxJobs": 50}
```

**`aurelix/workday-jobs-scraper`**: `sites` (string[]): Workday career sites (URLs); `companies` (string[]): Company names; `starterList` (string): Bundled starter list; `canadaOnly` (boolean): Canada only; `countries` (string[]): Countries (ISO codes); `remoteOnly` (boolean): Remote only; `titleKeywords` (string[]): Title keywords; `maxJobsPerSite` (integer): Max jobs per site.

```json
{"sites": ["https://td.wd3.myworkdayjobs.com/TD_Bank_Careers", "https://enbridge.wd3.myworkdayjobs.com/enbridge_careers"], "maxJobsPerSite": 20}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/greenhouse-jobs-scraper`: $0.0015 per job ($1.50 per 1,000); $0.004 start charge per run
- `aurelix/hiring-signal-monitor`: $0.01 per company check ($10.00 per 1,000); $0.015 start charge per run
- `aurelix/job-bank-canada-scraper`: $0.0005 per job ($0.50 per 1,000); $0.0025 start charge per run
- `aurelix/linkedin-jobs`: $0.0008 per job ($0.80 per 1,000); $0.02 start charge per run; a price change is announced; read the current price first
- `aurelix/multi-job-board-scraper`: $0.0015 per job ($1.50 per 1,000); $0.004 start charge per run
- `aurelix/naukri-jobs-scraper`: $0.00015 per job ($0.15 per 1,000); $0.0025 per job result with details; $0.003 per results page; $0.015 start charge per run
- `aurelix/remote-jobs-scraper`: $0.0009 per job ($0.90 per 1,000); $0.006 start charge per run
- `aurelix/wellfound-jobs-scraper`: $0.0005 per job ($0.50 per 1,000); $0.0004 per empty page; $0.003 start charge per run; some sources add a small per-page fee, listed by `fetch-actor-details`
- `aurelix/workday-jobs-scraper`: $0.0015 per job ($1.50 per 1,000); $0.02 start charge per run

## Output fields

- `aurelix/greenhouse-jobs-scraper`: `job_id`, `ats`, `company_token`, `company`, `title`, `department`, `team`, `locations`, `countries`, `provinces`, `is_canada`, `remote`, `workplace_type`, `employment_type`, `employment_type_raw`, `salary_min`, `salary_max`, `salary_currency`, `salary_interval`, `salary_text`, `posted_at`, `updated_at`, `apply_url`, `description_text`
- `aurelix/hiring-signal-monitor`: `record_type`, `watchlist_id`, `company`, `company_input`, `company_key`, `ats`, `careers_url`, `detected_via`, `status`, `baseline`, `open_roles`, `previous_open_roles`, `new_roles`, `removed_roles`, `reposted_roles`, `net_change`, `new_roles_7d`, `new_roles_30d`, `hiring_acceleration`, `top_departments_growing`, `top_locations_growing`, `top_seniority_growing`, `remote_share`, `tracking_since`
- `aurelix/job-bank-canada-scraper`: `job_id`, `snapshot_id`, `title`, `original_title`, `noc_code`, `noc_title`, `noc2016_code`, `industry`, `city`, `province`, `province_code`, `location`, `postal_code`, `economic_region`, `posted_date`, `dataset_month`, `vacancies`, `employment_type`, `employment_term`, `term_start_date`, `term_end_date`, `telework`, `work_schedule`, `salary_min`
- `aurelix/linkedin-jobs`: `job_id`, `title`, `company`, `company_url`, `location`, `countries`, `posted_date`, `posted_ago`, `job_url`, `seniority`, `employment_type`, `industries`, `applicants`, `salary_text`, `description_text`, `description_html`, `poster_name`, `poster_title`, `poster_profile_url`, `poster_photo_url`, `search_country`, `source_url`, `scraped_at`
- `aurelix/multi-job-board-scraper`: `job_id`, `source`, `source_job_id`, `title`, `company`, `company_url`, `location`, `city`, `region`, `country`, `workplace_type`, `job_types`, `seniority`, `salary_min`, `salary_max`, `salary_currency`, `salary_interval`, `salary_text`, `posted_at`, `posted_date`, `job_url`, `apply_url`, `description_text`, `description_html`
- `aurelix/naukri-jobs-scraper`: `job_id`, `source`, `source_job_id`, `site`, `title`, `company`, `company_id`, `company_url`, `company_logo_url`, `hiring_for`, `is_consultant`, `company_rating`, `company_reviews_count`, `location`, `locations`, `workplace_type`, `remote`, `experience_min`, `experience_max`, `experience_text`, `salary_min`, `salary_max`, `salary_currency`, `salary_interval`
- `aurelix/remote-jobs-scraper`: `job_id`, `source`, `source_site`, `title`, `company`, `company_logo_url`, `category`, `category_raw`, `tags`, `employment_type`, `employment_type_raw`, `seniority`, `locations`, `worldwide`, `salary_min`, `salary_max`, `salary_currency`, `salary_interval`, `posted_at`, `expires_at`, `apply_url`, `job_url`, `description_text`, `description_html`
- `aurelix/wellfound-jobs-scraper`: `job_id`, `source`, `source_job_id`, `title`, `role`, `company`, `company_slug`, `company_url`, `company_tagline`, `company_size`, `company_stage`, `company_badges`, `actively_hiring`, `company_logo_url`, `locations`, `remote_locations`, `countries`, `remote`, `workplace_type`, `wfh_flexible`, `employment_type`, `employment_type_raw`, `salary_min`, `salary_max`
- `aurelix/workday-jobs-scraper`: `job_id`, `ats`, `company_token`, `company`, `title`, `department`, `team`, `locations`, `countries`, `provinces`, `is_canada`, `remote`, `workplace_type`, `employment_type`, `employment_type_raw`, `salary_min`, `salary_max`, `salary_currency`, `salary_interval`, `salary_text`, `posted_at`, `updated_at`, `apply_url`, `description_text`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
