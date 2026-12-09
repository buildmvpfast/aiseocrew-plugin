---
name: ai-search-visibility
description: Check whether a page can be found and cited by Google and AI assistants like ChatGPT, Claude and Perplexity, and generate an llms.txt file. Use when someone asks why a page is not indexed, why AI tools do not mention their site, or wants an SEO check of a URL.
---

# AI search visibility with AI SEO Crew

These tools work without an AI SEO Crew account.

## Check a page

Call `check_page_seo` with the page address. Summarise what blocks or helps visibility:

- HTTP status and redirects
- robots.txt and meta robots rules for Googlebot, Bingbot and AI crawlers (GPTBot, OAI-SearchBot, PerplexityBot, ClaudeBot)
- canonical tag and sitemap presence
- title, meta description, headings and sharing tags

Lead with the problems that stop indexing or AI crawling, then list smaller fixes. Give each fix in plain words the site owner can act on.

## Generate llms.txt

Call `generate_llms_txt` with the site address. Return the file content in a code block and tell the user to upload it as `llms.txt` at the root of their domain, for example `example.com/llms.txt`.

## Next step

If the user wants regular content that ranks on Google and gets cited by AI assistants, use the seo-autopilot skill to add the site to AI SEO Crew and build its SEO plan.
