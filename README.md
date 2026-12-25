# Data Gleaner MCP server

[![Data Gleaner MCP connector](https://glama.ai/mcp/connectors/io.github.datagleaner/data-gleaner-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.datagleaner/data-gleaner-mcp)

Setup guide with install steps for Claude Code, Claude, Cursor and VS Code: [Data Gleaner MCP server guide](https://keencrest-guides.web.app/data-gleaner-mcp-server.html).

Six web data tools for AI agents, served as one remote MCP server, led by Company Contact Details & Website Email Finder ($5 per 1,000 sites with an email). Company contacts: website emails, team pages and decision makers, company enrichment by domain, company name to official website. Also a budget email extractor and website screenshots or PDFs. You pay per result returned, nothing to install and nothing to host.

The tools are [Data Gleaner](https://apify.com/datagleaner) Actors on Apify, served through Apify's official hosted MCP server at `mcp.apify.com`. This repository holds the connection configs and the registry metadata; there is no code to run.

## How clients see the tools

Apify's server sets each tool's name, title and safety hints; Data Gleaner cannot change them. Every Data Gleaner tool is marked `readOnlyHint: false`, `destructiveHint: true` and `openWorldHint: true`, because a call starts a paid run in your Apify account. Most clients therefore ask before each run. The tools read public web pages and store results in your Apify account. They do not change the websites they read.

The per-Actor tools have no spending limit in their input. To cap a run, add `call-actor` to the `tools` list and set `callOptions.maxTotalChargeUsd`.

## Connect

One URL exposes only the Data Gleaner tools:

```
https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-enrichment-by-domain,datagleaner/company-domain-finder,datagleaner/website-screenshot-pdf,datagleaner/cheap-website-email-extractor
```

Two ways to sign in:

- **OAuth (recommended).** Paste the URL alone. Your client opens an Apify sign-in on first use; a free Apify account works.
- **API token.** Send the header `Authorization: Bearer <APIFY_TOKEN>`, with a token from [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).

Runs are billed to your own Apify account at the prices below. Apify's free plan includes monthly usage credit, which covers a first test.

Want only one tool? Keep just that Actor in the `tools=` list, for example `https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper`.

### Claude Code

```bash
claude mcp add --transport http data-gleaner "https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-enrichment-by-domain,datagleaner/company-domain-finder,datagleaner/website-screenshot-pdf,datagleaner/cheap-website-email-extractor"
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
        "https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-enrichment-by-domain,datagleaner/company-domain-finder,datagleaner/website-screenshot-pdf,datagleaner/cheap-website-email-extractor",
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
      "url": "https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-enrichment-by-domain,datagleaner/company-domain-finder,datagleaner/website-screenshot-pdf,datagleaner/cheap-website-email-extractor"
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
      "url": "https://mcp.apify.com/?tools=datagleaner/website-contact-details-scraper,datagleaner/team-page-contacts,datagleaner/company-enrichment-by-domain,datagleaner/company-domain-finder,datagleaner/website-screenshot-pdf,datagleaner/cheap-website-email-extractor",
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

Each Actor is one tool, named like `datagleaner--website-contact-details-scraper`. Apify's server also adds its helper tools for reading results (`get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, `abort-actor-run`). None of them needs a login to the target site, and all charge only for results returned.

| Tool (Actor) | What it returns | Price |
| --- | --- | --- |
| [Company Contact Details & Website Email Finder](https://apify.com/datagleaner/website-contact-details-scraper) | Emails, E.164 phone numbers, social profiles, contact forms and addresses from company websites, each with its source page | $5 per 1,000 websites where an email is found; every other site is free |
| [Company Executives & Decision Makers](https://apify.com/datagleaner/team-page-contacts) | Named people from a company's own team, about and leadership pages, with title, seniority, LinkedIn and published email; never guesses emails. Never for German, Austrian, Swiss or Liechtenstein sites, and never from a legal notice | $0.004 per person |
| [Company Enrichment by Domain](https://apify.com/datagleaner/company-enrichment-by-domain) | Name, description, logo, official social profiles, email, phone, address and founding date per domain | $0.002 per enriched company |
| [Company Domain Finder](https://apify.com/datagleaner/company-domain-finder) | Company name (plus optional country or city) to official website and domain, with confidence score, method, logo URL and LinkedIn company page; each site checked on its own home page | $0.001 per company found ($1.00 per 1,000); names not found are free |
| [Cheap Website Email Extractor](https://apify.com/datagleaner/cheap-website-email-extractor) | One role inbox (info@, sales@) per website, from its homepage or one contact page | From $0.60 per 1,000 websites with an email ($0.90 on the Free plan); every other site is free |
| [Website Screenshot & PDF](https://apify.com/datagleaner/website-screenshot-pdf) | A public web page as a PNG or JPEG screenshot or a PDF, with a link to the file (it may need your Apify token) | $0.003 per page captured, less on higher Apify plans; failed pages are free |

Each Actor also runs with no input, returning a small built-in example of at most five results, so an agent can see the output shape for a few cents at most.

## What an agent can ask

- "Find the contact email and phone for these 50 company domains."
- "Who are the CEO and founders of these 200 companies, with LinkedIn pages?"
- "Turn this list of company names into official websites, then find their emails."
- "Save a full-page screenshot of each of these 20 landing pages."

## Files

- `server.json`: the entry for the [official MCP Registry](https://registry.modelcontextprotocol.io) (`io.github.datagleaner/data-gleaner-mcp`).
- `glama.json`: maintainer claim for [Glama](https://glama.ai/mcp/servers).
- `llms-install.md`: setup steps for agents such as Cline that install servers from a README.

## Support

Open an issue here, or use the Issues tab on any Actor's Apify Store page. Data Gleaner is an independent Apify Store developer; Apify runs the MCP server and the billing.

## License

MIT
