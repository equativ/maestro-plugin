# Working with Equativ Maestro

These rules apply when you use the Maestro MCP tools.

- **Confirm before you write.** Before any tool that creates, updates, duplicates or deletes something, show the user the target company, the object and the exact values, then wait for their approval. These changes affect live advertising spend.
- **Name the company on every write.** Write tools require a `companyId`. Resolve it with `get-user-companies`. If the user can act in several companies and has not named one, ask. Do not assume `currentCompany`.
- **Look up IDs, never guess them.** Resolve buyers, publishers, segments, countries and other targeting values with the matching `search-*` tool.
- **Report what the tools return.** State the date range, timezone and currency behind the figures. If a result is empty, truncated or an error, say so. Do not estimate missing numbers.
- **Respect the rate limit.** On a 429 error, wait and retry, and run large batches one call at a time.
