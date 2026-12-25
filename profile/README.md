# Photo Engine

A headless engine for photographer websites — and the code behind my own photography site.

It powers a portfolio of photo series, a gallery of best works and, later, sales of digital files and prints.

| Repo | Role | Stack |
|---|---|---|
| [api](https://github.com/photo-engine/api) | The engine: content, photos, publishing | Node, Fastify, OpenAPI, sharp, Postgres, Cloudflare R2 |
| [admin](https://github.com/photo-engine/admin) | Admin panel for the photographer | React, Vite |
| [website](https://github.com/photo-engine/website) | Public multilingual site (the theme) | Next.js static export, Cloudflare |

```mermaid
flowchart LR
  admin["admin<br/>React + Vite"] -->|REST| api["api<br/>Fastify + OpenAPI"]
  api --> db[("Postgres<br/>Neon")]
  api --> r2[("Photos<br/>Cloudflare R2")]
  api -->|deploy hook| build["website build<br/>Next.js"]
  build -->|public endpoints| api
  build --> site["Static site<br/>Cloudflare"]
  r2 -->|CDN| site
```

## Highlights

- **Static public site** — fast, cheap to host, nothing for visitors to wait on.
- **Multilingual by design** — English and Ukrainian, with `/en/` and `/uk/` URLs and hreflang; adding a language needs no code changes.
- **Image pipeline** — uploads become AVIF/WebP variants; metadata is stripped except copyright.
- **API-first** — the OpenAPI spec generates typed clients for the admin and the website.
- **Engine and theme are separate** — the same engine can serve a different design.

## Status

Work in progress. The `api` has its foundation and database schema in place, and its endpoints come next; `admin` and `website` come after that. See the [roadmap](https://github.com/orgs/photo-engine/projects/1) for details.

---

Built by **Polina Prokofieva** — photographer and developer.

[LinkedIn](https://www.linkedin.com/in/polina-prokofieva-182a2416a/) · [Instagram](https://www.instagram.com/p.polina.photo)
