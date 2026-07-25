# Product Serviceability Dashboard

> Aha Monday Dashboard for Serviceability — Real-time Product Tracking & Release Highlights powered by Monday.com

This dashboard connects to a Monday.com board and displays per-product serviceability metrics,
monthly change deltas, top highlights, and exports MOR (Monthly Operating Review) reports to
both text and PowerPoint formats.

## Features

- **Monthly Operating Review (MOR) Report** — export to `.txt` or `.pptx`
- **Last 30 Days Delta** — new, delivered, cancelled, and modified items per product
- **Total Items in Each State** — overall + per-product status distribution
- **Top 3 Highlights of the Month** — ranked by impact
- **Analytics Charts** — status distribution, delivery trend, completion rate, items by product
- **Filterable Items Table** — filter by product and status
- **IBM Carbon Design System** — consistent IBM design language

## Usage

1. Open `index.html` in a browser (or deploy to any static hosting)
2. Enter your **Monday.com API Token** (Profile → Developers → API)
3. Enter your **Board ID** (visible in the board URL: `monday.com/boards/[ID]`)
4. Click **Load Dashboard Data**

## File Structure

```
.
├── index.html          # Main dashboard page
├── css/
│   └── styles.css      # IBM Carbon Design System theme
└── js/
    ├── monday-api.js   # Monday.com GraphQL API service
    └── dashboard.js    # Dashboard controller & MOR export logic
```

## Export Formats

| Button | Output | Use case |
|--------|--------|----------|
| Quick Export MOR Report | `.pptx` or `.txt` | One-click MOR export |
| Export to Text | `.txt` | Plain-text report for email |
| Export to PowerPoint | `.pptx` | Presentation for management |

## Source

Originally published at https://rpatnani.github.io/monday-dashboard/

Copied to: https://github.com/rpatnani/Product-Serviceability-Dashboard

---

*Made with IBM Bob*
