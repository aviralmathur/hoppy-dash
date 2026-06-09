# 👋 Hello World

A tiny, self-contained **Hello World** web app — a single `index.html` with HTML, CSS, and a sprinkle of JavaScript. No build step, no dependencies.

## ▶️ Run locally

Just open `index.html` in any browser, or serve it:

```bash
python -m http.server 5544
# then visit http://localhost:5544
```

## 🚀 Deploy on Vercel

This is a static site, so Vercel needs **zero configuration**.

1. Go to [vercel.com/new](https://vercel.com/new) and sign in.
2. Click **Import** next to this GitHub repository.
3. Leave all defaults (Framework Preset: **Other**, no build command, output dir = root).
4. Click **Deploy**.

Every push to the default branch will then redeploy automatically.

> Prefer the CLI? Run `npx vercel` from this folder and follow the prompts.
