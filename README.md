# safa.chat — marketing site

Static marketing site for [Safa](https://safa.chat), a voice-first Hebrew learning app.
Two pages, one stylesheet, zero build step. Hosted on GitHub Pages at the apex domain
`safa.chat`.

## Structure

```
.
├── index.html          # Landing page
├── privacy.html        # Privacy policy
├── assets/
│   ├── styles.css      # Shared styles for both pages
│   └── favicon.svg     # Site icon (navy square + ש)
├── CNAME               # Tells GitHub Pages to serve at safa.chat
├── .nojekyll           # Disables GitHub Pages' Jekyll processing
├── APP-BRIEF.md        # Product context (not published)
└── PRIVACY-POLICY.md   # Source-of-truth privacy text (not published)
```

Only files at the repo root and `assets/` are served on the web.

## Local preview

Any static file server works. From this folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploying

Pushing to the default branch on GitHub automatically publishes the site.
GitHub Pages must be configured once, in the repo's **Settings → Pages**:

- **Source**: Deploy from a branch
- **Branch**: `main` (or whichever default) — folder `/` (root)
- **Custom domain**: `safa.chat` (matches the `CNAME` file)
- **Enforce HTTPS**: on (available once the DNS + certificate resolve)

## DNS

`safa.chat` is served at the apex, so it uses A/AAAA records pointing to GitHub Pages' IPs
plus an optional CNAME for `www`:

```
Type   Host   Value
A      @      185.199.108.153
A      @      185.199.109.153
A      @      185.199.110.153
A      @      185.199.111.153
AAAA   @      2606:50c0:8000::153
AAAA   @      2606:50c0:8001::153
AAAA   @      2606:50c0:8002::153
AAAA   @      2606:50c0:8003::153
CNAME  www    <github-username>.github.io.
```

## Editing the privacy policy

`PRIVACY-POLICY.md` is the source-of-truth text. `privacy.html` is the published version.
When you change one, update the other so they stay in sync.
