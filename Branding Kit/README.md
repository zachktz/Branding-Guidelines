# Your Social HQ — Brand Kit

Everything you need to apply the brand. One folder, organized by where you'll actually use it.

## 📁 Folder guide

### `/01-logos/`
Raw logo files. SVG (infinite resolution) and PNG (for platforms that don't accept SVG).

| File | When to use |
|------|-------------|
| `stamp-ink.svg` | Primary — dark backgrounds, most contexts |
| `stamp-inverted.svg` | Cream stamp for dark/photo backgrounds |
| `stamp-pink.svg` | Bold accent — sparingly, hero moments only |
| `stamp-outline.svg` | Minimal version — watermarks, subtle UI |
| `stamp-cream-on-ink.svg` | Cream disk with ink elements |
| `stamp-mini-*.svg` | HQ-only, no ring/stars — for favicons, tiny sizes |
| `wordmark-stacked.svg` | Full lockup: stamp + "YOUR social HQ" wordmark |
| `stamp-{variant}-{500,1000,2000}px.png` | PNGs for platforms without SVG support |
| `favicon-512.png` | Browser tab icon source |

### `/02-social/`
Ready-to-upload social media assets. Drop straight into the platform.

| File | Platform | Size |
|------|----------|------|
| `01-profile-picture-1080x1080.png` | Instagram, TikTok, YouTube, LinkedIn PFP | 1080×1080 |
| `01b-profile-picture-pink-1080x1080.png` | Alt pink version | 1080×1080 |
| `01c-profile-picture-cream-1080x1080.png` | Alt cream version | 1080×1080 |
| `02-linkedin-company-banner-1128x191.png` | LinkedIn Company Page banner | 1128×191 |
| `03-linkedin-zach-katz-1584x396.png` | Zach's LinkedIn personal banner | 1584×396 |
| `04-linkedin-carson-fassett-1584x396.png` | Carson's LinkedIn personal banner | 1584×396 |
| `05-x-twitter-header-1500x500.png` | X/Twitter profile header | 1500×500 |
| `email-signatures.html` | Open in browser, copy the formatted card into Gmail |

### `/03-for-claude-code/`
**Give this folder to Claude Code when you redesign the dashboard.**

- `tokens.css` — all brand colors, fonts, spacing as CSS variables
- `tokens.json` — same in JSON (Tailwind-friendly)
- `stamp.svg`, `stamp-cream.svg`, `stamp-pink.svg`, `wordmark.svg` — logos
- `README.md` — handoff prompt you can paste into Claude Code

### `/04-brand-doc/`
- `YSHQ-Brand-Guidelines.html` — full standalone brand doc. Open offline, share with partners/printers/designers. Works without internet.

---

## Quick-start: most common tasks

**Put the logo on Instagram:** Upload `02-social/01-profile-picture-1080x1080.png` as your PFP.

**Put a banner on LinkedIn (company):** Upload `02-social/02-linkedin-company-banner-1128x191.png`.

**Put a banner on Zach's LinkedIn:** Upload `02-social/03-linkedin-zach-katz-1584x396.png`.

**Add email signature:** Open `02-social/email-signatures.html` in your browser, select the signature card, copy, paste into Gmail settings.

**Hand off to Claude Code:** Zip `/03-for-claude-code/`, attach it, paste the prompt inside its README.md.

**Share the brand book:** Send `/04-brand-doc/YSHQ-Brand-Guidelines.html` — it's one self-contained file.

---

## Brand at a glance

**Colors**
- Ink `#0A0A0E` · Cream `#F4EEDD` · Pink `#FF2D6B`

**Type**
- Display: Archivo Black · Serif italic: Instrument Serif · UI/body: Instrument Sans

**Voice**
- Short-form video for brands that mean business.

---

Built by Zach Katz & Carson Fassett · San Diego
