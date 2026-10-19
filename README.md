# Epsilo for Cursor and Grok Bot

Connects Cursor and Grok Bot to [Epsilo](https://epsilo.ai)'s MCP server, so your agent can answer
questions about your retail media advertising across Shopee, Lazada, TikTok Shop and other networks.

## What you can ask

- "Which of my ad accounts spent the most on ads in the last 7 days, and what was their ROAS?"
- "Compare ads spend and GMV by marketplace for the last 30 days."
- "List my running campaigns on Shopee with their daily budget."
- "How is ROAS calculated in Epsilo?"
- "How do I schedule a daily budget change for a campaign in Epsilo?"

## Tools

All tools are read-only. They cannot change budgets, pause campaigns or edit anything.

| Tool | What it does |
|---|---|
| `list_dimensions` | Resolves your wording (an ad account, marketplace, campaign) to Epsilo's data |
| `describe_table` | Shows the columns of a dataset before it is queried |
| `get_database_schema` | Lists the datasets you can query |
| `find_metric` | Looks up how a metric such as ROAS or GMV is defined |
| `query_database` | Runs a read-only query on your advertising data |
| `search_product_docs` | Answers how-to questions about Epsilo One |

## Setup

Install the plugin. The first time a tool is used, you are asked to sign in with your Epsilo
account (OAuth). Every answer is limited to the workspaces and ad accounts your Epsilo login can
already see. No API key is stored in this repository or on your machine.

The server is `https://mcp.epsilo.ai/ads` (MCP Streamable HTTP, OAuth 2.1 with dynamic client
registration). Other MCP clients can connect to the same URL.

## Support

- Website: https://epsilo.ai
- Support: https://epsilo.ai/support
- Privacy policy: https://epsilo.ai/privacy-policy
- Contact: engineer@epsilo.ai
