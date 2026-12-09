---
name: seo-autopilot
description: Run a website's SEO with AI SEO Crew. Use when someone wants more traffic from Google, wants blog articles written and published for their business website, wants an SEO plan or keyword ideas, or asks how their SEO is doing.
---

# SEO on autopilot with AI SEO Crew

AI SEO Crew researches what a business's customers search on Google, writes articles in the site's own style and publishes them to the site. Use its tools in this order.

## Start or pick up a site

1. Call `list_sites` to see the user's sites, their plan status and where the crew publishes.
2. If the site is not there, call `add_site` with its address. Building the plan takes about three minutes. Tell the user, then call `get_seo_plan` with the returned `site_id` to follow progress.

## Show the plan

Call `get_seo_plan` and present the next articles as a short list: title, target Google search, monthly search volume and intent. Explain in one line why each fits the business.

If the user wants a specific search covered, call `add_topic` with the keyword and an optional title. It goes to the top of the plan.

If an article does not fit the business, call `skip_article` only after the user agrees, because it cannot be undone.

## Write and publish

1. Call `write_article` with a planned article's ID. It needs an active plan and takes two to four minutes. If the account has no active plan, say so plainly and share the link the tool returns.
2. Call `get_article` and show the title, meta description and a short excerpt.
3. Publishing makes the article public. Ask the user to confirm, then call `publish_article`.

## Results

Call `get_results` when the user asks how their SEO is doing. Report clicks and impressions when Search Console is connected, otherwise the searches the site already appears for and its best positions. Never tell the user they have no results: if Search Console is not connected, suggest connecting it.

## Quick research without an account

`find_keyword_ideas` returns real Google searches around a topic, grouped by intent. Use it for keyword research or blog ideas before a site is added.

## Rules

- Articles always put the user's own business first and never promote competitors.
- Confirm before anything public or permanent: publishing and skipping.
