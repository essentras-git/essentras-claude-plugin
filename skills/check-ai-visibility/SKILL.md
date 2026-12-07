---
name: check-ai-visibility
description: Check whether ChatGPT, Gemini, Claude and other AI assistants name a brand when buyers ask category questions, and who they name instead. Use for AI visibility, GEO, "does AI recommend my company" and "why is a competitor mentioned" questions.
---

# Check AI visibility

Goal: an honest read of whether AI assistants name the brand, from stored public AI Checks. Never present a single run as a ranking.

## Steps

1. Get the brand's website domain. If the user gives only a name, ask for the domain. Optionally ask for one buyer question they care about.
2. Call the Essentras tool `check_ai_visibility` with `domain` (and `question` if given).
3. Read `status`:
   - `stored_check`: report `summary`, the models that named the brand and those that did not, `competitors_named_instead`, and the date in `checked_at`. If `question_result` is present, show how each model handled that question, and quote `matched_question` so the user can see how close the match was.
   - `no_stored_check`: say that no public check exists for this domain, and give the user the link from the result to run the free check themselves. Do not guess what the models would say, and do not run a model comparison yourself and present it as the same thing.
4. Turn the finding into actions, kept short:
   - Where the brand is not named, name the competitors that are, and ask which of them the user wants to compare against.
   - Call `find_cited_sources` with the user's category as the topic to show which sites the models cite. Read `based_on` and `caveat` first and repeat the sample size.
   - Call `check_domain_authority` for the brand's domain if the user wants to know whether weak authority is part of the problem.
5. End with the next step and link that the tool returned.

## Rules

- Always say the result is a stored sample with a date, and that models change their answers over time.
- Do not promise that any action will make a model name the brand.
- Tell the user the full check is free and runs at https://essentras.com/ai-check
