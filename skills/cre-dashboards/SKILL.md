---
name: cre-dashboards
description: Create rich HTML artifacts for CRE data visualization — NOI waterfalls, rent roll breakdowns, cash flow timelines, IRR sensitivity tables, cap rate comparisons, and portfolio dashboards. Use when asked to visualize property financials, create a dashboard, chart performance metrics, or build any interactive CRE visual.
---

# CRE Dashboards Skill

A reference guide for producing polished, interactive HTML artifacts for commercial real estate data visualization. All outputs are self-contained HTML files using Chart.js and Tailwind — no build step, no dependencies to install.

---

## 1. Setup

Always load Chart.js and Tailwind via CDN with pinned versions and Subresource Integrity (SRI) hashes. Never use unpinned `@4` or bare CDN URLs — a CDN compromise could inject malicious code into every artifact.

```html
<script
  src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js"
  integrity="sha384-jb8JQMbMoBUzgWatfe6COACi2ljcDdZQ2OxczGA3bGNeWe+6DChMTBJemed7ZnvJ"
  crossorigin="anonymous"></script>
<script
  src="https://cdn.tailwindcss.com/3.4.17"
  integrity="sha384-igm5BeiBt36UU4gqwWS7imYmelpTsZlQ45FZf+XBn9MuJbn4nQr7yx1yFydocC/K"
  crossorigin="anonymous"></script>
```

**Why SRI matters for artifacts:** Claude artifacts are opened directly in users' browsers. Without `integrity=`, a compromised CDN can serve arbitrary JS. With SRI the browser rejects any file whose hash doesn't match — even if the CDN is fully compromised.

**When versions need updating:** If Chart.js or Tailwind releases a new patch, recompute hashes with:
```bash
curl -s <url> | openssl dgst -sha384 -binary | openssl base64 -A
# Then prefix with "sha384-"
```

Use `Inter` or system sans-serif for typography. Design for both light and dark backgrounds — use CSS variables or Tailwind dark-mode classes when the user might view in dark mode.

---

## 2. CRE Color Palette

Use these standard semantic colors consistently across all charts and cards:

| Semantic Role       | Hex       | Usage                                      |
|---------------------|-----------|--------------------------------------------|
| Income / positive   | `#22c55e` | GPI, revenue lines, positive variances     |
| Expenses / negative | `#ef4444` | OpEx, vacancy, deductions, negative values |
| NOI                 | `#3b82f6` | NOI bars, primary KPI highlight            |
| Debt service        | `#f59e0b` | Mortgage, debt service bars                |
| Cash flow           | `#8b5cf6` | Before-tax / after-tax cash flow           |
| Neutral / grid      | `#e5e7eb` | Chart grid lines, borders, dividers        |
| Chart bg (light)    | `#ffffff` | Card backgrounds                           |
| Chart bg (dark)     | `#1e293b` | Dark mode panel backgrounds                |

Define these as JS constants at the top of every script block so they can be referenced uniformly:

```js
const COLORS = {
  income:    '#22c55e',
  expense:   '#ef4444',
  noi:       '#3b82f6',
  debt:      '#f59e0b',
  cashflow:  '#8b5cf6',
  neutral:   '#e5e7eb',
};
```

---

## 3. Chart Types for CRE Metrics

Match the chart type to the metric. Never use a line chart where a waterfall is appropriate.

### NOI Waterfall
- **Use:** Showing the income statement step-by-step from GPI to cash flow
- **Chart type:** Floating horizontal or vertical bar (Chart.js floating bar technique)
- **Steps:** Gross Potential Income → Vacancy & Credit Loss → Effective Gross Income → Operating Expenses (itemized or total) → Net Operating Income → Debt Service → Before-Tax Cash Flow
- **Colors:** Income bars green, deduction bars red, NOI bar blue, cash flow bar purple

### Rent Roll — Lease Expiration Schedule
- **Use:** Showing when leases expire year-by-year
- **Chart type:** Vertical bar chart, x=year, y=SF expiring
- **Color coding by risk:** Next 12 months = red (`#ef4444`), 12–24 months = amber (`#f59e0b`), 24+ months = green (`#22c55e`)

