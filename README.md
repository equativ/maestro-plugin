# Equativ Maestro for Google Antigravity

Work in [Equativ Maestro](https://equativ.com), the buy-side platform for curation, deal management and programmatic campaign activation, from Google Antigravity. Ask in plain language, and the agent acts with the same permissions you have in the Maestro UI.

## Before you start

You need an active Maestro account (the email and password you use in the Maestro UI). Maestro API accounts and unattended jobs are not supported: a person has to sign in.

## Install

```bash
agy plugin install https://github.com/equativ/maestro-plugin
```

Then connect your account:

1. In Antigravity, open `/plugin` and expand **Equativ Maestro** under **Installed**.
2. Choose **Sign in**. Your browser opens the Equativ login page.
3. Sign in with your Maestro account and accept the access request.

## What you can do

| Area | Examples |
| --- | --- |
| Deals | Search, create and update deals, set budgets, estimate inventory |
| Campaigns | Manage advertisers, campaigns, line items and creatives |
| Reporting | Run reports, compare periods, check pacing and delivery |
| Troubleshooting | Break down the bid funnel and find why a deal is not delivering |
| Targeting | Look up geography, publishers, CTV and audience segments, manage site lists |

Try asking:

- "Why is deal 1234567 not delivering?"
- "Show last week's impressions and spend by deal, compared with the week before."
- "Help me set up a CTV deal in France, and estimate the available inventory first."

## What is included

- **Maestro MCP server**: `https://maestro.mcp.eqtv.io`, hosted by Equativ, with OAuth sign-in. The plugin stores no credentials.
- **Skills**: `/troubleshoot-delivery`, `/performance-report` and `/set-up-deal`.
- **A rule** that makes the agent name the target company and ask for your approval before it changes anything.

Changes made through the agent appear in the Maestro history under your name.

## Help

- [Get started with the Maestro MCP server](https://help.equativ.com/use-maestro-mcp/get-started-with-maestro-mcp-server)
- [Connect an AI agent](https://help.equativ.com/use-maestro-mcp/connect-ai-agent-to-maestro-mcp)
- [Use cases](https://help.equativ.com/use-maestro-mcp/use-cases-for-maestro-mcp-tools)
- [Privacy](https://privacy.equativ.com/)

For account or access questions, contact your Equativ representative.
