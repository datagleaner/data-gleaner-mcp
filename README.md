# Data Gleaner MCP server

Fourteen web data tools for AI agents, served as one remote MCP server, led by Company Contact Details & Website Email Finder ($2 per 1,000 sites with an email). Company contacts: website emails, team pages and decision makers, company domain finder, Google Maps leads with emails, company enrichment by domain. Creators: YouTube, TikTok and link-in-bio emails. China social: Weibo, WeChat articles, Xiaohongshu. Also Google Play, YouTube comments and AliExpress. You pay per result returned, nothing to install and nothing to host.

The tools are [Data Gleaner](https://apify.com/datagleaner) Actors on Apify, served through Apify's official hosted MCP server at `mcp.apify.com`. This repository holds the connection configs and the registry metadata; there is no code to run.

## Connect

One URL exposes only the Data Gleaner tools:

```
https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-domain-finder,datagleaner/google-maps-leads,datagleaner/youtube-channel-contacts,datagleaner/weibo-scraper,datagleaner/wechat-articles,datagleaner/google-play-scraper,datagleaner/youtube-comments-scraper,datagleaner/xiaohongshu-rednote-scraper,datagleaner/tiktok-contacts,datagleaner/company-enrichment-by-domain,datagleaner/bio-link-email-finder,datagleaner/aliexpress-scraper
```

Two ways to sign in:

- **OAuth (recommended).** Paste the URL alone. Your client opens an Apify sign-in on first use; a free Apify account works.
- **API token.** Send the header `Authorization: Bearer <APIFY_TOKEN>`, with a token from [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).

Runs are billed to your own Apify account at the prices below. Apify's free plan includes monthly usage credit, which covers a first test.

Want only one tool? Keep just that Actor in the `tools=` list, for example `https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-domain-finder,datagleaner/google-maps-leads,datagleaner/youtube-channel-contacts,datagleaner/weibo-scraper,datagleaner/wechat-articles,datagleaner/google-play-scraper,datagleaner/youtube-comments-scraper,datagleaner/xiaohongshu-rednote-scraper,datagleaner/tiktok-contacts,datagleaner/company-enrichment-by-domain,datagleaner/bio-link-email-finder,datagleaner/aliexpress-scraper`.

### Claude Code

```bash
claude mcp add --transport http data-gleaner "https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-domain-finder,datagleaner/google-maps-leads,datagleaner/youtube-channel-contacts,datagleaner/weibo-scraper,datagleaner/wechat-articles,datagleaner/google-play-scraper,datagleaner/youtube-comments-scraper,datagleaner/xiaohongshu-rednote-scraper,datagleaner/tiktok-contacts,datagleaner/company-enrichment-by-domain,datagleaner/bio-link-email-finder,datagleaner/aliexpress-scraper"
```

With a token instead of OAuth, add `--header "Authorization: Bearer $APIFY_TOKEN"`.

### Claude Desktop and Claude.ai

Settings, Connectors, **Add custom connector**: name it `Data Gleaner` and paste the URL. Claude opens the Apify sign-in.

To use a token instead, put this in `claude_desktop_config.json` (it runs the `mcp-remote` bridge, so Node.js must be installed; the header is written without a space after the colon because Claude Desktop on Windows splits arguments at spaces):

```json
{
  "mcpServers": {
    "data-gleaner": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-domain-finder,datagleaner/google-maps-leads,datagleaner/youtube-channel-contacts,datagleaner/weibo-scraper,datagleaner/wechat-articles,datagleaner/google-play-scraper,datagleaner/youtube-comments-scraper,datagleaner/xiaohongshu-rednote-scraper,datagleaner/tiktok-contacts,datagleaner/company-enrichment-by-domain,datagleaner/bio-link-email-finder,datagleaner/aliexpress-scraper",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": { "AUTH_HEADER": "Bearer <your Apify API token>" }
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "data-gleaner": {
      "url": "https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-domain-finder,datagleaner/google-maps-leads,datagleaner/youtube-channel-contacts,datagleaner/weibo-scraper,datagleaner/wechat-articles,datagleaner/google-play-scraper,datagleaner/youtube-comments-scraper,datagleaner/xiaohongshu-rednote-scraper,datagleaner/tiktok-contacts,datagleaner/company-enrichment-by-domain,datagleaner/bio-link-email-finder,datagleaner/aliexpress-scraper"
    }
  }
}
```

For a token instead of OAuth, add `"headers": { "Authorization": "Bearer ${env:APIFY_TOKEN}" }` next to `url`.

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "data-gleaner": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-domain-finder,datagleaner/google-maps-leads,datagleaner/youtube-channel-contacts,datagleaner/weibo-scraper,datagleaner/wechat-articles,datagleaner/google-play-scraper,datagleaner/youtube-comments-scraper,datagleaner/xiaohongshu-rednote-scraper,datagleaner/tiktok-contacts,datagleaner/company-enrichment-by-domain,datagleaner/bio-link-email-finder,datagleaner/aliexpress-scraper",
      "headers": { "Authorization": "Bearer ${input:apify-token}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "apify-token", "description": "Apify API token", "password": true }
  ]
}
```

Drop the `headers` and `inputs` blocks to use OAuth.

### Other clients

Any client that speaks Streamable HTTP takes the same URL: Windsurf, Cline, ChatGPT connectors, n8n, LangChain, the OpenAI and Anthropic APIs' remote MCP options.

## Tools

Each Actor is one tool, named like `datagleaner--website-contact-details-scraper`. Apify's server also adds its helper tools for reading results (`get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, `abort-actor-run`). None of the fourteen needs a login to the target site, and all charge only for results returned.

