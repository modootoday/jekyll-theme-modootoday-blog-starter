---
title: Designing for print and focused reading
date: 2026-12-03
author: alex
categories: [notes]
tags: [typography, print, accessibility]
description: "Practical lessons on line measure, print stylesheets, reading-time cues, and low-clutter navigation for long-form technical writing."
summary: Good editorial design treats web screens and printed paper as first-class reading surfaces, relying on restrained typography, predictable hierarchy, and unobtrusive navigation aids.
sources:
  - "W3C CSS Paged Media Module Level 3"
  - "WCAG 2.2 Web Content Accessibility Guidelines"
---
# Designing for print and focused reading

Long-form engineering essays ask for sustained attention. Visual flourishes that impress on a landing page—full-bleed animations, sticky banners, or competing sidebars—quickly become friction around the fourth paragraph of a technical argument. An editorial preset aims for the opposite: quiet structure that gets out of the way.

## Ergonomics on screen

Reading comfort starts with three modest proportions:

1. **Measure.** Keep prose lines around 60 to 75 characters so the eye tracks back to the next line without losing its place.
2. **Hierarchy.** Distinguish headings, body paragraphs, blockquotes, and code fences with consistent vertical rhythm rather than decorative boxes.
3. **Orientation.** Reading-time cues, series navigation, and previous/next essay links tell readers where they are without demanding attention.

## Treating print as a real target

Enabling `print: true` ensures essays print cleanly onto A4 or Letter paper or save neatly to PDF. Navigation bars, search dialogs, and interactive buttons disappear from printed output, while headings avoid stranding at the bottom of a page and external links stay legible.

> [!NOTE]
> Even readers who never touch a physical printer benefit from print rules—PDF archiving, offline annotation, and browser reader modes all reuse the same structural discipline.

## Keyboard navigation and previews

Focused reading pairs well with fast lookup. Two subtle additions help readers move across the site without losing context:

- **Command palette search (`search.palette: true`).** Press a shortcut to jump straight to any essay, heading, or archive entry inside a native modal dialog.
- **Link previews (`link_preview: true`).** Hovering or focusing an internal link surfaces the target title and summary before navigating away from the current paragraph.

## Accessibility pays off twice

Semantic HTML, descriptive image `alt` attributes, explicit `width` and `height` dimensions to prevent layout shift, and high-contrast text tokens help screen-reader users first—and simultaneously make the site faster, calmer, and easier to read on dim displays.

Explore the full list of published essays in the [archive](/archive/) or visit [about](/about/) to review the site's publishing standards.
