# cre-dashboards

CRE data visualization skills for Claude Code. Produces standalone HTML artifacts with NOI waterfalls, rent roll charts, cash flow dashboards, IRR sensitivity tables, and portfolio overviews — no build step, no dependencies.

## Commands

| Command        | Description                                                        |
|----------------|--------------------------------------------------------------------|
| `/dashboard`   | Full property performance dashboard: KPI cards, NOI waterfall, YoY trend, budget vs. actual table |
| `/noi`         | NOI waterfall chart: GPI → vacancy → EGI → OpEx → NOI → debt service → cash flow |
| `/rentroll`    | Rent roll visuals: lease expiration schedule, tenant concentration, WALT, occupancy summary |
| `/portfolio`   | Portfolio comparison: asset card grid, NOI by asset, occupancy comparison, concentration charts |

## Install

```bash
claude plugin install soapboxbuild/cre-dashboards
```

## How artifacts work

Each command produces a self-contained HTML file rendered directly in Claude's artifact panel. Charts use [Chart.js 4.5.1](https://www.chartjs.org/) and layout uses [Tailwind CSS 3.4.17](https://tailwindcss.com/) — both loaded via CDN with Subresource Integrity hashes, so no local tooling is needed and the browser verifies the scripts haven't been tampered with.

Artifacts can be opened in any browser, shared as standalone files, or embedded in reports.

## License

Apache-2.0
