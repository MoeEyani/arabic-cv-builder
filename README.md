# Arabic CV Builder — Marketing Site

A static marketing + legal site for **Arabic CV Builder**, designed to be deployed to GitHub Pages (or any static host) and submitted to Paddle/LemonSqueezy/Polar.sh for merchant verification.

This is **separate** from the main product (which lives one level up in `D:\CV Builder\apps\web`). Decoupling marketing from product means legal updates don't require a product redeploy, and the marketing site can be a `git init` away from going live.

---

## What's inside

```
marketing-site/
├── index.html              # Home — Arabic (default)
├── pricing.html            # Pricing — Arabic
├── terms.html              # Terms of Service — Arabic
├── privacy.html            # Privacy Policy — Arabic
├── refunds.html            # Refund Policy — Arabic
├── en/
│   ├── index.html          # Home — English
│   ├── pricing.html
│   ├── terms.html
│   ├── privacy.html
│   └── refunds.html
├── assets/
│   └── style.css           # Single shared stylesheet (RTL-aware, logical CSS only)
├── .nojekyll               # Tells GitHub Pages not to run Jekyll preprocessing
└── README.md               # This file
```

**10 HTML pages + 1 stylesheet, zero build step.** Push and go.

---

## Deploy to GitHub Pages — step by step

### Option A: Project page (recommended for first time)

Your site URL will be: `https://<your-username>.github.io/arabic-cv-builder/`

1. **Create the GitHub repo**
   - Go to https://github.com/new
   - Repo name: `arabic-cv-builder` (or whatever you want — this becomes part of the URL)
   - Public visibility (required for free GitHub Pages)
   - Don't initialize with README/license — we already have files

2. **Initialize git and push** (run from `D:\CV Builder\marketing-site`)

   ```powershell
   cd "D:\CV Builder\marketing-site"
   git init
   git add .
   git commit -m "Initial commit: marketing site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/arabic-cv-builder.git
   git push -u origin main
   ```

3. **Enable Pages**
   - Repo → Settings → Pages
   - Source: **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)`
   - Click Save

4. **Wait 1-2 minutes**, then visit:
   `https://<your-username>.github.io/arabic-cv-builder/`

### Option B: User page (cleaner URL)

Your site URL will be: `https://<your-username>.github.io/` (no subpath).

Same steps as Option A, but the repo **must** be named exactly `<your-username>.github.io`. Each GitHub account can only have one user page, so save this for your "main" site.

---

## Submitting to Paddle

Once your site is live, Paddle's "Tell us about your website" form needs these URLs:

| Paddle field | Your URL |
|---|---|
| Web domain | `https://<your-username>.github.io/arabic-cv-builder/` |
| Pricing page | `https://<your-username>.github.io/arabic-cv-builder/pricing.html` |
| Terms of service | `https://<your-username>.github.io/arabic-cv-builder/terms.html` |
| Privacy policy | `https://<your-username>.github.io/arabic-cv-builder/privacy.html` |
| Refund policy | `https://<your-username>.github.io/arabic-cv-builder/refunds.html` |

### ⚠️ Realistic expectations

- **GitHub Pages `*.github.io` URLs get rejected by Paddle ~50% of the time** as "doesn't look like a business." If yours is rejected, the fix is a custom domain (see below).
- **Paddle also KYCs *you* as a merchant.** Yemen residency is on OFAC's sanctioned list — Paddle is very likely to reject regardless of how good your site is. Worth applying to find out, but have alternatives ready:
  - **Polar.sh** — newer, friendlier to indie devs in restricted jurisdictions
  - **Gumroad** — higher fees (~10%) but minimal merchant verification
  - **Stripe Atlas** — incorporates you as a Delaware LLC (~$500 once + ~$300/yr franchise tax). Unlocks Stripe + Paddle + LemonSqueezy.

---

## Upgrading to a custom domain (when ready)

When you're ready to point a real domain (e.g. `arabiccvbuilder.com`) at this site:

1. **Buy a domain** — Porkbun, Namecheap, Cloudflare Registrar. `.xyz`/`.site` TLDs are $1–3/year.

2. **Add a `CNAME` file** at the root of `marketing-site/`:

   ```
   arabiccvbuilder.com
   ```

3. **DNS configuration** on your domain registrar:

   For apex domain (`arabiccvbuilder.com`), add 4 A records pointing to:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

   For subdomain (`www.arabiccvbuilder.com`), add a CNAME pointing to:
   ```
   <your-username>.github.io
   ```

4. **In repo Settings → Pages**, enter your custom domain and tick "Enforce HTTPS" (wait a few minutes for the cert to provision).

A custom domain flips Paddle approval odds from ~50% to ~85%.

---

## Editing content

All content is plain HTML. To edit:

- **Hero text, features, pricing tiers:** open `index.html` / `pricing.html` (Arabic) and `en/index.html` / `en/pricing.html` (English).
- **Legal text:** edit `terms.html`, `privacy.html`, `refunds.html` and their `en/` mirrors.
- **Styling:** all visual changes in `assets/style.css`. Uses CSS custom properties at the top (`--color-accent`, `--color-warm`, etc.) for easy theming.

### After editing, redeploy:

```powershell
git add .
git commit -m "Update pricing tiers"
git push
```

GitHub Pages rebuilds in ~30-60 seconds.

---

## RTL / Arabic notes (don't break these)

The site follows the same rules as the main CV Builder app ([see CLAUDE.md §15](../CLAUDE.md)):

1. **Logical CSS properties only** — `padding-inline-start`, `margin-block-end`, `inset-inline-start`. Never `padding-left` / `margin-right`.
2. **`dir="rtl"` on Arabic pages, `dir="ltr"` on English pages.** One stylesheet serves both.
3. **Real Arabic content** — never paste Google-translated text. Ligature and BiDi bugs only surface with real Arabic.
4. **Font is Tajawal** (Google Fonts, preconnected for speed) on Arabic pages, Inter on English pages.
5. **Bilingual structure: `/` for Arabic, `/en/` for English.** Language switcher in nav + footer.

---

## Local preview

Open any HTML file directly in your browser:

```powershell
start "D:\CV Builder\marketing-site\index.html"
```

Or run a tiny local server (for cleaner URLs):

```powershell
# Python
python -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000`.

---

## ⚠️ Disclaimer on legal content

The Terms, Privacy Policy, and Refund Policy in this site are **solid starter templates** based on common SaaS practices and GDPR/Paddle requirements — but they are not legal advice. Before opening to real paying customers:

1. Have a lawyer in your operating jurisdiction review them.
2. Update Section 13 of the Terms ("Governing Law") to name your actual jurisdiction once you incorporate.
3. Update the Privacy Policy if you add/change sub-processors (e.g. switching from Gemini to Claude).

---

## License

Site content © 2026 Arabic CV Builder. Code structure (HTML/CSS scaffolding) — feel free to adapt.
