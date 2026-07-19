# SiteNinja — MVP Lite

A lightweight AI-styled website auditor. Drop in a homepage URL and get a scored report across **7 categories** — Clarity, Trust, SEO, UX, Conversions, Accessibility, Performance — with prioritized, plain-English fixes. Under 60 seconds, no build step, no server.

This repo is the **MVP Lite** version described in `SiteNinja_MVP_Lite_Paper`: a single, dependency-free `index.html` that runs the full audit engine client-side, so you can try the real concept today without standing up Next.js, Supabase, or an OpenAI key.

**[Live demo →](#deploying)** (deploy in ~1 minute with GitHub Pages, see below)

---

## What it actually does

Open `index.html` in a browser (or host it anywhere), enter a URL, and it will:

1. Try to fetch the homepage's HTML (via a public read-only proxy, since browsers block cross-origin requests to arbitrary sites).
2. If fetching is blocked — many sites block proxies/bots — paste the page's HTML directly (View Source → paste), or click **"Try a demo audit"** to see the full report on a bundled sample page with no network required.
3. Run **43 heuristic checks across 7 categories** and compute a 0–100 score.
4. Render a ranked list of fixes, worst offenders first, with severity tags, plus a radar chart and per-category breakdown.
5. Compare against your previous run this session (score delta shown automatically).
6. Download the report as `.txt` (human-readable) or `.json` (structured, for piping into other tools).

Everything runs in the browser. Nothing is sent to a server you don't control, and nothing is persisted after you close the tab.

### The checks (v0.2 — 43 checks)

| Category | Examples of what's checked |
|---|---|
| Clarity | Title present & right length, exactly one H1, H1 length, enough homepage copy, supporting subheadings |
| Trust | HTTPS, social proof/testimonials, authority signals, contact info, privacy policy link, terms link, footer |
| SEO | Meta description, alt text coverage, `noindex` check, canonical tag, favicon, Open Graph tags |
| UX | Mobile viewport tag, nav size, content actually renders, no empty/generic links, `<nav>` landmark |
| Conversions | Clear CTA, CTA above the fold, a way to convert, pricing/offer clarity, risk-reducing language |
| Accessibility | `lang` attribute, form field labels, alt text, no empty links, `<main>` landmark, no ambiguous link text |
| Performance | HTML weight, script count, render-blocking scripts, image width/height attributes, stylesheet count, inline style count |

This is intentionally a **heuristic** engine, not an AI model — it's the "Lite" in MVP Lite. It gets you a real, working product loop today. Swapping in true AI-generated scoring/recommendations (per the original tech stack) is the natural next step — see [Roadmap](#roadmap).

### What's new in this upgrade (v0.2 → v0.3 — "sale ready")

`index.html` is now a full landing page wrapped around the same audit engine, structured the way you'd actually launch it:

- **Sticky nav** with anchor links (How it works / What we check / Pricing / FAQ) and a mobile menu
- **How it works** (3 steps) and **What we check** (7-category feature grid) sections for people who land before they trust you
- **Pricing section** — Free / Pro / Agency tiers, clearly marked as illustrative so you can drop in real numbers
- **Live paywall demo** — every report shows your top 3 fixes free; the rest render blurred behind an "Upgrade to Pro" overlay linking to Pricing. Change `FREE_FIX_LIMIT` in the script to adjust or remove the gate
- **Waitlist capture** — email input that shows a success state (in-memory only — see "Before you charge money" below to wire it up)
- **FAQ accordion**
- **Footer legal links** (Privacy / Terms / Contact) that open a modal, clearly flagged as placeholder text
- Favicon and Open Graph/Twitter meta tags for link previews
- Still one dependency-free HTML file, same declarative `check()` pattern in the audit engine — the marketing shell adds sections, not architecture

### Before you charge money

This is launch-shaped, not launch-complete. Before taking payment or real signups:

1. **Replace the legal placeholders.** Click Privacy/Terms in the footer — they're explicitly flagged as placeholder text. Get real Privacy Policy and Terms of Service content (a lawyer or a service like Termly/Rocket Lawyer) before collecting emails or payments.
2. **Wire the waitlist form** (`#waitlistForm` in the script) to a real service — Mailchimp, ConvertKit, Resend, or a Supabase table — instead of the current in-memory success message.
3. **Wire the pricing buttons** to real Stripe Checkout links or a `/pricing` flow once you have products set up in Stripe.
4. **Add a real OG image** at `/og-image.png` (1200×630) — the meta tag is already there, pointing at a file that doesn't exist yet.
5. **Set `FREE_FIX_LIMIT`** in the script to whatever your actual free-tier limit will be (or delete the gating block in `renderReport()` if you're launching free-only).
6. Swap the placeholder `$19` / `$79` pricing for real numbers once you've decided on them.

### Crypto payments (ETH / USDT via wallet connect)

The Pro and Agency cards show a live-ish ETH price and a fixed USDT price, plus **Pay in ETH** / **Pay in USDT** buttons. Clicking one connects the visitor's browser wallet (MetaMask, Coinbase Wallet, Brave Wallet, or anything that injects `window.ethereum`) and sends the payment directly from their wallet to yours. No processor, no library, no build step.

**What this is:** a real, working payment scaffold — wallet connect and the transaction itself both work today.
**What this isn't:** a payment system. There's no backend, so nothing verifies the transaction landed or automatically grants access. Treat a successful send the same way you'd treat a bank transfer notification — you still have to check it arrived and flip the person's access yourself (or build that automation).

Before you flip this on for real:

1. **Set `RECEIVE_ADDRESS`** in the script to your own wallet. It ships pointing at `0x000…dEaD` (Ethereum's well-known burn address) on purpose — the code refuses to send a transaction until you change it, so nobody can accidentally pay an address you don't control.
2. **USDT payments assume Ethereum mainnet.** The USDT contract address is chain-specific; the code requests a mainnet switch before sending, but if you want Polygon, Arbitrum, BSC, etc., swap in that chain's USDT contract address and chain ID.
3. **This only supports injected browser wallets** (MetaMask and similar extensions), not the full WalletConnect protocol (QR-code pairing with mobile wallets like Trust Wallet or Rainbow). Adding that means pulling in the WalletConnect/Web3Modal SDK via a CDN `<script>` tag — a reasonable next step, but it's an added dependency, so it's left out of this zero-dependency build.
4. **You need a way to confirm payment landed** before granting Pro access — polling the transaction hash, running a lightweight indexer, or using a service like a payment API that watches an address for you. Right now a "submitted" status just means the wallet accepted the request, not that it confirmed on-chain.
5. Accepting crypto payments may carry tax/regulatory obligations that vary by where you and your customers are — worth checking before you rely on it as a real payment rail.

---

## Why fetching sometimes fails (and what to do)

Browsers enforce CORS: a webpage can't just fetch the raw HTML of an arbitrary third-party site. This build tries a couple of public read-only proxies (`r.jina.ai`, `allorigins.win`) as a best-effort workaround, which works for a lot of sites but not all (some block proxies, some require JS rendering, some rate-limit).

When it fails, use the **"Paste HTML instead"** toggle: View Source on the target page (`Ctrl/Cmd+U`), copy, paste into the box, and it audits the pasted markup instead. This is the same reason the real MVP's tech stack (see paper) uses **Playwright** server-side — a real backend crawler doesn't hit CORS at all.

---

## Running it

No build, no install:

```bash
# just open it
open index.html        # macOS
start index.html        # Windows
xdg-open index.html      # Linux
```

Or serve it locally (needed if your browser blocks `fetch` from `file://` URLs):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

Easiest path is **GitHub Pages**, since this is a static file:

```bash
git init
git add .
git commit -m "SiteNinja MVP Lite"
git branch -M main
git remote add origin https://github.com/<your-username>/siteninja-mvp.git
git push -u origin main
```

Then in the repo: **Settings → Pages → Deploy from branch → `main` / root**. Your live demo will be at `https://<your-username>.github.io/siteninja-mvp/`.

> Claude can't create or push to a GitHub repo directly (no live network access in this environment) — the commands above are the fastest way to get this into your own GitHub and hosted.

---

## Project structure

```
siteninja-mvp/
├── index.html      # entire app: markup, styles, audit engine
├── README.md
├── LICENSE
└── .gitignore
```

Single file on purpose — it's the fastest way to validate the core loop (URL in → prioritized report out) before investing in the full stack below.

---

## Roadmap: from Lite → Full MVP

Per the original product paper, the full version adds a real backend:

| Layer | Planned tech |
|---|---|
| Frontend | Next.js, React, Tailwind CSS |
| Backend | Next.js API Routes, TypeScript |
| Database | Supabase (Auth + Postgres + Storage) |
| AI scoring | OpenAI Responses API |
| Crawling | Playwright (real browser render, no CORS issues) + Cheerio + Lighthouse (real performance metrics) |
| Payments | Stripe |
| Hosting | Vercel |

**Suggested build order:**
1. Next.js API route that runs Playwright server-side to fetch + screenshot the homepage (removes the CORS/proxy limitation entirely).
2. Pipe extracted content + Lighthouse metrics into the OpenAI Responses API for AI-generated scoring/recommendations, replacing the heuristic engine here (the heuristics can stay as a cheap pre-check/fallback).
3. Supabase for auth + storing report history.
4. Stripe for paid tiers (e.g. PDF export, more audits/month).
5. Later: competitor comparison, weekly monitoring, AI rewrite suggestions, PDF reports, team workspaces.

The heuristic engine in this repo (`buildReport()` in `index.html`) is written so each check is a single declarative line — it's meant to be easy to port into a server-side scoring function once you're ready to move to the full stack.

---

## License

MIT — see `LICENSE`.
