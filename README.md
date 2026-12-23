# shawnfang.com

Personal website of Shawn Fang — single static page, no build step.

## Deploy (Cloudflare Pages)

1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git
2. Select this repository
3. Framework preset: None · Build command: (empty) · Output directory: `/`
4. Project → Custom domains → add `shawnfang.com` (and `www.shawnfang.com` if desired)

Every push to `main` redeploys automatically.
