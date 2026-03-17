# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Website for **Streatham Common Kite Day 2026** — a free, family-friendly annual kite festival on Streatham Common, South London (26th edition). Event date: **Sunday 10th May 2026, 11:00am BST**.

The site is a single-page static HTML file with all CSS and JS inlined. No build system, no framework, no dependencies beyond Google Fonts CDN.

## Architecture

- `src/streatham-kite-day-2026.html` — The entire website (single self-contained HTML file with inline `<style>` and `<script>` blocks)
- `README.md` — Project briefing document: event details, brand guidelines, design requirements, content strategy
- `docs/` — Reserved for supplementary assets (currently empty)

## Development

Open the HTML file directly in a browser — no build step or server required:

```
open "src/streatham-kite-day-2026.html"
```

## Brand & Design Tokens

Defined as CSS custom properties in `:root`:

| Token | Value | Usage |
|---|---|---|
| `--sky` | #4AB3E8 | Primary sky blue |
| `--sun` | #FFD94A | Accent yellow |
| `--coral` | #FF6B4A | Accent coral/CTA |
| `--ink` | #1A2340 | Dark text |
| `--sky-pale` | #D6EEFC | Page background |

- **Heading font:** Fredoka One (via Google Fonts)
- **Body font:** Nunito (via Google Fonts)
- **Handwritten accent:** Caveat (via Google Fonts)

## Key Design Decisions

- Mobile-first responsive design — most visitors check schedules on their phones at the event
- Animated CSS sky background with floating clouds and kites (no canvas/WebGL)
- Countdown clock targeting 10 May 2026 11:00 BST
- All content is inline — no external data files or CMS yet
- No e-commerce or ticketing (free event)
- Logo asset is white-on-transparent (`kite_day_logo_white.jpg`) requiring dark/coloured backgrounds

## Content Source of Truth

All event details (schedule, vendors, kite pros, community groups) are documented in `README.md`. When updating site content, cross-reference the README to ensure accuracy.
