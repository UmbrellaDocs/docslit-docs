---
title: Why DocsLit
description: How DocsLit compares to React-based documentation tools like Docusaurus, Nextra, and Mintlify on bundle size, build speed, and authoring experience.
tag: Overview
readtime: 5 min read
---

<!-- docslit-lint-disable raw-html-block -->

# Why DocsLit

Most documentation tools are built on React. That means your docs site ships a JavaScript framework, hydrates static content the browser already rendered, and asks you to learn JSX just to add a callout. DocsLit takes a different approach: standard Markdown, native web components, and zero framework runtime.

## The numbers

These figures come from DocsLit 0.2.3 and from building this site, which has 66 pages.

<wc-tiles>
<wc-tile icon-name="package" title="57 KB per page" description="JavaScript a typical page loads, gzipped: Lit, the DocsLit core, the site shell and the components on the page."></wc-tile>
<wc-tile icon-name="zap" title="1.5 s build" description="A full build of this 66-page site on a laptop. No webpack, no Vite, no framework compiler."></wc-tile>
<wc-tile icon-name="blocks" title="67 components" description="Callouts, tabs, code blocks, an API playground, file trees and more, built in."></wc-tile>
<wc-tile icon="right-left" title="7 importers" description="Move from Mintlify, Fern, GitBook, MkDocs, Docusaurus, VitePress or Starlight with one command."></wc-tile>
</wc-tiles>

## Client-side JavaScript

This is the JavaScript your readers download. Less JavaScript means a faster Time to Interactive, better Lighthouse scores and lower mobile data costs.

| Framework | Client JS (gzipped) | React required | Hydration |
|---|---|---|---|
| DocsLit | 57 KB typical, 80 KB with every component | No | None |
| Nextra 4 | 106 KB | Yes (React 19) | Full page |
| Fumadocs | 161 KB | Yes (React 19) | Partial (RSC) |
| Docusaurus 3 | 250 to 400 KB | Yes (React 18) | Full page |
| Mintlify | More than 100 KB | Yes (Next.js) | Full page |

Figures for other tools are approximate and change with the version and the site.

### What a DocsLit page loads

A page loads only the component families it uses. The build adds a `modulepreload` link for each one, so the browser fetches them in parallel.

| File | What it does | Gzipped |
|---|---|---|
| `docslit-vendor/lit.js` | The Lit runtime, plus a 0.5 KB directive | 6.5 KB |
| `docslit-core.js` | Shared code for every component | 5.3 KB |
| `docslit-app.js` | The site shell: navigation, table of contents, theme and the search dialog | 19.3 KB |
| `docslit-c-<family>.js` | One file per component family, only when the page uses it | 1.7 to 10.5 KB each, 48.9 KB for all nine |
| `flexsearch.js` | The search engine, loaded the first time a reader searches | 17.4 KB |

The [Introduction](introduction) page uses five families and loads 57 KB. A page that used every family would load 80 KB. Every file is served from your own site. The one exception is Mermaid, which `wc-mermaid` loads from a CDN only on pages that have a diagram.

## Why the gap is so large

React-based documentation tools pay three costs that DocsLit avoids:

<wc-steps>
<wc-step title="Framework runtime">

React and ReactDOM add about 45 KB gzipped before your site adds a single word. A client-side router, state management and the framework's bootstrapping code come on top of that.

DocsLit ships Lit with your site in `docslit-vendor/` and loads it through an import map. Lit is 6 KB gzipped. There is no router library, no state management layer and no bootstrapping code.

</wc-step>
<wc-step title="Hydration cost">

With React server rendering, the server renders the page to HTML, then the browser downloads JavaScript to hydrate it: it rebuilds the virtual DOM, attaches event listeners and compares the result with what's already on screen. Headings, paragraphs and lists gain nothing from that work.

DocsLit produces plain HTML at build time. Web components upgrade themselves in place, with no virtual DOM and no diffing. Block components render only when they come near the viewport, so a long page doesn't pay for content the reader hasn't reached.

</wc-step>
<wc-step title="Build toolchain">

MDX compilation needs a dedicated pipeline: the MDX compiler, a bundler integration such as webpack or Vite, and a JSX runtime. A new Docusaurus project installs more than 1,000 npm packages.

DocsLit uses `unified`, `remark` and `rehype`, the same Markdown pipeline, but outputs plain HTML instead of JSX. The components ship prebuilt, and the build minifies them with `esbuild` when it's installed. DocsLit has 26 direct production dependencies and installs about 300 packages in total.

</wc-step>
</wc-steps>

## Build performance

<wc-columns cols="2">
<div>

### React-based tools

Each build runs a bundler (webpack, Rspack or Vite), a JavaScript compiler (Babel or SWC), the MDX compiler and React's server-side renderer. The output is a single-page app with code-split route bundles. Build time grows with the number of pages and the size of the bundle graph.