### Rent Roll — Tenant Concentration
- **Use:** Showing relative size of tenants
- **Chart type:** Horizontal bar chart sorted descending by SF, showing % of total on labels

### Cash Flow Timeline
- **Use:** Showing projected cash flows over a hold period
- **Chart type:** Line chart with area fill, x=year, y=cash flow or NOI
- **Include:** A reference line at $0 or target return

### IRR / Sensitivity Analysis
- **Use:** Showing how IRR changes with exit cap rate and hold period
- **Chart type:** HTML table with conditional background formatting (heatmap style)
- Not a Chart.js chart — render as a `<table>` with inline `background-color` styles

### Cap Rate Comparison
- **Use:** Benchmarking a property's cap rate against comps or market
- **Chart type:** Horizontal bar chart sorted by cap rate

### Occupancy Trend
- **Use:** Tracking occupancy over time vs. target
- **Chart type:** Line chart with a dashed reference line for target occupancy

### Budget vs. Actual
- **Use:** Comparing actual performance to budget
- **Chart type:** Grouped bar (actual + budget side-by-side) with a variance overlay line
- **Color:** Actual = blue, Budget = gray, Variance line = green/red depending on sign

### Portfolio Overview
- **Use:** Showing all assets at a glance
- **Chart type:** Card grid (HTML/CSS) with mini sparklines per asset using small Chart.js instances

---

## 4. HTML Artifact Template

