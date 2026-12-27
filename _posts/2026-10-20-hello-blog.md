---
title: Hello, blog
date: 2026-10-20
image: {path: /assets/images/hello.webp, alt: "Rounded page tiles arranged like a magazine grid", width: 1024, height: 576}
author: alex
categories: [notes]
tags: [blog, workflow, markdown]
series: Getting started
description: "An introduction to this plain-Markdown blog, its four-stage publishing pipeline, bylines, reading time, and series links."
summary: Every post on Example Blog starts as a single plain-Markdown file and compiles through a verified four-stage pipeline into HTML, a Markdown twin, an RSS entry, and a JSON Feed item.
sources:
  - "Jekyll static site generator documentation"
  - "GitHub Pages Actions deployment documentation"
---
# Hello, blog

Posts get a byline, reading time, previous and next links, and related posts directly from the post layout. Behind that quiet reading surface sits a strict static build pipeline designed so every article stays legible, verifiable, and easy to archive years from now.

## One file, four publication formats

When you write a single file inside `_posts/`, the site generates four outputs together:

1. **Semantic HTML** with editorial typography, print stylesheets, and strict Content Security Policy defaults.
2. **A Markdown twin** served beside the HTML page so archival tools and language models can read clean text without scraping markup.
3. **Syndication entries** in both [RSS](/feed.xml) and [JSON Feed](/feed.json) with full descriptions and canonical URLs.
4. **Search and discovery metadata** covering `search.json`, `sitemap.xml`, `llms.txt`, and `llms-full.txt`.

![Four-stage plain-Markdown publishing pipeline showing Author, Build, Verify, and Publish stages]({{ '/assets/images/publishing-pipeline.svg' | relative_url }}){: width="880" height="310"}

## Front matter that pulls its weight

Instead of hiding metadata inside a separate CMS table, each essay carries a compact YAML header:

```yaml
---
title: Hello, blog
date: 2026-10-20
author: alex
categories: [notes]
tags: [blog, workflow, markdown]
series: Getting started
description: "An introduction to this plain-Markdown blog."
---
```

Keeping the schema small and consistent lets automated checks verify missing descriptions, broken author references, and invalid image dimensions before a single byte deploys.

## Where to go next

Read the author profile for [Alex Kim](/authors/alex/), explore every post grouped by year in the [archive](/archive/), or continue to the next essay in the series, [Storm warning for the weekend](/notes/2026/10/27/storm-warning/).
