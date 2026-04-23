# Claude Code · Dashboard Redesign Brief

Paste this whole file into Claude Code (or attach this folder) when kicking off the dashboard redesign.

---

## The job

Redesign the Your Social HQ dashboard to match the new brand. Use `tokens.css` for every color, font, and spacing value — do not invent new ones.

## Files in this folder

| File | What it's for |
|------|---------------|
| `tokens.css` | All brand design tokens as CSS variables. Import this first in your global stylesheet. |
| `tokens.json` | Same tokens in JSON for Tailwind or a design-token pipeline. |
| `stamp.svg` | Logo, ink variant — use in headers, footers, loading states. |
| `stamp-cream.svg` | Logo for dark backgrounds. |
| `stamp-pink.svg` | Logo for accent moments (empty states, confetti celebrations). |
| `wordmark.svg` | Full lockup: stamp + "YOUR social HQ" wordmark for marketing surfaces. |

## Rules for Claude Code

### Palette

- **Two papers.** Every screen lives on either `--yshq-ink` (#0A0A0E) or `--yshq-cream` (#F4EEDD). Pick one as the base. Cards/surfaces on the ink paper use `--yshq-ink-soft` (#1A1A22). Cards on cream use `--yshq-cream-soft` (#EFE8D4).
- **Pink is an accent.** `--yshq-pink` (#FF2D6B) is reserved for: primary CTAs, key numbers/stats, the stars in the stamp, active-state indicators. **Never use pink as a large fill.** If a screen has more than ~10% pink coverage, it's wrong.
- **Muted text** uses `--yshq-ink-muted` (#6B6B78) on cream, or 50% cream on ink.
- **Hairlines** are 1px, `--yshq-line` on cream backgrounds, or `rgba(244,238,221,.1)` on ink.

### Typography

- **Big numbers & hero headlines:** `--yshq-font-display` (Archivo Black). Heavy, tight tracking, mixed case. No ALL CAPS except for the small label style.
- **Emphasis words** — words like "social," "video," or a highlighted outcome: `--yshq-font-serif` (Instrument Serif), italic, same size as surrounding display text. This is the brand's signature move — a word of italic serif inside an otherwise block-heavy line.
- **Body copy, UI labels, table data:** `--yshq-font-sans` (Instrument Sans).
- **Micro-labels** (section headers like "CLIENTS" or "THIS MONTH"): Instrument Sans 600, UPPERCASE, `letter-spacing: 0.18em`, small (11–13px), muted color.

### Spacing & shape

- Use the `--yshq-space-*` scale. No magic numbers.
- Cards: `--yshq-radius-md` (8px). Buttons: `--yshq-radius-sm` (4px). Status badges/chips: `--yshq-radius-full`.
- Shadows are subtle — only `--yshq-shadow-sm` or `-md`. Never heavy drop shadows.

### Voice in UI copy

- Direct, confident, no filler.
- Never corporate-speak ("leverage," "synergy," "empower").
- Never emoji.
- Write like Zach and Carson talk: short sentences, occasional italic serif emphasis.

### Examples of the look

- Brand guidelines doc: `../04-brand-doc/YSHQ-Brand-Guidelines.html`
- LinkedIn banner: `../02-social/02-linkedin-company-banner-1128x191.png`
- X header: `../02-social/05-x-twitter-header-1500x500.png`

### Font loading

```html
<link href="https://fonts.googleapis.com/css2?family=Archivo+Black&family=Instrument+Sans:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">
```

---

## Good first task for Claude Code

Before redesigning anything, create a demo page that shows:
1. A button bar (primary, secondary, ghost) using the tokens
2. A card with a big display number + italic-serif emphasis word + muted label
3. A small stat strip with 3 stats side by side
4. A data table row with muted headers

If those four components feel on-brand, the rest of the dashboard will follow.
