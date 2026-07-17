# Actor index: pre seed investors outreach

The primary Actor for this skill, plus enrichment Actors worth chaining. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Curated investor database | Stage-filtered investor outreach lists with contacts | `johnvc/startup-investors-data-scraper` | community | Pay per firm + per contact. Center on `Investment_Stages` + `Include_Contacts` true; `Max_Results` is the cost cap. |

## Chain with enrichment Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Verify a firm's recent activity | `johnvc/crunchbase-company-api` | Feed `crunchbase_url` from a firm row. |
| Private-company context before outreach | `johnvc/pitchbook-company-api` | Funding and firmographic enrichment. |
| A partner's company page | `johnvc/linkedin-company-api` | Feed `firm_linkedin_url`. |

## How to extend

1. Search candidates: `apify actors search "investors" --json --limit 20 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/startup-investors-data-scraper" --input --json 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
