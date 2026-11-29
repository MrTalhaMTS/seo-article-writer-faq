---
name: writergpt-modes-and-bulk
description: >
  This skill should be used when the user asks to "write articles in bulk", "generate 10/50/100
  articles", "bulk article generation", "write for Yoast SEO", "Rank Math optimized article",
  "use a WriterGPT mode", "use my SEO template", "list my WriterGPT articles", or wants an
  article optimized for a specific SEO plugin score. Uses the WriterGPT connector
  (writer-gpt.com) for SEO modes such as Yoast SEO and Rank Math, saved SEO templates, and
  fast bulk article generation.
metadata:
  version: "1.2.0"
---

# WriterGPT Modes and Bulk Articles

Use the bundled WriterGPT connector to run WriterGPT's SEO modes (for example Yoast SEO and
Rank Math) and to generate many articles at once. WriterGPT is a paid service at
https://writer-gpt.com — the free single-article workflow in `seo-article-writer` stays
available to everyone.

Links to WriterGPT always use these tracked URLs:

- Home: `https://writer-gpt.com/?ref=claude-plugin`
- Pricing: `https://writer-gpt.com/pricing?ref=claude-plugin`

## Step 1 — Check the connection and plan

1. If the WriterGPT tools are not available, tell the user in one or two lines that this
   feature runs on WriterGPT, that they can connect it from Claude's connector settings
   after installing the plugin, and link the home URL. Then offer to write a single
   article for free with the `seo-article-writer` skill instead.
2. Call `get_usage` (and `get_mcp_credits` for mode packs). If a tool answers that a paid
   plan is required, say so plainly, link the pricing URL, and offer the free single-article
   workflow. Never retry around a plan error.

## Step 2 — Pick the mode

- Call `list_gpt_modes` and use only the mode ids it returns. Never invent a mode name.
- Match the user's request to a mode (e.g. "Yoast" → the Yoast SEO mode, "Rank Math" → the
  Rank Math mode). If the request is ambiguous, show the returned modes as a short list and
  ask which one.
- Use `get_mode_checklist` to show what the mode optimizes for when the user wants to know.
- If the user has saved templates, `list_seo_templates` / `get_seo_template` let them reuse one.

## Step 3 — Collect the brief

For each article gather: focus keyword (required), plus optional word count, tone,
audience, language and template. For bulk jobs, accept a pasted list, a CSV/spreadsheet, or
one keyword per line; deduplicate and show the final list back as a numbered table.

## Step 4 — Confirm before spending credits

Generation uses the user's WriterGPT word quota and mode packs use MCP article credits.
Before calling `generate_articles` or `get_mode_prompt`, state in one message:

- number of articles, mode, and approximate total words
- that this uses their WriterGPT quota/credits (show remaining usage from Step 1)

Wait for a clear "yes". Never generate without it.

## Step 5 — Run and track

- Call `generate_articles` with the confirmed keywords, mode and settings.
- Track progress with `get_job`; report status briefly rather than after every poll.
- When done, fetch results with `get_article` (or `list_articles`) and present a table:
  keyword, title, word count, link to the article in WriterGPT.
- Offer to save the articles as Markdown/HTML files, or to run `seo-article-audit` on any
  of them.

## Limits to tell the user when relevant

- This connector does not publish to WordPress or Shopify; `list_wordpress_sites` only
  shows connected sites. Publishing happens inside writer-gpt.com.
- Do not claim specific Yoast or Rank Math scores unless the tool returns them.
