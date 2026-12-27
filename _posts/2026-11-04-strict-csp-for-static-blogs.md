---
title: Strict CSP for static blogs
date: 2026-11-04
author: alex
categories: [notes]
tags: [security, csp, static-sites]
description: "How to run a modern static blog under strict Content Security Policy rules without inline scripts or fragile third-party embeds."
summary: Strict CSP removes inline script execution and unverified third-party origins from static blogs, shifting interactive features like search and navigation to small, auditable modules.
sources:
  - "W3C Content Security Policy Level 3"
  - "MDN Web Docs: Content-Security-Policy header"
  - "W3C Subresource Integrity specification"
---
# Strict CSP for static blogs

Many static sites claim to be secure simply because they lack a backend database. Yet a single careless analytics snippet, inline event handler, or unpinned third-party stylesheet can reopen the exact cross-site scripting surface a static generator tried to avoid. Enabling `csp: strict` forces every page to earn its script and asset permissions explicitly.

## What strict mode forbids

Under a strict policy, the browser rejects the shortcuts that routinely creep into blog templates:

- **Inline script execution** and `javascript:` URLs.
- **String-to-code sinks** such as `eval()`, `new Function()`, and unsafe `innerHTML` assignments.
- **Unverified external scripts** that omit Subresource Integrity hashes.
- **Mixed `http://` assets** loaded inside HTTPS pages.

When a blog treats these constraints as build-time rules rather than post-launch wishes, regressions fail CI before they ever reach readers.

## Keeping interactive UX intact

Strict security does not mean giving up useful features. On this site, the keyboard command palette (`search.palette: true`), reading-time indicator, link previews, and print stylesheet all operate without inline JavaScript or third-party trackers.

> [!TIP]
> Prefer native browser primitives such as `<dialog>` for command palettes and declarative `<meta>` tags for social cards and color schemes. Native elements require less code and avoid DOM injection patterns entirely.

## Practical checklist for blog owners

| Check | Why it matters |
|---|---|
| Local `og_image` asset | Avoids external image fetches and guarantees `1200x630` dimensions |
| `.well-known/security.txt` | Gives researchers a clear, RFC 9116 disclosure channel |
| Clean SVG diagrams | Inline-free, script-free diagrams keep strict CSP intact |
| Automated CI verification | Catches mixed URLs and unsafe DOM sinks on every pull request |

## Deploying CSP headers at the edge

Static hosts such as GitHub Pages do not let a repository set arbitrary HTTP response headers directly. Enabling `csp: strict` emits a compatible `<meta>` policy and guarantees the markup stays clean; if you front the site with a CDN or reverse proxy, mirror the same directives in HTTP response headers so framing protections (`frame-ancestors`) apply as well.

Continue reading with [Machine-readable feeds and Markdown twins](/notes/2026/11/18/machine-readable-feeds-and-twins/) or browse the full [archive](/archive/).
