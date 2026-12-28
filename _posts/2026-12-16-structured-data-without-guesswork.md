---
title: Structured data without guesswork
date: 2026-12-16
author: alex
comments_url: https://bsky.app/profile/example.bsky.social/post/3l7example12345
categories: [notes]
tags: [schema, indieweb, metadata]
description: "Combining strict schema.org JSON-LD validation with IndieWeb microformats2 so every essay carries reliable author, date, and source metadata."
summary: Strict JSON-LD validation catches broken nested schema objects at build time, while IndieWeb microformats2 keeps semantic HTML classes usable directly inside the rendered page.
sources:
  - "schema.org BlogPosting and Person vocabulary"
  - "Microformats2 specification (h-entry and h-card)"
---
# Structured data without guesswork

Metadata has a habit of rotting silently. A page builds cleanly in HTML even if its JSON-LD block references a relative image path, drops an author object's required fields, or emits a malformed date string. Turning on `schema.strict: true` promotes those quiet mistakes into clear build errors.

## Strict JSON-LD at build time

Structured data exists so search engines, citation managers, and link previews can interpret an essay accurately without guessing from CSS class names. Validating nested objects catches subtle issues early:

- **Absolute canonical URLs** for page `@id`, author profiles, and social preview images.
- **Valid ISO 8601 timestamps** for publication and modification dates.
- **Complete author nodes** linked cleanly to `_data/authors.yml` entries such as [Alex Kim](/authors/alex/).
- **Consistent descriptions** matching the visible page summary and Open Graph metadata.

## Pairing JSON-LD with IndieWeb microformats2

JSON-LD lives inside a `<script type="application/ld+json">` block, separated from the prose. IndieWeb microformats2 (`h-entry` on essays and `h-card` on author profiles) annotates the visible HTML elements themselves.

```yaml
modootoday:
  schema:
    strict: true
  indieweb:
    enabled: true
    h_card: true
```

Keeping both enabled means classic IndieWeb tools and modern structured-data validators read identical facts—title, author, publication date, summary, and canonical permalink—without maintaining duplicate templates.

## Why source attribution belongs in front matter

Listing `summary:` and `sources:` directly in an essay's front matter creates a durable paper trail. Reviewers can audit references inside the same pull request diff that edits the text, and readers see what primary documents grounded the essay.

> [!TIP]
> Start small with metadata: populate `title`, `description`, `author`, `date`, and `tags` on every essay, then add `summary` and `sources` on technical guides and news dispatches.

Return to the [blog index](/) to browse all essays, or review how strict metadata fits into the broader pipeline in [Hello, blog](/notes/2026/10/20/hello-blog/).
