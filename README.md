# Day Food B2B Pilot — Design Doc

Static single-page HTML rendering of `deepsight-production-design-20260608-012426.md`. Self-contained: open `index.html` in a browser, no build step.

## Publish to GitHub Pages

Two paths — pick one.

### Path A — dedicated repo, served at the repo root

```bash
cd /Users/deepsight/code/dayfood-report-080626
git init
git add index.html README.md
git commit -m "Day Food B2B Pilot — design doc rev 3"

# create the repo via gh (public, under dayfood-mv org)
gh repo create dayfood-mv/dayfood-report-080626 --public --source=. --remote=origin --push

# enable Pages on main branch root
gh api -X POST "/repos/dayfood-mv/dayfood-report-080626/pages" \
  -f source[branch]=main -f source[path]=/
```

URL: `https://dayfood-mv.github.io/dayfood-report-080626/`

### Path B — existing repo, served from a subfolder

```bash
# from inside your existing Pages repo
mkdir -p dayfood-report-080626
cp /Users/deepsight/code/dayfood-report-080626/index.html dayfood-report-080626/
git add dayfood-report-080626
git commit -m "Add Day Food pilot design doc"
git push
```

URL: `https://<your-username>.github.io/<repo-name>/dayfood-report-080626/`

## Local preview

```bash
open index.html
# or, with a tiny HTTP server (only needed if you add subresources later)
python3 -m http.server 8000
```

## What's in the file

- Single self-contained `index.html` — all CSS inline, fonts from Google Fonts CDN
- Sticky sidebar TOC with active-section scrollspy (IntersectionObserver)
- Mobile-responsive (collapsing top drawer under 960px)
- Print-friendly (sidebar hidden, single column)
- No JS framework, no build step — works on any static host
