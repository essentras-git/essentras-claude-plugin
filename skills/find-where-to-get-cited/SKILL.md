---
name: find-where-to-get-cited
description: Find the websites that AI answers and search results cite for a topic, and price press, guest post or backlink placements on the ones that can be bought. Use for link building, digital PR and "where should we be mentioned so AI recommends us" questions.
---

# Find where to get cited

Goal: a short, priced list of places worth getting coverage, chosen because AI answers already cite them, with the risks stated.

## Steps

1. Get the topic (a category or a question) and, if there is one, a budget and the brand's domain.
2. Call the Essentras tool `find_cited_sources` with `topic`. First read `based_on` and `caveat`: repeat how many stored answers it rests on. If `status` is `no_data`, say so and fall back to `search_outlets` with a topic filter, making clear that is a catalog search and not citation evidence.
3. Call `find_cited_sources` again with `only_buyable` set to true to list the cited sites that the Essentras catalog can place coverage on. For each, keep the outlet name, the price in USD, `domain_rating`, whether it is dofollow, and `outlet_id`.
4. Read `placement_note`. A placement can be a syndication or press release slot rather than a regular article. Say which each one is, from its name, and do not call a syndication slot an editorial article.
5. Check quality before recommending. Call `check_domain_authority` for the 3 to 5 best candidates. Drop or warn on any with a `linkFarmRisk` flag. Show Domain Rating as "Domain Rating by Ahrefs".
6. If the user has a budget, call `quote_placements` with the chosen `outlet_id` values to get the total and the checkout link. Tell the user the link is where a person reviews the basket and pays. Never complete a purchase for them.
7. Present a table: site, why it is cited (times and models), price, Domain Rating, flags. Then a plain recommendation of 2 or 3, with the reasoning.

## Rules

- Being cited today does not mean a new placement on that site will be cited. Say it.
- No promise of rankings, traffic or AI mentions.
- Prices are fixed USD prices from the catalog, quoted as returned.
- Pass no personal data to the tools. They need only a topic, a domain and outlet ids.
