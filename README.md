# jimmy-yang.dev

Personal technical blog — Rust, mathematics, cryptography, zero-knowledge proofs.

Built with [Zola](https://www.getzola.org), deployed to [Cloudflare Pages](https://pages.cloudflare.com).

## Tech Stack

| Component | Choice |
|---|---|
| Static Site Generator | Zola 0.22 |
| Math Rendering | KaTeX (auto-render, `$...$` and `$$...$$`) |
| Syntax Highlighting | Giallo (dual theme: github-light / github-dark) |
| Styling | Hand-written SASS, dark mode with toggle |
| Hosting | Cloudflare Pages (unlimited bandwidth, free) |
| CI/CD | GitHub Actions → Cloudflare Pages |

## Local Development

```bash
brew install zola        # macOS
zola serve               # http://127.0.0.1:1111
```

The site hot-reloads on file changes.

## Writing Posts

Create a new Markdown file in `content/posts/`:

```bash
content/posts/my-post.md
```

Front matter:

```toml
+++
title = "Post Title"
date = 2026-06-27

[taxonomies]
category = ["rust", "math"]
+++

<!-- more -->

Body content here. Use `$...$` for inline math, `$$...$$` for display math.
```

The `<!-- more -->` marker separates the excerpt (shown on the homepage) from
the full content.

## Deployment

### Option A: GitHub Actions (recommended)

1. Push this repo to GitHub.
2. In Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git**.
   - Or create an empty Pages project named `jimmy-yang-dev`.
3. Get API credentials:
   - **Account ID**: Cloudflare dashboard → right sidebar.
   - **API Token**: Create a token with `Cloudflare Pages:Edit` permission.
4. Add secrets to the GitHub repo:
   - `CLOUDFLARE_ACCOUNT_ID`
   - `CLOUDFLARE_API_TOKEN`
5. Push to `main`. The workflow in `.github/workflows/deploy.yml` builds and
   deploys automatically.

### Option B: Cloudflare Pages direct Git integration

1. In Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git**.
2. Select this repo.
3. Set build configuration:
   - **Build command**: `curl -sL https://github.com/getzola/zola/releases/download/v0.22.1/zola-v0.22.1-x86_64-unknown-linux-gnu.tar.gz | tar xz -C /usr/local/bin && zola build`
   - **Build output directory**: `public`
4. Deploy.

### Custom Domain

1. Cloudflare dashboard → **Pages → jimmy-yang-dev → Custom domains**.
2. Add `jimmy-yang.dev`.
3. Add a CNAME record pointing to the Pages project (or let Cloudflare manage
   DNS if the domain is on Cloudflare).
4. SSL is automatic.

## Project Structure

```
jimmy-yang.dev/
├── config.toml              # Zola configuration
├── content/
│   ├── _index.md            # Homepage
│   └── posts/
│       ├── _index.md        # Posts listing
│       └── tate-edit-distance.md
├── templates/
│   ├── base.html            # Base layout
│   ├── index.html           # Homepage
│   ├── page.html            # Single post
│   ├── section.html         # Post listing
│   ├── taxonomy_list.html   # Category listing
│   ├── taxonomy_single.html # Posts in a category
│   ├── 404.html
│   └── partials/
│       ├── head.html        # <head> with KaTeX
│       ├── nav.html         # Navigation + theme toggle
│       └── footer.html
├── sass/
│   └── main.scss            # All styles
├── static/
│   ├── favicon.svg
│   └── _headers             # Cloudflare cache headers
└── .github/workflows/
    └── deploy.yml           # CI/CD
```

## Cloudflare Pages vs Vercel

| | Cloudflare Pages | Vercel |
|---|---|---|
| Bandwidth | Unlimited (free) | 100 GB/month, then paid |
| CDN | 300+ locations | ~100 |
| Static site support | Perfect fit | Fine, but overkill |
| Overages | None | $40/100GB |
| Build minutes | 500/month free | 6000 min/month free |

Cloudflare Pages wins for a static blog: unlimited bandwidth, no overage risk,
equally simple setup.
