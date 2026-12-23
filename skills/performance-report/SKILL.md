---
name: performance-report
description: >-
  Build a performance report or period comparison from Equativ Maestro data.
  Use when the user asks for impressions, spend, CPM, CTR, win rate, top deals
  or a week-over-week or month-over-month comparison.
---

# Performance report

## 1. Settle the question

You need the metrics, the breakdown (by deal, country, day and so on), the period, and any filter. Ask only for what you cannot reasonably infer, and state the defaults you chose.

## 2. Pick the tool

- **Most requests**: `run-report`, with the request in plain language, including the period and any names to filter on. To refine the same report, pass back the `threadId` it returned. Never send the same `threadId` in parallel calls.
- **Exact control over fields**: `run-instant-report` for one period, or `run-compare-report` for two. Find valid field names with `get-metrics` and `get-dimensions`, and filter values with `get-filter-suggestions`. Both cover the last 90 days only.
- **A few known objects**: `get-deal-metrics`, `get-campaign-metrics` or `get-line-item-metrics`.

End dates cannot be in the future. When a result is marked `truncated`, fetch the next page or say that rows are missing.

## 3. Present

Lead with the answer in one or two sentences, then a table sorted by the metric the user cares about. Always state the period, timezone and currency. For comparisons, show both values and the relative change, and flag a partial period compared with a full one.

Describe what changed. Offer a cause only when the data shows it. To explain a delivery drop, continue with the `troubleshoot-delivery` skill.
