# Sofiyan Electronics & Home Appliances — Website

A single-file static site (`index.html`, HTML/CSS/JS — no build step, no dependencies).

## Deploy to Vercel (2 minutes)

**Option A — Vercel dashboard (no CLI):**
1. Go to https://vercel.com/new
2. Choose "Deploy without Git" / drag-and-drop, and drop this folder (or just `index.html`) into the upload area.
3. Click **Deploy**. Vercel will detect it as a static site automatically — no framework preset needed.

**Option B — Vercel CLI:**
```bash
npm i -g vercel
cd this-folder
vercel
```
Follow the prompts (link/create a project) and it will give you a live URL. Run `vercel --prod` to push to production.

**Option C — GitHub:**
1. Push this folder to a new GitHub repo.
2. In Vercel, click **New Project** → import the repo.
3. Framework preset: **Other** (static). No build command needed. Deploy.

## Customizing
- Products/prices live in the `products` array near the bottom of `index.html` — edit name, cat, price, mrp, rating, grade, badge.
- Categories are in the `.cat-grid` section — icons are inline SVG, easy to swap.
- Brand colors are CSS variables at the top of the `<style>` block (`--ink`, `--blue`, `--teal`, etc).
- Replace the phone/email/address placeholders in the footer with real contact details before going live.
