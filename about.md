---
title: About
description: Editorial scope, technical architecture, feeds, and publishing standards behind Example Blog.
summary: Example Blog is a fictional editorial publication demonstrating plain-Markdown essays, strict CSP compliance, IndieWeb microformats, and machine-readable discovery on static hosting.
sources:
  - "W3C Content Security Policy Level 3"
  - "JSON Feed Version 1.1 specification"
  - "RFC 9116 security.txt specification"
---
# About

Example Blog publishes long-form technical essays, notes, and occasional dispatches written directly in plain GitHub Flavored Markdown. Every article, feed, and metadata endpoint builds deterministically into static files with no database, no server-side session state, and no client framework required to read the text.

> [!NOTE]
> Example Blog is a neutral demonstration publication. Posts, author profiles, and dispatches illustrate editorial structure and publishing standards rather than real-world news events.

## Editorial principles

1. **Plain text first.** Essays live as versioned Markdown files with explicit YAML front matter (`title`, `description`, `author`, `date`, `tags`, and optional `summary` and `sources`).
2. **Verify before publish.** Every change runs automated checks for strict Content Security Policy rules, nested schema.org JSON-LD validity, Markdown twin parity, and `.well-known` metadata.
3. **Reader ergonomics.** Long essays include reading-time estimates, clean print stylesheets, keyboard command-palette search, and link previews without popups or tracking pixels.
4. **Open syndication.** Readers can subscribe with RSS or JSON Feed, browse every essay by year in the [archive](/archive/), or inspect the author profile for [Alex Kim](/authors/alex/).

## Publishing standards

| Capability | Endpoint or setting |
|---|---|
| RSS 2.0 feed | `/feed.xml` |
| JSON Feed 1.1 | `/feed.json` |
| Search index | `/search.json` and keyboard command palette |
| Sitemap | `/sitemap.xml` via `jekyll-sitemap` |
| Crawler directives | `/robots.txt` with `Content-Signal` |
| Security disclosure | `/.well-known/security.txt` (RFC 9116) |
| TDM reservation | `/.well-known/tdmrep.json` |
| LLM discovery | `/llms.txt` and `/llms-full.txt` |

## Continue reading

Start with [Hello, blog](/notes/2026/10/20/hello-blog/) for an overview of the four-stage publishing pipeline, or jump directly to the technical essays on [strict CSP](/notes/2026/11/04/strict-csp-for-static-blogs/) and [machine-readable feeds](/notes/2026/11/18/machine-readable-feeds-and-twins/).
