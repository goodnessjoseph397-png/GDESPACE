# GDESPACE by GDE

A single-file web app. Everything — styles, scripts, fonts, icons — is inside
`index.html`. There are no external requests and no build step.

**Build R130** · 2,032,518 bytes

---

## Publish it free on GitHub Pages

### Option A — the website (easiest, no terminal)

1. Go to **https://github.com/new**
2. Repository name: `gde` · set it **Public** · click **Create repository**
3. On the empty repo page click **uploading an existing file**
4. Drag **all three files** from this folder (`index.html`, `.nojekyll`, `README.md`)
   > On macOS press `Cmd + Shift + .` to see `.nojekyll` — it is a hidden file.
   > If your file picker will not show it, that is OK: skip it and use Option B,
   > which creates it for you.
5. Click **Commit changes**
6. Go to **Settings → Pages**
7. Under *Build and deployment* → **Source: Deploy from a branch**
8. **Branch: `main`** · **Folder: `/ (root)`** → **Save**
9. Wait 1–2 minutes. Your site is live at:

   **`https://YOUR-USERNAME.github.io/gde/`**

### Option B — terminal (creates `.nojekyll` for you)

```bash
cd gde-github
git init
git add .
git commit -m "GDESPACE by GDE"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/gde.git
git push -u origin main
```

Then **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.

---

## Using it from GitHub Copilot / VS Code

If you are working in Copilot and want to preview locally:

```bash
cd gde-github
python3 -m http.server 8000
```

Open **http://localhost:8000** — not the `file://` path. The app uses hash routing
(`#/login`, `#/app`) which works from a plain file too, but a local server matches
production behaviour.

---

## Why this works on GitHub Pages without configuration

- **No CSP to fight.** GitHub Pages sends no Content-Security-Policy header, so the
  inline `<style>` and `<script>` blocks run normally. (On hosts that *do* send a
  strict CSP, this same file needs `'unsafe-inline'` allowed — that is the single
  most common reason a single-file app renders blank after deploying.)
- **No rewrite rules needed.** Navigation is hash-based, so `#/app/wallet` never
  asks the server for a file. `200.html` / `404.html` tricks are unnecessary.
- **No absolute paths.** Every asset is `data:` or inline, so serving from
  `/gde/` rather than `/` changes nothing.
- **`.nojekyll`** stops GitHub's Jekyll processor from touching the file.

---

## Checking it worked

Open your URL and confirm:

- Background is near-black, headings use the Fraunces serif face
- The demo login button gets you to a dashboard
- Press F12 → Console — there should be **no** errors
- The build chip in the top bar reads **R130**

---

## What does NOT work the same way

- **A code repository is not a website.** Opening the repo page shows source code.
  You must enable Pages (step 6–8 above) to get the live URL.
- **Private repos** can serve Pages only on paid plans. Use **Public**.
- Do not publish through **GitHub Copilot Chat** — it edits code, it does not deploy.
  Copilot can help you *edit* this file; GitHub Pages is what *publishes* it.
