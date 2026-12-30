# Unslopify: website audit skill and MCP server for Claude Code, Cursor and Codex

[![M8ven Score](https://m8ven.ai/badge/mcp/sagarmandakki-unslopify-skill-k8dwms?v=3939e8ecd3f7671dd43232fe021b1438)](https://m8ven.ai/mcp/sagarmandakki-unslopify-skill-k8dwms?s=readme)

Checks whether Google, ChatGPT, Claude and Perplexity can read your website, finds what makes it look AI-made, and fixes both in your code. Made for sites built with Lovable, Bolt, v0, Cursor and Claude Code. Free, no account, no API key.

It answers questions like:

- Why doesn't my site show up in ChatGPT or on Google?
- Does my robots.txt block AI search crawlers?
- Does my website look AI-generated?
- Did I ship a secret key to the browser?

## Install the skill

Claude Code, Cursor, Codex and other agents that read skills:

```bash
npx skills add sagarmandakki/unslopify-skill
```

Or copy the one file yourself:

```bash
mkdir -p ~/.claude/skills/unslopify && curl -fsSL https://unslopifythis.com/skill/SKILL.md -o ~/.claude/skills/unslopify/SKILL.md
```

Then say "unslopify my site" and review the diff.

## Add the MCP server

One tool, `scan_website`. Give it a public URL and it returns a score out of 100, each problem, and a fix prompt.

Claude Code:

```bash
claude mcp add --transport http unslopify https://unslopifythis.com/mcp
```

Cursor, in `.cursor/mcp.json`:

```json
{ "mcpServers": { "unslopify": { "url": "https://unslopifythis.com/mcp" } } }
```

## What it checks

| Check | Weight | Examples |
|---|---|---|
| Google can see it | 30% | Empty app shell, default title, noindex, missing sitemap |
| AI assistants can read it | 25% | robots.txt blocks on OAI-SearchBot, Claude-SearchBot, PerplexityBot or Bingbot; nosnippet |
| Looks AI-made | 15% | Inter, purple gradients, the stock shadcn theme, emoji icons |
| Reads AI-made | 15% | Stock words and phrases, em dash habit |
| Leaked keys | 15% | Secret keys in public JavaScript, Supabase tables that need Row Level Security |

It doesn't mark you down for blocking training crawlers such as GPTBot, or for having no llms.txt. [Why](https://unslopifythis.com/ai-visibility-audit/).

## Limits

- It reads one page at a time, from the HTML the server sends. It can't tell you whether an assistant will recommend you.
- The skill sends the URL you name to unslopifythis.com. It never sends your code. Reports are public to anyone with the link, and are deleted after 90 days.
- 15 new scans a day per network.
- The skill asks before large changes, such as adding prerendering.

## Links

[Scan in the browser](https://unslopifythis.com/) · [What ChatGPT recommended in six tests](https://unslopifythis.com/blog/how-to-get-recommended-by-chatgpt/) · [Our crawler](https://unslopifythis.com/bot/)

MIT license.
