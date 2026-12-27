---
title: Machine-readable feeds and Markdown twins
date: 2026-11-18
author: alex
categories: [notes]
tags: [feeds, discovery, markdown]
description: "Why pairing RSS, JSON Feed, llms.txt, Content-Signal directives, and Markdown twins makes a blog resilient for both humans and software."
summary: Publishing clean feeds alongside Markdown twins, sitemaps, and explicit crawler signals lets feed readers, search engines, and AI assistants read canonical text without brittle scraping.
sources:
  - "JSON Feed Version 1.1 specification"
  - "RSS 2.0 specification"
  - "RFC 9309 Robots Exclusion Protocol"
---
# Machine-readable feeds and Markdown twins

For decades, syndication meant choosing between a human-facing HTML page and an XML feed. Today the range of automated readers is much wider: feed aggregators, search indexers, archival crawlers, accessibility readers, and language models all consume the same essays for different purposes.

## Dual syndication: RSS and JSON Feed

Keeping both `/feed.xml` and `/feed.json` costs almost nothing at build time and eliminates guesswork for subscribers:

- **RSS 2.0** remains the universal baseline supported by decades of desktop, mobile, and self-hosted readers.
- **JSON Feed 1.1** uses straightforward JSON structures that scripts, static dashboards, and modern reader apps parse without XML libraries.

Both formats derive from the same `_posts/` directory and respect the same `description`, `date`, and `author` metadata.

## Why Markdown twins matter

When an automated tool fetches an HTML page, it has to guess which elements are navigation, footer boilerplate, or actual prose. A Markdown twin placed beside every rendered HTML route strips away presentation noise and exposes the original headings, lists, code blocks, and links verbatim.

```text
/notes/2026/11/18/machine-readable-feeds-and-twins/index.html
/notes/2026/11/18/machine-readable-feeds-and-twins/index.md
```

Publishing both representations from the same build guarantees the twin never drifts out of sync with the rendered essay.

## Explicit discovery and crawler signals

Rather than leaving crawlers to infer permissions, this blog publishes small, explicit discovery files at predictable paths:

| File | Purpose |
|---|---|
| `/robots.txt` | Declares `Sitemap:` and `Content-Signal` preferences (`ai_train`, `search`, `ai_input`) |
| `/sitemap.xml` | Lists canonical public URLs via `jekyll-sitemap` |
| `/llms.txt` and `/llms-full.txt` | Compact index and full corpus for language model retrieval |
| `/.well-known/tdmrep.json` | Machine-readable text and data mining reservation policy |

> [!IMPORTANT]
> Make sure `_config.yml` includes `include: [.well-known]` and your Pages workflow uploads hidden files. Otherwise dot-prefixed metadata files silently disappear from the deployed artifact.

## Durable publishing means fewer assumptions

Standards evolve slowly on purpose. By expressing intent in plain files—RSS, JSON Feed, `robots.txt`, `sitemap.xml`, and clean Markdown—a publication remains readable long after any particular client or platform disappears. Read more about semantic validation in [Structured data without guesswork](/notes/2026/12/16/structured-data-without-guesswork/).
