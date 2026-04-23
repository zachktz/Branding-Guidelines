# Your Social HQ — Claude Code Handoff

Drop this folder into your project when redesigning the dashboard. Everything you need to match the brand is here.

## Files

| File | What it is |
|------|------------|
| `tokens.css` | All colors, fonts, spacing, shadows as CSS custom properties. Import this first. |
| `tokens.json` | Same tokens in JSON (Tailwind/Style Dictionary-compatible). |
| `stamp.svg` | The logo (primary, ink variant). Use as-is for headers, footers, loading states. |
| `stamp-cream.svg` | Cream version for dark backgrounds. |
| `stamp-pink.svg` | Pink accent version. |
| `wordmark.svg` | Horizontal lockup (stamp + "YOUR SOCIAL HQ" wordmark). |

## How to use (paste this into your Claude Code prompt)

> Use `tokens.css` for ALL colors, fonts, and spacing. Do not invent new values.
>
> **Type system:**
> - Display (big headlines): `Archivo Black`, heavy, tight tracking, lowercase-or-mixed
> - Serif italic accents (words like "social" or key emphasis): `Instrument Serif` italic
> - Body + UI text: `Instrument Sans`
> - Small labels & section headers: `Instrument Sans` 600, uppercase, tracking `0.18em`
>
> **Palette rules:**
> - Ink (#0A0A0E) + Cream (#F4EEDD) are the two "papers." One is always the base.
> - Pink (#FF2D6B) is an ACCENT ONLY. Use for CTAs, key stats, stars, occasional highlights. Never as a large fill.
> - Hairlines and dividers: `--yshq-line` on cream, 10% cream on ink.
>
> **Voice:**
> - Confident, direct, no filler. "Short-form video for brands that mean business."
> - Never corporate-speak. Never emoji.
>
> **Spacing:** use the `--yshq-space-*` scale. Default gap between sections: `--yshq-space-7` (48px). Default inside cards: `--yshq-space-5` (24px).
>
> **Radius:** `--yshq-radius-md` (8px) on cards, `--yshq-radius-sm` (4px) on buttons. Full pills (`--yshq-radius-full`) only on status badges and accent chips.

## Fonts

Load from Google Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Archivo+Black&family=Instrument+Sans:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">
```

## Brand doc

The full brand guidelines (tone, logo rules, do/don't, examples) are in `../04-brand-doc/`. Open `guidelines.html` in a browser.
