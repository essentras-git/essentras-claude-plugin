# Essentras SEO: a Claude plugin for SEO, AI visibility and digital PR

[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757)](https://essentras.com/agents?utm_source=github&utm_medium=essentras-claude-plugin)
[![MCP](https://img.shields.io/badge/MCP-essentras.com%2Fapi%2Fmcp-6E56CF)](https://github.com/essentras-git/essentras-mcp)
[![Version](https://img.shields.io/badge/version-1.0.0-blue)](.claude-plugin/plugin.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

Essentras SEO adds 4 skills and the Essentras MCP server to Claude. Ask in plain language and Claude can:

- check how strong a website is (Essentras Authority, Ahrefs Domain Rating, Moz Domain Authority) and whether it carries risk flags,
- see whether AI assistants such as ChatGPT, Gemini, Claude and Perplexity name a brand, and who they name instead,
- find the sources those assistants cite for a topic,
- price press and backlink placements on the sites that can be bought,
- and plan and draft an article that AI assistants can quote.

No account and no API key. Everything is read-only.

## Contents

- [Install](#install)
- [Skills](#skills)
- [Example prompts](#example-prompts)
- [MCP tools included](#mcp-tools-included)
- [How the skills work together](#how-the-skills-work-together)
- [What it never does](#what-it-never-does)
- [Data and privacy](#data-and-privacy)
- [FAQ](#faq)
- [Repository layout](#repository-layout)
- [More from Essentras](#more-from-essentras)
- [License](#license)

## Install

### Claude Code

```bash
claude plugin marketplace add essentras-git/essentras-claude-plugin
claude plugin install essentras-seo@essentras-plugins
```

Or from inside a session:

```
/plugin marketplace add essentras-git/essentras-claude-plugin
/plugin install essentras-seo@essentras-plugins
```

Restart the session if the skills do not show up right away, then type `/essentras-seo:` to see them.

### Only the MCP server (no skills)

```bash
claude mcp add --transport http essentras https://essentras.com/api/mcp
```

Configs for Claude Desktop, Cursor, VS Code, Windsurf and others are in the [essentras-mcp](https://github.com/essentras-git/essentras-mcp) repository.

### claude.ai and Claude Desktop

Open **Settings**, **Connectors**, **Add custom connector**, and paste `https://essentras.com/api/mcp`. Once the plugin is listed in the Claude plugin directory you can also install it from **Settings**, **Plugins**, by searching for "Essentras SEO".

## Skills

| Skill | What it does | Tools it uses |
| --- | --- | --- |
| [`/essentras-seo:check-ai-visibility`](skills/check-ai-visibility/SKILL.md) | Shows whether AI models name your brand for buyer questions, which models do, and who they name instead. Never presents a single run as a ranking. | `check_ai_visibility`, `check_domain_authority`, `find_cited_sources` |
| [`/essentras-seo:find-where-to-get-cited`](skills/find-where-to-get-cited/SKILL.md) | Lists the sites AI answers cite for a topic and prices coverage on the ones you can buy, with the risks stated. | `find_cited_sources`, `check_domain_authority`, `search_outlets`, `quote_placements` |
| [`/essentras-seo:authority-check`](skills/authority-check/SKILL.md) | Compares the authority and risk of up to 5 domains (yours, competitors, or a site you plan to buy a link on), with the source of every figure. | `check_domain_authority`, `seo_keyword_ideas`, `quote_placements` |
| [`/essentras-seo:ai-citable-article`](skills/ai-citable-article/SKILL.md) | Plans and drafts an article that search engines and AI assistants can cite, using the top results, the questions people ask, the sources AI answers cite and your own data. | `find_cited_sources`, `seo_keyword_ideas`, `check_domain_authority`, web search |

Each skill is a short, readable `SKILL.md` file. Open them to see exactly what Claude is told to do.

## Example prompts

You do not have to type the skill name. Claude picks the right skill from what you ask:

**AI visibility and GEO**

- "Does ChatGPT recommend our company (example.com) when people ask for the best payroll software?"
- "Why does Claude mention our competitor and not us? What would change that?"
- "Check AI visibility for notion.so and summarize who is named instead."

**Where to get cited**

- "Which websites do AI assistants cite for 'best project management software'?"
- "We have $2,000. Where should we get mentioned so AI tools start recommending us for 'expense management'?"
- "Show only cited sites where we can buy a placement, with prices and turnaround."

**Authority and link vetting**

- "Compare the domain authority of stripe.com, adyen.com and checkout.com."
- "Someone offered us a guest post on this site for $300. Does it look like a link farm?"
- "Is our domain's backlink profile thin compared to the 3 competitors above?"

**Content**

- "Write an article on 'how to choose a CRM for a 10-person team' that AI assistants can quote. Use our survey data from the attached CSV."
- "Find keyword ideas around 'press release' in the UK, then outline an article on the best one."

**Press and placements**

- "Find dofollow technology publications under $300 with Domain Rating above 50."
- "Price these 3 outlets together and give me the checkout link."

## MCP tools included

The plugin connects to `https://essentras.com/api/mcp` (server v1.8.0). It exposes 14 read-only tools:

| Tool | Purpose |
| --- | --- |
| `check_domain_authority` | Essentras Authority, Ahrefs DR, Moz DA when available, risk flags, higher authority publishers with prices |
| `check_ai_visibility` | Stored public AI Check for a domain: questions asked, models that named the brand, competitors named instead |
| `find_cited_sources` | Domains cited in stored AI answers for a topic, matched to buyable placements |
| `seo_keyword_ideas` | Google Keyword Planner volume and CPC ranges for 12 markets |
| `search_outlets`, `get_outlet` | Search 5,600+ publications by budget, topic, country, Domain Rating and link policy |
| `quote_placements` | Price a basket, apply volume discounts, return a checkout link |
| `list_services`, `quote_service` | Prices and refund terms for Knowledge Panels, removals, Wikipedia, verification and more |
| `check_review_removability` | Does a Google review match one of Google's named rules? |
| `check_knowledge_panel_readiness` | Readiness score for a Google Knowledge Panel |
| `check_wikipedia_notability` | Source-by-source test against Wikipedia notability guidelines |
| `find_removal_route` | The official route to remove a type of content about a person from Google |
| `check_instagram_recovery_path` | The official recovery route for a hacked, disabled or locked Instagram account |

Full arguments and descriptions, generated from the live server: [essentras-mcp/docs/tools.md](https://github.com/essentras-git/essentras-mcp/blob/main/docs/tools.md).

## How the skills work together

A typical GEO session looks like this:

1. **check-ai-visibility**: "Are we named today, and who is named instead?"
2. **find-where-to-get-cited**: "Which sites do those answers lean on, and which can we get coverage on?"
3. **authority-check**: "Are those sites strong and clean enough to be worth it?"
4. **ai-citable-article**: "Write the piece we will place, with facts a model can quote."
5. `quote_placements` returns a checkout link. You review and pay on essentras.com, or not at all.

For writing the announcement itself, the [PR playbook](https://github.com/essentras-git/pr-playbook) has guides and 11 templates.

## What it never does

- It is read-only. Nothing here buys, charges or publishes. `quote_placements` returns a checkout link that a person opens and pays on.
- It never starts a paid multi-model AI run. `check_ai_visibility` reads stored public AI Checks and links the free full check.
- It never promises rankings, traffic, backlinks, removals or that an AI assistant will name a brand.
- Authority figures keep their source names: Domain Rating by Ahrefs, Domain Authority by Moz, and Essentras Authority, which is our own score.

## Data and privacy

The tools receive only what you pass them: a domain, a topic, a question or a seed keyword. The case checkers take facts as fixed choices and never ask for names, emails, handles or links. Do not pass personal data. Full policy: [essentras.com/legal/privacy](https://essentras.com/legal/privacy). Terms: [essentras.com/legal/terms](https://essentras.com/legal/terms). Support: [essentras.com/contact](https://essentras.com/contact?utm_source=github&utm_medium=essentras-claude-plugin).

## FAQ

**Do I need an Essentras account?**
No. All 14 tools work without one. Account holders can connect an API key to see their own prices and place orders; see [essentras.com/developers](https://essentras.com/developers?utm_source=github&utm_medium=essentras-claude-plugin).

**Does it cost anything?**
The plugin and the tools are free. Placements and services are paid separately on essentras.com, only if you choose to buy. Press placements are refunded if they are not published or the stated turnaround is missed ([refund terms](https://essentras.com/legal/refunds?utm_source=github&utm_medium=essentras-claude-plugin)).

**How fresh is the AI visibility data?**
Each result shows the date of the stored check and a caveat that a single run is a sample, not a ranking. To track a brand over time, use the [AI Tracker](https://essentras.com/ai-tracker?utm_source=github&utm_medium=essentras-claude-plugin) or run a new free [AI Check](https://essentras.com/ai-check?utm_source=github&utm_medium=essentras-claude-plugin).

**Why does it say there is no data for my topic?**
`find_cited_sources` only reports sources found in stored AI answers and never guesses. Running a free AI Check for a brand in that topic adds its sources for the next query.

**Can I use it with Cursor, VS Code or another client?**
The skills are Claude Code specific; the MCP server works everywhere. See [essentras-mcp](https://github.com/essentras-git/essentras-mcp) for configs, or use the [seo-tools-cli](https://github.com/essentras-git/seo-tools-cli) from a terminal.

**Can I edit the skills?**
Yes. They are plain Markdown under `skills/`. Fork the repo, change them, and install your fork with `claude plugin marketplace add <you>/essentras-claude-plugin`.

**Where do I report a problem?**
Open an issue in this repository or write to [essentras.com/contact](https://essentras.com/contact?utm_source=github&utm_medium=essentras-claude-plugin).

## Repository layout

```
.claude-plugin/
  plugin.json          plugin manifest (name, version, homepage)
  marketplace.json     marketplace entry used by `claude plugin marketplace add`
.mcp.json              connects the Essentras MCP server over HTTP
skills/
  ai-citable-article/SKILL.md
  authority-check/SKILL.md
  check-ai-visibility/SKILL.md
  find-where-to-get-cited/SKILL.md
icon.png
```

## More from Essentras

| Repository | What it is |
| --- | --- |
| [essentras-mcp](https://github.com/essentras-git/essentras-mcp) | MCP connector docs, configs for every client, TypeScript and Python clients, live examples |
| [seo-tools-cli](https://github.com/essentras-git/seo-tools-cli) | `essentras-seo dr`, `ai-visibility`, `cited-sources`, `keywords` from your terminal |
| [awesome-ai-visibility](https://github.com/essentras-git/awesome-ai-visibility) | Curated list of GEO and AI visibility research, tools and guides |
| [pr-playbook](https://github.com/essentras-git/pr-playbook) | Open press release and digital PR playbook with templates |

Free tools: [AI Visibility Score](https://essentras.com/tools/ai-visibility-score?utm_source=github&utm_medium=essentras-claude-plugin), [Authority Audit](https://essentras.com/tools/authority-audit?utm_source=github&utm_medium=essentras-claude-plugin), [Domain Authority Checker](https://essentras.com/tools/domain-authority-checker?utm_source=github&utm_medium=essentras-claude-plugin).

Services: [publications marketplace](https://essentras.com/publishers?utm_source=github&utm_medium=essentras-claude-plugin), [full catalog](https://essentras.com/full-catalog?utm_source=github&utm_medium=essentras-claude-plugin), [press release distribution](https://essentras.com/services/press-release-distribution?utm_source=github&utm_medium=essentras-claude-plugin), [digital PR](https://essentras.com/services/digital-pr?utm_source=github&utm_medium=essentras-claude-plugin), [Google Knowledge Panels](https://essentras.com/services/google-knowledge-panel?utm_source=github&utm_medium=essentras-claude-plugin), [Wikipedia page creation](https://essentras.com/services/wikipedia-page-creation?utm_source=github&utm_medium=essentras-claude-plugin), [reputation management](https://essentras.com/services/online-reputation-management?utm_source=github&utm_medium=essentras-claude-plugin). Agent docs: [essentras.com/agents](https://essentras.com/agents?utm_source=github&utm_medium=essentras-claude-plugin).

## License

MIT, see [LICENSE](LICENSE). The Essentras name and icon are trademarks of Essentras.
