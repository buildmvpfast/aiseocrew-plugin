# AI SEO Crew

AI SEO Crew runs a website's SEO on autopilot. It reads the site, plans articles from real Google searches, writes each article in the site's own style with sources, and publishes it to WordPress, Shopify, Webflow, Wix, Framer or a coded site, then resubmits the sitemap. The goal is more traffic from Google and more mentions in AI assistants like ChatGPT, Claude and Perplexity.

## Install

In Claude, add AI SEO Crew from the plugin directory. In Claude Code:

```
/plugin install aiseocrew --marketplace buildmvpfast/aiseocrew-plugin
```

Then sign in to your AI SEO Crew account when the connector asks.

## What this plugin contains

- **MCP server**: connects to AI SEO Crew's hosted server at `https://www.aiseocrew.com/mcp`. You sign in with your AI SEO Crew account in the browser (OAuth). No API key is stored in this plugin.
- **Skill `seo-autopilot`**: teaches the assistant to add a site, show its SEO plan, write and publish articles, and report results.
- **Skill `ai-search-visibility`**: checks a page for indexing and AI crawler access, and generates an `llms.txt` file.

## Tools

| Tool | What it does | Account |
|---|---|---|
| `list_sites` | Lists your sites and plan status | Yes |
| `add_site` | Adds a site and builds its SEO plan | Yes, free |
| `get_seo_plan` | Shows planned articles with target searches | Yes |
| `add_topic` | Adds a search you want to rank for | Yes |
| `write_article` | Writes one article from the plan | Paid plan |
| `get_article` | Reads an article | Yes |
| `list_articles` | Lists articles by status | Yes |
| `publish_article` | Publishes an article to your site | Paid plan |
| `skip_article` | Removes a planned article | Yes |
| `get_results` | Shows how the site does on Google | Yes |
| `find_keyword_ideas` | Real Google searches around a topic | No |
| `check_page_seo` | Checks a page for search engines and AI crawlers | No |
| `generate_llms_txt` | Writes an llms.txt file for a site | No |

## Try it on Glama

AI SEO Crew is listed on Glama: [AI SEO Crew on Glama](https://glama.ai/mcp/connectors/com.aiseocrew.www/ai-seo-crew). There you can browse the server's tools, check its quality score and test it online with the [Glama MCP Inspector](https://glama.ai/mcp/inspector) before installing it.

## Data

The plugin sends the website addresses, keywords and article requests you give it to AI SEO Crew's server at `www.aiseocrew.com`. Publishing sends articles to the platform you connected in your AI SEO Crew account. Nothing else is sent anywhere, and the plugin runs no local code.

## Pricing

Keyword ideas, page checks, llms.txt and the first article are free. Writing and publishing articles every month needs a paid plan, from $49 a month. See https://www.aiseocrew.com.

## Links

- Website: https://www.aiseocrew.com
- Privacy policy: https://www.aiseocrew.com/privacy
- Terms: https://www.aiseocrew.com/terms
- Support: hello@aiseocrew.com
