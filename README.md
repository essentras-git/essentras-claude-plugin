# Essentras SEO

Essentras SEO adds four skills and the Essentras MCP server to Claude. It helps you check how strong a website is, see whether AI assistants such as ChatGPT, Gemini and Claude name a brand, find the sources those assistants cite for a topic, and price press and backlink placements on those sources.

## What is inside

| Skill | What it does |
| --- | --- |
| `/essentras-seo:ai-citable-article` | Plans and drafts an article that AI assistants can quote, using the top search results, the questions people ask, the sources AI answers cite, and your own data. |
| `/essentras-seo:check-ai-visibility` | Shows whether AI models name your brand for buyer questions, and who they name instead. |
| `/essentras-seo:find-where-to-get-cited` | Lists the sites AI answers cite for a topic and prices coverage on the ones you can buy. |
| `/essentras-seo:authority-check` | Checks the authority and risk of one or more domains (yours, competitors, or a site you plan to buy a link on). |

The MCP server is `https://essentras.com/api/mcp`. It needs no account and no API key. The tools it adds are `check_domain_authority`, `check_ai_visibility`, `find_cited_sources`, `seo_keyword_ideas`, plus placement search and pricing (`search_outlets`, `quote_placements`) and free case checkers.

## Install

In Claude Code:

```
claude plugin marketplace add essentras-git/essentras-claude-plugin
claude plugin install essentras-seo@essentras-plugins
```

In claude.ai: Settings, Plugins, Browse plugins, search for "Essentras SEO" (once listed in the directory).

## What it never does

- It is read-only. Nothing here buys, charges or publishes. `quote_placements` returns a checkout link that a person opens and pays on.
- It never starts a paid multi-model AI run. `check_ai_visibility` reads stored public AI Checks and links the free full check.
- It never promises rankings, traffic or that an AI assistant will name a brand.
- Authority figures keep their source names: Domain Rating by Ahrefs, Domain Authority by Moz, and Essentras Authority, which is our own score.

## Data and privacy

The tools receive only what you pass them: a domain, a topic, a question or a seed keyword. Do not pass personal data. Full policy: https://essentras.com/legal/privacy. Terms: https://essentras.com/legal/terms. Support: https://essentras.com/contact.

## License

MIT, see `LICENSE`. The Essentras name and icon are trademarks of Essentras.
