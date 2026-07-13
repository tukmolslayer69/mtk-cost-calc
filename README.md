# Made to Kanto — 3D Print Cost Calculator

Offline, single-file web calculator for exact per-unit costing and pricing of 3D prints (PHP ₱).

**Live:** `https://YOURNAME.github.io/mtk-cost-calc/` (enable GitHub Pages → Settings → Pages → `main` `/root`)

## What it does

Per-print cost breakdown and suggested pricing, mirroring our spreadsheet cost model:

- **Filament** — `(grams + purge) × ₱/kg ÷ 1000`
- **Electricity** — `print hours × (printer watts ÷ 1000 × ₱/kWh)`
- **Depreciation** — `print hours × (printer capex ÷ useful-life hours)`
- **Labor** — `minutes ÷ 60 × ₱/hr`
- **Components / add-ons** — unlimited parts per print (NFC tag, keyring, packaging…), each with quantity
- **Total COGS**, **suggested price** = `COGS ÷ (1 − channel fee% − target margin%)`
- **Profit**, **actual margin**, **profit per print-hour**, **break-even price**

## Features

- Editable libraries: printers, filaments, sales-channel fees, components (₱/piece from bulk pack price ÷ qty)
- Multi-component add-on list per print
- Batch quantity totals (COGS, revenue, machine time, filament)
- "Where your ₱ goes" cost-composition bar
- Saved product table with averages + CSV export
- All data stored locally in the browser (localStorage) — no internet, no accounts

## Usage

Open `index.html` in any browser. That's it.

## Hosting

Static file — host free on GitHub Pages, Netlify, Cloudflare Pages, or any static host.
