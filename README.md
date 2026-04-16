# seopreeshopy.sk

Presentation site for **seo pre e-shopy**, a Slovak SEO agency focused on e-commerce.

- Static site, vanilla HTML + CSS (no build step).
- Hosted on GitHub Pages from the `main` branch root.
- Custom domain: `seopreeshopy.sk` (set via `CNAME` file + DNS records at hostcreators).

## Local preview

```bash
python3 -m http.server -d . 8080
# open http://localhost:8080
```

## Deploy

Push to `main`. GitHub Pages picks up changes in ~30s.

## Custom domain setup

DNS records at the registrar (hostcreators):

- `A` `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `AAAA` `@` → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
- `CNAME` `www` → `simon3030e.github.io.`

After DNS propagates, enable *Enforce HTTPS* in repo → Settings → Pages.
