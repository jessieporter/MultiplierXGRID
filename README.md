# GRID Alternatives × Multiplier — India EOR Microsite

A single-page informational microsite for sharing with GRID Alternatives as part of a Multiplier EOR sales conversation. No build tools, no dependencies, no server required.

## Files

- `index.html` — the microsite (self-contained, open in any browser)
- `README.md` — this file

## How to use

**Share directly:** Send `index.html` as an email attachment. The recipient opens it in any browser — no internet connection required except to load Google Fonts.

**Host it:** Drop `index.html` onto any static host (Netlify, GitHub Pages, Vercel, an S3 bucket) and share the URL.

## What's inside

- **Hero** with calendar booking link
- **Stats bar** — key Multiplier numbers at a glance
- **How it works** — EOR model explained for a nonprofit audience
- **Benefits & Compensation** — health plans (ICICI Bronze/Silver/Gold), EPF/PF, ESI, gratuity, overtime, fringe benefits, equity incentives
- **Statutory leave table** — all 7 leave types with entitlements and rules
- **2026 India public holidays** — all 12 dates
- **India income tax brackets** — FY 2025-26 slab table
- **Employment law & compliance** — termination, contracts, who owns what, POSH Act, future entity transition
- **Pricing** — flat-fee model, invoice cycle, deposit explanation
- **Onboarding timeline** — Day 0 through Day 7
- **Trust section** — G2 rating, scale stats, notable clients
- **CTA** with calendar booking link

## Customization

All editable content is plain HTML — no framework or build step needed. Key things to update:

| What | Where |
|------|-------|
| Calendar link | Two `<a>` tags in hero + CTA section, and the nav `Book a Call` button |
| Multiplier link | Footer `<a href="https://www.usemultiplier.com/india">` |
| Stats bar numbers | `.stats-inner` section |
| Brand colors | CSS variables in `:root` (`:--g9` through `--g0`) |

## Tech

Plain HTML + CSS + vanilla JS (one 10-line toggle function, now removed since accordions were replaced with inline content). Google Fonts loaded via CDN (`DM Serif Display` + `DM Sans`). No npm, no bundler, no frameworks.
