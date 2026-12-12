# Aurelix skills

Agent Skills that teach an AI agent (Claude Code, Claude, Cursor, Codex and other [Agent Skills](https://agentskills.io) clients) when and how to run Aurelix Actors on [Apify](https://apify.com/aurelix): which Actor to call, the exact input fields, what each result costs, and which fields come back.

| Skill | What it gets | Actors |
|---|---|---|
| [google-maps-leads](skills/google-maps-leads/SKILL.md) | Local business lead lists from Google Maps, with emails and social links the business publishes on its own website | `aurelix/google-maps-scraper` |
| [sports-odds-history](skills/sports-odds-history/SKILL.md) | Results with opening and closing bookmaker odds for soccer, tennis, basketball, American football, baseball, hockey and handball | `aurelix/*-odds-scraper` |
| [amazon-best-sellers](skills/amazon-best-sellers/SKILL.md) | Best Sellers and New Releases top 100 on 10 Amazon marketplaces, with rank and price change versus your previous run | `aurelix/amazon-best-sellers` |
| [ad-libraries](skills/ad-libraries/SKILL.md) | Ads from the Meta, Google, LinkedIn and TikTok public ad libraries | `aurelix/facebook-ad-library-scraper`, `aurelix/google-ads-transparency`, `aurelix/linkedin-ad-library-scraper`, `aurelix/tiktok-ads-library-scraper` |

## Install

Any Agent Skills client, with the [skills CLI](https://skills.sh):

```bash
npx skills add Aurelix-Solutions-Hub/aurelix-skills
```

Claude Code, as a plugin (adds the skills and Apify's hosted MCP server):

```text
/plugin marketplace add Aurelix-Solutions-Hub/aurelix-skills
/plugin install aurelix-data@aurelix
```

Or copy a folder from `skills/` into your agent's skills directory (for example `~/.claude/skills/`).

## What you need

- An Apify account. The Actors are paid per result; each skill lists the prices, and the agent reads the live price before a large run.
- One way to run Actors:
  - the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp) at `https://mcp.apify.com` (the plugin adds it; sign in with OAuth on first use), or
  - the [Apify CLI](https://docs.apify.com/cli) with `apify login` or an `APIFY_TOKEN` environment variable.

The skills never ask for a token in a prompt or a file.

## Data

The Actors read only public pages a logged-out visitor can see. No login, no CAPTCHA solving, robots.txt obeyed. Data goes from the source to your Apify account; the skills themselves send nothing anywhere.

## License

MIT, see [LICENSE](LICENSE). Privacy: [PRIVACY.md](PRIVACY.md).
