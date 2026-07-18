---
description: Run the full 8-step market deep-analysis pipeline on a market, sector, or ticker list
argument-hint: "[market / sector / theme, or explicit tickers]"
---

# Market Deep Analysis Command

Run the end-to-end market deep-analysis pipeline: macro backdrop → sector structure → per-name valuation → linkage map → forward view → QC'd deliverables.

## Workflow

### Step 1: Scope

If a market, sector, theme, or ticker list is provided in `$ARGUMENTS`, use it. Otherwise ask:
- "Which market, sector, or set of tickers should I analyze?"

### Step 2: Dispatch the pipeline

Invoke the `market-deep-analyst` agent with the scoped target. The agent runs the full 8-step workflow (data pack → macro → structure → models → linkages → catalysts/theses → QC → deliverables) and pauses for your review after the shortlist (Step 2) and before the forward view (Step 5).

### Step 3: Review checkpoints

At each pause, confirm or adjust:
- the stock pool shortlist (add/remove names)
- the consolidation pairs selected for merger math

## Notes

- Data comes from the bundled MCP connectors when authorized; otherwise the agent falls back to free official sources (SEC EDGAR, FRED, Treasury, BLS/BEA, company IR) and labels every number with source + date.
- Output is scenario analysis and market-structure mapping — not a prediction and not investment advice.
