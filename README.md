# runbooks.cloud

Static landing page for [Runbook Cloud](https://runbooks.cloud), served from GitHub Pages.

## Local preview

Open `index.html` directly in a browser or serve the directory locally:

```bash
python3 -m http.server 8080
```

## DNS (GitHub Pages)

Configured via `CNAME` (`runbooks.cloud`) with apex `A` records pointing to GitHub Pages (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and `www` `CNAME` pointing to `runbook-cloud.github.io`.
