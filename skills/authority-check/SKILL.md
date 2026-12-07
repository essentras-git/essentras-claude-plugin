---
name: authority-check
description: Check the SEO authority, backlink strength and risk flags of one or more websites. Use for domain authority, Domain Rating, Domain Authority, "is this site worth a backlink", link farm checks and competitor comparisons.
---

# Authority check

Goal: a clear comparison of site strength with the source of every figure, and a warning when a site looks risky.

## Steps

1. Collect up to 5 domains. Say which one is the user's and which are competitors or link targets.
2. For each domain, call the Essentras tool `check_domain_authority`. One call per domain.
3. Build one comparison table with these columns: domain, Essentras Authority (score and band), Domain Rating by Ahrefs, Moz Domain Authority when present, referring domains when present, flags. Use the `attribution` lines from each result next to the vendor figures. A missing figure stays missing: write "not available", never estimate it.
4. Explain `what_drives_the_score` for the user's domain in two sentences, and quote `to_reach_next_band` as an order of magnitude, not a promise.
5. Flags: explain each in plain words. A `linkFarmRisk` flag means a strong rating with an almost empty spam-filtered link graph, which is the pattern of manufactured authority. Advise against buying links there.
6. If the user asked about link building, use `higher_authority_publishers_to_get_links_from` from the result, and offer to price them with `quote_placements`.
7. Offer keyword ideas for the user's topic with `seo_keyword_ideas`, reporting volume as ranges.
8. End with the report link from the result so the user can share it.

## Rules

- Essentras Authority is Essentras' own score. Domain Rating is Ahrefs' figure and Domain Authority is Moz'. Never mix or relabel them.
- Results can be cached for up to 7 days. Say when `cached` is true and show `checked_at`.
- If a result says the data sources did not answer, report that and offer to retry. Do not show a score.
