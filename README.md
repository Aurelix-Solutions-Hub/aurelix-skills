# Aurelix skills

Agent Skills that teach an AI agent (Claude Code, Claude, Cursor, Codex and other [Agent Skills](https://agentskills.io) clients) when and how to run Aurelix Actors on [Apify](https://apify.com/aurelix): which Actor to call, the exact input fields, what each result costs, and which fields come back.

15 skills cover 93 Actors.

| Skill | What it gets | Actors |
|---|---|---|
| [google-maps-leads](skills/google-maps-leads/SKILL.md) | Local business lead lists from Google Maps, with emails and social links the business publishes on its own website | `aurelix/google-maps-scraper` |
| [sports-odds-history](skills/sports-odds-history/SKILL.md) | Results with opening and closing bookmaker odds for soccer, tennis, basketball, American football, baseball, hockey and handball | `aurelix/soccer-odds-scraper`, `aurelix/tennis-odds-scraper`, `aurelix/basketball-odds-scraper`, `aurelix/american-football-odds-scraper`, `aurelix/baseball-odds-scraper`, `aurelix/hockey-odds-scraper`, `aurelix/handball-odds-scraper` |
| [amazon-best-sellers](skills/amazon-best-sellers/SKILL.md) | Best Sellers and New Releases top 100 on 10 Amazon marketplaces, with rank and price change versus your previous run | `aurelix/amazon-best-sellers` |
| [ad-libraries](skills/ad-libraries/SKILL.md) | Ads from the Meta, Google, LinkedIn and TikTok public ad libraries | `aurelix/facebook-ad-library-scraper`, `aurelix/google-ads-transparency`, `aurelix/linkedin-ad-library-scraper`, `aurelix/tiktok-ads-library-scraper` |
| [company-contacts](skills/company-contacts/SKILL.md) | Company emails, phones, decision makers and tech stacks, plus leads from public business registries | `aurelix/companies-house-scraper`, `aurelix/contact-details-scraper`, `aurelix/decision-maker-finder`, `aurelix/fmcsa-carrier-api`, `aurelix/funded-companies-hiring`, `aurelix/new-business-registrations`, `aurelix/npi-registry-search`, `aurelix/recently-funded-companies`, `aurelix/tech-stack-detector`, `aurelix/uspto-pro-se-trademark-leads` |
| [local-business-leads](skills/local-business-leads/SKILL.md) | Yellow Pages Canada, online stores by niche and city, new business and liquor licenses, restaurant inspections | `aurelix/liquor-license-applications`, `aurelix/new-business-licenses`, `aurelix/restaurant-inspections`, `aurelix/shopify-woocommerce-store-leads`, `aurelix/yellow-pages-canada-scraper` |
| [public-records](skills/public-records/SKILL.md) | Building permits, planning applications, tenders, council agendas, layoff notices and trademarks | `aurelix/brand-name-check`, `aurelix/building-permits-scraper`, `aurelix/canada-building-permits-scraper`, `aurelix/city-council-agendas`, `aurelix/government-tenders-scraper`, `aurelix/trademark-search-australia-canada`, `aurelix/uk-australia-tenders`, `aurelix/us-development-applications`, `aurelix/uspto-trademark-search`, `aurelix/warn-layoff-notices` |
| [jobs](skills/jobs/SKILL.md) | Jobs from LinkedIn, company career sites, Wellfound, Naukri, Job Bank Canada and remote boards | `aurelix/greenhouse-jobs-scraper`, `aurelix/hiring-signal-monitor`, `aurelix/job-bank-canada-scraper`, `aurelix/linkedin-jobs`, `aurelix/multi-job-board-scraper`, `aurelix/naukri-jobs-scraper`, `aurelix/remote-jobs-scraper`, `aurelix/wellfound-jobs-scraper`, `aurelix/workday-jobs-scraper` |
| [ecommerce-products](skills/ecommerce-products/SKILL.md) | Amazon search, product pages, sellers and ranks; AliExpress, Best Buy Canada, Vinted and Shopify | `aurelix/aliexpress-product-search`, `aurelix/amazon-brand-audit`, `aurelix/amazon-international-search`, `aurelix/amazon-keyword-rank-tracker`, `aurelix/amazon-price-rank-tracker`, `aurelix/amazon-product-details-scraper`, `aurelix/amazon-product-search`, `aurelix/amazon-seller-scraper`, `aurelix/best-buy-canada-scraper`, `aurelix/shopify-best-sellers-tracker`, `aurelix/shopify-products-scraper`, `aurelix/vinted-scraper` |
| [seo-and-ad-research](skills/seo-and-ad-research/SKILL.md) | Keyword ideas, SEO audits, local rank grids, archive history and ad research | `aurelix/competitor-ads-checker`, `aurelix/competitor-watch`, `aurelix/google-autocomplete-scraper`, `aurelix/google-maps-rank-tracker`, `aurelix/seo-audit-crawler`, `aurelix/tiktok-creative-center-scraper`, `aurelix/wayback-snapshot-history` |
| [social-media](skills/social-media/SKILL.md) | Threads, TikTok, Pinterest and YouTube posts, profiles, videos and comments | `aurelix/pinterest-scraper`, `aurelix/threads-profile-scraper`, `aurelix/threads-scraper`, `aurelix/tiktok-profile-scraper`, `aurelix/youtube-comments-scraper`, `aurelix/youtube-video-scraper` |
| [reviews](skills/reviews/SKILL.md) | Google Maps, hotel, App Store and Google Play reviews | `aurelix/agoda-reviews-scraper`, `aurelix/app-store-google-play-scraper`, `aurelix/google-maps-reviews-scraper`, `aurelix/google-play-reviews-scraper`, `aurelix/shopify-app-store-scraper` |
| [transcripts](skills/transcripts/SKILL.md) | YouTube, TikTok, Instagram reel and podcast transcripts | `aurelix/instagram-reels-transcripts`, `aurelix/podcast-transcript-audio-to-text`, `aurelix/tiktok-transcript-scraper`, `aurelix/youtube-transcript-scraper` |
| [web-to-data](skills/web-to-data/SKILL.md) | Website and PDF to Markdown, RAG chunks, changed pages, screenshots, dataset merge | `aurelix/dataset-merge-dedup`, `aurelix/pdf-to-markdown`, `aurelix/rag-site-sync`, `aurelix/website-change-monitor`, `aurelix/website-screenshot`, `aurelix/website-to-markdown` |
| [news-and-trends](skills/news-and-trends/SKILL.md) | Google News, Google Trends, Substack, Telegram, academic papers and Polymarket odds | `aurelix/google-news-scraper`, `aurelix/google-trends-scraper`, `aurelix/polymarket-odds-tracker`, `aurelix/scholarly-works-search`, `aurelix/substack-posts-scraper`, `aurelix/telegram-channel-scraper` |

## Install

Any Agent Skills client, with the [skills CLI](https://skills.sh):

```bash
npx skills add Aurelix-Solutions-Hub/aurelix-skills
```

Claude Code, as a plugin (adds the skills; connect Apify once, see below):

```text
/plugin marketplace add Aurelix-Solutions-Hub/aurelix-skills
/plugin install aurelix-data@aurelix
```

Or copy a folder from `skills/` into your agent's skills directory (for example `~/.claude/skills/`).

## What you need

- An Apify account. The Actors are paid per result; each skill lists the prices, and the agent reads the live price before a large run.
- One way to run Actors:
  - the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp) at `https://mcp.apify.com` (add it once in your client, for example `claude mcp add --transport http apify https://mcp.apify.com`, then sign in with OAuth), or
  - the [Apify CLI](https://docs.apify.com/cli) with `apify login` or an `APIFY_TOKEN` environment variable.

The skills never ask for a token in a prompt or a file.

## Data, legal basis and opt-out

**Where the data comes from.** The Actors read only public pages a logged-out visitor can see, with no login, and robots.txt is obeyed. Some Actors return named people's business contact details (names, job titles, business emails and phone numbers). That data comes from:
- businesses' own public websites (contact, team and about pages);
- public business listings such as Google Maps and Yellow Pages;
- official public registers: USPTO trademark filings, the FMCSA carrier register, the NPPES/NPI provider registry, UK Companies House, building-permit and licence registers, and WARN notices.

**Legal basis.** Aurelix processes this data on the basis of legitimate interests (GDPR / UK GDPR Art. 6(1)(f); PIPEDA in Canada) in making business contact information that a person or business has published, or that a public register publishes, findable for business-to-business purposes. No sensitive categories are collected. Aurelix keeps no copy of results: each run's output goes only to the Apify account of the user who ran it. That user needs their own lawful basis for using the data and must follow anti-spam rules (CAN-SPAM, CASL, GDPR/PECR).

**How a listed person opts out.** Email **aurelix_solutions@outlook.com** with the name, email address or website domain to remove. It is added to a suppression list that every Aurelix Actor returning contact details checks on every run, so it no longer appears in any future results. We confirm within 30 days.

The skills themselves send nothing anywhere: data goes from the source to the user's Apify account.

## License

MIT, see [LICENSE](LICENSE). Privacy: [PRIVACY.md](PRIVACY.md).