| Tool (Actor) | What it returns | Price |
| --- | --- | --- |
| [Company Contact Details & Website Email Finder](https://apify.com/datagleaner/website-contact-details-scraper) | Emails, E.164 phone numbers, social profiles, contact forms and addresses from company websites, each with its source page | $2 per 1,000 websites where an email is found; every other site is free |
| [Company Executives & Decision Makers](https://apify.com/datagleaner/team-page-contacts) | Named people from a company's own team, about, leadership and Impressum pages, with title, seniority, LinkedIn and published email; never guesses emails | $0.004 per person |
| [Company Domain Finder](https://apify.com/datagleaner/company-domain-finder) | Company names to official websites and domains, checked on the home page, with confidence score, logo and LinkedIn page; optional emails | $0.0008 per website found |
| [Google Maps Leads Scraper](https://apify.com/datagleaner/google-maps-leads) | Local businesses by category and city: name, address, phone, website, rating, plus emails, socials and named decision makers | $0.0015 per place, plus per-contact events |
| [YouTube Channel Email Scraper](https://apify.com/datagleaner/youtube-channel-contacts) | Public emails of YouTube channels from the description, About links, link-in-bio page and creator website, plus socials and subscribers | $0.015 per channel with an email |
| [Weibo Scraper](https://apify.com/datagleaner/weibo-scraper) | Public Weibo posts by keyword or user: text, dates, likes, reposts, comments, media, poster region | $3 per 1,000 posts |
| [WeChat Articles Scraper](https://apify.com/datagleaner/wechat-articles) | Official Account articles from links or search: title, account, time, text, Markdown, images | $5 per 1,000 articles |
| [Google Play Scraper](https://apify.com/datagleaner/google-play-scraper) | App details, reviews, keyword search, developer apps, installs, rating and developer email | $0.0003 per app, $0.0001 per review |
| [YouTube Comments Scraper](https://apify.com/datagleaner/youtube-comments-scraper) | Comments and replies of a video with author, likes, reply count and flags | $0.40 per 1,000 comments |
| [Xiaohongshu (RedNote) Scraper](https://apify.com/datagleaner/xiaohongshu-rednote-scraper) | Note details, creator profiles with recent notes, and trending feeds | $3 per 1,000 notes or profiles |
| [TikTok Email Scraper](https://apify.com/datagleaner/tiktok-contacts) | Creator bio email, bio link, website email, socials, followers and likes | $0.007 per creator with an email |
| [Company Enrichment by Domain](https://apify.com/datagleaner/company-enrichment-by-domain) | Name, description, logo, official social profiles, email, phone, address and founding date per domain | $0.002 per enriched company |
| [Link in Bio Email Finder](https://apify.com/datagleaner/bio-link-email-finder) | A creator's email, phone and socials from Linktree, Taplink, AllMyLinks and similar pages | $0.004 per profile with an email |
| [AliExpress Product Scraper](https://apify.com/datagleaner/aliexpress-scraper) | Product search by keyword: title, price, discount, units sold, rating, images, delivery estimate | $2 per 1,000 products |

Each Actor also runs with no input, returning a small built-in example of at most five results, so an agent can see the output shape for a few cents at most.

## What an agent can ask

- "Find the contact email and phone for these 50 company domains."
- "Who are the CEO and founders of these 200 companies, with LinkedIn pages?"
- "Turn this list of company names into official websites, then find their emails."
- "List dentists in Austin with phone, website, email and the owner's name."
- "Find the emails of the top 100 YouTube channels about home espresso."
- "Pull the last 200 Weibo posts mentioning Xiaomi SU7 with their engagement."

## Files

- `server.json`: the entry for the [official MCP Registry](https://registry.modelcontextprotocol.io) (`io.github.datagleaner/data-gleaner-mcp`).
- `glama.json`: maintainer claim for [Glama](https://glama.ai/mcp/servers).
- `llms-install.md`: setup steps for agents such as Cline that install servers from a README.

## Support

Open an issue here, or use the Issues tab on any Actor's Apify Store page. Data Gleaner is an independent Apify Store developer; Apify runs the MCP server and the billing.

## License

MIT
