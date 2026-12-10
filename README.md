# Publish GDE — free public URL in under a minute

Your site is **one file**. `index.html` is the whole app: styles, scripts and fonts are
all inside it. Nothing else is required.

## Fastest option — Netlify Drop (no account needed to test, free URL)

1. Go to **https://app.netlify.com/drop**
2. Drag this entire `gde-publish` folder onto the page
3. You immediately get a public URL like `https://random-name-123.netlify.app`
4. Sign up (free) to keep it permanently

The `_headers` file in this folder makes Netlify send the correct
Content-Security-Policy automatically, so **inline styles and scripts are allowed**.

## Alternative — Vercel

```bash
npm i -g vercel
cd gde-publish
vercel --prod
```
`vercel.json` is already configured with the right CSP.

## Alternative — GitHub Pages (sends no CSP, so it just works)

```bash
cd gde-publish
git init && git add . && git commit -m "GDE"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/gde.git
git push -u origin main
```
Then: Settings → Pages → Source: `main` / root.

Your URL: `https://YOUR-USERNAME.github.io/gde/`

## Alternative — Cloudflare Pages

1. https://dash.cloudflare.com → Workers & Pages → Create → Pages
2. Upload assets → drag this folder
3. Free URL: `https://gde.pages.dev`

## What NOT to do

- Do not publish `upload/gde-app.html.gz` as your page unless the host sends
  `Content-Encoding: gzip`. Otherwise browsers download a binary file.
- Do not add a Content-Security-Policy that omits `'unsafe-inline'` — the page will
  render unstyled or blank. Every config file here already has it right.

## Verify after publishing

Open the URL and check:
- Background is near-black, headings use the serif (Fraunces) face
- Press F12 → Console: no "Refused to apply inline style" messages
