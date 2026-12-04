# rithmo.net — GitHub Pages Static Site

Static HTML/CSS redesign of **https://www.rithmo.net/** featuring **https://rithmomachia.club/** prominently alongside the classic Godot browser build, rules booklet (PDF), animated games, and Professor Pyramid video tutorials.

## Site Structure & Preserved URLs

All paths from the original Google Sites build remain intact so existing bookmarks and blog citations do not break:

- `/` (`index.html`) — Redesigned Home page (Hero CTA, 2-column Play Online showcase, 2-column Tutorials/Rules media zone, piece movement guide, persistent footer)
- `/about` (`about/index.html`) — Historical & mathematical overview
- `/project-page` (`project-page/index.html`) — Web, Godot, and open-source Python/SageMath/Blender software overview
- `/home` (`home/index.html`) — Automatic redirect to `/` for legacy Google Sites `/home` links
- `CNAME` — Pre-configured for `www.rithmo.net`
- `.nojekyll` — Ensures fast, unmodified static serving on GitHub Pages

## Quick Deploy to GitHub Pages

1. Create a new public repository on GitHub (for example, `wdjoyner/rithmo-net`).
2. Unzip this folder and push the files from the terminal:

```bash
cd rithmo-net-gh-pages
git init -b main
git add .
git commit -m "Initial redesigned rithmo.net static site"
git remote add origin git@github.com:wdjoyner/rithmo-net.git
git push -u origin main
```

3. On GitHub, open **Settings -> Pages**:
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
   - Once your live preview at `https://wdjoyner.github.io/rithmo-net/` looks the way you want, confirm **Custom domain** is `www.rithmo.net` and check **Enforce HTTPS** after DNS propagates.
   *(Note: If you want to preview on `wdjoyner.github.io/rithmo-net/` **before** switching your live domain away from Google Sites, temporarily delete or rename the `CNAME` file before pushing, then re-add `CNAME` when ready to cut over DNS.)*

## Cutting Over Custom Domain DNS (Squarespace Domains)

When you are ready to switch `rithmo.net` from Google Sites (`ghs.googlehosted.com` / `216.239.32.21`...) to GitHub Pages:

1. In Squarespace **DNS Settings** for `rithmo.net`, replace the existing records with:
   - **`CNAME` record:** Host `www` -> `wdjoyner.github.io`
   - **Four `A` records** for `@` (root `rithmo.net` — GitHub Pages automatically redirects `rithmo.net` to `www.rithmo.net` for you!):
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
2. Wait 15-60 minutes for DNS propagation, then check **Enforce HTTPS** in your GitHub repository's **Settings -> Pages**.
