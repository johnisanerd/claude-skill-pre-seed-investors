# claude-skill-pre-seed-investors

A [Claude and agent skill](https://agentskills.io/specification) that builds stage-filtered investor outreach lists, powered by the [Startup Investors Data Scraper](https://apify.com/johnvc/startup-investors-data-scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Filters a curated database of 10,469 firms to the investors who invest at your stage and in your space (Pre-Seed through IPO), and returns partner contacts with job titles, emails when available, LinkedIn URLs, and check sizes, ready to load into a CRM. Research and outreach data only, no investment advice.

## Install

```bash
npx skills add johnisanerd/claude-skill-pre-seed-investors
```

The skill lives in the `apify-pre-seed-investors/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Startup Investors Data Scraper](https://apify.com/johnvc/startup-investors-data-scraper?fpr=9n7kx3&fp_sid=skillrepo) (pay per firm, MCP-ready)
- Companion skill: [claude-skill-investor-database](https://github.com/johnisanerd/claude-skill-investor-database)
