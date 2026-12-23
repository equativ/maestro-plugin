---
name: troubleshoot-delivery
description: >-
  Diagnose why an Equativ Maestro deal or line item is not delivering or is
  under-delivering, and recommend fixes. Use when the user asks why a deal or
  line item has no impressions, low spend, a low win rate or is behind pacing.
---

# Troubleshoot delivery

Find where delivery breaks, back it with figures, and recommend a fix. This skill only reads data. Apply a fix only if the user asks for it.

## 1. Identify the object

Ask for the deal ID or line item ID if you do not have it. If the user only knows the name, use `search-deals` or `search-line-items`, and confirm the match when there are several.

## 2. Collect the evidence

| Step | Deal | Line item |
| --- | --- | --- |
| Configuration | `get-deal` | `search-line-items` |
| Bid funnel and failure reasons | `get-deal-troubleshooting` | `get-line-item-troubleshooting` |
| Pacing against target | `get-deal-pacing` | `get-line-item-pacing` |
| Available volume, if there are no bid requests | `get-deal-avails` | `get-line-item-avails` |
| Recent changes, if delivery dropped suddenly | `get-deal-changelog` | `get-line-item-changelog` |

The funnel defaults to the last 2 days, and its start date must be within the last 14 days. Check status and dates first: a paused or expired object explains itself.

## 3. Find the first break in the funnel

The funnel runs: bid requests → bids → eligible bids → wins → impressions. Work on the first stage where volume collapses, because later stages depend on it.

| Break | What to check |
| --- | --- |
| No bid requests, no avails | Targeting is too narrow, or its criteria conflict |
| No bid requests, avails exist | Status, dates, budget caps and pacing |
| Bid requests, few bids | The buyer is not bidding: deal ID set up in the DSP, buyer seat, DSP-side targeting and budget |
| Bids, few eligible bids | The failure reasons returned by the tool, such as bids below the floor or creative errors |
| Eligible bids, few wins | Price is not competitive in the auction |
| Wins, few impressions | Creative rendering or timeouts |

Treat this table as a starting point. The failure reasons the tool returns take precedence.

## 4. Report

1. **Diagnosis**: one sentence naming the stage that breaks and why.
2. **Evidence**: the funnel figures, with date range and timezone.
3. **Recommended fixes**: ordered by expected impact, saying who acts (the user in Maestro, or the buyer in the DSP).

If the data does not settle the cause, say so and name the next check.
