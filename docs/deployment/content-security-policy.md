---
title: Content Security Policy
description: Add a strict, hash-based Content-Security-Policy to every page of a static DocsLit site with one setting.
tag: Deployment
readtime: 3 min read
---

# Content Security Policy

A Content Security Policy (CSP) tells the browser which scripts a page may run. A strict policy stops injected scripts from running, even if someone gets markup into a page. DocsLit pages carry no inline event handlers (`onclick=` and similar), so they can run under a strict policy without `'unsafe-inline'`.

## Turn it on

Set `build.csp` in `docslit.json` and build as usual:

```json title="docslit.json"
{
  "build": { "csp": true }
}
```

Each page gets a policy in a `<meta http-equiv="Content-Security-Policy">` tag, placed before any script:

```text
script-src 'self' 'sha256-…' 'sha256-…' https://cdn.jsdelivr.net/npm/mermaid@10.9.8/; object-src 'none'; base-uri 'self'
```

## What the policy allows

<wc-fields>
<wc-field name="'self'" type="source">
The site's own files: the app script, components, search and Lit, all served from your domain.
</wc-field>
<wc-field name="'sha256-…'" type="source">
One hash for each inline script on that page, such as the theme setup, the page id, the import map and analytics snippets. A script whose text changes no longer matches, so the browser refuses to run it.
</wc-field>
<wc-field name="External origins" type="source">
The origin of each external script the page links with `<script src>`, such as an analytics loader from your `analytics` settings.
</wc-field>
<wc-field name="Mermaid" type="source">
The pinned Mermaid build that `wc-mermaid` loads from jsDelivr. Only that version's folder is allowed, not the whole CDN.
</wc-field>
</wc-fields>

`object-src 'none'` blocks plugins and `base-uri 'self'` stops an injected `<base>` tag from redirecting relative URLs. Styles, images, fonts and network requests are not restricted, so the policy doesn't interfere with embeds, images or analytics beacons.

## Allow more script sources

Some third-party scripts load further scripts from another origin. PostHog, for example, loads its library from an assets domain. The policy can't see those from the page, so list them in `scriptSrc`:

```json title="docslit.json"
{
  "build": {
    "csp": { "scriptSrc": ["https://us-assets.i.posthog.com"] }
  }
}
```

If a script is blocked, the browser console names the source it wanted. Add that source to `scriptSrc` and rebuild.

## Your own scripts and handlers

Inline `<script>` blocks in your Markdown are hashed too, so they keep working. An `on…=` attribute in your Markdown is allowed by its hash with `'unsafe-hashes'`. Scripts that your page's JavaScript writes into the page at runtime are blocked: load them from a file on your site instead.

## Why a meta tag

Each page's inline scripts differ, so each page needs its own hash list. A `<meta>` policy travels with the page and works on any static host, including GitHub Pages, which can't set headers. A meta policy can't set `frame-ancestors` or reporting. If you need those, add them as a response header on your host. The browser applies both policies.

<wc-callout type="info" title="Static builds only">
`build.csp` applies to `docslit build`. Offline builds already use no inline event handlers and make no external requests. The dev server doesn't add a policy.
</wc-callout>

## Related

- [Static hosting](static-hosting) for deploy recipes and the files a build writes
- [Offline builds](offline-builds) for air-gapped and locked-down environments
