# Gotchas: pre seed investors outreach list (johnvc/startup-investors-data-scraper)

Cost guardrails, error recovery, and outreach-specific quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: about $0.01 setup per run, about $0.04 per firm returned, and about $0.02 per contact returned (contacts are the point of this workflow, so budget for them), plus a negligible per-result fee. Confirm the live price on the Store card or with `apify actors info "johnvc/startup-investors-data-scraper" --json --user-agent apify-awesome-skills/apify-pre-seed-investors 2>/dev/null` (look at `pricingInfo`).

Estimate before running: about $0.01 + (`Max_Results` x $0.04) + (roughly 2 to 3 contacts per firm x $0.02).

- 25-firm outreach list with contacts: about $2 to $3.
- 100-firm target list with contacts: about $9 to $11; warn the user.
- Full-stage sweeps (several hundred firms): over $20; get explicit confirmation.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Few or zero firms | Stage plus industry over-constrained | Widen `Investment_Stages` by one stage, then relax `Focus_Areas`. |
| Firms without contact rows | Not every firm has contacts on file | Expected; keep the firm row and use `firm_linkedin_url` for manual lookup. |
| Contacts without email | Email populated only when available | Route those to LinkedIn-first outreach. |
| Country filter ignored | Abbreviation used | Full English names: "United States", "United Kingdom". |

## Outreach-specific notes

- A raise usually spans two stages; ["Pre-Seed","Seed"] beats a single-stage filter for list size.
- Check-size fields (minimum, maximum, target) are the qualifier: drop contacts whose minimum check exceeds the round size.
- Flatten to one row per CONTACT for CRM import; keep `firm_name` on every row.
- Dedupe on contact `linkedin_url` when merging multiple pulls.
- Data supports research and outreach only; do not phrase results as investment recommendations.