Every artifact follows this standard shell. Replace `{{title}}` with the property or dashboard name.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{title}}</title>
  <script
    src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js"
    integrity="sha384-jb8JQMbMoBUzgWatfe6COACi2ljcDdZQ2OxczGA3bGNeWe+6DChMTBJemed7ZnvJ"
    crossorigin="anonymous"></script>
  <script
    src="https://cdn.tailwindcss.com/3.4.17"
    integrity="sha384-igm5BeiBt36UU4gqwWS7imYmelpTsZlQ45FZf+XBn9MuJbn4nQr7yx1yFydocC/K"
    crossorigin="anonymous"></script>
  <style>
    body { font-family: -apple-system, BlinkMacSystemFont, 'Inter', sans-serif; }
    .chart-container { position: relative; width: 100%; }
    .kpi-card { background: white; border-radius: 0.75rem; padding: 1.25rem; box-shadow: 0 1px 3px rgba(0,0,0,0.08); }
    .kpi-label { font-size: 0.75rem; font-weight: 500; color: #6b7280; text-transform: uppercase; letter-spacing: 0.05em; }
    .kpi-value { font-size: 1.875rem; font-weight: 700; color: #111827; margin-top: 0.25rem; }
    .kpi-delta { font-size: 0.8125rem; color: #6b7280; margin-top: 0.25rem; }
    .kpi-delta.positive { color: #22c55e; }
    .kpi-delta.negative { color: #ef4444; }
  </style>
</head>
<body class="bg-gray-50 min-h-screen p-6">
  <!-- Page header -->
  <div class="max-w-7xl mx-auto">
    <div class="mb-6">
      <h1 class="text-2xl font-bold text-gray-900">{{title}}</h1>
      <p class="text-sm text-gray-500 mt-1">{{subtitle}}</p>
    </div>

    <!-- KPI Cards Row -->
    <div class="grid grid-cols-2 md:grid-cols-5 gap-4 mb-8" id="kpi-row">
      <!-- Cards inserted here -->
    </div>

    <!-- Charts -->
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <div class="bg-white rounded-xl shadow-sm p-5">
        <h2 class="text-base font-semibold text-gray-800 mb-4">{{chart1 title}}</h2>
        <div class="chart-container" style="height: 320px;">
          <canvas id="chart1"></canvas>
        </div>
      </div>
      <!-- Additional chart panels... -->
    </div>
  </div>

  <script>
    // Color constants
    const COLORS = {
      income: '#22c55e', expense: '#ef4444', noi: '#3b82f6',
      debt: '#f59e0b', cashflow: '#8b5cf6', neutral: '#e5e7eb',
    };

    // Financial formatters
    const fmt = {
      currency: (v) => new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(v),
      abbrev: (v) => {
        if (Math.abs(v) >= 1e6) return '$' + (v / 1e6).toFixed(1) + 'M';
        if (Math.abs(v) >= 1e3) return '$' + (v / 1e3).toFixed(0) + 'K';
        return '$' + v;
      },
      pct: (v) => v.toFixed(1) + '%',
    };

    // Chart.js global defaults
    Chart.defaults.font.family = "-apple-system, BlinkMacSystemFont, 'Inter', sans-serif";
    Chart.defaults.color = '#6b7280';
    Chart.defaults.plugins.legend.position = 'bottom';
    Chart.defaults.plugins.tooltip.callbacks = {};

    // Charts initialized here
  </script>
</body>
</html>
```

---

## 5. Key Metrics Cards (KPI Row)

Always show summary KPIs at the top of every dashboard. Standard CRE KPIs:

| Metric        | Format          | Color logic                        |
|---------------|-----------------|------------------------------------|
| NOI           | `$1.2M`         | Always blue                        |
| Cap Rate      | `5.8%`          | Green if above market, red if below|
| DSCR          | `1.42x`         | Green ≥1.25, amber 1.0–1.25, red <1.0 |
| Occupancy     | `94.2%`         | Green ≥90%, amber 80–90%, red <80% |
| Cash-on-Cash  | `8.4%`          | Green ≥8%, amber 5–8%, red <5%     |

Card HTML pattern:
```html
<div class="kpi-card">
  <div class="kpi-label">Net Operating Income</div>
  <div class="kpi-value">$1.2M</div>
  <div class="kpi-delta positive">↑ 4.2% vs prior year</div>
</div>
```

---

## 6. Financial Formatting Rules

Always use `Intl.NumberFormat` — never manually format with string concatenation.

```js
// Currency (full)
const fmtCurrency = (v) => new Intl.NumberFormat('en-US', {
  style: 'currency', currency: 'USD', maximumFractionDigits: 0
}).format(v);

// Abbreviated (for chart labels and KPI cards)
const fmtAbbrev = (v) => {
  const abs = Math.abs(v);
  const sign = v < 0 ? '-' : '';
  if (abs >= 1e6) return sign + '$' + (abs / 1e6).toFixed(1) + 'M';
  if (abs >= 1e3) return sign + '$' + (abs / 1e3).toFixed(0) + 'K';
  return sign + '$' + abs;
};

// Percentage (1 decimal)
const fmtPct = (v) => v.toFixed(1) + '%';

// Multiplier (for DSCR, equity multiple)
const fmtMult = (v) => v.toFixed(2) + 'x';
```

Formatting rules:
- **Negative numbers:** Red color (`color: #ef4444`) — apply via inline style or a `.negative` CSS class
- **Zero:** Gray color (`color: #9ca3af`)
- **Large numbers:** Abbreviate above $10K in chart labels, show full in tooltips
- **Percentages:** Always 1 decimal place (e.g., `94.2%` not `94%`)

---

## 7. NOI Waterfall Specifics

The waterfall is the signature CRE chart. Use Chart.js floating bars (an array of `[start, end]` values).

**Steps and colors:**
1. Gross Potential Income — green, starts at 0
2. Vacancy & Credit Loss — red, floats down from GPI
3. Effective Gross Income — blue, cumulative total line (optional)
4. Operating Expenses — red, floats down from EGI
5. Net Operating Income — blue, cumulative
6. Debt Service — amber, floats down from NOI
7. Before-Tax Cash Flow — purple, final cumulative

**Float calculation:**
```js
// For each step, compute [bottom, top] for Chart.js floating bar
// Positive items: [previous_total, previous_total + value]
// Negative items: [previous_total + value, previous_total]  (inverted for visual)
// Subtotal bars: [0, cumulative] with a different color
```

**Data labels:** Always show the dollar amount on or near each bar. Use Chart.js `datalabels` plugin or manually position with `afterDatasetsDraw`.

**Example data for a 50,000 SF office building:**

```js
const waterfallData = {
  gpi:        2_500_000,   // $50/SF market rent × 50,000 SF
  vacancy:     -125_000,   // 5% vacancy
  egi:        2_375_000,
  expenses:    -950_000,   // $19/SF opex
  noi:        1_425_000,
  debtService: -855_000,   // ~60% LTV, 6.5% rate
  cashFlow:     570_000,
};
```

---

## 8. Rent Roll Chart Specifics

### Lease Expiration Schedule
```js
// x-axis: years (current year through current year + 10)
// y-axis: SF expiring in that year
// Color function based on proximity:
const expirationColor = (year) => {
  const yearsOut = year - new Date().getFullYear();
  if (yearsOut <= 1) return '#ef4444';   // red — near-term risk
  if (yearsOut <= 2) return '#f59e0b';   // amber — watch
  return '#22c55e';                      // green — comfortable
};
```

### WALT (Weighted Average Lease Term)
Display prominently as a KPI card. Formula:
```js
const walt = tenants.reduce((sum, t) => sum + t.sf * t.remainingYears, 0) /
             tenants.reduce((sum, t) => sum + t.sf, 0);
```
Show as: `4.2 years` in large bold text.

### Tenant Concentration
Horizontal bar chart sorted descending by SF. Show % of total NRA as bar labels.
```js
// Sort tenants by sf descending, show top 10
const topTenants = [...tenants].sort((a, b) => b.sf - a.sf).slice(0, 10);
```

---

## 9. Portfolio Dashboard Layout

For multi-asset dashboards, use a two-tier layout:

**Tier 1 — Asset Card Grid (top)**
```html
<div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4 mb-8">
  <!-- One card per asset -->
  <div class="bg-white rounded-xl p-4 shadow-sm border border-gray-100">
    <div class="flex items-start justify-between mb-3">
      <div>
        <div class="font-semibold text-gray-900">123 Main Street</div>
        <div class="text-xs text-gray-500">Office · Chicago, IL · 85,000 SF</div>
      </div>
      <span class="px-2 py-1 bg-green-50 text-green-700 text-xs font-medium rounded-full">Stabilized</span>
    </div>
    <div class="grid grid-cols-3 gap-2 text-sm">
      <div><div class="text-xs text-gray-400">NOI</div><div class="font-semibold">$2.1M</div></div>
      <div><div class="text-xs text-gray-400">Cap Rate</div><div class="font-semibold">5.8%</div></div>
      <div><div class="text-xs text-gray-400">Occupancy</div><div class="font-semibold text-green-600">96%</div></div>
    </div>
    <canvas id="sparkline-1" height="40" class="mt-3 w-full"></canvas>
  </div>
</div>
```

**Tier 2 — Portfolio Charts (bottom)**
- NOI by asset: horizontal bar sorted by NOI
- Occupancy comparison: grouped bar or dot plot
- Cap rate scatter vs. asset type (if data available)

Assign each asset a consistent color from a palette and use that color across all charts for that asset:
```js
const ASSET_COLORS = ['#3b82f6','#22c55e','#f59e0b','#8b5cf6','#ef4444','#06b6d4','#84cc16'];
```

---

## 10. Responsive Design

Charts must resize with their container. Always:
- Wrap `<canvas>` in a `.chart-container` div with `position: relative`
- Set height on the container div, not the canvas
- Use `responsive: true, maintainAspectRatio: false` in Chart.js options

```js
const chart = new Chart(ctx, {
  type: 'bar',
  data: { ... },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    // ...
  }
});
```

Use percentage widths for chart panels. Max-width the entire dashboard:
```html
<div class="max-w-7xl mx-auto px-4">
```

---

## 11. Interactivity

**Tooltips:** Always format tooltip values using the financial formatters. Override the default tooltip callback:
```js
plugins: {
  tooltip: {
    callbacks: {
      label: (ctx) => ' ' + fmtCurrency(ctx.parsed.y),
      title: (items) => items[0].label,
    }
  }
}
```

**Dataset toggles:** When showing multiple series (e.g., actual vs. budget), Chart.js legend click-to-toggle works by default. Ensure legend is visible (`display: true`).

**Simple filter:** For portfolio dashboards with many assets, include a small toggle row:
```html
<div class="flex gap-2 mb-4 flex-wrap" id="asset-filters">
  <!-- Render one button per asset type -->
</div>
```
Use vanilla JS event listeners — no frameworks needed.

---

## 12. IRR Sensitivity Table

Render as an HTML `<table>` — not a Chart.js chart. Two axes:
- **Rows:** Exit cap rate (e.g., 4.5% → 7.5% in 0.5% steps)
- **Columns:** Hold period (3, 5, 7, 10 years) OR entry price/LTV

Conditional background formatting:
```js
function irrBgColor(irr) {
  if (irr >= 0.15) return '#dcfce7';   // green-100
  if (irr >= 0.10) return '#fef9c3';   // yellow-100
  return '#fee2e2';                     // red-100
}
function irrTextColor(irr) {
  if (irr >= 0.15) return '#15803d';   // green-700
  if (irr >= 0.10) return '#a16207';   // yellow-700
  return '#b91c1c';                     // red-700
}
```

Table cell markup:
```html
<td style="background:${irrBgColor(irr)}; color:${irrTextColor(irr)}; 
           padding:0.5rem 1rem; text-align:center; font-weight:600;">
  ${fmtPct(irr * 100)}
</td>
```

---

## 13. DSCR & Debt Yield Display

DSCR is a critical underwriting metric. Display as an oversized colored number with context:

```html
<div class="kpi-card text-center">
  <div class="kpi-label">Debt Service Coverage Ratio</div>
  <div class="text-5xl font-black mt-2" id="dscr-value" style="color: #22c55e;">1.67x</div>
  <div class="mt-2 text-xs text-gray-500">
    NOI: <span class="font-medium text-gray-700">$1,425,000</span> /
    Debt Service: <span class="font-medium text-gray-700">$855,000</span>
  </div>
  <div class="mt-3 flex justify-center gap-4 text-xs">
    <span class="text-green-600 font-medium">≥1.25 Healthy</span>
    <span class="text-amber-500 font-medium">1.0–1.25 Watch</span>
    <span class="text-red-500 font-medium">&lt;1.0 Default Risk</span>
  </div>
</div>
```

Color logic:
```js
function dscrColor(dscr) {
  if (dscr >= 1.25) return '#22c55e';
  if (dscr >= 1.0)  return '#f59e0b';
  return '#ef4444';
}
```

Debt Yield = NOI / Loan Amount. Display alongside DSCR. Healthy range is typically 8–12%.

---

## 14. Complete Working Example — NOI Waterfall (50,000 SF Office)

This is a full, copy-paste-ready HTML artifact using Chart.js floating bars. Adapt the data for any property.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NOI Waterfall — 123 Main Street</title>
  <script
    src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js"
    integrity="sha384-jb8JQMbMoBUzgWatfe6COACi2ljcDdZQ2OxczGA3bGNeWe+6DChMTBJemed7ZnvJ"
    crossorigin="anonymous"></script>
  <script
    src="https://cdn.tailwindcss.com/3.4.17"
    integrity="sha384-igm5BeiBt36UU4gqwWS7imYmelpTsZlQ45FZf+XBn9MuJbn4nQr7yx1yFydocC/K"
    crossorigin="anonymous"></script>
  <style>
    body { font-family: -apple-system, BlinkMacSystemFont, 'Inter', sans-serif; }
    .kpi-card { background: white; border-radius: 0.75rem; padding: 1.25rem; box-shadow: 0 1px 3px rgba(0,0,0,0.08); }
  </style>
</head>
<body class="bg-gray-50 p-6">
  <div class="max-w-5xl mx-auto">

    <div class="mb-6">
      <h1 class="text-2xl font-bold text-gray-900">123 Main Street — NOI Waterfall</h1>
      <p class="text-sm text-gray-500 mt-1">50,000 SF Class B Office · Chicago, IL · FY 2024</p>
    </div>

    <!-- KPI Cards -->
    <div class="grid grid-cols-2 md:grid-cols-5 gap-4 mb-8">
      <div class="kpi-card">
        <div style="font-size:0.7rem;font-weight:500;color:#6b7280;text-transform:uppercase;letter-spacing:.05em">NOI</div>
        <div style="font-size:1.75rem;font-weight:700;color:#3b82f6;margin-top:0.2rem">$1.43M</div>
        <div style="font-size:0.75rem;color:#22c55e;margin-top:.2rem">↑ 3.8% YoY</div>
      </div>
      <div class="kpi-card">
        <div style="font-size:0.7rem;font-weight:500;color:#6b7280;text-transform:uppercase;letter-spacing:.05em">Cap Rate</div>
        <div style="font-size:1.75rem;font-weight:700;color:#111827;margin-top:0.2rem">5.8%</div>
        <div style="font-size:0.75rem;color:#6b7280;margin-top:.2rem">Mkt: 6.0–6.5%</div>
      </div>
      <div class="kpi-card">
        <div style="font-size:0.7rem;font-weight:500;color:#6b7280;text-transform:uppercase;letter-spacing:.05em">DSCR</div>
        <div style="font-size:1.75rem;font-weight:700;color:#22c55e;margin-top:0.2rem">1.67x</div>
        <div style="font-size:0.75rem;color:#6b7280;margin-top:.2rem">Min req: 1.25x</div>
      </div>
      <div class="kpi-card">
        <div style="font-size:0.7rem;font-weight:500;color:#6b7280;text-transform:uppercase;letter-spacing:.05em">Occupancy</div>
        <div style="font-size:1.75rem;font-weight:700;color:#22c55e;margin-top:0.2rem">95%</div>
        <div style="font-size:0.75rem;color:#6b7280;margin-top:.2rem">47,500 / 50,000 SF</div>
      </div>
      <div class="kpi-card">
        <div style="font-size:0.7rem;font-weight:500;color:#6b7280;text-transform:uppercase;letter-spacing:.05em">Cash-on-Cash</div>
        <div style="font-size:1.75rem;font-weight:700;color:#8b5cf6;margin-top:0.2rem">7.9%</div>
        <div style="font-size:0.75rem;color:#6b7280;margin-top:.2rem">$570K / $7.2M equity</div>
      </div>
    </div>

    <!-- Waterfall Chart -->
    <div class="bg-white rounded-xl shadow-sm p-5">
      <h2 class="text-base font-semibold text-gray-800 mb-4">Income Statement Waterfall</h2>
      <div style="position:relative;height:380px;">
        <canvas id="waterfall"></canvas>
      </div>
    </div>

  </div>

  <script>
    // ── Data ──────────────────────────────────────────────────────────────────
    const GPI        =  2_500_000;   // $50/SF × 50,000 SF
    const VACANCY    =   -125_000;   // 5%
    const EGI        = GPI + VACANCY;
    const OPEX       =   -950_000;   // $19/SF
    const NOI        = EGI + OPEX;
    const DEBT_SVC   =   -855_000;   // 60% LTV @ 6.5%, 25yr am
    const CASH_FLOW  = NOI + DEBT_SVC;

    // ── Floating bar calculation ──────────────────────────────────────────────
    // Each bar is [bottom, top]. Subtotal bars start from 0.
    const bars = [
      { label: 'Gross Potential\nIncome',    val: GPI,       start: 0,         isSubtotal: false },
      { label: 'Vacancy &\nCredit Loss',     val: VACANCY,   start: GPI,       isSubtotal: false },
      { label: 'Effective\nGross Income',    val: EGI,       start: 0,         isSubtotal: true  },
      { label: 'Operating\nExpenses',        val: OPEX,      start: EGI,       isSubtotal: false },
      { label: 'Net Operating\nIncome',      val: NOI,       start: 0,         isSubtotal: true  },
      { label: 'Debt\nService',              val: DEBT_SVC,  start: NOI,       isSubtotal: false },
      { label: 'Before-Tax\nCash Flow',      val: CASH_FLOW, start: 0,         isSubtotal: true  },
    ];

    const floatData = bars.map(b => {
      if (b.isSubtotal) return [0, b.val];
      return b.val >= 0 ? [b.start, b.start + b.val] : [b.start + b.val, b.start];
    });

    const barColors = bars.map(b => {
      if (b.isSubtotal) {
        if (b.label.includes('NOI'))      return '#3b82f6';
        if (b.label.includes('Cash'))     return '#8b5cf6';
        return '#64748b';
      }
      return b.val >= 0 ? '#22c55e' : '#ef4444';
    });

    // ── Formatters ────────────────────────────────────────────────────────────
    const fmtAbbrev = (v) => {
      const abs = Math.abs(v), sign = v < 0 ? '-' : '';
      if (abs >= 1e6) return sign + '$' + (abs/1e6).toFixed(2) + 'M';
      if (abs >= 1e3) return sign + '$' + (abs/1e3).toFixed(0) + 'K';
      return sign + '$' + abs;
    };
    const fmtFull = (v) => new Intl.NumberFormat('en-US', {
      style:'currency', currency:'USD', maximumFractionDigits:0
    }).format(v);

    // ── Chart ─────────────────────────────────────────────────────────────────
    const ctx = document.getElementById('waterfall').getContext('2d');
    new Chart(ctx, {
      type: 'bar',
      data: {
        labels: bars.map(b => b.label),
        datasets: [{
          label: 'NOI Waterfall',
          data: floatData,
          backgroundColor: barColors,
          borderColor: barColors.map(c => c + 'dd'),
          borderWidth: 1,
          borderRadius: 4,
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: { display: false },
          tooltip: {
            callbacks: {
              label: (ctx) => {
                const [lo, hi] = ctx.raw;
                const val = hi - lo;
                return ' ' + fmtFull(val);
              },
              title: (items) => items[0].label.replace('\n', ' '),
            }
          }
        },
        scales: {
          x: {
            grid: { display: false },
            ticks: { font: { size: 11 } }
          },
          y: {
            grid: { color: '#f1f5f9' },
            ticks: {
              callback: (v) => fmtAbbrev(v),
              font: { size: 11 }
            }
          }
        },
        // Draw data labels on bars
        animation: {
          onComplete: function() {
            const chart = this;
            const { ctx: c, data, chartArea } = chart;
            c.save();
            c.font = 'bold 11px Inter, sans-serif';
            c.textAlign = 'center';
            data.datasets[0].data.forEach((range, i) => {
              const [lo, hi] = range;
              const val = hi - lo;
              const meta = chart.getDatasetMeta(0);
              const bar = meta.data[i];
              const y = val >= 0 ? bar.y - 6 : bar.y + bar.height + 14;
              c.fillStyle = barColors[i];
              c.fillText(fmtAbbrev(val), bar.x, y);
            });
            c.restore();
          }
        }
      }
    });
  </script>
</body>
</html>
```

---

## Quick Reference: When to Use Each Command

| User asks for...                    | Use command    |
|-------------------------------------|----------------|
| "Show me the property performance"  | `/dashboard`   |
| "Break down the NOI"                | `/noi`         |
| "Show lease expirations"            | `/rentroll`    |
| "Compare all my assets"             | `/portfolio`   |
| Any CRE chart or visualization      | This skill directly |

## Data Extraction Tips

When the user provides PDFs, rent rolls, or financial statements:
1. Extract the key line items first (GPI, vacancy, expenses, NOI, debt service)
2. Confirm units (per SF vs. total, annual vs. monthly)
3. Note the date/period for the header
4. Ask for the property name and address if not in the document
5. Default to annual figures for the waterfall
