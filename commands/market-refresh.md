---
description: Rolling update — plug new earnings into the models, re-check theses, refresh the deck
argument-hint: "[tickers that reported, or 'all']"
---

# Market Refresh Command

Run Step 8 of the market deep-analysis pipeline: the rolling earnings-update loop for an existing analysis.

## Workflow

1. Identify which names in the existing stock pool have reported since the last update (use `$ARGUMENTS` if given, otherwise check the catalyst calendar).
2. For each reporting name, invoke the `market-deep-analyst` agent scoped to the update loop:
   - `earnings-analysis` on the new print
   - `model-update` to plug the numbers and refresh estimates
   - `thesis-tracker` to mark each thesis intact / broken / needs-revision
3. `deck-refresh` to roll the summary deck to the new numbers — do not rebuild it.
4. Report: what changed, which theses moved, and what the next catalysts are.

## Notes

- Requires a prior `/market-analysis` run (existing data pack, models, and theses).
- Same data policy as the main pipeline: connectors first, labeled free sources as fallback.
