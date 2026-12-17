# NityaPath • ବୈଦିକ ଦିନଚର୍ଯ୍ୟା (v1.0.0)
Built by **NEXORA AI (PROJ-001)** — Free-tier, 100% offline-first Progressive Web App.

## Option A — Cloudflare Pages Direct Upload (Recommended, ~30 sec, $0)
1. Go to Cloudflare Dashboard -> Workers & Pages -> Create -> Pages -> Direct Upload.
2. Name the project `nityapath`.
3. Upload this zip file (`nityapath_pwa_deploy_v1.zip`).
4. Click **Deploy site** to receive your live HTTPS URL (e.g., `https://nityapath.pages.dev`).

## Option B — GitHub Pages (`dkanha283-hub`, $0)
1. Create a public repo named `nityapath`.
2. Upload all 5 files (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) to the root of `main`.
3. Settings -> Pages -> Deploy from branch `main` / `(root)`.

## Rollback Plan
In Cloudflare Pages: Deployments -> select previous version -> **Rollback to this deployment**.
