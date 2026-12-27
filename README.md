# 💧 Water Saving Steroid

**Litres saved, fixture by fixture.**

Built for households, landlords and gardeners: twelve calculators that answer in seconds, plus a local **Fixtures & fixes** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Water Saving Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/water-saving-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Fixtures & fixes board (for example: Fix dripping tap / bathroom).

## The 12 tools

- **Shower water use** (L) — fields: Minutes, Flow (L/min)
- **Shorter shower saving** (L/year) — fields: Minutes saved, Flow (L/min), Showers per week
- **Toilet flush saving** (L/day) — fields: Flushes per day, Litres saved per flush
- **Dripping tap loss** (L/day) — fields: Drips per minute, ml per drip
- **Rain tank capture** (L/month) — fields: Roof area (m²), Rain (mm/month), Runoff share (0-1)
- **Garden watering need** (L/week) — fields: Area (m²), Litres per m²/week
- **Washing machine use** (L/year) — fields: Loads per week, Litres per load
- **Dishwasher vs hand saving** (L/week) — fields: Loads per week, Hand washing (L/load), Machine (L/load)
- **Bath vs shower difference** (L) — fields: Bath (L), Shower minutes, Flow (L/min)
- **Water bill saving** (€/year) — fields: Saved (m³/year), Price (€/m³)
- **Pool evaporation** (L/week) — fields: Pool area (m²), Evaporation (mm/day)
- **Daily use per person** (L/person/day) — fields: Household use (L/day), People

## Honest limits

- Flow rates and prices differ by home and region — measure yours with a jug and timer for a truer number.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
