---
name: ai-citable-article
description: Plan and write an SEO article that AI assistants and search engines can cite. Use when the user wants an article, blog post or landing page that ranks in Google and gets quoted by ChatGPT, Gemini or Claude for a topic. Gathers the top results, the questions people ask, the sources AI answers cite, and the user's own data before writing.
---

# Write an AI-citable article

Goal: one article that answers the topic better than what ranks today, with facts a model can quote safely. Do not promise rankings or citations. Say plainly what is measured and what is a judgment.

## Inputs to collect first

Ask once, briefly, for anything missing:

1. The topic or the exact question the article answers.
2. The site it will live on (domain) and the audience.
3. The user's own data: a Search Console export, customer numbers, survey results, product facts, quotes. If they have none, say that the article will lean on public sources and will be weaker for it.

## Steps

1. **Read what ranks.** Use Claude's web search for the topic. Open the top 10 organic results. For each, note the angle, the headings, what it leaves out, and its date. Note the questions in "People also ask" and related searches. If web search is not available, say so and continue with the Essentras tools only.
2. **Keyword demand.** Call the Essentras tool `seo_keyword_ideas` with a short seed from the topic (market `us` unless the user names another). Report volumes as the ranges the tool returns, never as exact numbers. Pick one primary phrase and 3 to 5 supporting phrases that fit the article.
3. **What AI answers cite.** Call `find_cited_sources` with the topic. Read `based_on` first: if it says `no_data` or a small sample, tell the user the AI citation picture is thin and do not infer much from it. Otherwise note which kinds of pages get cited (guides, comparisons, studies, forums) and which sites.
4. **How strong the competition is.** Call `check_domain_authority` for the user's domain and for the 2 or 3 strongest ranking domains. Use the figures with their source names: Domain Rating by Ahrefs, Domain Authority by Moz, Essentras Authority. If the user's domain is far weaker, say the article needs a distinctive angle or original data, and that links will matter.
5. **Outline.** Write the outline before the draft and show it. It must include: a direct 40 to 60 word answer under the first heading, one section per question people ask, a comparison table or step list where the topic calls for it, an original data point or first-hand detail from the user's data in at least 2 sections, and a short "what we did not cover" note. Ask the user to approve or change it.
6. **Draft.** After approval, write the article. Rules: plain English, short paragraphs, numerals for numbers, no em dashes, no filler intro, each claim either from the user's data or from a named public source with its date. Never invent statistics, quotes, studies or customers. If a fact is needed and unavailable, leave a clearly marked gap for the user to fill.
7. **Make it quotable.** Put the key facts in self-contained sentences that make sense without the surrounding text. Add a short FAQ with the real questions from step 1. Suggest FAQ and Article structured data and tell the user which fields to fill.
8. **Next step.** Tell the user that being cited also depends on the page being indexed and on other sites mentioning the brand. If they want coverage on sites AI answers already cite, run the `find-where-to-get-cited` skill. Link: https://essentras.com/agents

## Honest limits to state at the end

- The Essentras tools read stored AI Check answers and a dated Keyword Planner snapshot. They are not live Google or live ChatGPT results.
- No article guarantees a ranking or a citation.
