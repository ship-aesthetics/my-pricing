# My Pricing Page 💼

> Honest freelance pricing. No hidden costs. No "it depends." Built to be used for real.

---

## Before You Deploy — Personalise These

Search for every `↓ UPDATE` comment in `index.html` and replace:

| What | Where |
|---|---|
| Your name | `.name-title` in masthead |
| Availability date | Masthead right column |
| Updated date | Sub-row + footer |
| WhatsApp number | `.btn-ink` href — replace `91XXXXXXXXXX` |
| Email address | `.btn-outline` href |
| Footer name + year | `<footer>` at bottom |

That's it. Everything else — pricing, packages, process — is ready to use or tweak to match your rates.

---

## Adjust the Pricing

All prices are in the `<div class="pricing-grid">` section:

- **Landing Page** — currently ₹8,000 · 5–7 days
- **Full Site** — currently ₹18,000 · 10–14 days
- **Custom** — "Let's talk"

Add-ons are in `.addons-grid`. Edit freely.

---

## Why Publish Your Prices

- Filters out timewasters before the first message
- Signals confidence — people trust devs who know their worth
- Clients who read your full pricing page are pre-qualified
- The page itself becomes content — people screenshot and share it

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | None — vanilla HTML/CSS |
| Fonts | Libre Baskerville + IBM Plex Mono |
| Images | Zero |
| Build step | None |
| Deploy | Vercel static |

---

## Deploy

```bash
git init
git add .
git commit -m "💼 My pricing page — day 8"
git remote add origin https://github.com/YOUR_USERNAME/my-pricing.git
git push -u origin main
```

Vercel → New Project → Import → Deploy. No config needed.

**GitHub repo name:** `my-pricing`

---

## Project Structure

```
my-pricing/
├── index.html   ← entire page
├── .gitignore
└── README.md
```

---

*Built in under an hour. Day 8 of building in public.*