</div>
<div>

### DocsLit

DocsLit renders Markdown to HTML with `unified`, writes the files and is done. No bundler runs and no framework compiles. A full build of this site, 66 pages, takes about 1.5 seconds on a laptop.

`docslit build --incremental` reuses unchanged pages and assets. The output is one HTML file per page, a stylesheet, the component modules and a search index, so any static host can serve it without a Node.js server.

</div>
</wc-columns>

## Built for AI agents

Docs are now written and read by AI tools as often as by people. Many docs frameworks treat that as an add-on. DocsLit treats it as a design goal, so its agent features are part of the CLI and work offline:

| Capability | What DocsLit provides |
|---|---|
| Learn the component set | `docslit components --json` and `docslit schema` print attributes, allowed values, nesting and examples from the same manifest the validators use |
| Write pages | `docslit new --json`, or the `create_page` tool in the MCP server |
| Check the result | `docslit validate --format json` and `docslit lint --format json` return stable issue codes with a line number and a suggested fix |
| Check markup before writing | The `check_markup` MCP tool flags unknown tags, bad attribute values and wrong nesting |
| Set up any AI tool | `docslit agents init` writes `AGENTS.md`, Claude Code skills, Cursor, Copilot, Windsurf, Codex and Gemini files, and MCP config |
| Read published docs | `llms.txt`, `.md` URLs, `Accept: text/markdown`, `agent.json` and an MCP server, hosted for you on DocsLit Cloud |

The whole toolchain is open source. DocsLit does not call a language model and does not send your content anywhere. Start with [Built for AI agents](../ai-and-agents/overview).

## What you don't need

| Concept | React tools | DocsLit |
|---|---|---|
| JSX / MDX | Required for any component | Standard Markdown + HTML tags |
| Import statements | Every page needs component imports | None. Components are available on every page |
| Webpack / Vite config | Often customized for plugins | No bundler at all |
| A large node_modules folder | React, webpack, Babel, MDX and their dependencies | 26 direct dependencies, about 300 packages in total |
| React knowledge | Needed for custom components | Standard web components (Lit or vanilla) |
| Hydration debugging | Common source of SSR/client mismatches | No hydration to debug |

## What you get for free

Features that require plugins, configuration, or paid tiers on other platforms are built into every DocsLit site:

<wc-accordion-group>
<wc-accordion title="AI agent discovery">

Every static build generates `llms.txt`, `llms-full.txt`, `sitemap.md`, a `.md` file for every page, `.well-known/agent.json` and a standalone MCP server (`mcp-server.js`). No plugin, no configuration, no third-party service. See [How agents read your site](../ai-and-agents/reading-agents).

</wc-accordion>
<wc-accordion title="Full-text search">

A search index is generated at build time and loaded client-side. No Algolia account, no DocSearch application, no external API calls.

</wc-accordion>
<wc-accordion title="Content negotiation">

Request any page with `Accept: text/markdown` and get raw Markdown back. APIs and AI agents can consume your docs as structured content without scraping HTML.

</wc-accordion>
<wc-accordion title="Offline builds">

Run `docslit build --offline` to produce a self-contained site with lazy-loaded pages. Works without a server, from a `file://` URL, or on an air-gapped network. No external requests and no inline event handlers, so it suits locked-down environments.

</wc-accordion>
<wc-accordion title="One-command migration">

`docslit import` auto-detects and converts Mintlify, Fern, GitBook, MkDocs, Docusaurus, VitePress and Starlight projects: pages, components, code blocks, navigation, branding and redirects, with a `MIGRATION.md` report for everything that needs a human. Other Markdown or MDX folders import with an automatic sidebar. See [Migrate from Mintlify](../migration/from-mintlify).

</wc-accordion>
</wc-accordion-group>

## The authoring experience

With React-based tools, adding a callout to a documentation page looks like this:

```jsx title="React / MDX"
import { Callout } from '@/components/Callout'

<Callout type="warning">
  You need to restart the server after changing config.
</Callout>
```

With DocsLit, you write:

```markdown title="DocsLit"
<wc-callout type="warning" title="Restart required">
You need to restart the server after changing config.
</wc-callout>
```

No import. No JSX. No file-level configuration. The component is available everywhere because it is a web component registered in the browser, not a framework-specific module.

## When React-based tools make sense

DocsLit is not the right choice for every project:

- **You need deeply custom interactive pages.** If your docs include full React applications (embedded playgrounds, drag-and-drop editors), a React-based tool gives you direct access to the React ecosystem.
- **Your team already maintains a React design system.** If you want to reuse existing React components without porting them to web components, staying in React avoids duplication.
- **You need ISR or server-side logic per request.** Tools like Mintlify and Nextra can run server-side code on each page load. DocsLit produces static files.

For documentation sites that prioritize speed, simplicity, and portability, DocsLit delivers a faster site with less complexity.
