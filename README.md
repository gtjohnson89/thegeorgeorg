# The George Org

Public company site for **thegeorgeorg.org** — parent of mash.baby, Mutiny, and d-Tech.

Small static pages so the business has a live website (needed for toll-free SMS signup). No app server.

## Local

```bash
python3 -m http.server 8766 --directory site
# http://127.0.0.1:8766/
```

## Hosting

GitHub Pages (free). Every push to `main` publishes `site/` via `.github/workflows/pages.yml`. Custom domain is set by `site/CNAME`. (Moved off Fly on 2026-12-12.)

GoDaddy DNS:

| Type | Name | Value |
|------|------|--------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `gtjohnson89.github.io` |

Outlook email DNS (MX / SPF / autodiscover / Microsoft 365 CNAMEs) stays on GoDaddy and must not be removed when changing A / www.
