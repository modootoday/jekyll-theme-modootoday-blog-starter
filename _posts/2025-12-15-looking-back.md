---
title: Looking back on the year
date: 2025-12-15
author: alex
categories: [notes]
tags: [year-in-review, markdown]
description: "A look back at migrating every page and essay on this blog from database templates to plain Markdown files."
summary: Moving every post into versioned plain Markdown reduced maintenance work, simplified archival backups, and prepared the site for automated security and schema checks.
sources:
  - "GitHub Flavored Markdown specification"
  - "CommonMark 0.31 specification"
---
# Looking back on the year

This year we moved every page of the blog to plain Markdown files. What began as an experiment to reduce template friction ended up reshaping how we draft, review, and archive writing.

## Why move away from dynamic templates

Dynamic publishing platforms solve collaboration and draft previews well, yet most personal blogs and engineering journals spend far more time being read than edited. Keeping posts in a database meant migrations, plugin upgrades, and export scripts whenever we wanted to verify a decade-old essay.

Storing articles as plain text under `_posts/` changed the maintenance profile immediately:

- **Readable without tooling.** Any text editor, diff viewer, or terminal can inspect a draft or compare two revisions.
- **Clean attribution.** Front matter records `author`, `date`, `categories`, `tags`, and `description` right next to the prose.
- **Predictable URLs.** Permalink rules stay explicit so links published years ago keep resolving without redirect spreadsheets.

## Lessons from the migration

The hardest part was not converting prose; it was auditing metadata. Older posts often lacked descriptions, explicit image dimensions, or consistent dates. Normalizing those fields took longer than exporting the bodies, and it revealed how much quality lives in small structural details.

We also dropped third-party comment widgets and analytics snippets that injected external scripts. The result felt noticeably calmer on slow connections and mobile devices.

## What comes next

Next year the new essays start here—covering strict Content Security Policy on static hosts, dual RSS and JSON Feed publishing, print-friendly typography, and validated JSON-LD structured data. Browse everything chronologically in the [archive](/archive/) or read the next post in the series, [Hello, blog](/notes/2026/10/20/hello-blog/).
