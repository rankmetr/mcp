# Rankmetr: AI visibility and SEO checks

Ask Claude about any public website and get a live check instead of an answer from memory. The plugin adds the Rankmetr MCP server with nine read-only tools and four skills. It is free and needs no account or API key.

## Install

```
/plugin install rankmetr --marketplace rankmetr/mcp
```

## Skills

| Skill | When it helps |
|---|---|
| `ai-visibility-check` | Can ChatGPT, Claude, Gemini and Perplexity open, read and cite the site, and what to fix |
| `robots-txt-ai-crawlers` | Allow or block GPTBot, ClaudeBot, PerplexityBot and other AI crawlers, and find a firewall that blocks them |
| `seo-page-audit` | Title, headings, canonical, indexing, hreflang and broken links of a live page, fixed in your code |
| `schema-markup-check` | Errors and missing properties in schema.org JSON-LD |

## Try it

- Can ChatGPT and Claude read my homepage? Fix what blocks them.
- Block AI training crawlers in robots.txt, but stay visible in AI search.
- Audit this page before we publish it and list only what I need to change.
- Which dental clinics in Tbilisi do AI assistants name most often?

## What it connects to

One remote MCP server, `https://api.rankmetr.com/mcp`, run by Rankmetr. It receives the website address, or the niche and city, that Claude passes to a tool. It does not receive your conversation or your files. The plugin has no hooks and runs no scripts on your computer. [Privacy policy](https://rankmetr.com/privacy).

New checks are limited to 100 a day from one network. Results describe one page or one domain, not the whole site.

## Support

[hello@rankmetr.com](mailto:hello@rankmetr.com), [setup guide](https://rankmetr.com/mcp), [source](https://github.com/rankmetr/mcp).
