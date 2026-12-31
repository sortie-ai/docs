# Sortie Documentation

## Project Facts

This repository is the source of [docs.sortie-ai.com](https://docs.sortie-ai.com).

| Component | Value |
|---|---|
| Static site generator | Hugo ≥ 0.164.0, **extended** edition |
| Theme | Hextra v0.13.0, pulled as a Hugo Module (see `go.mod`) |
| Build output | `public/` (`publishDir` in `hugo.toml`) |
| Hosting | **Cloudflare Workers static assets** — not Cloudflare Pages |
| Deploy command | `npx wrangler deploy` — not `wrangler pages deploy` |
| Deploy config | `wrangler.toml`, `[assets] directory = "./public"` |

### Hosting: read this before touching deploy config

The site runs on Cloudflare **Workers**, using the static-assets binding. It was migrated off Cloudflare Pages in commit `090d160`. Several older commit messages still say "Pages" (for example `5cef252`), and comments elsewhere may too. Those are stale. The authoritative signals, in order:

1. `wrangler.toml` has `[assets] directory` and **no** `pages_build_output_dir`. Pages projects have the latter.
2. `README.md` states the stack explicitly and gives `npx wrangler deploy`.

Cloudflare's own guidance is to start new projects on Workers rather than Pages; Pages remains supported but receives no new feature investment.

### Per-page Markdown

Two representations. Both are live, and neither replaces the other.

1. **Static mirrors.** Every regular page publishes its Markdown source at `<path>/index.md`, and no `_index.md` gets one, because `[outputs]` in `hugo.toml` assigns the format to `page` alone. The format itself is `[outputFormats.Markdown]`, the template is `layouts/page.markdown.md`. They exist so that an agent can guess a URL rather than having to know about content negotiation. Note the shape: `<path>/index.md`, never `<path>.md`, because most content files pin an explicit `url:` in front matter and an explicit trailing-slash `url` overrides an output format's `ugly` setting.

   Every one of these files is served with `X-Robots-Tag: noindex, nofollow` by the `/*.md` rule in `static/_headers`. That header is the only thing keeping the mirrors out of the search index, and `static/robots.txt` must never `Disallow` them — a Disallow would block the agents they exist for *and* prevent Google from ever reading the `noindex`.

2. **Content negotiation.** Requesting the canonical page URL with `Accept: text/markdown` returns Markdown. That mechanism lives outside this repository — do not look for it in `layouts/` or `wrangler.toml`. It is what the "Copy page" context menu uses; see the comments above `[params.page.contextMenu]` in `hugo.toml` for the client-side half.

`/llms.txt` and `/llms-full.txt` are likewise generated at build time, by the custom output formats declared at the bottom of `hugo.toml`. `/llms.txt` follows <https://llmstxt.org/>; `/llms-full.txt` is a Mintlify convention and is not in that specification.

### HTTP API reference

The `http-api` shortcode renders the parameters, request bodies, response schemas, and stream events of `content/reference/http-api.md` from `params.apiDescriptionURL`, the `openapi.json` of the latest Sortie release. Hand-written tables on that page carry meaning and never a type. A route the description adds appears under the `other-routes` call, with its description, until someone writes its section. The description names no role per route, so each section states the required role by hand, in the first line under its heading. A build fails when the URL answers 404, when the description lists no paths, or when a `route=` call names a route the description lacks. The development environment overrides that URL in `config/development/hugo.toml` with the description on Sortie's main branch, so a local preview works before any release carries one. `HUGO_PARAMS_APIDESCRIPTIONURL` points a local build at another published description, and production never sets it.
