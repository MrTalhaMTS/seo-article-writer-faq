# SEO Article Writer with FAQ

Write search-optimized articles with FAQ sections — and audit existing ones.

## Powered by MrGPTs

The plugin connects to [MrGPTs](https://mrgpts.com) and writes with the GPT
[Fully SEO Optimized Article including FAQ's](https://mrgpts.com/gpts/fully-seo-optimized-article-including-faqs):
an outline table of 15+ headings, then a long-form article with an SEO title, meta
description, H1–H6 headings, at least six FAQs and a conclusion.

- The first time you use it, Claude asks you to sign in to MrGPTs. A free account works.
- Each part of an article uses one message from your MrGPTs plan; long articles arrive in parts.
- Every article is also saved to your MrGPTs chat history, so you can continue it on the site.
- Not connected? The plugin falls back to its built-in writer below.

You can also add the connection without the plugin: in Claude, go to **Settings → Connectors →
Add custom connector** and enter `https://mrgpts.com/mcp`. In Claude Code:
`claude mcp add --transport http mrgpts https://mrgpts.com/mcp`.

## Skills

### seo-article-writer
Give it a focus keyword (plus optional audience, length, tone, website). With MrGPTs connected,
the GPT writes the article. Without it, the built-in writer will:

1. Research the live search results (top pages, People Also Ask, related searches)
2. Build an intent-matched outline that covers content gaps
3. Write a 1,500–2,000 word article (default) following an on-page SEO checklist
4. Add a 6–8 question FAQ section written for featured snippets and voice search
5. Deliver:
   - SEO summary (meta title, meta description, slug, keywords, intent, word count)
   - Article in Markdown and HTML
   - FAQPage JSON-LD schema
   - Internal and external link suggestions
   - A 20-point pre-publish SEO scorecard

Example prompts:
- "Write an SEO article for 'best budget laptops for students'"
- "Write a 2,500-word SEO blog post with FAQ on 'how to start a podcast' for my site example.com"

### seo-article-audit
Paste an article, share a file, or give a URL. It scores the article out of 20, lists the
top 5 fixes with ready-to-paste text, identifies content gaps, and writes an FAQ section
with schema if one is missing. It can then produce an optimized rewrite.

Example prompts:
- "Audit this article for the keyword 'home workout plan'"
- "Why isn't https://example.com/blog/post ranking? Check its SEO"

### writergpt-modes-and-bulk — powered by [WriterGPT](https://writer-gpt.com/?ref=claude-plugin)
Connects to WriterGPT (`https://mcp.writer-gpt.com/mcp`) to write in SEO modes such as Yoast SEO
and Rank Math, reuse saved SEO templates, and generate articles in bulk with speed and accuracy.
Requires a paid WriterGPT plan — see [pricing](https://writer-gpt.com/pricing?ref=claude-plugin).
Claude always confirms before using your WriterGPT credits.

Example prompts:
- "Generate 20 Rank Math optimized articles from this keyword list"
- "Write a Yoast SEO mode article for 'best CRM for small business'"

## Notes
- Bulk articles and Yoast/Rank Math modes use the WriterGPT connection.
- Article writing uses the MrGPTs connection when available; the built-in writer and the audit
  use web search for research.
- Statistics are always sourced; the plugin never invents data or URLs.
- FAQ schema is valid structured data, but Google currently shows FAQ rich results mainly
  for authoritative government and health sites, so a rich result isn't guaranteed.

## Install

In Claude Code:

```
/plugin marketplace add MrTalhaMTS/seo-article-writer-faq
/plugin install seo-article-writer-faq@mrtalhamts-plugins
```

In Cowork: download this repo as a zip, rename it to `.plugin`, and open it in the Claude desktop app.

## License

MIT
