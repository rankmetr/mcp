---
name: robots-txt-ai-crawlers
description: Check and write robots.txt rules for AI crawlers (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, CCBot). Use when the user wants to allow or block AI bots, asks whether ChatGPT, Claude or Perplexity can access a site, edits robots.txt, or suspects that Cloudflare or a firewall blocks AI crawlers.
---

# robots.txt for AI crawlers

Finds out which AI crawlers a site lets in, and changes robots.txt to match what the owner wants.

## Two kinds of crawlers

| Purpose | User agents | Closing them means |
|---|---|---|
| AI search and live answers | OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User | Assistants may be unable to open the site and link to it |
| Model training | GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Meta-ExternalAgent | Pages are not used for training. Search is not affected |

Google AI Overviews and AI Mode use Googlebot. Google-Extended does not control them.

## Steps

1. Find out the goal. If the user did not say, assume "visible in AI answers" and ask about training only when the file has to change.
2. Run `check_robots` for the live domain. For a section of the site, pass `path`.
3. Compare two things in the answer: what robots.txt allows, and how the site answers the crawler. A firewall, CDN or bot protection can return 403 to a crawler that robots.txt allows. In that case editing robots.txt will not help: the setting is in the CDN or server.
4. If robots.txt is in the current project, edit it there. Look for the real source: a static file, a framework route (`app/robots.ts`, `robots.txt.ts`), a CMS plugin or a CDN setting that rewrites the file.
5. After deployment run the same check again.

## Rules that are easy to get wrong

- A crawler obeys only the most specific group that names it. If a group for GPTBot exists, the rules under `User-agent: *` no longer apply to GPTBot. Repeat the common `Disallow` lines in every named group.
- Several `User-agent` lines in a row share the rules below them.
- `Allow` and `Disallow` are resolved by the longest matching path, not by order.
- robots.txt is a request, not protection. Private content needs a login.

## Templates

Open to AI search, closed to training:

```
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: Claude-SearchBot
User-agent: Claude-User
User-agent: PerplexityBot
User-agent: Perplexity-User
Allow: /

User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Google-Extended
User-agent: Applebot-Extended
User-agent: CCBot
User-agent: Meta-ExternalAgent
Disallow: /
```

Open to all: remove the groups that close these crawlers. An extra `Allow: /` group is not required.

Keep the existing `Sitemap` line and rules for other crawlers.

## Calling the checks

Use the tools of the `rankmetr` MCP server (they may appear with a prefix, such as `mcp__rankmetr__check_robots`). They read public pages only and need no account or key.

If the tools are not connected, ask the user to connect the server, or call it over HTTP:

```bash
# Claude Code
claude mcp add --transport http rankmetr https://api.rankmetr.com/mcp

# any shell, no connection needed
curl -s https://api.rankmetr.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_robots","arguments":{"domain":"example.com"}}}'
```

The address of the page is sent to rankmetr.com, so do not pass private or staging addresses. If the service does not answer, say so and check by hand what you can.
