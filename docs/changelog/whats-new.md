---
title: What's new
description: Latest features, improvements, and fixes in DocsLit releases.
tag: Changelog
date: 2026-12-02
readtime: 1 min read
---

# What's new

Changes that are not yet in a release. Each release line has its own page.

## Unreleased

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Performance">
**Faster pages:** presentational components (callouts, cards, steps and similar) render to HTML at build time and need no JavaScript; `"build": { "prerender": false }` turns this off. Assets get content-hashed names and a one-year cache rule, theme fonts are self-hosted, and search and the sidebar filter load on first use. A typical page now loads 50 KB of JavaScript instead of 57 KB. See [Asset caching](../deployment/static-hosting#asset-caching).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Deployment">
**Content Security Policy:** `"build": { "csp": true }` adds a hash-based `script-src` policy to every page. Pages no longer use inline event handlers, and Ctrl or Cmd-click on sidebar links now opens a new tab. See [Content Security Policy](../deployment/content-security-policy).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, CLI">
**Invalid frontmatter:** `validate` and `build` no longer crash on frontmatter that isn't valid YAML, and `lint` no longer passes it. All three report a `frontmatter-invalid` error with the line and a fix, such as quoting a value that contains `: `. See [Frontmatter](../writing-content/frontmatter#quote-values-that-contain-a-colon).
</wc-update>

## Releases

<wc-tiles cols="3">
<wc-tile icon="rocket" title="DocsLit 0.3" href="v0-3" description="Agent skills and discovery, zero-config projects, accessibility checks and faster pages."></wc-tile>
<wc-tile icon="layers" title="DocsLit 0.2" href="v0-2" description="The 0.2.0 to 0.2.2 releases."></wc-tile>
<wc-tile icon="sprout" title="DocsLit 0.1" href="v0-1" description="The first release to 0.1.11."></wc-tile>
</wc-tiles>
