---
name: schema-markup-check
description: Validate schema.org JSON-LD on a live page and write missing structured data for Organization, LocalBusiness, Product, Article, FAQPage, BreadcrumbList, Event and WebSite. Use when the user asks about schema markup, structured data, JSON-LD, rich results or rich snippets, or wants to add or fix schema on a website.
---

# Schema markup check

Finds errors in JSON-LD on a live page and fixes or adds markup in the code.

## Steps

1. Run `validate_schema` on the public address of the page.
2. Fix syntax errors first: a block that does not parse is ignored as a whole.
3. Then add missing required properties, then the recommended ones for which the page has real data.
4. If there is no markup, pick the type from the content of the page:

| Page | Type |
|---|---|
| Homepage of a company | Organization, WebSite |
| Local business with an address | LocalBusiness or a more specific type, such as Dentist or Restaurant |
| Product page | Product with Offer |
| Article or news | Article, NewsArticle or BlogPosting |
| Inner pages | BreadcrumbList |
| Event page | Event |

5. After deployment run the check again. Google's own Rich Results Test shows whether the page can get a rich result.

## Rules

- Mark up only what visitors can see on the page. Never invent ratings, reviews, prices, addresses or dates: this breaks Google's guidelines and can lead to a manual action. Ask the user for missing facts.
- One `@id` for one entity, for example `https://example.com/#organization`, and reuse it on other pages.
- Dates in ISO 8601, prices as numbers with `priceCurrency`, full addresses in `url` and `image`.
- Put JSON-LD into the HTML that the server returns. Markup added by scripts may be missed by crawlers that do not run JavaScript.
- Google stopped showing FAQ rich results in May 2026. `FAQPage` can stay on a page that has questions and answers, but do not promise a rich result for it.

## Example

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://example.com/#organization",
  "name": "Example",
  "url": "https://example.com/",
  "logo": "https://example.com/logo.png",
  "sameAs": ["https://www.linkedin.com/company/example"]
}
```

## Calling the checks

Use the tools of the `rankmetr` MCP server (they may appear with a prefix, such as `mcp__rankmetr__validate_schema`). They read public pages only and need no account or key.

If the tools are not connected, ask the user to connect the server, or call it over HTTP:

```bash
# Claude Code
claude mcp add --transport http rankmetr https://api.rankmetr.com/mcp

# any shell, no connection needed
curl -s https://api.rankmetr.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"validate_schema","arguments":{"url":"https://example.com/"}}}'
```

The address of the page is sent to rankmetr.com, so do not pass private or staging addresses. If the service does not answer, say so and check by hand what you can.
