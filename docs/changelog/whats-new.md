---
title: What's new
description: Latest features, improvements, and fixes in DocsLit releases.
tag: Changelog
date: 2026-11-24
readtime: 3 min read
---

# What's new

All notable changes to DocsLit, organized by release.

## Unreleased

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Agents">
**Agent discovery:** every static page links to its Markdown copy with `<link rel="alternate" type="text/markdown">`. Static hosts send `noindex` on `.md` files, a `Link` header that points at `llms.txt` and the skills index, and a `Content-Signal` header when you set `agents.contentSignals`. Negotiated Markdown carries `noindex` and a canonical `Link`. `agents.markdownFrontmatter` adds `title`, `description`, `url`, `updated` and `tokens` to the `.md` copies. The build writes `sitemap.md` and `changes.md`, and `llms.txt` ends with an `## Optional` section. `robots.txt` now has groups for `GPTBot`, `ChatGPT-User`, `OAI-SearchBot`, `ClaudeBot`, `Claude-User`, `Claude-SearchBot`, `PerplexityBot`, `Google-Extended`, `Applebot-Extended` and `CCBot`, and drops the retired `Claude-Web`. See [How agents read your site](../ai-and-agents/reading-agents) and [Search and SEO](../writing-content/search-and-seo#content-signals).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Agents">
**Agent renditions:** add `docs/<id>.agent.md` next to a page to replace what agents read, in `.md` copies, `llms-full.txt`, MCP results and content negotiation, while the web page and site search keep the normal page. It works per locale and per version, and `docslit validate` warns with `agent-rendition-orphaned` when no page matches. See [Conditional content](../components/conditional-content#replace-a-whole-page-for-agents).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Agents">
**Agent skills:** put skills in `skills/<name>/SKILL.md` and the build publishes them under `.well-known/agent-skills/` and the legacy `.well-known/skills/`, with a generated `skill.md` for your site. Readers install them with `npx skills add <url>`. Set `agents.skills` to `false` to turn it off, and `docslit validate` reports invalid skills as `skill-invalid`. See [Publish agent skills](../ai-and-agents/agent-skills).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Deployment">
**Pattern redirects:** `redirects` accepts an array of `{ source, destination, permanent }` rules with `:name`, `:name*` and `*` patterns, and a 302 when `permanent` is `false`. The build writes them to `_redirects` and `vercel.json`, and `docslit validate` reports `redirect-invalid` and `redirect-target-missing`. `docslit import` from Mintlify and Fern now carries pattern redirects over instead of skipping them. See [Redirects](../customization/site-chrome#redirects) and [Static hosting](../deployment/static-hosting#redirects-and-headers-by-host).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, CLI">
**Zero-config projects:** `docslit.json` is optional. A folder with a `docs/` directory of `.md` files works with `build`, `dev`, `validate`, `lint` and `mcp`, using an automatic sidebar and the folder name as the site name. A page title now falls back from frontmatter to the first `# ` heading to the file name, and the missing-title warning fires only when a page has no H1 either. See [Quickstart](../getting-started/quickstart#start-without-a-config-file) and [Frontmatter](../writing-content/frontmatter).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Components">
**Changelog filters and RSS:** `wc-update` entries get automatic anchors, pages with two or more distinct tags get filter buttons, and with `url` set each page with entries gets a `<page>.rss.xml` feed. New `rss-title` and `rss-description` attributes set an entry's feed text. See [Update entries](../components/interactive-elements#update-entries).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Agents">
**MCP tools, prompts and resources:** `docslit mcp <url>` and the generated `mcp-server.js` add `get_code_examples`, `get_navigation` and the `answer_from_docs` and `implement_with_docs` prompts. `docslit mcp <url>` also exposes each page as a `docs://page/<slug>` resource. See [MCP server](../ai-and-agents/mcp-server#reader-mode).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, Agents">
**Agent file fixes:** on sites with `basePath`, URLs in `llms.txt`, the `.md` agent note and `agent.json` now include the base path. `docslit mcp <url>` no longer lists the `llms.txt` Optional links as pages, and the site search index no longer contains the "For AI agents" note. The build writes `.nojekyll` so GitHub Pages serves `.well-known/`.
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Search and SEO">
**SEO extras:** `seo.titleTemplate` sets the `<title>` of static pages and in-page navigation, for example `"%s | Acme Docs"`. Page JSON-LD now has a `publisher` Organization with `seo.organization`, the logo and your `footer.socials` as `sameAs`. See [Search and SEO](../writing-content/search-and-seo#page-titles).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Customization">
**Report an issue link:** set `issueUrl` to add a prefilled new-issue link next to "Edit this page". `true` derives it from a GitHub or GitLab `editUrl`. See [Site chrome](../customization/site-chrome#edit-and-issue-links).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="changed" tags="Changed, Customization">
**Brand asset detection and monogram favicon:** when `favicon` or `logo` isn't set, DocsLit finds `favicon.*`, `logo.*` and `logo-dark.*` in the project root, `docs/assets/`, `assets/`, `public/` and `images/`. With no favicon, the build generates a monogram in your accent color. The bundled DocsLit favicon is gone. See [Logo](../customization/logo#automatic-detection).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="changed" tags="Changed, Performance">
**Faster first image:** the first content image loads eagerly with `fetchpriority="high"`, and `wc-image` accepts `loading`, `decoding` and `fetchpriority`. See [Markdown basics](../writing-content/markdown-basics#images).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="changed" tags="Changed, Search and SEO">
**hreflang only for translated pages:** alternate-language tags now cover just the locales that have the page, plus the default locale and `x-default`. See [Internationalization](../customization/i18n#hreflang-tags).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, CLI">
**Home page at docs/index.md:** a page named `index` now becomes the site's home page. Before, the build replaced its `index.html` with a redirect to `/index`, which looped.
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Agents">
**llms.txt for large sites:** `agents.llms.fullMaxChars` caps `llms-full.txt` at a page boundary and the build warns when it truncates. `agents.llms.indexMaxChars` splits a large `llms.txt` into `llms/<section>.txt` sub-indexes, and tabs get their own `<tab-id>/llms.txt`. `docslit mcp <url>` follows the sub-indexes. See [How agents read your site](../ai-and-agents/reading-agents#limits-for-large-sites).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Agents">
**WebMCP tools (experimental):** set `agents.webmcp` to `true` and pages register `search_docs`, `get_current_page`, `read_page`, `get_site_overview` and `open_page` with the browser's WebMCP API. It works in Chrome and Edge behind a flag or origin trial. See [WebMCP tools](../ai-and-agents/reading-agents#webmcp-tools).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Agents">
**Open in Claude Code and Codex, one-click MCP install:** the `contextual` menu accepts `claude-code`, `codex`, `cursor-mcp` and `vscode-mcp`, and `wc-prompt` `actions` accepts `claude-code` and `codex`. The default menu is unchanged. See [Contextual menu](../customization/contextual-menu).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, Agents">
**MCP install links with basePath:** the MCP install links and the copied command now include `basePath`.
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Customization">
**More analytics presets:** `analytics.provider` accepts `clarity`, `hotjar`, `segment`, `mixpanel` and `amplitude`. Each also accepts `siteId` as an alias for its key, and page views follow in-site navigation. Custom scripts can listen for the `docslit:navigate` event. See [Analytics presets](../customization/site-chrome#analytics-presets).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Customization, Migration">
**Mintlify CSS compatibility:** the stylesheet set by `css` can use Mintlify-style ids, classes and `[data-component-part]` hooks, which the build rewrites to DocsLit's elements and `::part()` selectors. Page regions carry `data-layout-item`, and `<html>` has `data-current-path`. Set `cssHooks` to `false` to turn the rewrite off. See [Custom CSS](../customization/custom-css).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, Search and SEO, Agents">
**Search and agent files on translated sites:** search works on non-default languages. Each language now has its own `llms.txt`, `llms-full.txt`, `sitemap.md` and search index under `/<locale>/`.
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, Deployment, Agents">
**Agent headers with docslit deploy --vercel:** the `vercel.json` it writes now includes the `Link` and `Content-Signal` headers.
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, CLI">
**Accessibility checks:** `docslit check a11y` runs axe-core in Chromium on every page of a built site, in light and dark themes, and exits with code 1 when a violation reaches `--fail-on`. See [Accessibility checks](../cli-reference/accessibility).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="added" tags="Added, Migration">
**Mintlify compatibility mode:** run `docslit dev` or `docslit build` in a Mintlify repo with `docs.json` or `mint.json` and no `docslit.json`, and DocsLit converts it in the background and serves or builds the result. Pass `--no-compat` to turn it off. See [Try DocsLit without converting](../migration/from-mintlify#try-docslit-without-converting).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, Components">
**Accessibility fixes in components:** dimmed walkthrough steps and code lines, `wc-versions`, `wc-page-meta`, the `wc-visibility` badge and the `minimal`, `outlined` and `danger` button variants meet WCAG AA contrast in both themes. File trees use the disclosure pattern instead of orphaned tree items, scrollable tables are reachable with the keyboard, and the API playground's selects have labels. `wc-visibility` takes `audience` in place of `role`, which still works. Changelog tag filters have room below them, and `version="Unreleased"` no longer shows as "vUnreleased". See [Accessibility checks](../cli-reference/accessibility).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, CLI">
**Playwright from your project:** `--pdf` and `check a11y` find Playwright and axe-core installed in your project when you run DocsLit with `npx`. See [Chapter PDF export](../deployment/chapter-pdf-export) and [Accessibility checks](../cli-reference/accessibility).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, Migration">
**Files outside the project in imports:** `docslit import` and Mintlify compatibility mode copy only files inside the source project. An image, `logo`, `favicon`, `<Code src>` or snippet path that points outside it is reported as missing instead of being copied into your site. See [Import reference](../migration/import-reference).
</wc-update>

<wc-update version="Unreleased" date="December 2026" type="fixed" tags="Fixed, Migration">
**Repository files in Mintlify imports:** `AGENTS.md`, `README.md` and similar files are no longer imported as pages. See [Import reference](../migration/import-reference#known-limits).
</wc-update>

## 0.2.2

<wc-update version="0.2.2" date="November 2026" type="changed" tags="Changed, Performance">
**Lit ships with your site:** static builds no longer load Lit from `esm.sh`. `docslit build` copies the bundled Lit into `docslit-vendor/` next to `docslit.js`, and the import map points there, so sites render components without a third-party CDN and always run the Lit version DocsLit was tested with. The Lit bundles now share one copy of Lit core, and the lazily loaded Mermaid is pinned to 10.9.8.
</wc-update>

<wc-update version="0.2.2" date="November 2026" type="fixed" tags="Fixed, Components">
**Safer inline Markdown in attributes:** links in `wc-endpoint` and `wc-field` descriptions and `wc-frame` hints only allow relative paths, `#anchors`, `http(s):` and `mailto:` URLs. Other targets, such as `javascript:`, are shown as plain text, and quotes are escaped. Descriptions from third-party OpenAPI specs could previously run script on the docs site.
</wc-update>

## 0.2.1

<wc-update version="0.2.1" date="November 2026" type="added" tags="Added, API docs">
**Python API reference:** document a Python package with mkdocstrings-style `:::` directives and no Python at build time. `docslit api python mypkg --pages` runs Griffe once to write `api/python/mypkg.json` (commit it), adds a `python` setting to `docslit.json` and scaffolds one page per public module. Pages get headings, signatures, parameter tables, examples and callouts. `[text][pkg.Obj]` cross-references resolve across pages, the build writes an `objects.inv` for intersphinx, and `docslit validate` reports missing data, missing objects and unresolved references. `docslit import` keeps mkdocstrings directives and writes the `python` setting. See [Python API reference](../integrations/python-api) and [Migrate from MkDocs](../migration/from-mkdocs).
</wc-update>

<wc-update version="0.2.1" date="November 2026" type="added" tags="Added, Components">
**Code annotations:** add the `annotate` flag to a fence (```` ```python annotate ````) and end a comment with `(1)`, `(2)`, and so on (`(1)!` hides the comment characters). The ordered list right after the block holds the notes. Each marker becomes a numbered badge that opens its note in a popover, and without JavaScript the list stays visible under the code. Missing lists, markers or items are reported as build warnings. `docslit import` converts Material for MkDocs code annotations to this syntax. See [Code blocks](../components/code-blocks#code-annotations).
</wc-update>

<wc-update version="0.2.1" date="November 2026" type="changed" tags="Changed, Migration">
**Better MkDocs import:** Material grid cards become `wc-tiles` of `wc-card`. Material Design, Octicons and Simple Icons shortcodes are mapped to the closest Lucide or Font Awesome icon, and icons with no faithful match are listed in `MIGRATION.md`. Emoji shortcodes become Unicode. Blog plugin posts keep their metadata, get generated blog index, category and archive pages, and the old dated URLs redirect to the new pages. See [Migrate from MkDocs](../migration/from-mkdocs).
</wc-update>

<wc-update version="0.2.1" date="November 2026" type="changed" tags="Changed, Performance">
**Faster, leaner builds:** `--incremental` (or `"build": { "cache": true }`) reuses unchanged pages and assets. `--no-search-index`, `--no-llms-txt`, `--no-mcp` and `--no-sitemap` skip individual generators, `--profile` prints per-phase timings and `docslit cache clean` clears the build cache. OG images render in a worker pool, are cached and are about 5x smaller. Very large sites no longer run out of memory, and `docslit validate` is about 4x faster on large sites. See [Commands](../cli-reference/commands#faster-builds).
</wc-update>

<wc-update version="0.2.1" date="November 2026" type="changed" tags="Changed, Search and SEO">
**Open Graph images are opt-in:** `docslit build` no longer generates an image per page unless you pass `--og-images` or set `"ogImage": true` or `"build": { "ogImages": true }`. Pages keep their `og:title` and `og:description` tags either way, and `--no-og-images` turns them off for one build. Node.js 22.22.0 or later is now required.
</wc-update>

## 0.2.0

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Customization">
**Themes:** six prebuilt looks, `default`, `peppermint`, `frond`, `tonal`, `folio` and `ledger`, with thirteen palettes, brand colors, fonts, corner radius and appearance settings. Switch with `"theme": "peppermint"` or `docslit theme use`, try every combination live with `docslit dev --theme-picker` or the built-in `themePicker`, and read the design tokens with `docslit theme tokens`. Derived colors meet WCAG AA, and existing configs render exactly as before. See [Themes](../customization/theming), [Palettes and brand colors](../customization/palettes-and-brand) and [Design tokens](../customization/design-tokens).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Migration">
**Switch from Mintlify or Fern in one command:** `docslit import` was rewritten on a real MDX parser. It converts every Mintlify and Fern component, code block, snippet, link and asset, maps `docs.json`, `mint.json` and `docs.yml` navigation, branding, redirects and analytics, picks a matching theme, validates the result and writes `MIGRATION.md` with a file, line and fix for everything that needs a human. New flags are `--from`, `--theme`, `--no-theme`, `--versions`, `--force` and `--json`, and GitBook projects are covered too. See [Migrate from Mintlify](../migration/from-mintlify), [Migrate from Fern](../migration/from-fern), [Migrate from GitBook](../migration/from-gitbook) and the [component mapping](../migration/component-mapping).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Migration">
**Switch from MkDocs, Material for MkDocs or Zensical in one command:** `docslit import` reads `mkdocs.yml` or `zensical.toml` and maps the navigation, site settings, branding, palette and fonts, analytics and redirects. Pages convert to plain Markdown: admonitions, collapsibles, content tabs, snippets, code block options, Mermaid, icons and math. `MIGRATION.md` lists every Jinja expression, theme override, plugin and mike version that was not carried over. See [Migrate from MkDocs](../migration/from-mkdocs).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Migration, Agents">
**Agent-driven migration:** the MCP tool `convert_mdx` converts one Mintlify, Fern, GitBook or MkDocs page without writing anything and returns the issues to fix. `get_project_info` now reports the theme and the available themes and palettes. See [Migrate with your AI agent](../migration/migrate-with-ai).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Components">
**Component parity with Mintlify and Fern:** new `wc-embed`, `wc-github-repo`, `wc-walkthrough`, `wc-colors` and `wc-if`, and new attributes across callouts (`danger`, `check`, `launch`, `icon`, `color`), banners, badges, tooltips, updates, frames, accordions, asides, steps, tabs, views, file trees, cards, tiles, buttons, prompts, tables, fields, downloads, copy chips, images and includes with props. See [Callouts and alerts](../components/callouts-and-alerts), [Embeds and media](../components/embeds-and-media), [Walkthrough](../components/walkthrough) and [Cards and tiles](../components/cards-and-tiles).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Components">
**Conditional content:** `wc-if` includes or removes content at build time by version, locale, variable or audience. `for="agents"` appears only in the Markdown that AI agents read, and `for="humans"` only on the web. See [Conditional content](../components/conditional-content).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Components">
**Build-time icons:** icons resolve to inline SVG from Lucide and Font Awesome Free, with no CDN request, so they work offline. Write a bare name, Font Awesome classes such as `fa-solid fa-gear`, `lucide:zap`, an emoji, an image or inline SVG, and set `icons.library` to choose which library wins. `docslit validate` flags unknown icons with a suggestion. See [Icons](../components/icons).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Components">
**Code block features:** highlighted and focused lines, diff and error notation, line numbers with a start line, collapsible long blocks, wrapping, icons, and dropdown code groups that sync by language. Mintlify and Fern fence options work as they are. See [Code blocks](../components/code-blocks).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Customization">
**Navigation parity:** top-level `tabs` in the header or the sidebar, `anchors`, sidebar icons, badges, availability and hidden pages, external links in the sidebar, groups with a linked `root`, navbar dropdowns, buttons, a primary button and a GitHub star count, light and dark logos, footer columns and social icons, site layout settings, seven page layouts with `hide_toc`, `toc_depth` and more, and a configurable contextual menu. See [Tabs and anchors](../customization/tabs-and-anchors), [Page layout](../customization/page-layout), [Site chrome](../customization/site-chrome) and [Contextual menu](../customization/contextual-menu).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="changed" tags="Changed, Breaking, Migration">
**Behavior changes for Mintlify-style tags:** the build step that reads Mintlify tags written in Markdown no longer adds a title to callouts (`<Note>` is a plain `note` callout) and no longer numbers steps, because both are automatic. `Panel` becomes `wc-aside`, `Tabs` sync with each other, and `Icon` and `Tooltip` convert instead of being removed.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="changed" tags="Changed, CLI">
**Hidden pages are built:** a page with `hidden: true` is built and reachable even when no sidebar lists it, and it stays out of the sidebar, search, `llms.txt` and the sitemap. Sidebar links are written as absolute paths, so they work from any page depth. `layout: changelog`, `blog` and `post` (and the aliases `landing` and `centre`) are valid page layouts. In frontmatter, `tag` still means the page-header category, and the sidebar badge is `badge`. See [Pages and navigation](../writing-content/pages-and-navigation#hidden-pages).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Agents">
**MCP server:** `docslit mcp` runs a Model Context Protocol server over stdio. In a project it offers 14 authoring tools, resources and prompts. With a URL it reads and searches any published DocsLit site. `docslit mcp --print-config` prints client config. See [MCP server](../ai-and-agents/mcp-server).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Agents">
**Agent setup:** `docslit agents init` writes `AGENTS.md`, Claude Code skills, Cursor, Copilot, Windsurf and Gemini files, and merges MCP config. `docslit init` now writes `AGENTS.md` too. `docslit agents print` prints the skills. See [Agent setup](../ai-and-agents/agent-setup).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, CLI, Agents">
**Machine-readable CLI:** `docslit components [tag] --json`, `docslit schema [config|frontmatter]`, `docslit new --json --description --position`, and a `$schema` key in new `docslit.json` files. See [Machine-readable CLI](../ai-and-agents/machine-readable-cli).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, CLI">
**Validation as JSON:** `docslit validate --format json` prints `{ ok, summary, issues }` with a stable `code` and a `fix` for every issue. Line numbers now count from the first line of the file, including frontmatter. See [Validation](../cli-reference/validation).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, CLI">
**Lint:** `docslit lint` checks documentation quality with 16 configurable rules, `--format pretty|json|github`, and disable comments. See [Lint](../cli-reference/lint).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Customization">
**Autogenerated sidebars:** `"sidebar": "auto"` or `autogenerate` on a group builds the sidebar from `docs/`. Order with `sidebar_position`, hide with `sidebar: false`, and label with `_category.json`. See [Autogenerated sidebars](../writing-content/autogenerated-sidebars).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Customization">
**Collapsible sidebar groups:** add `collapsed` to any group. The reader's choice is remembered.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Writing">
**Code import:** fence meta `file=`, `lines=` and `region=` pull code from real source files at build time. See [Import code from files](../writing-content/code-import).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Writing">
**Math:** `$$...$$` and `math` fences render with KaTeX at build time. Opt in to `$...$` with `math.singleDollar`, or turn math off with `"math": false`. See [Math](../writing-content/math).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Components">
**Synced tabs:** give `wc-tabs` and `wc-code-group` the same `sync` key and they switch together, remembered across pages. See [Tabs and accordions](../components/tabs-and-accordions).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Customization">
**Page feedback widget:** the `feedback` option adds "Was this page helpful?" with an optional endpoint, analytics events and a `docslit:feedback` browser event. See [Page feedback widget](../customization/feedback-widget).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Customization">
**Reader polish:** headings show a copy-link icon, and `kbd` and `details` elements have styles.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="added" tags="Added, Deployment, Agents">
**DocsLit Cloud for agents:** every published site has a hosted MCP endpoint at `/mcp`, a `/.well-known/mcp.json` descriptor, and `Accept: text/markdown` negotiation. See [DocsLit Cloud](../deployment/docslit-cloud).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="changed" tags="Changed, Breaking, CLI">
**Breaking: `docslit build` no longer writes `functions/` into your project.** It writes only into the output folder and refreshes an existing generated `functions/_middleware.js`. Run `docslit deploy --cloudflare` after a build to install it for Cloudflare Pages.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="changed" tags="Changed, Breaking, Deployment">
**Breaking: `docslit login` uses your account password or a dashboard token.** It prompts for email and a hidden password, or takes `--token <token>`. It no longer creates accounts: sign up on the website and verify your email first. Use `DOCSLIT_TOKEN` and `DOCSLIT_API_URL` in CI, and `docslit logout` to remove and revoke the token. `docslit rollback` takes a deploy id. See [DocsLit Cloud](../deployment/docslit-cloud).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="changed" tags="Changed, Deployment">
**Cloud publishing limits:** uploads are limited in zip size, file count and file size, and plans limit projects, monthly deploys and rollback. Hosting files such as `_middleware.js`, `functions/`, `vercel.json`, `_headers`, `_redirects` and `mcp-server.js` are not served.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="changed" tags="Changed, Migration">
**Importer mappings:** Mintlify `Danger` becomes a callout of type `error`. `Badge` `color` becomes `variant`. `Expandable` `defaultOpen` becomes `open`. `Update` `label` becomes `version`. `ParamField` keeps its location as `in`. Unsupported attributes such as `Card` `color` and `Frame` `type` are dropped.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="fixed" tags="Fixed, Search and SEO">
**Search:** the bundled FlexSearch now keeps its default export, and `--offline` builds ship a classic-script copy, so search works again, including from `file://`.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="fixed" tags="Fixed, Agents">
**Generated `mcp-server.js`:** it now uses newline-delimited JSON-RPC, the standard MCP stdio framing, and negotiates protocol versions correctly.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="fixed" tags="Fixed, Components">
**Code blocks:** multi-line code blocks no longer render double-spaced, and line numbers no longer count a phantom last line. Fenced `filename` and `linenumbers` now take effect.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="fixed" tags="Fixed, Agents">
**Versioned `mcp-server.js`:** the generated server now reads each version's folder, takes an optional `version` argument and defaults to your default version.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="fixed" tags="Fixed, CLI">
**Validation:** `validate` now checks component attributes, values and nesting, reports code-import failures and invalid math with their own codes, understands runtime `wc-var` variables, and checks bare relative image paths. `lint --fix` is gone, and `sidebar_title`, `new --position` and `deploy --out` work as documented.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="fixed" tags="Fixed, CLI">
**Asset paths:** `logo`, `favicon` and `css` files are copied to the same relative path the HTML references, including files in subfolders.
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="fixed" tags="Fixed, Search and SEO">
**Search engine 404s and canonical warnings:** every link the build generates, including OpenAPI sidebar items, the Docs and API Reference mode links and tab links, is now an absolute path with `basePath`, the locale and the version, so it resolves from any page depth. The site, version and locale roots redirect to the first page instead of copying it, and the sitemap lists only canonical page URLs. `robots.txt` no longer lists `llms.txt` as a sitemap, `basePath` reaches the sitemap, `robots.txt`, the version switcher and version links, untranslated locale pages are built with a canonical link to the default-locale page, and offline builds use `#page` links that work from `file://`. See [Search and SEO](../writing-content/search-and-seo#search-engine-optimization).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="fixed" tags="Fixed, Deployment, Agents">
**Markdown negotiation on Vercel:** the `Accept: text/markdown` rewrite in `dist/vercel.json` never ran. New `docslit deploy --vercel` writes a project-root `middleware.js` that serves a page's Markdown, plus a `vercel.json` if you have none. Every host's middleware now reads quality values in the `Accept` header, and `llms.txt` no longer contains a placeholder `{slug}.md` URL that link checkers flagged. See [Content negotiation](../ai-and-agents/reading-agents#content-negotiation).
</wc-update>

<wc-update version="0.2.0" date="November 2026" type="changed" tags="Changed, Agents">
**Docs:** the AI Skills page moved to [Agent setup](../ai-and-agents/agent-setup). The old URL redirects there.
</wc-update>

## 0.1.11

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Writing">
**AsciiDoc tables:** author tables with AsciiDoc syntax via `<wc-asciidoc-table>`. Column specs, spans, alignment, cell styles, CSV/DSV/TSV, titles, and footers. Parsed at build time into real HTML tables. See [AsciiDoc tables](../components/asciidoc-tables).
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="changed" tags="Changed">
**Apache-2.0 license:** the DocsLit CLI is now licensed under Apache-2.0 (was AGPL-3.0). DocsLit Cloud remains a separate proprietary product.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="changed" tags="Changed, CLI">
**Node.js `>=20.19.0`:** engines no longer require Node 24. Installs work on common CI images and corporate machines running Node 20 or 22.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="changed" tags="Changed, Search and SEO">
**Vendored FlexSearch:** client search loads a local FlexSearch bundle instead of `esm.sh`, so air-gapped and CSP-restricted environments work reliably.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Customization">
**Site chrome:** configure `navbar`, `footer`, `head`, `css`, `analytics` (Plausible, PostHog, GA4, Fathom), and `favicon` in `docslit.json`. See [Site chrome](../customization/site-chrome).
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Deployment">
**`basePath`:** deploy under a subpath such as GitHub Pages project sites (`https://user.github.io/repo/`). Asset URLs, SPA navigation, and sitemaps respect the prefix.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Deployment">
**Redirects:** site-level `redirects` in `docslit.json` and frontmatter `redirect` emit meta-refresh stubs plus `_redirects` / `vercel.json` entries for Netlify, Vercel, and Cloudflare.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, API docs">
**API playground:** `<wc-playground>` lets readers try OpenAPI endpoints from the docs (auth, params, live response). Scaffold and `ref` resolution wire it automatically. Optional `playground.proxyUrl` for CORS proxies. See [OpenAPI integration](../integrations/openapi).
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Writing">
**Changelog / blog + RSS:** pages with `layout: changelog|blog` (or under `changelog/` / `blog/`) get dated collection support and build-time `rss.xml` / `atom.xml` feeds when `url` is set.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Components">
**Images:** lazy loading, lightbox zoom via `<wc-image>`, dark-mode variants (`#dark=` / `dark-src`), and build-time width/height for CLS. Docs assets are served in `dev` and copied on build.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Search and SEO">
**Social / OG images:** each page gets a build-time card (`og/{page}.png`) with title and site name; `og:image` and `twitter:card=summary_large_image` are set automatically. Opt out with `ogImage: false`.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="changed" tags="Changed, Search and SEO">
**Section search:** headings get stable IDs at build time; the search index returns `Page → Heading` chunks with anchor links, and page bodies are trimmed to keep the index smaller.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="changed" tags="Changed, Search and SEO">
**Sitemap `lastmod`:** uses git history (mtime fallback) per page instead of stamping today’s date on every URL.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Customization">
**i18n:** locale trees like `docs.fr/` / `docs.ja/`, locale switcher, `hreflang` tags, and per-locale sidebars. See [Internationalization](../customization/i18n).
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, CLI, Deployment">
**`docslit new` and `docslit deploy`:** scaffold pages into the sidebar; write GitHub Pages, Netlify, or Cloudflare recipe files. See [Commands](../cli-reference/commands) and [Static hosting](../deployment/static-hosting).
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, CLI">
**Validate for CI:** `docslit validate --external` checks outbound links; `--format github` prints Actions annotations for inline PR feedback. See [Validation](../cli-reference/validation).
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Customization">
**Plugin hooks:** optional `docslit.config.js` with `transformPage` and `onBuildEnd` escape hatches. Shiki highlighting now persists a disk cache across runs for faster rebuilds.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Agents">
**Copy page dropdown:** the per-page action bar replaces the old copy/view Markdown buttons with a split **Copy page** dropdown. Options: copy the page as Markdown for LLMs, open the page in ChatGPT, open in Claude, and copy the `npx` MCP install command for the site's MCP server.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="added" tags="Added, Agents">
**Agent directives and root `llms.txt` for versioned sites:** every HTML page and Markdown output file now includes an in-band agent directive pointing to the documentation index. Versioned sites get a root `/llms.txt` that acts as a version index, listing each version with a link to its own `llms.txt`. Follows the [Agent-Friendly Documentation Spec](https://agentdocsspec.com/spec/).
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="fixed" tags="Fixed, Customization">
**Frontmatter titles in sidebar:** pages now use their frontmatter `title` in the sidebar instead of falling back to the filename when a title is set.
</wc-update>

<wc-update version="0.1.11" date="August 2026" type="fixed" tags="Fixed, Customization">
**Versioned doc links:** links inside web components in versioned sites now resolve correctly relative to the page's URL rather than the site root.
</wc-update>

## 0.1.10

<wc-update version="0.1.10" date="June 2026" type="added" tags="Added, Customization">
**Custom logo:** set `"logo": "logo.svg"` in `docslit.json` to replace the default favicon in the navigation bar with your own logo. Place the image file in your project root and it will be copied to the build output automatically. See [Logo](../customization/logo).
</wc-update>

<wc-update version="0.1.10" date="June 2026" type="added" tags="Added, CLI">
**Chapter PDF export:** run `docslit build --pdf` to generate chapter PDFs (one per sidebar group), per-page PDFs, and a full documentation PDF in `dist/pdf/`. Readers get a **Download PDF** dropdown on each page. Configure via the `pdf` block in `docslit.json`, or enable permanently with `"enabled": true`. Requires Playwright as an optional peer dependency. See [Chapter PDF export](../deployment/chapter-pdf-export).
</wc-update>

<wc-update version="0.1.10" date="June 2026" type="added" tags="Added, Customization">
**Color presets and brand themes:** set `"theme": "ocean"` (or `teal`, `slate`, `forest`, `violet`, `rose`, `amber`, `graphite`) in `docslit.json` to apply a professional color palette with full light and dark support. Define corporate branding with `docslit theme init`, which scaffolds a `brand-theme.json` file you can extend from any preset and override accent colors, surfaces, fonts, and radius. See [Theming](../customization/theming).
</wc-update>

<wc-update version="0.1.10" date="June 2026" type="added" tags="Added, Customization">
**Announcement banner:** add an `announcement` block to `docslit.json` to show a dismissible site-wide banner at the top of every page. The message supports Markdown and HTML. Readers can dismiss it; updating the message brings it back. Version-specific overrides are supported in `versions.list`. Fern imports pick up `announcement` from `docs.yml`. See [Announcement banner](../customization/announcement-banner).
</wc-update>

## 0.1.9

<wc-update version="0.1.9" date="June 2026" type="added" tags="Added, Customization">
**Accessibility settings widget:** a new accessibility button in the navbar opens a settings panel with text size adjustment, high contrast mode, grayscale mode, and underline links toggle. Settings are stored in localStorage and persist across page reloads. The widget works in all three modes (dev, static, offline) and respects the offline security model with event delegation.
</wc-update>

<wc-update version="0.1.9" date="June 2026" type="added" tags="Added, Customization">
**Favicon and edit-this-page link:** static builds now include a favicon and an "Edit this page" link on every page. The edit URL is auto-detected from your Git remote, so no manual configuration is needed for GitHub-hosted projects.
</wc-update>

<wc-update version="0.1.9" date="June 2026" type="changed" tags="Changed, Customization">
**Typography refinements:** text rendering is improved across all platforms with font smoothing, OpenType features (ligatures, kerning, contextual alternates), and refined letter and word spacing for body text, headings, and code blocks.
</wc-update>

<wc-update version="0.1.9" date="June 2026" type="fixed" tags="Fixed, Components">
`wc-tree-item` now accepts a `title` attribute as an alias for `label`, improving compatibility with imported content.
</wc-update>

## 0.1.8

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Performance">
**Multi-file offline builds with lazy loading:** offline mode now splits into per-page JS files that load on demand via script injection, working directly from `file://` URLs without a server. Vendor JS is inlined as data URIs to avoid CORS restrictions. Hash-based navigation handles `file://` with History API fallback, and delegated click handlers support links inside web components. SEO-only artifacts are skipped in offline mode. See [Offline builds](../deployment/offline-builds).
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Performance">
**Parallel builds and caching:** page builds now run in parallel, Shiki syntax highlighting results are cached, and languages load lazily on demand. The dev server caches build artifacts for faster reloads. Build timing is reported so you can see where time is spent.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Performance">
**Reduced layout shift and faster loading:** `docslit-app.js` is now deferred and Google Fonts CSS loads asynchronously with metric-matched fallback fonts. Layout space is reserved for `wc-columns`, `wc-tiles`, `wc-tabs`, and `wc-accordion` before component upgrade to eliminate cumulative layout shift.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Search and SEO">
**Dynamic meta descriptions:** the SPA shell now includes a `<meta name="description">` tag that updates dynamically during navigation across all three modes. Falls back to `config.description` when pages lack a frontmatter description.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Writing">
**Reusable content includes:** DocsLit now supports compile-time includes with `pass:[<wc-include src="..."/>]`. Includes are intentionally strict: targets must be Markdown files under `docs/_reusables/**`, include tags must be self-closing, and unsafe paths are blocked.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Writing">
**Variable precedence for compile-time rendering:** `pass:[{{VAR}}]` placeholders in prose now resolve with clear precedence: global `attributes` in `docslit.json`, then page frontmatter `attributes`, then page-local `pass:[<wc-var name="X" value="Y" />]` declarations.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Writing">
**Pass-through escape syntax:** use `pass:[pass:[...]]` to render syntax literally when you are documenting templates or components. Example: `pass:[{{TOKEN}}]` or `pass:[<wc-include src="..." />]`.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Agents">
**Expanded Markdown for AI consumers:** markdown output now uses preprocessed content (includes and compile-time variables resolved), improving quality for `llms-full.txt`, search indexing, and markdown-based AI ingestion.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="added" tags="Added, Writing">
**Version-aware global variables:** two built-in globals are now available on every page: `{{DOCSLIT_VERSION}}` and `{{DOCSLIT_BRANCH}}`.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="changed" tags="Changed, Deployment">
**Offline build security hardening:** offline builds are now hardened for secure, air-gapped environments. All inline event handlers (`onclick`, `oninput`, etc.) are replaced with event delegation. User-facing values are HTML-escaped to prevent DOM-based XSS. Google Fonts and all external requests are removed.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="changed" tags="Changed, Customization">
**WCAG contrast improvements:** light-mode text and accent colors are darkened for WCAG AA compliance. Theme toggle and copy buttons get proper `aria-label` attributes, and the menu button meets minimum touch target size requirements.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="fixed" tags="Fixed, Writing">
Nested include checks no longer fail when reusable files contain include syntax only inside fenced code examples.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="fixed" tags="Fixed, Writing">
Inline literal rendering now uses explicit `pass:[...]` behavior, avoiding accidental formatting regressions while keeping variable syntax usable in normal prose.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="fixed" tags="Fixed, CLI">
Validator now resolves relative internal links correctly and excludes reusable files under `docs/_reusables/` from validation.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="fixed" tags="Fixed, CLI">
Versioned offline builds no longer write null shared files to disk.
</wc-update>

<wc-update version="0.1.8" date="May 2026" type="fixed" tags="Fixed, Customization">
Mobile sidebar now extends to the full viewport height instead of stopping short on pages with little content.
</wc-update>

## 0.1.7

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, Components">
**Syntax highlighting with Shiki:** code blocks now use Shiki for build-time highlighting with dual-theme support. Blocks automatically match your page's light or dark theme, and a kebab menu on every code block lets readers switch code between light and dark mode independently of the page theme. The preference is saved for future visits. See [Code blocks](../components/code-blocks).
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, Components">
**Copy button on code groups:** tabbed code groups now include a copy button matching individual code blocks, so readers can copy the active tab's code without selecting text.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, Components">
**Opt-in line numbers:** add `linenumbers="true"` to any code block to display a non-selectable line number gutter. Line numbers are off by default and only appear when explicitly requested.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, Customization">
**Save as PDF:** a "Save as PDF" button now appears in the page toolbar alongside "Copy as Markdown" and "View as Markdown". It produces clean print output with all accordions and tabs expanded, page chrome hidden, and page breaks prevented inside code blocks and tables.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, API docs">
**Generate API docs from OpenAPI specs:** point DocsLit at your OpenAPI 3.x spec and run `docslit openapi scaffold` to generate a complete API reference site. Every endpoint gets its own page with parameters, request bodies, response fields, and examples pulled directly from the spec. See [OpenAPI integration](../integrations/openapi).
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, API docs">
**API reference layout:** API pages now use a dedicated three-column layout with your endpoint documentation on the left and code examples on the right, similar to Stripe and Twilio docs.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, API docs">
**Organized API sidebar:** the sidebar automatically mirrors your spec's tag structure with nested groups and color-coded HTTP method badges (GET, POST, PUT, DELETE) next to each endpoint.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, API docs">
**Rich parameter documentation:** request parameters and body fields display their type, format, constraints (min/max length, allowed values, patterns), defaults, and examples. Nested objects and arrays are rendered as collapsible sections.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, API docs">
**Response schema documentation:** response body fields are extracted from the spec and displayed with the same rich formatting as request parameters, including nested structures.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, Components">
**Redesigned parameter fields:** the `wc-field` component now uses a single-column Stripe-style layout with inline expand/collapse for nested fields and a dedicated box for enum values. New attributes let you display parameter location, format, constraints, and inline Markdown descriptions.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, API docs">
**Hybrid sidebar:** sites with both regular documentation and an OpenAPI spec now get separate "API Reference" and "Documentation" sidebars with toggle links in the nav bar.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, API docs">
**Mobile API examples:** on smaller screens (1280px and below), API examples now appear below the main content instead of being hidden.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, API docs, Agents">
**AI-readable API docs:** when AI agents request your API pages, they get clean Markdown with parameter tables, field descriptions, and JSON examples instead of raw component tags. Works with any agent that reads Markdown.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, Agents">
**MCP server for AI tools:** every build generates an MCP server that AI tools like Claude Desktop and Cursor can connect to. Agents can list pages, read full content, and search your docs without leaving their workflow.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, Agents">
**Content negotiation:** AI agents can request any page URL with `Accept: text/markdown` to get raw Markdown instead of HTML. Works out of the box on Cloudflare Pages, Vercel, and Netlify.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="added" tags="Added, Agents">
**AI authoring and migration skills:** install skill files into Claude Code, Cursor, or Windsurf so your AI assistant knows how to write correct DocsLit pages and convert existing MDX docs. See [Agent setup](../ai-and-agents/agent-setup).
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="fixed" tags="Fixed, API docs">
Sidebar search no longer breaks method badges -- filtering and clearing the search input keeps badges intact.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="fixed" tags="Fixed, API docs">
Switching between API pages no longer shows leftover request and response examples from the previous page.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="fixed" tags="Fixed, Components">
Code group theme toggle dropdown no longer gets clipped by the tab bar.
</wc-update>

<wc-update version="0.1.7" date="May 2026" type="fixed" tags="Fixed, API docs">
OpenAPI scaffold now properly escapes frontmatter values containing special YAML characters.
</wc-update>

## 0.1.6

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Migration">
**Drop-in MDX support:** PascalCase component names like `<Tip>`, `<Card>`, and `<Steps>` now work directly in Markdown files. DocsLit recognizes roughly 25 Mintlify and MDX component names and rewrites them to their DocsLit equivalents at parse time. Most Mintlify projects can be moved over without changing source files. See [Markdown basics](../writing-content/markdown-basics).
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Search and SEO">
**Full-text search:** press Cmd+K (or Ctrl+K) to open a search dialog that searches across all pages with instant results as you type. Results are grouped by sidebar section with highlighted matches and full keyboard navigation.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Customization">
**Multi-version documentation:** host multiple versions of your documentation on a single site with a version selector. Versions map to git branches, so teams can maintain separate branches for each product release and build them into a unified site with versioned URLs. See [Versioning](../customization/versioning).
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Customization">
**Active section tracking:** the table of contents on the right now shows a colored guide line that follows you as you scroll. The active section updates smoothly, and clicking a heading highlights it instantly.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Writing">
**Fenced code block variables:** `{{VAR}}` placeholders in fenced code blocks now update in real time when readers edit a variable on the page. All fenced code blocks also get copy buttons automatically.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Writing">
**Inline variable references:** `{{VAR}}` patterns in regular Markdown text are automatically converted to live variable displays that update when the variable is changed elsewhere on the page.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Agents">
**Copy as Markdown and View as Markdown:** every page now shows buttons to copy the raw Markdown source to your clipboard or open it in a new tab.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Search and SEO">
**Per-route HTML pages:** static builds now generate a full HTML file for every page route instead of a single SPA shell. Your site works on any static host without rewrite rules or fallback configuration.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Search and SEO">
**SEO improvements:** static builds now generate `robots.txt`, `sitemap.xml`, Open Graph and Twitter Card meta tags, canonical URLs, and JSON-LD structured data automatically. See [Search and SEO](../writing-content/search-and-seo).
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Components">
**Accordion group component:** a new `wc-accordion-group` component visually connects adjacent accordions into a unified group with shared borders.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Customization">
**Custom 404 page:** navigating to a non-existent page now shows a styled error page with a search button and a link back to your docs.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Customization">
**Sidebar keyboard navigation:** arrow keys, Home, End, Enter, and Escape now work in the sidebar filter for fast navigation without a mouse.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Migration">
**Expanded import detection:** the import tool now recognizes 11 documentation frameworks including Docusaurus, MkDocs, Sphinx, ReadMe, VuePress, VitePress, Starlight, and Nextra, in addition to Mintlify, Fern, and GitBook.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Migration">
**Import versioning:** importing a Mintlify project with multiple versions now offers four strategies: branch-based versioning, keep only latest, merge all versions, or skip for manual setup.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Components">
**Icon support:** built-in Lucide icons are available via `wc-icon`, and Font Awesome icons from imported projects are fetched from CDN and rendered inline.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Customization">
**Nested page IDs:** page slugs in `docslit.json` now support folder paths (e.g., `getting-started/introduction`) for organizing pages in subdirectories.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="added" tags="Added, Customization">
**Accessibility improvements:** skip-to-content link, focus traps in search, `prefers-reduced-motion` and `prefers-contrast` support, ARIA tab patterns with arrow key navigation, visible focus indicators, and semantic landmarks across all components.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="fixed" tags="Fixed, Search and SEO">
Search result navigation no longer stacks path segments on nested page IDs.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="fixed" tags="Fixed, Components">
Web components are no longer stripped during client-side navigation.
</wc-update>

<wc-update version="0.1.6" date="April 2026" type="fixed" tags="Fixed, Components">
Tiles grid layout no longer overlaps when using auto-fill columns.
</wc-update>

## 0.1.5

<wc-update version="0.1.5" date="April 2026" type="added" tags="Added, Deployment">
**Client-side Markdown rendering:** published sites now fetch and render Markdown in the browser, so pages load without a server-side rendering step.
</wc-update>

<wc-update version="0.1.5" date="April 2026" type="added" tags="Added, Agents">
**llms.txt improvements:** generated `llms.txt` files now include clearer instructions showing where to fetch raw Markdown for each page.
</wc-update>

<wc-update version="0.1.5" date="April 2026" type="added" tags="Added, Migration">
**Import resilience:** the import tool now handles malformed frontmatter, invalid YAML, and inline JSX expressions without crashing.
</wc-update>

## Earlier releases

<wc-accordion-group>
<wc-accordion title="0.1.4 — Component polish and shareable links">

- Fixed padding in tabbed panels, file tree lines, highlighted filenames in light mode, and inline anchor layout
- Shareable anchor links — clicking any heading in the "On this page" sidebar updates the URL so you can copy and share a direct link to any section
- Security hardening for the dev server and auth token storage

</wc-accordion>

<wc-accordion title="0.1.3 — Open source license">

- DocsLit is now open source under the AGPL-3.0 license
- Free for personal and open source projects — the docs you generate are always yours

</wc-accordion>

<wc-accordion title="0.1.2 — Dark mode, mobile sidebar, and icons">

- Cards and tiles now support icons via the `iconName` attribute
- Dark and light mode works across all components — switching themes updates everything instantly
- Mobile sidebar with hamburger menu, slide-in overlay, and tap-outside-to-close
- Browser back/forward button works correctly when navigating between pages
- Lit vendor bundles ship locally — no CDN requests, fully offline capable

</wc-accordion>

<wc-accordion title="0.1.1 — Code blocks and new components">

- Code blocks display source text correctly — no more disappearing angle brackets
- New components: file trees, visual trees, download buttons, copy-to-clipboard, anchor links, and version badges
- Built-in preview server for browsing component examples locally

</wc-accordion>

<wc-accordion title="0.1.0 — Initial release">

The first public release of DocsLit with:

- Markdown rendering with web component preservation
- 39 built-in Lit web components
- Dev server with hot reload
- Static site builder
- Offline single-file builds
- Mintlify, Fern, and GitBook migration
- Project validation
- DocsLit Cloud deployment

</wc-accordion>
</wc-accordion-group>
