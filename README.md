# PACE Dashboard

A self-contained HTML mockup of a sales analytics dashboard for PACE base participants. Built as a visual reference prototype for reconfiguring a Looker Studio dashboard.

## Preview

The dashboard provides a clean, light-theme analytics interface with interactive filters, live scorecard breakdowns, batch-wise charts, and a comparative study mode.

## Features

### Scorecards
- **Overall Sales** — total enrollment count with a 4-row bifurcation:
  - Fresh Sales (no reschedule)
  - 1st Reschedule
  - 2nd Reschedule
  - 3rd+ Reschedule
- **Reschedules** — count + percentage of enrollments pending rescheduling
- **Refunds** — count + percentage of enrollments in refund process
- **Net Sales** — confirmed enrollments with percentage

### Filters (Left Sidebar)
| Filter | Type | Description |
|--------|------|-------------|
| Base Batch | Dropdown | Select a single PACE batch; all charts update |
| Comparative Study | Toggle | Enable side-by-side batch comparison |
| Batch Selector | Multi-select | Choose batches to compare (visible when toggle is on) |
| Ticket Value | Checkboxes | Filter by ticket price (₹0 / ₹9,999 / ₹14,999 / ₹15,000 / ₹19,999 / ₹21,999) |
| Closing Source | Checkboxes | Filter by lead source (Inside Sales, Seminar, Webinar, etc.) |

### Charts & Tables
- **Batch Wise Net Sales** — bar chart showing net confirmed enrollments per batch
- **PACE Overall Summary** — table with opted, overall sales, reschedules, refunds, net sales and their percentages per batch with a grand total row
- **RSC Movement Matrix** — cross-tab showing reschedule flow from original batch to final batch with intensity-scaled cells
- **Comparative Study Section** — appears at the bottom when enabled; shows a side-by-side metrics table and a grouped bar chart across selected batches

## Data

Mock data is seeded deterministically from real batch totals. Grand totals match the source dashboard exactly:

| Metric | Value |
|--------|-------|
| Overall Sales | 4,232 |
| Reschedules | 279 (6.59%) |
| Refunds | 122 (2.88%) |
| Net Sales | 3,831 (90.52%) |

Batches included: PACE 2607 MUM, 2605 BLR, 2604, 2603 BLR, 2601 MUM, 2512 BLR, 2511 DEL, 2510 HYD, 2508 BLR, 2502.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 |
| Styles | CSS3 (custom properties, no framework) |
| Logic | Vanilla JavaScript (ES6+) |
| Charts | [Chart.js 4.4.0](https://www.chartjs.org/) via CDN |
| Fonts | [Outfit](https://fonts.google.com/specimen/Outfit) + [DM Mono](https://fonts.google.com/specimen/DM+Mono) via Google Fonts |

No build step, no dependencies to install.

## Usage

1. Clone or download this repository
2. Open `index.html` in any modern browser
3. No server required — the file is fully self-contained

```bash
git clone https://github.com/your-username/pace-dashboard.git
cd pace-dashboard
open index.html      # macOS
# or
start index.html     # Windows
```

## File Structure

```
pace-dashboard/
├── index.html                # Complete dashboard (single file)
└── README.md
```

## Intended Use

This dashboard is a **visual reference prototype** for rebuilding the equivalent Looker Studio report. Use it to:

- Communicate layout and filter requirements to the Looker Studio editor
- Validate data structure assumptions before connecting live data sources
- Demo the comparative study feature to stakeholders

When connecting to live data in Looker Studio, the underlying data source should include the following fields:

| Field | Description |
|-------|-------------|
| `first_batch` | Original batch the participant enrolled in |
| `final_batch` | Batch the participant ultimately attended |
| `rsc_count` | Number of times the participant rescheduled (0 = fresh) |
| `ticket_value` | Ticket price paid |
| `closing_source` | Lead source (Inside Sales, Seminar, Webinar, etc.) |
| `status` | `net` / `rsc` / `ref` (net sale, reschedule pending, refund) |

## License

MIT
