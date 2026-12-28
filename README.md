# Rankmetr MCP server

Check any website for AI visibility and SEO from Claude, ChatGPT, Cursor, VS Code or your own agent. Nine read-only tools, no account, no API key.

```
https://api.rankmetr.com/mcp
```

Transport: Streamable HTTP. Authentication: none. Page with step-by-step setup: [rankmetr.com/mcp](https://rankmetr.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=mcp).

## What it looks like

![Rankmetr MCP page: AI ranking of dental clinics in Tbilisi returned by get_ai_ranking](docs/mcp-ai-ranking.png)

> **You:** Does nytimes.com let AI search crawlers in?

```
Check robots.txt for AI crawlers: https://nytimes.com/
Result: problems found (incomplete: some checks gave no definite answer or cover only part of the page).

- [OK] robots.txt file: The file exists and was read.
- [PROBLEM] robots.txt rules for AI crawlers: Closed to AI search crawlers: OAI-SearchBot,
  ChatGPT-User, PerplexityBot, Claude-SearchBot. Also closed to model training crawlers:
  GPTBot, ClaudeBot, Google-Extended.
  Fix: Remove the Disallow rules for these crawlers in robots.txt or add Allow for them.
```

Part of a real answer from 28 December 2026.

## Connect

**Claude (web, desktop, mobile).** Open [Connectors](https://claude.ai/customize/connectors), press Add, then Add custom connector, paste the address, keep "No sign-in".

**Claude Code**

```bash
claude mcp add --transport http rankmetr https://api.rankmetr.com/mcp
```

Or install the plugin, which adds the server and four skills:

```bash
claude plugin marketplace add rankmetr/mcp
claude plugin install rankmetr@rankmetr
```

**Codex**

```bash
codex mcp add rankmetr --url https://api.rankmetr.com/mcp
```

Or add this repository as a plugin marketplace: `codex plugin marketplace add rankmetr/mcp`.

**Cursor.** Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rankmetr": { "url": "https://api.rankmetr.com/mcp" }
  }
}
```

**VS Code.** Run `Chat: Open Customizations`, choose MCP Servers, Add Server, HTTP, paste the address.

**ChatGPT.** Open [Plugins](https://chatgpt.com/plugins), press plus, Add custom MCP server, paste the address, no authentication. Availability depends on your plan and workspace settings.

**Your own agent (TypeScript)**

```ts
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

const client = new Client({ name: 'my-agent', version: '1.0.0' });
await client.connect(new StreamableHTTPClientTransport(new URL('https://api.rankmetr.com/mcp')));

const result = await client.callTool({
  name: 'check_ai_readiness',
  arguments: { url: 'https://example.com/' },
});
console.log(result.structuredContent);
```

## Tools

| Tool | Arguments | What it returns |
|---|---|---|
| `check_ai_readiness` | `url` | Whether AI assistants can open and read the page: crawler access, text without JavaScript, markup, title, indexing |
| `check_robots` | `domain`, `path` (optional) | What robots.txt allows to Googlebot and to AI search and training crawlers, and how the site responds to them |
| `audit_page` | `url` | On-page SEO: title, description, headings, canonical, hreflang, images, structured data |
| `validate_schema` | `url` | JSON-LD errors and properties required for Google rich results |
| `check_links` | `url` | Broken links, server errors and redirects on one page |
| `get_domain_authority` | `domain` | Rankmetr score from 0 to 100 based on Common Crawl, and the place in the Tranco list |
| `detect_technology` | `domain` | CMS, frameworks, hosting, analytics and ad tags |
| `get_ai_ranking` | `niche`, `city`, `language` (optional) | Companies that ChatGPT, Gemini, Perplexity and Google AI name most often for a local niche |
| `list_ai_rankings` | `niche`, `city`, `language` (all optional) | Published rankings |

Every tool is read-only. Results come as text and as `structuredContent` with an output schema.

A check has four states: `ok`, `warn`, `fail` and `unknown`. `unknown` means the website gave no definite answer, for example because of bot protection. It is not a problem found on the site.

## Skills

The skills work in Claude Code, Codex, Cursor and other agents that read `SKILL.md`. Install only the skills with `npx skills add rankmetr/mcp`.

| Skill | What it does |
|---|---|
| [`ai-visibility-check`](plugins/rankmetr/skills/ai-visibility-check/SKILL.md) | Whether AI assistants can open, read and cite a website, and what to fix |
| [`robots-txt-ai-crawlers`](plugins/rankmetr/skills/robots-txt-ai-crawlers/SKILL.md) | Rules for GPTBot, ClaudeBot, PerplexityBot and other AI crawlers, with templates |
| [`seo-page-audit`](plugins/rankmetr/skills/seo-page-audit/SKILL.md) | On-page SEO of a live page, fixed in your code |
| [`schema-markup-check`](plugins/rankmetr/skills/schema-markup-check/SKILL.md) | Errors and gaps in schema.org JSON-LD |

## Prompts to try

- Can ChatGPT and Claude read my homepage? Fix what blocks them.
- Compare robots.txt rules for AI crawlers on our site and these three competitors.
- Audit this page before we publish it and list only what I need to change.
- Which dental clinics in Tbilisi do AI assistants name most often?
- What is this website built with?

## Call it without an MCP client

The server keeps no sessions, so one POST is enough:

```bash
curl -s https://api.rankmetr.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_robots","arguments":{"domain":"example.com"}}}'
```

Machine-readable description: [server card](https://api.rankmetr.com/mcp/server-card), [AI catalog](https://rankmetr.com/.well-known/ai-catalog.json). In the official MCP Registry the server is `com.rankmetr/ai-visibility-seo-audit`.

## Limits

| Limit | Value |
|---|---|
| New checks from one network | 100 a day |
| Checks of one website with one tool | 30 a day |
| Repeat of a recent check | from the saved result, not counted |

There is also a shared daily limit for all users. Limits reset at 00:00 UTC. AI assistants that call us from shared provider addresses have a higher limit.

## Data

We receive the website address, or the niche and city, that your assistant passes to a tool. We do not receive your conversation. Check results are kept for up to a day, daily call counts with a one-way hash of the network address for up to 120 days. [Privacy policy](https://rankmetr.com/privacy).

AI rankings show how often assistants name a company in answers to a fixed set of questions. They are not a rating of quality. [Method](https://rankmetr.com/ai-rankings/methodology).

## Support

[hello@rankmetr.com](mailto:hello@rankmetr.com) or an issue in this repository.

The skill, configuration files and documentation here are under the MIT license. The server itself is a hosted service, its code is not in this repository.
